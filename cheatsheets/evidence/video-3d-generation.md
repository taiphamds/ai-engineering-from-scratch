# Evidence: cheatsheets/video-3d-generation.md

Abbreviations: V = phases/08-generative-ai/10-video-generation, G = phases/08-generative-ai/12-3d-generation, GS = phases/04-computer-vision/22-3d-gaussian-splatting, W = phases/04-computer-vision/28-world-models-video-diffusion. d = docs/en.md, c = code/main.py.

## Video diffusion pipeline (architecture, 8 nodes, 7 edges)
- Video gồm T khung hình: V/d:12, W/d:55
- VAE 3D, nén không-thời gian: V/d:14, 27
- Chia thành patch [t_p, h_p, w_p]: V/d:27
- Prompt với chú thích lại dày đặc: V/d:39
- Bộ mã hóa văn bản T5-XXL, cross-attention: V/d:39
- Video DiT với embedding vị trí 3D và attention chia tách: V/d:31-34, W/d:61-64
- Latent đã khử nhiễu, dự đoán ε hoặc v: V/d:43
- Khung hình từ giải mã VAE: V/d:23 (chia patch, DiT, giải mã)

## Render and fit Gaussian splats (flow, 8 steps)
1. Chiếu với tham số ngoại tại và nội tại camera: GS/d:47
2. Gán vào các tile không gian màn hình 16x16: GS/d:48
3. Sắp xếp độ sâu theo từng tile: GS/d:49
4. Tổng hợp alpha từ trước ra sau: GS/d:50-51
5. Loss pixel đã render so với ground truth: GS/d:92
6. Cập nhật (mu, q, s, alpha, c_lm) bằng gradient descent: GS/d:92
7. Sao chép nhỏ, chia lớn, gradient cao: GS/d:98-99
8. Cắt tỉa độ mờ thấp, ~30,000 vòng lặp: GS/d:92, 100

## Formulas and numbers (concepts, 8)
- Sigma = R S S^T R^T: GS/d:39
- Sigma' = J W Sigma W^T J^T (2 × 2): GS/d:67
- C = sum alpha_i T_i c_i, tích T_i: GS/d:81-82, giống NeRF: GS/d:88
- (L+1)^2 cơ sở mỗi kênh, bậc 3 cho 16: GS/d:39, 106
- ~60 float mỗi Gaussian, 240 MB cho năm triệu: GS/d:41
- công thức số lượng token: W/d:58
- chi phí chia tách (H*W) * T^2 và T * (H*W)^2, O((THW)^2): W/d:64, 216
- 240 khung hình, ~1.5 GB: V/d:12, 142

## Tiny video DiT (annotated-code, 9 lines)
- vid = torch.randn(1, 4, 8, 16, 16), (N, C, T, H, W): W/d:240, W/c:84
- TinyVideoDiT(in_channels=4, dim=64, depth=2, heads=2): W/c:85
- lưới (4, 8, 8), đầu ra (1, 256, 32): W/d:248
- self.patch(x), Conv3d với stride bằng kernel: W/c:58, W/c:9-13, W/d:155
- view và reshape attention thời gian: W/c:36-37
- view và reshape attention không gian: W/c:40-41
- residual MLP: W/c:44

## Fit 2D splats to an image (annotated-code, 10 lines)
- Splats2D(num_splats=64, image_size=64), Adam lr=0.05, 200 bước: GS/d:255-258
- pred, mse_loss, zero_grad, backward, step: GS/d:259-261
- rasterise_2d trả về từ forward: GS/d:231
- alphas.clamp(0.0, 0.99): GS/c:30
- torch.argsort(depths), giá trị vô hướng được học cho thứ tự: GS/c:32, GS/d:162
- out = out + (T * a)... và T = T * (1.0 - a): GS/c:40-41

## Functions in the lessons (task-table, 8)
- count_tokens(T, H, W, p_t=2, p_h=8, p_w=8): W/c:64
- rope_3d(tokens, t_dim, h_dim, w_dim, grid): W/d:162
- DividedAttentionBlock(dim=64, heads=2): W/c:23
- patchify_with_pos(noisy): V/c:139
- frame_deltas(clip): V/c:187
- eval_2d_gaussian(means, covs, points): GS/c:8
- R @ S @ R.transpose(-1, -2): GS/c:65
- eval_sh_degree_3(sh_coeffs, dirs): GS/c:108

## nerfstudio and export (command-table, 7)
- pip install nerfstudio gsplat: GS/d:322
- ví dụ ns-download-data: GS/d:323
- ns-train splatfacto --data path/to/data, 10-30 phút trên RTX 4090: GS/d:324, 327
- .ply đám mây thô, di động, lớn nhất: GS/d:331
- .splat định dạng lượng tử hóa: GS/d:332
- KHR_gaussian_splatting glTF, di động giữa các trình xem: GS/d:333
- UsdVolParticleField3DGaussianSplat OpenUSD 26.03: GS/d:15, 334

## 3D representations side by side (comparison, 4 rows)
- NeRF: trọng số MLP, tích phân tia, chậm hơn 100-1000x, huấn luyện lại để chỉnh sửa: GS/d:19, G/d:60
- 3DGS: Gaussian tường minh, raster hóa và tổng hợp alpha, ~100 fps ở 1080p trên một 4090, tịnh tiến một tập con: G/d:29, GS/d:21
- Triplane: ba lưới 2-D thẳng hàng theo trục: G/d:142; ray-marching + MLP: G/d:152; LRM ~5 s: G/d:47
- Mesh: vật liệu PBR: G/d:145, engine trò chơi: G/d:124; TripoSR ~1 s: G/d:51; remesher: G/d:109

## World model families (comparison, 4 rows)
- Đầu vào và đầu ra của ba họ: W/d:32-40
- Sora 2 không thể được điều khiển giữa rollout: W/d:48
- Genie 3 được điều kiện hóa theo hành động với hành động latent: W/d:49, 71
- DreamerV3 điều kiện hóa hành động tường minh: W/d:50

## Defaults in the code (defaults, 8)
- patch_t=2, patch_h=2, patch_w=2: W/c:7, giảm một nửa T, H, W: W/d:155
- dim=64: W/c:7
- heads=2: W/c:23
- p_h=8, p_w=8, p_t=2 trong count_tokens: W/c:64
- num_splats=64 trong file mã: GS/c:46
- lr=0.05 trong tài liệu, 0.08 trong mã: GS/d:256, GS/c:119
- chặn alpha 0.99: GS/c:30
- ~100k Gaussian ban đầu từ các điểm SfM: GS/d:102

## Troubleshooting (troubleshooting, 8)
- nhấp nháy do lấy mẫu độc lập từng khung hình: V/d:97
- attention 3D đầy đủ OOM, phân tách: V/d:98
- clip dài hơn 10s bị lệch, cửa sổ trượt và khung hình chính: V/d:101
- thiếu biểu diễn đối tượng bền vững: W/d:79, kiểm tra tính hợp lý trước khi phát hành: W/d:274
- thiếu nhất quán giữa góc nhìn, diffusion đa góc nhìn với attention dùng chung: G/d:106
- splat bùng nổ lên 10M, tăng mật độ + cắt tỉa: G/d:108
- lỗ mesh, chạy remesher: G/d:109
- ValueError khi t_dim+h_dim+w_dim != D: W/d:170-171

## Questions (qa, 6)
- 3DGS 100+ fps, vài phút, chỉnh sửa trực tiếp: GS/d:21
- cùng phương trình trường bức xạ: GS/d:88
- băng thông bộ nhớ, không phải FLOPs: V/d:142
- chú thích chi tiết hơn ~10x: V/d:99
- diffusion đa góc nhìn rồi fit 3D: G/d:19
- FVD và CLIPScore mỗi khung hình: W/d:104-105
