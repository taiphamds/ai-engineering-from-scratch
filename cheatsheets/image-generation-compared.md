---
id: image-generation-compared
title: GANs, Diffusion and Flow Compared
code: GD
subtitle: GAN, DDPM, latent diffusion, DiT với rectified flow, flow matching và VAR. Các mục tiêu, bước, mã và cách khắc phục.
hue: 315
sources: phases/04-computer-vision/09-image-generation-gans, phases/04-computer-vision/10-image-generation-diffusion, phases/04-computer-vision/11-stable-diffusion, phases/04-computer-vision/23-diffusion-transformers-rectified-flow, phases/08-generative-ai/13-flow-matching-rectified-flows, phases/08-generative-ai/19-visual-autoregressive-var
source_hash: 45fc3bd2c684c3f5
---

## Sampling cost side by side
type: comparison
from: phases/04-computer-vision/10-image-generation-diffusion/docs/en.md, phases/04-computer-vision/11-stable-diffusion/docs/en.md, phases/04-computer-vision/23-diffusion-transformers-rectified-flow/docs/en.md, phases/08-generative-ai/19-visual-autoregressive-var/docs/en.md

| Họ | Số lượt | Ghi chú |
|---|---|---|
| GAN | một lượt lan truyền xuôi | Nhanh. Khó huấn luyện |
| DDPM | 1000 | Lịch trình beta tuyến tính |
| DDIM | 50 | Tất định. Cùng huấn luyện với DDPM |
| DPM-Solver++ 2M Karras | 20-30 | Mặc định production SD |
| Rectified flow (Euler) | 20-30 | SD3, FLUX, Z-Image |
| Schnell, Turbo, LCM | 1-4 | Được chưng cất từ một mô hình nhiều bước |
| VAR, K = 10 thang | 10 lượt | DiT cần 28-50 tại 256x256 |

## Training target side by side
type: comparison
from: phases/04-computer-vision/09-image-generation-gans/docs/en.md, phases/04-computer-vision/10-image-generation-diffusion/docs/en.md, phases/04-computer-vision/23-diffusion-transformers-rectified-flow/docs/en.md, phases/08-generative-ai/13-flow-matching-rectified-flows/docs/en.md, phases/08-generative-ai/19-visual-autoregressive-var/docs/en.md

| Họ | Mục tiêu | Loss |
|---|---|---|
| Bộ phân biệt GAN | P(thật) | Binary cross-entropy trên thật và giả |
| Bộ sinh GAN | `D(G(z))` | Cao là tốt. Dạng không bão hòa |
| DDPM | `epsilon_theta(x_t, t)` | MSE trên nhiễu thật |
| Rectified flow (4.23) | `epsilon - x0` | MSE trên vận tốc |
| Flow matching (8.13) | `x1 - x0` | Ở đây x1 là nhiễu, x0 là dữ liệu |
| VAR | Cross-entropy | Trên các mã VQ của thang tiếp theo |

## Use X when
type: tips
from: phases/04-computer-vision/09-image-generation-gans/docs/en.md, phases/04-computer-vision/11-stable-diffusion/docs/en.md, phases/04-computer-vision/23-diffusion-transformers-rectified-flow/docs/en.md, phases/08-generative-ai/13-flow-matching-rectified-flows/docs/en.md, phases/08-generative-ai/19-visual-autoregressive-var/docs/en.md

- **GAN**: sinh thời gian thực dưới 10 ms, chuyển phong cách, chuyển đổi Pix2Pix hoặc CycleGAN.
- **Latent diffusion SD 1.5**: các bản fine-tuning cộng đồng mã nguồn mở với LoRA.
- **DiT + rectified flow**: văn bản thành ảnh tiên tiến nhất. FLUX.1-schnell là mặc định mã nguồn mở.
- **Flow chưng cất (LCM-LoRA, schnell)**: độ trễ dưới 1s, 1-4 bước.
- **Flow matching**: âm thanh, video và khoa học cũng như ảnh.
- **VAR**: ImageNet có điều kiện lớp. Ít lượt hơn, mở rộng kiểu GPT.

## Stable Diffusion pipeline
type: architecture
from: phases/04-computer-vision/11-stable-diffusion/docs/en.md

```arch
node | txt | 1,1 | Text prompt | | client
node | te | 2,1 | Text encoder | CLIP-L or T5 | model
node | noise | 1,2 | Noise | 4x64x64 | store
node | unet | 3,1 | UNet | cross-attention to text | gpu
node | sched | 3,2 | Scheduler | DPM-Solver++, Euler | process
node | lat | 2,2 | Clean latent | 4x64x64 | store
node | vae | 2,3 | VAE decoder | | model
node | img | 3,3 | Image | 512x512 RGB | client
edge | txt | te |
edge | te | unet | embedding
edge | noise | unet |
edge | unet | sched |
edge | sched | lat |
edge | lat | vae |
edge | vae | img |
```

## Tasks in code
type: task-table
from: phases/04-computer-vision/09-image-generation-gans/docs/en.md, phases/04-computer-vision/10-image-generation-diffusion/code/main.py, phases/04-computer-vision/23-diffusion-transformers-rectified-flow/code/main.py, phases/08-generative-ai/19-visual-autoregressive-var/code/main.py

| Tác vụ | Mã |
|---|---|
| GAN với spectral norm | `build_sn_discriminator()` |
| Lịch trình beta tuyến tính | `linear_beta_schedule(T=1000)` |
| Lấy mẫu DDPM | `sample_ddpm(model, schedule, shape)` |
| Lấy mẫu DDIM | `sample_ddim(..., steps=50, eta=0.0)` |
| Bước rectified flow | `rectified_flow_train_step(model, x0, ...)` |
| Lấy mẫu Euler | `rectified_flow_sample(model, shape, steps=20)` |
| Các token VQ đa thang | `tokenize_multiscale(img, codebooks)` |

## diffusers calls
type: task-table
from: phases/04-computer-vision/11-stable-diffusion/docs/en.md, phases/04-computer-vision/23-diffusion-transformers-rectified-flow/docs/en.md

| Tác vụ | Mã |
|---|---|
| SD văn bản thành ảnh | `guidance_scale=7.5, num_inference_steps=25` |
| Đổi scheduler | `DPMSolverMultistepScheduler.from_config(...)` |
| Ảnh sang ảnh | `img2img(..., image=init_image, strength=0.6)` |
| Inpaint vùng trắng | `inpaint(..., mask_image=mask)` |
| Hợp nhất một LoRA | `pipe.fuse_lora(lora_scale=0.8)` |
| FLUX.1-schnell | `guidance_scale=0.0, num_inference_steps=4` |
| SD 3.5 Large | `guidance_scale=3.5, num_inference_steps=28` |

## DDPM against rectified flow
type: annotated-code
lang: python
from: phases/04-computer-vision/10-image-generation-diffusion/code/main.py, phases/04-computer-vision/23-diffusion-transformers-rectified-flow/code/main.py

```python
t = torch.randint(0, T, (bs,), device=device)   # DDPM: integer step
x_t = q_sample(x0, t, noise, schedule)          # closed-form jump
loss = F.mse_loss(pred, noise)                  # predict the noise
t = torch.rand(n, device=device)                # RF: t in [0, 1]
x_t = (1 - t[:, None, None, None]) * x0 + t[:, None, None, None] * epsilon
target_v = epsilon - x0                         # velocity, data to noise
loss = F.mse_loss(pred_v, target_v)
dt = 1.0 / steps                                # Euler, steps=20
for _ in range(steps):
    v = model(x, t)
    x = x - dt * v                              # walk from noise to data
    t = t - dt
```

## One GAN training step
type: annotated-code
lang: python
from: phases/04-computer-vision/09-image-generation-gans/code/main.py, phases/04-computer-vision/09-image-generation-gans/docs/en.md

```python
opt_d.zero_grad()
d_real = D(real)
d_fake = D(G(z).detach())                    # no gradient into G
loss_d = (F.binary_cross_entropy_with_logits(d_real, torch.ones_like(d_real))
          + F.binary_cross_entropy_with_logits(d_fake, torch.zeros_like(d_fake)))
loss_d.backward()
opt_d.step()
opt_g.zero_grad()
d_fake = D(G(z))
loss_g = F.binary_cross_entropy_with_logits(d_fake, torch.ones_like(d_fake))  # non-saturating
loss_g.backward()
opt_g.step()
opt_g = torch.optim.Adam(G.parameters(), lr=2e-4, betas=(0.5, 0.999))  # DCGAN default
```

## Key formulas
type: concepts
from: phases/04-computer-vision/09-image-generation-gans/docs/en.md, phases/04-computer-vision/10-image-generation-diffusion/docs/en.md, phases/04-computer-vision/11-stable-diffusion/docs/en.md, phases/04-computer-vision/23-diffusion-transformers-rectified-flow/docs/en.md, phases/08-generative-ai/13-flow-matching-rectified-flows/docs/en.md

- **Trò chơi GAN**: $\min_G \max_D \; \mathbb{E}_x[\log D(x)] + \mathbb{E}_z[\log(1 - D(G(z)))]$
- **Bước nhảy DDPM**: $x_t = \sqrt{\bar{\alpha}_t} \, x_0 + \sqrt{1 - \bar{\alpha}_t} \, \epsilon$, với $\bar{\alpha}_t = \prod_{s=1}^{t} \alpha_s$
- **CFG**: $\epsilon = \epsilon_{\text{uncond}} + w \cdot (\epsilon_{\text{cond}} - \epsilon_{\text{uncond}})$
- **Rectified flow**: $x_t = (1 - t) \, x_0 + t \, \epsilon$ với $t \in [0, 1]$
- **CFG với vận tốc**: $v_{\text{cfg}} = (1+w) v_{\text{cond}} - w v_{\text{uncond}}$
- **Tiết kiệm latent**: (3*512*512)/(4*64*64) = tính toán ít hơn 48x.

## VAR next-scale generation
type: flow
from: phases/08-generative-ai/19-visual-autoregressive-var/docs/en.md, phases/08-generative-ai/19-visual-autoregressive-var/code/main.py

1. **Tokenizer**: một VQ residual đa thang. Huấn luyện một lần, rồi đóng băng nó.
2. **Thang 1**: lấy mẫu z_1. Đây là 1 token.
3. **Thang 2**: lấy mẫu 4 token song song, cho trước z_1.
4. **Thang 3**: lấy mẫu 16 token song song, cho trước z_1 và z_2.
5. **Giải mã**: cộng tổng các embedding được upsample của mọi thang. Decoder VAE tạo ảnh.
6. **Lượt chạy minh họa**: `SCALES = (1, 2, 4, 8)`, `CODEBOOK = 16`. Tổng cộng 4 lượt.

## Troubleshooting
type: troubleshooting
from: phases/04-computer-vision/09-image-generation-gans/docs/en.md, phases/04-computer-vision/11-stable-diffusion/docs/en.md, phases/04-computer-vision/11-stable-diffusion/code/main.py, phases/04-computer-vision/23-diffusion-transformers-rectified-flow/docs/en.md, phases/08-generative-ai/13-flow-matching-rectified-flows/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Sự đa dạng mẫu giảm | Mode collapse | Spectral norm hoặc điều kiện hóa nhãn |
| Độ chính xác D ~100% | D thắng, các gradient G biến mất | D nhỏ hơn, tốc độ học D thấp hơn |
| Cả hai loss dao động, không có xu hướng | G và D thay nhau thắng | TTUR: D học nhanh hơn 2-4x |
| Các mẫu phụ thuộc vào batch | BN dùng các thống kê batch | Gọi `G.eval()` trước khi lấy mẫu |
| Các artifact nặng | Thang guidance quá cao | SD 7.5. Rectified flow 3.5-5 |

## Questions
type: qa
from: phases/04-computer-vision/10-image-generation-diffusion/docs/en.md, phases/04-computer-vision/11-stable-diffusion/docs/en.md, phases/04-computer-vision/23-diffusion-transformers-rectified-flow/docs/en.md, phases/08-generative-ai/13-flow-matching-rectified-flows/docs/en.md, phases/08-generative-ai/19-visual-autoregressive-var/docs/en.md

- **Tại sao diffusion dễ huấn luyện?** Loss là MSE. Không có trò chơi đối kháng.
- **Tại sao rectified flow cần ít bước hơn?** Đường đi gần với một đường thẳng.
- **Tại sao VAR nhanh?** Một lượt tạo mọi token của một thang. Độ dài tăng theo log thang.
- **Tại sao FLUX.1-schnell dùng guidance 0.0?** Nó được huấn luyện không có CFG.
