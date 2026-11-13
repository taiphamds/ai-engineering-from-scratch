---
id: video-3d-vision
title: Video, Depth and 3D Vision
code: VD
subtitle: Lấy mẫu khung hình, mô hình hóa thời gian, render NeRF và Gaussian splat, dự đoán độ sâu và theo dõi đối tượng qua các khung hình.
hue: 190
sources: phases/04-computer-vision/12-video-understanding, phases/04-computer-vision/13-3d-vision-nerf, phases/04-computer-vision/22-3d-gaussian-splatting, phases/04-computer-vision/26-monocular-depth, phases/04-computer-vision/27-multi-object-tracking, phases/04-computer-vision/28-world-models-video-diffusion
source_hash: c86ac84265db2ca6
---

## Video models
type: concepts
from: phases/04-computer-vision/12-video-understanding/docs/en.md

- **2D + pool**: CNN cho từng khung hình, lấy trung bình theo thời gian.
- **Conv 3D**: kernel (T, H, W). Mô hình hóa chuyển động.
- **I3D**: mở rộng kernel 2D dọc theo thời gian.
- **(2+1)D**: conv không gian 2D, rồi conv thời gian 1D.
- **Chia tách**: attention theo thời gian, rồi không gian.
- **Đồng đều**: T khung hình cách đều. Mặc định 2D+pool.
- **Dày đặc**: cửa sổ liên tiếp ngẫu nhiên. Conv 3D.
- **Độ chính xác clip / video**: một clip hoặc trung bình các clip.

## Pick a 3D, depth or tracking model
type: concepts
from: phases/04-computer-vision/13-3d-vision-nerf/docs/en.md, phases/04-computer-vision/22-3d-gaussian-splatting/docs/en.md, phases/04-computer-vision/26-monocular-depth/docs/en.md, phases/04-computer-vision/27-multi-object-tracking/docs/en.md

- **NeRF**: một MLP là cảnh. Mất hàng giờ để huấn luyện.
- **3DGS**: Gaussian tường minh. Mất vài phút để huấn luyện.
- **Depth Anything V3**: tương đối, DINOv2 đóng băng.
- **ZoeDepth**: theo đơn vị đo. Nhạy với tham số nội tại.
- **Marigold**: độ sâu diffusion. 10-50 bước.
- **ByteTrack**: xe và người ở 30+ fps.
- **DeepSORT**: che khuất nặng, đặc trưng ReID.
- **SAM 3.1 Multiplex**: đám đông thuộc một lớp.

## Tracking by detection
type: architecture
from: phases/04-computer-vision/27-multi-object-tracking/docs/en.md

```arch
node | frame | 1,1 | Frame t | video input | client
node | det | 2,1 | Detector | detections at t | model
node | assoc | 3,1 | Hungarian assignment | IoU, cosine, motion
node | upd | 4,1 | Update | matched tracks
node | prev | 1,2 | Tracks up to t-1 | | store
node | kal | 2,2 | Kalman predict | constant velocity
node | born | 3,2 | Birth | new tracks
node | age | 4,2 | Age unmatched | delete after N
edge | frame | det |
edge | det | assoc | detections
edge | prev | kal |
edge | kal | assoc | predicted boxes
edge | assoc | upd | matched
edge | assoc | born | unmatched detections
edge | assoc | age | unmatched tracks
```

## Formulas
type: concepts
from: phases/04-computer-vision/13-3d-vision-nerf/docs/en.md, phases/04-computer-vision/22-3d-gaussian-splatting/docs/en.md, phases/04-computer-vision/26-monocular-depth/docs/en.md, phases/04-computer-vision/27-multi-object-tracking/docs/en.md

- **PointNet**: $f(P) = \max_{p \in P} \mathrm{MLP}(p)$. Thứ tự điểm không làm nó thay đổi.
- **Mã hóa vị trí**: $\sin(2^l \pi p), \cos(2^l \pi p)$ lên đến $L = 10$ mức.
- **Render thể tích**: $C = \sum_i T_i (1 - e^{-\sigma_i \delta_i}) c_i$, $T_i = e^{-\sum_{j<i} \sigma_j \delta_j}$
- **Hình dạng 3DGS**: $\Sigma = R S S^T R^T$. Trên màn hình $\Sigma' = J W \Sigma W^T J^T$.
- **Pixel 3DGS**: $C = \sum_i \alpha_i T_i c_i$, $T_i = \prod_{j<i} (1 - \alpha_j)$
- **Nâng pinhole**: $X = (u - c_x) d / f_x$, $Y = (v - c_y) d / f_y$, $Z = d$
- **AbsRel**: trung bình của $|d_{pred} - d_{gt}| / d_{gt}$. Thấp hơn thì tốt hơn.
- **MOTA**: $1 - (FN + FP + \mathrm{IDSW}) / GT$

## Frames, inflation and (2+1)D
type: annotated-code
lang: python
from: phases/04-computer-vision/12-video-understanding/docs/en.md, phases/04-computer-vision/12-video-understanding/code/main.py

```python
idx = sample_uniform(num_frames_total, T)          # even spread
idx = sample_dense(num_frames_total, T)            # contiguous window
model = FramePool(num_classes=10)                  # ResNet-18 per frame, mean over T
x = torch.randn(2, 8, 3, 224, 224)                 # (N, T, 3, H, W)
conv2d = nn.Conv2d(3, 64, kernel_size=3, padding=1, bias=False)
conv3d = inflate_2d_to_3d(conv2d, time_kernel=3)   # repeat on time, divide by 3
c = Conv2Plus1D(3, 64)                             # spatial, then temporal
c(torch.randn(1, 3, 8, 56, 56))                    # same 3D input as conv3d
```

## Render one NeRF ray
type: annotated-code
lang: python
from: phases/04-computer-vision/13-3d-vision-nerf/docs/en.md, phases/04-computer-vision/13-3d-vision-nerf/code/main.py

```python
y = positional_encoding(x, L=10)                   # (5, 3) to (5, 60)
t_vals = torch.linspace(2.0, 6.0, N)               # N = 64 samples on the ray
delta = torch.cat([t_vals[1:] - t_vals[:-1], torch.full_like(t_vals[:1], 1e10)])
alpha = 1.0 - torch.exp(-sigma * delta)            # opacity of each sample
trans = torch.cumprod(torch.cat([torch.ones_like(alpha[..., :1]), 1.0 - alpha + 1e-10], dim=-1), dim=-1)[..., :-1]
weights = alpha * trans                            # transmittance times opacity
rendered = (weights.unsqueeze(-1) * rgb).sum(dim=-2)  # pixel colour
depth = (weights * t_vals).sum(dim=-1)             # depth along the ray
```

## Depth metrics and lifting
type: annotated-code
lang: python
from: phases/04-computer-vision/26-monocular-depth/docs/en.md, phases/04-computer-vision/26-monocular-depth/code/main.py

```python
aligned = align_scale_shift(pred, gt)              # fit a * pred + b for relative depth
abs_rel_error(aligned, gt)                         # 0.05-0.1 for production models
delta_accuracy(pred, target, threshold=1.25)       # 0.9+ for SOTA
intr = (320.0, 320.0, 160.0, 120.0)                # fx, fy, cx, cy
pc = depth_to_point_cloud(depth, intr)             # (H, W, 3)
pipe = pipeline(task="depth-estimation", model="depth-anything/Depth-Anything-V2-Large-hf")
out = pipe(image)
depth_np = np.array(out["depth"])                  # PIL grayscale to numpy
```

## IoU and Hungarian association
type: annotated-code
lang: python
from: phases/04-computer-vision/27-multi-object-tracking/docs/en.md, phases/04-computer-vision/27-multi-object-tracking/code/main.py

```python
iou = bbox_iou(track_boxes, det_boxes)             # (tracks, detections)
cost = 1 - iou
cost[iou < self.iou_threshold] = 1e6               # block weak matches
row, col = linear_sum_assignment(cost)             # minimum total cost
for r, c in zip(row, col):
    if cost[r, c] < 1.0:
        self.tracks[r].update(det_boxes[c], frame)
self.tracks = [t for t in self.tracks if frame - t.last_frame <= self.max_age]
tracker = SimpleTracker()                          # iou_threshold=0.3, max_age=5
tracks = tracker.step(dets, f)                     # list of (id, bbox)
```

## Commands and exports
type: command-table
from: phases/04-computer-vision/22-3d-gaussian-splatting/docs/en.md, phases/04-computer-vision/27-multi-object-tracking/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `pip install nerfstudio gsplat` | Cài đặt các công cụ 3DGS |
| `ns-download-data example` | Lấy một bộ dữ liệu ví dụ |
| `ns-train splatfacto --data path/to/data` | Huấn luyện 3DGS, 10-30 phút trên một RTX 4090 |
| `.ply` | Đám mây Gaussian thô. Di động, file lớn nhất |
| `.splat` | Định dạng lượng tử hóa |
| `KHR_gaussian_splatting` | Chuẩn glTF giữa các trình xem |
| `UsdVolParticleField3DGaussianSplat` | Schema OpenUSD |
| `model.track(source, tracker="bytetrack.yaml")` | YOLOv8 với ByteTrack |

## Defaults and numbers
type: defaults
from: phases/04-computer-vision/12-video-understanding/docs/en.md, phases/04-computer-vision/13-3d-vision-nerf/docs/en.md, phases/04-computer-vision/22-3d-gaussian-splatting/docs/en.md, phases/04-computer-vision/26-monocular-depth/docs/en.md, phases/04-computer-vision/27-multi-object-tracking/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Khung hình mỗi clip T | 8, 16, 32, hoặc 64 | T lớn hơn, nhiều tín hiệu và tính toán hơn |
| `time_kernel` | 3 | Trọng số mở rộng được chia cho nó |
| NeRF `L` | 10 | Hướng dùng `L_dir=4` |
| Mẫu mỗi tia | 64 | t từ 2.0 đến 6.0 |
| Bậc SH | 3 | 16 hệ số mỗi kênh, 48 float |
| Vòng lặp 3DGS | ~30,000 | Tăng ~100k Gaussian lên 1-5M |
| `iou_threshold` của tracker | 0.3 | Với `max_age=5` |
| Ngưỡng delta | 1.25 | Tỷ lệ pixel trong phạm vi 25% |

## Troubleshooting
type: troubleshooting
from: phases/04-computer-vision/12-video-understanding/docs/en.md, phases/04-computer-vision/13-3d-vision-nerf/docs/en.md, phases/04-computer-vision/26-monocular-depth/docs/en.md, phases/04-computer-vision/27-multi-object-tracking/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| "Mở cửa" bằng "đóng cửa" | Pooling thời gian bất biến theo thứ tự | Dùng conv 3D hoặc (2+1)D |
| BN hỏng sau khi mở rộng | Trọng số chưa được điều chỉnh tỷ lệ | Chia cho `time_kernel` |
| NeRF trông mờ | Không có mã hóa vị trí | Thêm đặc trưng Fourier |
| Đúng thứ tự, sai mét | Mô hình độ sâu tương đối | Mô hình theo đơn vị đo cộng tham số nội tại |
| Độ sâu sai trên kính, gương | Bề mặt phản chiếu | Đừng tin những pixel đó |
| AbsRel cao trên đầu ra MiDaS | Tỷ lệ và độ dịch chưa căn chỉnh | `align_scale_shift` trước |
| Đổi ID gần đám đông | Liên kết chỉ dựa trên IoU | Lượt thứ hai ByteTrack hoặc ReID |
| Mất track trong che khuất ngắn | Không có mô hình chuyển động | Thêm bước dự đoán Kalman |

## Questions
type: qa
span: 2
from: phases/04-computer-vision/12-video-understanding/docs/en.md, phases/04-computer-vision/22-3d-gaussian-splatting/docs/en.md, phases/04-computer-vision/26-monocular-depth/docs/en.md, phases/04-computer-vision/27-multi-object-tracking/docs/en.md

- **Tại sao 3DGS đạt chất lượng NeRF?** Cả hai dùng cùng phương trình tổng hợp.
- **Tại sao bắt đầu với 2D + pool?** Nó tái sử dụng trọng số ImageNet. Nó thường nằm trong khoảng 5-10 điểm.
- **Metric theo dõi nào?** IDF1 cho ai là ai. HOTA cho thể thao và so sánh.
- **Một ảnh không thể cho điều gì?** Tỷ lệ tuyệt đối khi không có tham số nội tại, và hình học bị che khuất.
- **Tại sao giữ các box có độ tin cậy thấp?** ByteTrack ghép chúng ở lượt thứ hai. Điều này khôi phục các che khuất ngắn.
