---
id: gans
title: GANs from DCGAN to StyleGAN
code: GA
subtitle: Các loss, mã DCGAN, Pix2Pix, CycleGAN và StyleGAN. Các mặc định, dấu hiệu thất bại và cách khắc phục.
hue: 12
sources: phases/08-generative-ai/01-generative-models-taxonomy-history, phases/08-generative-ai/03-gans-generator-discriminator, phases/08-generative-ai/04-conditional-gans-pix2pix, phases/08-generative-ai/05-stylegan, phases/04-computer-vision/09-image-generation-gans
source_hash: bcbf16df3147b7bf
---

## StyleGAN generator
type: architecture
from: phases/08-generative-ai/05-stylegan/docs/en.md

```arch
node | z | 1,1 | z | N(0, I), 512 dims | store
node | map | 2,1 | Mapping network | 8-layer MLP | model
node | w | 3,1 | w in W | roughly disentangled | store
node | const | 1,2 | Learned constant | 4×4×512 | store
node | synth | 2,2 | Synthesis block | upsample, conv, AdaIN, noise | gpu
node | img | 3,2 | Image | 4 up to 1024 | client
node | noise | 1,3 | Per-layer noise | learned per-channel scale | process
edge | z | map |
edge | map | w |
edge | w | synth | AdaIN at every block
edge | const | synth |
edge | noise | synth |
edge | synth | img | resolution doubles
```

## One training step
type: flow
from: phases/04-computer-vision/09-image-generation-gans/docs/en.md, phases/08-generative-ai/03-gans-generator-discriminator/docs/en.md, phases/08-generative-ai/03-gans-generator-discriminator/code/main.py

1. **Lấy mẫu**: lấy một batch thật và nhiễu `z` từ N(0, I).
2. **Bước D**: chấm điểm các ảnh thật so với 1 và `G(z).detach()` so với 0.
3. **Bước G**: tạo các mẫu giả mới. Chấm điểm `D(G(z))` so với 1.
4. **Lặp lại**: một bước D, rồi một bước G, mỗi batch.
5. **Thăm dò**: mỗi 100 bước, đếm các mẫu theo mode. Cảnh báo dưới 50.
6. **Kiểm tra**: xem 64 mẫu ở cuối mỗi epoch.
7. **Cân bằng**: `p_G = p_data` và D xuất 0.5 ở mọi nơi.

## Losses and formulas
type: concepts
from: phases/04-computer-vision/09-image-generation-gans/docs/en.md, phases/08-generative-ai/03-gans-generator-discriminator/docs/en.md, phases/08-generative-ai/04-conditional-gans-pix2pix/docs/en.md, phases/08-generative-ai/05-stylegan/docs/en.md

- **Minimax**: $\min_G \max_D \; \mathbb{E}_x[\log D(x)] + \mathbb{E}_z[\log(1 - D(G(z)))]$
- **Loss D**: binary cross-entropy với thật = 1 và giả = 0.
- **Loss G**: $-\log D(G(z))$. Đây là dạng không bão hòa.
- **WGAN**: $\text{loss}_D = \mathbb{E}[D(\text{fake})] - \mathbb{E}[D(\text{real})]$, $\text{loss}_G = -\mathbb{E}[D(\text{fake})]$
- **Pix2Pix G**: $-\log D(x, G(x)) + \lambda \cdot \lVert y - G(x) \rVert_1$
- **Chu kỳ**: $F(G(x)) \approx x$ và $G(F(y)) \approx y$.
- **AdaIN**: $y_{\text{scale}} \cdot \frac{x - \mathrm{mean}(x)}{\mathrm{std}(x)} + y_{\text{bias}}$
- **Cắt ngắn**: $w' = \hat{w} + \psi \cdot (w - \hat{w})$. $\psi < 1$ đánh đổi đa dạng lấy chất lượng.

## DCGAN train_step
type: annotated-code
lang: python
from: phases/04-computer-vision/09-image-generation-gans/code/main.py, phases/04-computer-vision/09-image-generation-gans/docs/en.md

```python
opt_d.zero_grad()
d_real = D(real)                    # logits, sigmoid only in the loss
d_fake = D(G(z).detach())           # no gradient flows into G
loss_d = (F.binary_cross_entropy_with_logits(d_real, torch.ones_like(d_real))
          + F.binary_cross_entropy_with_logits(d_fake, torch.zeros_like(d_fake)))
loss_d.backward()
opt_d.step()
opt_g.zero_grad()
d_fake = D(G(z))                    # second pass keeps the graph
loss_g = F.binary_cross_entropy_with_logits(d_fake, torch.ones_like(d_fake))
loss_g.backward()                   # non-saturating G loss
opt_g.step()
```

## Tasks in code
type: task-table
from: phases/04-computer-vision/09-image-generation-gans/code/main.py, phases/04-computer-vision/09-image-generation-gans/docs/en.md, phases/08-generative-ai/04-conditional-gans-pix2pix/code/main.py, phases/08-generative-ai/05-stylegan/code/main.py

| Tác vụ | Mã |
|---|---|
| Xây dựng bộ sinh | `Generator(z_dim=64, img_channels=3, feat=32)` |
| Bọc một conv D trong SN | `spectral_norm(c)` |
| Tạo các bộ tối ưu hóa | `Adam(lr=2e-4, betas=(0.5, 0.999))` |
| Lấy mẫu trong chế độ eval | `sample(G, n=8, z_dim=z_dim, device=device)` |
| Đếm các tham số | `sum(p.numel() for p in G.parameters())` |
| Điều kiện hóa G hoặc D | `inp = z + one_hot(c, num_classes)` |
| Ánh xạ z sang w | `w = mapping(z, mapping_net)` |
| Cắt ngắn w | `w_bar[i] + psi * (w_test[i] - w_bar[i])` |

## Four GANs side by side
type: comparison
from: phases/04-computer-vision/09-image-generation-gans/docs/en.md, phases/08-generative-ai/04-conditional-gans-pix2pix/docs/en.md, phases/08-generative-ai/05-stylegan/docs/en.md
span: 2

| Yếu tố | DCGAN | Pix2Pix | CycleGAN | StyleGAN |
|---|---|---|---|---|
| Đầu vào | nhiễu z | ảnh x, dropout làm nhiễu | ảnh từ miền X | z được ánh xạ sang w |
| Bộ sinh | các conv chuyển vị, đầu ra tanh | U-Net với các skip | G: X sang Y và F: Y sang X | hằng số cộng AdaIN mỗi block |
| Loss bổ sung | không có | λ nhân L1 | tính nhất quán chu kỳ | regularization độ dài đường đi trong StyleGAN2 |
| Dữ liệu | chỉ các ảnh | ghép cặp (x, y) | không ghép cặp | miền hẹp, khuôn mặt |
| Dùng cho | đường cơ sở 32x32 | phác thảo thành ảnh | ngựa thành ngựa vằn, các mùa | các khuôn mặt chân thực, chỉnh sửa |

## One pass against many steps
type: comparison
from: phases/08-generative-ai/04-conditional-gans-pix2pix/docs/en.md, phases/08-generative-ai/05-stylegan/docs/en.md

| Yếu tố | Pix2Pix | SD-Img2Img | SDXL-Turbo | ControlNet + SDXL |
|---|---|---|---|---|
| Số bước | 1 | 20 | 1-4 | 20-30 |
| 512² trên một L4 | ~30 ms | ~1.2 s | ~0.15-0.35 s | ~3-5 s |

## Defaults
type: defaults
from: phases/04-computer-vision/09-image-generation-gans/docs/en.md, phases/04-computer-vision/09-image-generation-gans/code/main.py, phases/08-generative-ai/04-conditional-gans-pix2pix/docs/en.md, phases/08-generative-ai/05-stylegan/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Adam `lr` | 2e-4 | Mặc định DCGAN cho G và D |
| Adam `betas` | (0.5, 0.999) | Beta1 thấp |
| `z_dim` | 64 | Nhiễu cho DCGAN 32x32 |
| Độ dốc LeakyReLU D | 0.2 | Mọi lớp D |
| Pix2Pix λ trên L1 | 100 | Bắt đầu ở đây, anneal xuống |
| Trường PatchGAN | ~70×70 | Pixel mỗi ô đầu ra |
| Cắt ngắn ψ | 0.7 | Dùng 1.0 cho đa dạng |
| Tỷ lệ TTUR | 2-4 | D học nhanh hơn G |

## Troubleshooting
type: troubleshooting
from: phases/04-computer-vision/09-image-generation-gans/docs/en.md, phases/08-generative-ai/03-gans-generator-discriminator/docs/en.md, phases/08-generative-ai/04-conditional-gans-pix2pix/docs/en.md, phases/08-generative-ai/05-stylegan/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Loss D thấp, loss G dao động, sự đa dạng giảm | Mode collapse | Minibatch discrimination, spectral norm, các nhãn |
| Độ chính xác D ~100%, loss G rất lớn và tĩnh | D thắng | D nhỏ hơn, tốc độ học D thấp hơn, làm trơn nhãn |
| Cả hai loss dao động không có xu hướng | Dao động | TTUR hoặc loss Wasserstein |
| D trên độ chính xác 95% | D quá mạnh | Giảm tốc độ học D 2-5x |
| Một mode thật không bao giờ xuất hiện | G ghi nhớ một mode | Nhiễu trên các đầu vào D, hoặc WGAN-GP |
| Đầu ra bỏ qua điều kiện | Tín hiệu điều kiện yếu trong D | Điều kiện hóa D sớm, projection D |
| Đầu ra Pix2Pix mờ | Trọng số L1 quá cao | Anneal λ xuống khi đã ổn định |
| Các artifact giọt nước | AdaIN đặt trung bình về không | Khử điều chế trọng số của StyleGAN2 |

## Terms
type: glossary
from: phases/08-generative-ai/03-gans-generator-discriminator/docs/en.md, phases/04-computer-vision/09-image-generation-gans/docs/en.md, phases/08-generative-ai/04-conditional-gans-pix2pix/docs/en.md, phases/08-generative-ai/05-stylegan/docs/en.md

- **DCGAN**: các conv có stride, batch norm, ReLU trong G, LeakyReLU trong D.
- **WGAN-GP**: khoảng cách Wasserstein cộng hình phạt gradient.
- **SN**: spectral norm. Chặn hằng số Lipschitz của từng lớp D.
- **TTUR**: quy tắc cập nhật hai thang thời gian. Hai tốc độ học.
- **cGAN**: GAN có điều kiện. G(z, c) và D(x, c) đều thấy điều kiện.
- **PatchGAN**: D xuất một lưới N × N các điểm theo patch.
- **AdaIN**: chuẩn hóa thực thể thích nghi. Chuẩn hóa, rồi đổi tỷ lệ và dịch chuyển theo w.
- **FID**: Khoảng cách Fréchet Inception. Thấp hơn là tốt hơn.

## Use X when
type: tips
from: phases/04-computer-vision/09-image-generation-gans/docs/en.md, phases/08-generative-ai/03-gans-generator-discriminator/docs/en.md, phases/08-generative-ai/04-conditional-gans-pix2pix/docs/en.md, phases/08-generative-ai/05-stylegan/docs/en.md, phases/08-generative-ai/01-generative-models-taxonomy-history/docs/en.md

- **GAN**: sinh thời gian thực dưới 10 ms, chuyển phong cách, chuyển đổi ảnh sang ảnh.
- **StyleGAN3**: các khuôn mặt người chân thực với một tư thế cố định.
- **Pix2Pix**: hàng nghìn ví dụ ghép cặp, một tác vụ hẹp và suy luận nhanh.
- **CycleGAN**: chuyển đổi ảnh không có dữ liệu ghép cặp.
- **Mạng ánh xạ được đóng băng**: thích nghi miền từ một vài ảnh.
- **Diffusion hoặc flow matching**: bất cứ thứ gì đa mode hoặc mở.

## Questions
type: qa
from: phases/04-computer-vision/09-image-generation-gans/docs/en.md, phases/08-generative-ai/04-conditional-gans-pix2pix/docs/en.md, phases/08-generative-ai/05-stylegan/docs/en.md, phases/08-generative-ai/01-generative-models-taxonomy-history/docs/en.md

- **Tại sao `G(z).detach()` trong bước D?** Nó ngăn các gradient vào G trong cập nhật D.
- **Tại sao loss không bão hòa?** Ban đầu `D(G(z))` gần không. Loss G gốc khi đó có các gradient biến mất.
- **Tại sao chuyển sang chế độ eval trước khi lấy mẫu?** Batch norm khi đó dùng các thống kê chạy.
- **Tại sao D thấy cặp (x, y)?** Không có x, D không thể kiểm tra tính nhất quán.
- **Tại sao StyleGAN vẫn được phát hành?** Một lượt lan truyền xuôi. Dưới 10 ms cho một khuôn mặt 1024² trên một 4090.
- **GAN có thể cho p(x) không?** Không. Nó là một mô hình mật độ ngầm định. Nó chỉ lấy mẫu.
