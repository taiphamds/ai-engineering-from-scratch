# Evidence: cheatsheets/video-3d-vision.md

Abbreviations: P04 = phases/04-computer-vision. L12 = P04/12-video-understanding, L13 = P04/13-3d-vision-nerf, L22 = P04/22-3d-gaussian-splatting, L26 = P04/26-monocular-depth, L27 = P04/27-multi-object-tracking. d = docs/en.md, c = code/main.py.

## Video models (concepts, 8)
- 2D + pool, CNN 2D mỗi khung hình, lấy trung bình theo thời gian, không thể mô hình hóa chuyển động: L12/d:46, 54
- Conv 3D kernel (T, H, W), mô hình hóa chuyển động, C3D, I3D, SlowFast: L12/d:61, 66
- I3D mở rộng kernel 2D dọc theo thời gian, 3x3 thành 3x3x3: L12/d:63
- (2+1)D không gian 2D + thời gian 1D, ít tham số hơn: L12/d:211, 265
- Attention chia tách, một theo thời gian, một theo không gian: L12/d:81
- Lấy mẫu đồng đều, mặc định cho 2D+pool: L12/d:99
- Lấy mẫu dày đặc, cửa sổ liên tiếp ngẫu nhiên, conv 3D: L12/d:100
- Độ chính xác cấp clip so với cấp video, báo cáo cả hai: L12/d:107-111

## Pick a 3D, depth or tracking model (concepts, 8)
- NeRF, MLP là cảnh, mất hàng giờ để huấn luyện: L13/d:73, 112, L22/d:19
- 3DGS Gaussian tường minh, mất vài phút để huấn luyện: L22/d:21
- Depth Anything V3 độ sâu tương đối, DINOv2 đóng băng: L26/d:32, 48, 70
- ZoeDepth độ sâu theo đơn vị đo, nhạy với tham số nội tại: L26/d:32
- Marigold diffusion, 10-50 bước khử nhiễu: L26/d:80
- ByteTrack cho người đi bộ / xe ở 30+ fps: L27/d:255
- DeepSORT / StrongSORT che khuất nặng, ReID: L27/d:257
- SAM 3.1 Object Multiplex cho nhiều thể hiện của một lớp trong đám đông: L27/d:256

## Tracking by detection (architecture, 8 nodes)
- Khung hình t: L27/d:31
- Bộ phát hiện, các phát hiện tại t: L27/d:31
- Gán Hungarian IoU / cosine / chuyển động: L27/d:34
- Cập nhật các track đã ghép: L27/d:36
- Track đến t-1: L27/d:32
- Dự đoán Kalman, vận tốc không đổi: L27/d:32-33, 58
- Tạo track mới: L27/d:37
- Tăng tuổi track chưa ghép, xóa sau N: L27/d:38

## Formulas (concepts, 8)
- PointNet f(P) = max MLP(p), bất biến hoán vị: L13/d:42-48
- Mã hóa vị trí sin/cos(2^l pi p), lên đến L=10: L13/d:92-96
- Render thể tích C(r), T_i, delta_i: L13/d:100-106
- Sigma = R S S^T R^T, Sigma' = J W Sigma W^T J^T: L22/d:39, 64-71
- C_pixel = sum alpha_i T_i c_i, T_i = prod (1 - alpha_j): L22/d:79-86
- Pinhole X, Y, Z: L26/d:86-93
- AbsRel mean(|d_pred - d_gt| / d_gt), thấp hơn thì tốt hơn: L26/d:101
- MOTA 1 - (FN + FP + đổi ID) / GT: L27/d:93

## Frames, inflation and (2+1)D (annotated-code, 8 lines)
- sample_uniform, sample_dense: L12/d:133, 140, L12/c:7, 16
- FramePool(num_classes=10), ResNet-18 mỗi khung hình, trung bình theo T: L12/d:152, 175
- x = torch.randn(2, 8, 3, 224, 224), (N, T, 3, H, W): L12/d:168, 176
- conv2d 3 sang 64, inflate_2d_to_3d(conv2d, time_kernel=3), chia cho time_kernel: L12/d:191, 199-200, 207
- Conv2Plus1D(3, 64) trên torch.randn(1, 3, 8, 56, 56): L12/d:203, 229-230

## Render one NeRF ray (annotated-code, 8 lines)
- positional_encoding(x, L=10), (5, 3) sang (5, 60): L13/d:186-189, L13/c:32
- t_vals = torch.linspace(2.0, 6.0, N), N = 64: L13/d:251-252
- delta, alpha, trans, weights, rendered, depth: L13/d:242-247, L13/c:68-69

## Depth metrics and lifting (annotated-code, 8 lines)
- align_scale_shift(pred, gt), a * pred + b: L26/d:136, 192
- abs_rel_error, 0.05-0.1 cho production: L26/d:101, 193
- delta_accuracy threshold=1.25, 0.9+ SOTA: L26/d:102, 124
- intr = (320.0, 320.0, 160.0, 120.0), fx, fy, cx, cy: L26/d:161, 170
- depth_to_point_cloud(depth, intr), (H, W, 3): L26/d:171-172
- pipeline depth-estimation Depth-Anything-V2-Large-hf, out["depth"] PIL thang xám sang numpy: L26/d:204-211

## IoU and Hungarian association (annotated-code, 10 lines)
- bbox_iou(track_boxes, det_boxes), cost = 1 - iou, 1e6 dưới ngưỡng: L27/d:167-169, L27/c:50
- linear_sum_assignment(cost): L27/d:174, L27/c:54
- cập nhật khi cost < 1.0: L27/d:175-177
- bỏ track cũ hơn max_age: L27/d:185, L27/c:66
- SimpleTracker iou_threshold=0.3, max_age=5: L27/d:151, L27/c:33
- tracker.step(dets, f) trả về (t.id, t.bbox): L27/d:186, 210

## Commands and exports (command-table, 8)
- pip install nerfstudio gsplat: L22/d:322
- ví dụ ns-download-data: L22/d:323
- ns-train splatfacto --data path/to/data, 10-30 phút trên RTX 4090: L22/d:324-327
- .ply đám mây Gaussian thô, di động, file lớn nhất: L22/d:331
- .splat định dạng lượng tử hóa: L22/d:332
- KHR_gaussian_splatting chuẩn glTF: L22/d:333
- UsdVolParticleField3DGaussianSplat OpenUSD: L22/d:334
- model.track(source, tracker="bytetrack.yaml"), YOLOv8 + ByteTrack: L27/d:248

## Defaults and numbers (defaults, 8)
- T 8, 16, 32, hoặc 64, T lớn hơn nhiều tín hiệu và tính toán hơn: L12/d:103
- time_kernel 3, chia cho nó: L12/d:188, 207
- NeRF L 10, L_dir=4: L13/d:96, 198
- 64 mẫu, t 2.0 đến 6.0: L13/d:251-252, 260
- Bậc SH 3, 16 hệ số mỗi kênh, 48 float: L22/d:39
- ~30,000 vòng lặp: L22/d:92; ~100k đến 1-5M Gaussian: L22/d:102
- iou_threshold 0.3, max_age=5: L27/d:151
- delta 1.25, trong phạm vi 25%: L26/d:102, 252

## Troubleshooting (troubleshooting, 8)
- pooling thời gian bất biến theo thứ tự, mở cửa so với đóng cửa: L12/d:55; dùng mô hình chuyển động: L12/d:66, 73
- chia cho time_kernel để giữ thống kê BN: L12/d:207
- NeRF mờ khi không có mã hóa vị trí: L13/d:90, 96
- độ sâu tương đối không có mốc theo đơn vị đo, mô hình theo đơn vị đo cần tham số nội tại: L26/d:29-32, 64
- bề mặt phản chiếu cho độ sâu có vẻ hợp lý nhưng sai: L26/d:66
- align_scale_shift trước abs_rel_error cho MiDaS: L26/d:152
- giai đoạn thứ hai ByteTrack khôi phục các lần đổi ID gần đám đông, DeepSORT ReID: L27/d:51, 68
- dự đoán Kalman tiếp tục track qua che khuất ngắn: L27/d:58, 270

## Questions (qa, 5)
- 3DGS cùng phương trình với render thể tích NeRF: L22/d:88
- 2D+pool tái sử dụng backbone ImageNet, trong khoảng 5-10 điểm: L12/d:181
- IDF1 cho ai là ai, HOTA cho thể thao và so sánh học thuật: L27/d:97
- không có tỷ lệ tuyệt đối khi không có tham số nội tại, không có hình học bị che khuất: L26/d:64-65
- giai đoạn thứ hai độ tin cậy thấp ByteTrack khôi phục che khuất ngắn: L27/d:68
