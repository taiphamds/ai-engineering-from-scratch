---
id: video-3d-generation
title: Video and 3D Generation
code: V3
subtitle: Các patch DiT video và attention chia tách, các mô hình thế giới, Gaussian splat, NeRF và 3D đa góc nhìn. Các công thức và cách khắc phục.
hue: 170
sources: phases/08-generative-ai/10-video-generation, phases/08-generative-ai/12-3d-generation, phases/04-computer-vision/22-3d-gaussian-splatting, phases/04-computer-vision/28-world-models-video-diffusion
source_hash: 25b0ab34ed437c9b
---

## Video diffusion pipeline
type: architecture
from: phases/08-generative-ai/10-video-generation/docs/en.md, phases/04-computer-vision/28-world-models-video-diffusion/docs/en.md

```arch
node | vid | 1,1 | Video | T frames | client
node | vae | 2,1 | 3D VAE | spatiotemporal compression | model
node | patch | 3,1 | Patchify | t_p, h_p, w_p patches | process
node | txt | 1,2 | Prompt | dense re-captions | client
node | te | 2,2 | Text encoder | T5-XXL | model
node | dit | 3,2 | Video DiT | 3D positions, divided attention | gpu
node | lat | 4,2 | Denoised latent | ε or v prediction | store
node | out | 4,1 | Frames | VAE decode | client
edge | vid | vae |
edge | vae | patch | latent
edge | patch | dit | tokens
edge | txt | te |
edge | te | dit | cross-attention
edge | dit | lat | each step
edge | lat | out |
```

## Render and fit Gaussian splats
type: flow
from: phases/04-computer-vision/22-3d-gaussian-splatting/docs/en.md

1. **Chiếu**: ánh xạ mỗi Gaussian 3D sang 2D với các ngoại tham số và nội tham số camera.
2. **Chia ô**: gán mỗi Gaussian 2D vào các ô màn hình 16x16.
3. **Sắp xếp**: sắp xếp các Gaussian theo độ sâu trong mỗi ô.
4. **Tổng hợp**: hòa trộn từ trước ra sau vào màu pixel.
5. **Loss**: so sánh bản render với ảnh ground-truth.
6. **Backprop**: cập nhật `(mu, q, s, alpha, c_lm)` bằng gradient descent.
7. **Làm dày đặc**: nhân bản các Gaussian nhỏ và tách các Gaussian lớn nơi gradient cao.
8. **Cắt tỉa**: loại bỏ các Gaussian có độ đục thấp. Huấn luyện trong ~30,000 vòng lặp.

## Formulas and numbers
type: concepts
from: phases/04-computer-vision/22-3d-gaussian-splatting/docs/en.md, phases/04-computer-vision/28-world-models-video-diffusion/docs/en.md, phases/08-generative-ai/10-video-generation/docs/en.md

- **Hiệp phương sai**: $\Sigma = R S S^T R^T$ từ quaternion và các thang tỷ lệ.
- **Phép chiếu**: $\Sigma' = J W \Sigma W^T J^T$, một hiệp phương sai 2 × 2.
- **Tổng hợp**: $C = \sum_i \alpha_i T_i c_i$ với $T_i = \prod_{j < i} (1 - \alpha_j)$. NeRF sử dụng cùng phương trình.
- **Màu SH**: bậc L cho $(L+1)^2$ số hạng mỗi kênh. Bậc 3 cho 16 số hạng.
- **Kích thước Gaussian**: khoảng 60 số thực. Năm triệu Gaussian sử dụng 240 MB.
- **Các token video**: $(T / P_t) \cdot (H / P_h) \cdot (W / P_w)$
- **Attention chia tách**: $(HW) \cdot T^2 + T \cdot (HW)^2$ thay vì $O((THW)^2)$.
- **Video thô**: 10 s 1080p tại 24 fps là 240 frame, khoảng 1.5 GB.

## Tiny video DiT
type: annotated-code
lang: python
from: phases/04-computer-vision/28-world-models-video-diffusion/code/main.py, phases/04-computer-vision/28-world-models-video-diffusion/docs/en.md

```python
vid = torch.randn(1, 4, 8, 16, 16)                # (N, C, T, H, W)
model = TinyVideoDiT(in_channels=4, dim=64, depth=2, heads=2)
out, grid = model(vid)                            # grid (4, 8, 8), out (1, 256, 32)
tokens, grid = self.patch(x)                      # Conv3d, stride equals kernel
xt = x.view(n, T, H * W, d).permute(0, 2, 1, 3).reshape(n * H * W, T, d)
a, _ = self.time_attn(self.ln1(xt), self.ln1(xt), self.ln1(xt), need_weights=False)
xs = xt.view(n, T, H * W, d).reshape(n * T, H * W, d)
a, _ = self.space_attn(self.ln2(xs), self.ln2(xs), self.ln2(xs), need_weights=False)
xs = xs + self.mlp(self.ln3(xs))                  # MLP after time and space
```

## Fit 2D splats to an image
type: annotated-code
lang: python
from: phases/04-computer-vision/22-3d-gaussian-splatting/docs/en.md, phases/04-computer-vision/22-3d-gaussian-splatting/code/main.py

```python
model = Splats2D(num_splats=64, image_size=64)
opt = torch.optim.Adam(model.parameters(), lr=0.05)
for step in range(200):
    pred = model((64, 64))                        # rasterise_2d inside
    loss = F.mse_loss(pred, target)
    opt.zero_grad(); loss.backward(); opt.step()
alphas = alphas.clamp(0.0, 0.99)                  # in rasterise_2d
order = torch.argsort(depths)                     # learned depth scalar in 2D
out = out + (T * a)[..., None] * colours_sorted[i][None, None, :]
T = T * (1.0 - a)                                 # transmittance
```

## Functions in the lessons
type: task-table
from: phases/04-computer-vision/28-world-models-video-diffusion/code/main.py, phases/04-computer-vision/28-world-models-video-diffusion/docs/en.md, phases/04-computer-vision/22-3d-gaussian-splatting/code/main.py, phases/08-generative-ai/10-video-generation/code/main.py

| Tác vụ | Mã |
|---|---|
| Đếm các token video | `count_tokens(T, H, W, p_t=2, p_h=8, p_w=8)` |
| Thêm các vị trí 3D | `rope_3d(tokens, t_dim, h_dim, w_dim, grid)` |
| Khối thời gian rồi không gian | `DividedAttentionBlock(dim=64, heads=2)` |
| Embed patch cộng thời gian | `patchify_with_pos(noisy)` |
| Đo nhấp nháy | `frame_deltas(clip)` |
| Mật độ Gaussian | `eval_2d_gaussian(means, covs, points)` |
| Xây dựng các hiệp phương sai | `R @ S @ R.transpose(-1, -2)` |
| Màu phụ thuộc góc nhìn | `eval_sh_degree_3(sh_coeffs, dirs)` |

## nerfstudio and export
type: command-table
from: phases/04-computer-vision/22-3d-gaussian-splatting/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `pip install nerfstudio gsplat` | Cài trainer và bộ raster hóa CUDA |
| `ns-download-data example` | Tải xuống dữ liệu ví dụ |
| `ns-train splatfacto --data path/to/data` | Huấn luyện 3DGS. 10-30 phút trên một RTX 4090 |
| `.ply` | Đám mây Gaussian thô. Có thể di chuyển, file lớn nhất |
| `.splat` | Định dạng được lượng tử hóa |
| `KHR_gaussian_splatting` | Tiêu chuẩn glTF, có thể di chuyển giữa các trình xem |
| `UsdVolParticleField3DGaussianSplat` | Schema OpenUSD 26.03 |

## 3D representations side by side
type: comparison
from: phases/08-generative-ai/12-3d-generation/docs/en.md, phases/04-computer-vision/22-3d-gaussian-splatting/docs/en.md
span: 2

| Yếu tố | NeRF | Gaussian splat 3D | Triplane | Mesh |
|---|---|---|---|---|
| Lưu | Các trọng số MLP | các Gaussian tường minh | ba lưới đặc trưng 2-D | bề mặt cộng vật liệu PBR |
| Render | tích phân tia | raster hóa và alpha-composite | ray-marching cộng một MLP | game engine |
| Tốc độ | chậm hơn mesh 100-1000x | ~100 fps tại 1080p trên một 4090 | LRM cho một cái trong ~5 s | TripoSR cho một cái trong ~1 s |
| Chỉnh sửa | huấn luyện lại | di chuyển một tập con các Gaussian | không được đề cập | remesh trước đưa vào sử dụng |

## World model families
type: comparison
from: phases/04-computer-vision/28-world-models-video-diffusion/docs/en.md

| Yếu tố | Sinh video | Có điều kiện theo hành động | Mô hình thế giới RL |
|---|---|---|---|
| Đầu vào | prompt văn bản hoặc hình ảnh | các frame trước + hành động | trạng thái + hành động |
| Đầu ra | các frame video | các frame tiếp theo | latent tiếp theo + phần thưởng |
| Điều hướng giữa rollout | không | có, các hành động latent | có |
| Ví dụ | Sora 2 | Genie 3 | DreamerV3 |

## Defaults in the code
type: defaults
from: phases/04-computer-vision/28-world-models-video-diffusion/code/main.py, phases/04-computer-vision/22-3d-gaussian-splatting/docs/en.md, phases/04-computer-vision/22-3d-gaussian-splatting/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `patch_t`, `patch_h`, `patch_w` | 2 | `VideoPatch3D` giảm một nửa T, H và W |
| `dim` | 64 | Độ rộng token |
| `heads` | 2 | Mỗi attention trong khối |
| `p_h`, `p_w` trong `count_tokens` | 8 | `p_t` là 2 |
| `num_splats` | 64 | `Splats2D` trong file mã |
| Adam `lr` | 0.05 | File mã sử dụng 0.08 |
| Chặn alpha | 0.99 | Giới hạn trên mỗi Gaussian |
| Các Gaussian ban đầu | ~100k | Được khởi tạo từ các điểm SfM |

## Troubleshooting
type: troubleshooting
from: phases/08-generative-ai/10-video-generation/docs/en.md, phases/08-generative-ai/12-3d-generation/docs/en.md, phases/04-computer-vision/28-world-models-video-diffusion/code/main.py, phases/04-computer-vision/28-world-models-video-diffusion/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Các frame nhấp nháy | Mỗi frame được lấy mẫu riêng | Ghép các frame qua attention hoặc nhiễu dùng chung |
| Hết bộ nhớ | Attention 3D đầy đủ | Phân tách thành không gian và thời gian |
| Các clip trên 10s drift | Các lỗi tích lũy | Các cửa sổ trượt và anchor keyframe |
| Các đối tượng biến mất hoặc gộp | Không có mô hình đối tượng bền vững | Chạy các kiểm tra tính thường tồn đối tượng trước đưa vào sử dụng |
| Fit 3D mờ | Các góc nhìn bất đồng về cấu trúc | Diffusion đa góc nhìn với attention dùng chung |
| 10M splat, overfit | Không kiểm soát làm dày đặc và cắt tỉa | Sử dụng các heuristic làm dày đặc và cắt tỉa |
| Mesh có lỗ | Cấu trúc liên kết trường ngầm định | Chạy một remesher trước đưa vào sử dụng |
| `ValueError` trong `rope_3d` | `t_dim+h_dim+w_dim` không phải D | Chia D trên ba trục |

## Questions
type: qa
from: phases/04-computer-vision/22-3d-gaussian-splatting/docs/en.md, phases/08-generative-ai/10-video-generation/docs/en.md, phases/08-generative-ai/12-3d-generation/docs/en.md, phases/04-computer-vision/28-world-models-video-diffusion/docs/en.md

- **Tại sao 3DGS thay thế NeRF?** Nó render tại 100+ fps, huấn luyện trong vài phút và chỉnh sửa trực tiếp.
- **Tại sao 3DGS khớp chất lượng NeRF?** Cả hai tích phân cùng phương trình trường bức xạ.
- **Điều gì giới hạn một DiT video tại thời điểm serving?** Băng thông bộ nhớ, không phải FLOP.
- **Điều gì cải thiện Sora nhiều nhất?** Các chú thích chi tiết hơn khoảng 10x.
- **Stack năm 2026 về 3D hoạt động thế nào?** Diffusion tạo các hình ảnh đa góc nhìn. Một fit 3D, thường là splat, theo sau.
- **Chất lượng video được đo thế nào?** FVD cho hình ảnh, CLIPScore mỗi frame cho căn chỉnh prompt.
