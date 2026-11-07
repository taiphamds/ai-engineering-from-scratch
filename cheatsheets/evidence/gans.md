# Evidence: cheatsheets/gans.md

Abbreviations: T = phases/08-generative-ai/01-generative-models-taxonomy-history, G3 = phases/08-generative-ai/03-gans-generator-discriminator, P2P = phases/08-generative-ai/04-conditional-gans-pix2pix, SG = phases/08-generative-ai/05-stylegan, CV9 = phases/04-computer-vision/09-image-generation-gans. d = docs/en.md, c = code/main.py.

## StyleGAN generator (architecture, 7 nodes, 6 edges)
- z, N(0, I) với 512 chiều: SG/d:22
- Mạng ánh xạ, MLP 8 lớp: SG/d:14, 22
- w trong W, gần như được phân tách: SG/d:124
- Hằng số được học 4×4×512: SG/d:14, 24
- Block tổng hợp upsample, conv, AdaIN, nhiễu: SG/d:24
- Ảnh, các độ phân giải từ 4 lên 1024, tăng gấp đôi: SG/d:24
- Nhiễu theo từng lớp với một hệ số theo từng kênh được học: SG/d:34
- AdaIN tại mọi độ phân giải: SG/d:3, 14

## One training step (flow, 7 steps)
1. Batch thật và z ~ N(0, I): CV9/d:31, G3/d:28
2. D chấm điểm thật so với 1 và G(z).detach() so với 0: CV9/c:58-61, CV9/d:186-188
3. Các mẫu giả mới, D(G(z)) so với 1: CV9/c:66-67, G3/d:88
4. Một bước D, một bước G: G3/d:37, CV9/d:174
5. Thăm dò mỗi 100 bước, cảnh báo dưới 50 mỗi mode: G3/c:174-180
6. Xem 64 mẫu mỗi epoch: CV9/d:102
7. p_G = p_data, D xuất 0.5 ở mọi nơi: CV9/d:54

## Losses and formulas (concepts, 8)
- Minimax: CV9/d:49
- Loss D là BCE trên thật=1, giả=0: G3/d:34
- Loss G không bão hòa -log D(G(z)): G3/d:35, CV9/d:63
- WGAN loss_D và loss_G: G3/d:133
- Pix2Pix loss_G với lambda L1: P2P/d:32
- Tính nhất quán chu kỳ F(G(x)) ≈ x, G(F(y)) ≈ y: P2P/d:41
- Công thức AdaIN: SG/d:29
- Cắt ngắn w' = ŵ + ψ(w − ŵ), ψ < 1 đánh đổi đa dạng lấy chất lượng: SG/d:36

## DCGAN train_step (annotated-code, 12 lines)
- opt_d.zero_grad, d_real, d_fake với detach: CV9/c:57-59
- loss_d là hai số hạng BCE-with-logits: CV9/c:60-61
- backward và step cho D: CV9/c:62-63
- Bước G với D(G(z)) và ones_like: CV9/c:65-69
- Sigmoid chỉ trong loss: CV9/d:170
- detach ngăn các gradient vào G: CV9/d:202

## Tasks in code (task-table, 8)
- Generator(z_dim=64, img_channels=3, feat=32): CV9/c:105
- spectral_norm(c): CV9/c:37
- Adam(lr=2e-4, betas=(0.5, 0.999)): CV9/d:239
- sample(G, n=8, z_dim=z_dim, device=device): CV9/c:123
- sum(p.numel() for p in G.parameters()): CV9/c:110
- inp = z + one_hot(c, num_classes): P2P/c:49
- w = mapping(z, mapping_net): SG/c:90
- w_bar[i] + psi * (w_test[i] - w_bar[i]): SG/c:110

## Four GANs side by side (comparison, 5 rows)
- Đầu vào: nhiễu z (CV9/d:42), ảnh x với dropout làm z (P2P/d:20), miền X (P2P/d:41), z được ánh xạ sang w (SG/d:14)
- Bộ sinh: các conv chuyển vị và tanh (CV9/d:31, 76), U-Net với các skip (P2P/d:24), G: X sang Y và F: Y sang X (P2P/d:41), hằng số cộng AdaIN (SG/d:24)
- Loss bổ sung: lambda L1 (P2P/d:32, 37), tính nhất quán chu kỳ (P2P/d:41), regularization độ dài đường đi trong StyleGAN2 (SG/d:43)
- Dữ liệu: ghép cặp (P2P/d:14), không ghép cặp (P2P/d:41), các khuôn mặt miền hẹp (SG/d:48, 100)
- Dùng cho: các ảnh 32x32 (CV9/d:13), phác thảo thành ảnh (P2P/d:100), ngựa thành ngựa vằn, mùa hè sang mùa đông (P2P/d:41), các khuôn mặt và chỉnh sửa (SG/d:48, 101)

## One pass against many steps (comparison, 2 rows)
- Số bước 1, 20, 1-4, 20-30: P2P/d:139-142
- Độ trễ tại 512² trên một L4: ~30 ms, ~1.2 s, ~0.15-0.35 s, ~3-5 s: P2P/d:137-142

## Defaults (defaults, 8)
- lr 2e-4: CV9/c:107-108, CV9/d:239
- betas (0.5, 0.999), beta1 thấp: CV9/d:239
- z_dim 64: CV9/c:100, CV9/d:117
- LeakyReLU 0.2 trên mọi lớp D: CV9/d:77
- lambda 100, anneal xuống: P2P/d:37, 89-90
- trường tiếp nhận ~70×70 mỗi ô: P2P/d:26
- psi 0.7, dùng 1.0 cho đa dạng: SG/d:36, 93
- Hệ số TTUR 2-4: CV9/d:96, 307

## Troubleshooting (troubleshooting, 8)
- Dấu hiệu mode collapse và cách khắc phục: CV9/d:85, 94
- Dấu hiệu D thắng và cách khắc phục: CV9/d:86, 95
- Dấu hiệu dao động và cách khắc phục: CV9/d:87, 96
- D trên độ chính xác 95%, giảm tốc độ học D 2-5x: G3/d:105
- G ghi nhớ một mode, nhiễu trên các đầu vào D hoặc WGAN-GP: G3/d:106
- Điều kiện bị bỏ qua, điều kiện hóa D sớm, projection D: P2P/d:88
- Trọng số L1 quá cao gây mờ, anneal: P2P/d:90
- Các artifact giọt nước, khử điều chế trọng số: SG/d:91

## Terms (glossary, 8)
- Các quy tắc DCGAN: CV9/d:73-77, G3/d:47
- WGAN-GP: G3/d:48
- Spectral norm chặn hằng số Lipschitz: CV9/d:308
- TTUR hai tốc độ học: CV9/d:307
- cGAN G(z, c), D(x, c): P2P/d:125
- PatchGAN lưới N × N: P2P/d:26
- AdaIN: SG/d:125
- FID, thấp hơn là tốt hơn: CV9/d:103

## Use X when (tips, 6)
- GAN cho thời gian thực dưới 10 ms, chuyển phong cách, ảnh sang ảnh: CV9/d:283
- StyleGAN3 cho các khuôn mặt với một tư thế cố định: G3/d:117
- Pix2Pix với hàng nghìn cặp, tác vụ hẹp, suy luận nhanh: P2P/d:109
- CycleGAN không có các cặp: P2P/d:41
- Đóng băng mạng ánh xạ để thích nghi miền: SG/d:104
- Diffusion hoặc flow matching cho đa mode, mở: G3/d:122

## Questions (qa, 6)
- detach ngăn các gradient vào G: CV9/d:202
- D(G(z)) gần không cho các gradient biến mất: CV9/d:58
- chế độ eval dùng các thống kê chạy của batch norm: CV9/d:253
- D cần cặp để kiểm tra tính nhất quán: P2P/d:22, 91
- StyleGAN3 dưới 10 ms tại 1024² trên một 4090: SG/d:107, 134
- GAN là mật độ ngầm định, không có p(x): T/d:26, 114
