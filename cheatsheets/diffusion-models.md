---
id: diffusion-models
title: Diffusion and Generative Models
code: DG
subtitle: Huấn luyện và lấy mẫu một VAE, một GAN, DDPM, latent diffusion và flow matching, rồi đo lường chúng. Python minh họa từ các bài học.
hue: 300
sources: phases/08-generative-ai/02-autoencoders-vae, phases/08-generative-ai/03-gans-generator-discriminator, phases/08-generative-ai/06-diffusion-ddpm-from-scratch, phases/08-generative-ai/07-latent-diffusion-stable-diffusion, phases/08-generative-ai/08-controlnet-lora-conditioning, phases/08-generative-ai/13-flow-matching-rectified-flows, phases/08-generative-ai/14-evaluation-fid-clip-score
source_hash: fa31bd8433c7b343
---

## Latent diffusion with CFG
type: architecture
from: phases/08-generative-ai/07-latent-diffusion-stable-diffusion/docs/en.md, phases/08-generative-ai/02-autoencoders-vae/docs/en.md

```arch
node | text | 1,1 | Text encoder | frozen, CLIP or T5
node | noise | 2,1 | Noisy latent | starts as N(0, I)
node | den | 3,1 | Denoiser | U-Net or DiT
node | cfg | 4,1 | CFG mix | cond and uncond
node | lat | 4,2 | Clean latent | 64 x 64 x 4
node | dec | 3,2 | VAE decoder | latent to pixels
node | img | 2,2 | Image | 512 x 512 x 3
node | enc | 1,2 | VAE encoder | training and img2img
edge | text | den | cross attn
edge | noise | den |
edge | den | cfg | two eps
edge | cfg | lat | T steps
edge | lat | dec |
edge | dec | img |
edge | img | enc | train
edge | enc | noise | add noise
```

## DDPM train and sample
type: flow
from: phases/08-generative-ai/06-diffusion-ddpm-from-scratch/docs/en.md, phases/08-generative-ai/06-diffusion-ddpm-from-scratch/code/main.py

1. **Lịch trình**: $\beta_t$ tuyến tính từ 1e-4 đến 0.02 qua $T$ bước, rồi $\bar\alpha_t$.
2. **Lấy mẫu**: $x_0$ từ dữ liệu, $t$ ngẫu nhiên, $\epsilon \sim \mathcal{N}(0, I)$.
3. **Nhiễu**: tính $x_t$ trong một lần từ dạng đóng.
4. **Dự đoán**: mạng nhận $x_t$ và một embedding hình sin của $t$ rồi xuất $\hat\epsilon$.
5. **Loss**: sai số bình phương giữa $\epsilon$ và $\hat\epsilon$, rồi một bước gradient.
6. **Bắt đầu lấy mẫu**: lấy mẫu $x_T \sim \mathcal{N}(0, I)$.
7. **Đảo ngược**: áp dụng bước đảo ngược từ $t = T$ đến 1. Thêm nhiễu ở mọi bước trừ bước cuối.

## Key formulas
type: concepts
from: phases/08-generative-ai/06-diffusion-ddpm-from-scratch/docs/en.md, phases/08-generative-ai/02-autoencoders-vae/docs/en.md, phases/08-generative-ai/03-gans-generator-discriminator/docs/en.md, phases/08-generative-ai/07-latent-diffusion-stable-diffusion/docs/en.md, phases/08-generative-ai/13-flow-matching-rectified-flows/docs/en.md

- **Xuôi**: $q(x_t \mid x_0) = \mathcal{N}\left( \sqrt{\bar\alpha_t} \, x_0, (1 - \bar\alpha_t) I \right)$
- **Alpha gạch trên**: $\bar\alpha_t = \prod_{s=1}^{t} (1 - \beta_s)$
- **Loss đơn giản**: $L_{\text{simple}} = \lVert \epsilon - \epsilon_\theta(x_t, t) \rVert^2$
- **Bước đảo ngược**: $x_{t-1} = \frac{1}{\sqrt{\alpha_t}} \left( x_t - \frac{\beta_t}{\sqrt{1 - \bar\alpha_t}} \epsilon_\theta(x_t, t) \right) + \sigma_t z$
- **Loss VAE**: $\lVert x - \hat{x} \rVert^2 + \beta \sum_i \frac{\sigma_i^2 + \mu_i^2 - \log \sigma_i^2 - 1}{2}$
- **Trò chơi GAN**: $\min_G \max_D \, \mathbb{E}[\log D(x)] + \mathbb{E}[\log(1 - D(G(z)))]$
- **CFG**: $\epsilon_{\text{cfg}} = (1 + w) \epsilon_{\text{cond}} - w \epsilon_{\text{uncond}}$
- **Flow matching**: $x_t = t x_1 + (1 - t) x_0$, $L = \lVert v_\theta(x_t, t) - (x_1 - x_0) \rVert^2$

## Tasks in code
type: task-table
from: phases/08-generative-ai/06-diffusion-ddpm-from-scratch/code/main.py, phases/08-generative-ai/02-autoencoders-vae/docs/en.md, phases/08-generative-ai/03-gans-generator-discriminator/docs/en.md, phases/08-generative-ai/07-latent-diffusion-stable-diffusion/docs/en.md, phases/08-generative-ai/07-latent-diffusion-stable-diffusion/code/main.py, phases/08-generative-ai/13-flow-matching-rectified-flows/docs/en.md

| Tác vụ | Mã |
|---|---|
| Thêm nhiễu vào $x_0$ đến bước $t$ | `x_t = math.sqrt(a_bar) * x0 + math.sqrt(1 - a_bar) * eps` |
| Tái tham số hóa VAE | `[m + s * e for m, s, e in zip(mu, sigma, eps)]` |
| Loss G không bão hòa | `-sum(math.log(max(p, 1e-8)) for p in d_fake) / len(d_fake)` |
| Bỏ nhãn cho CFG | `use_c = NULL_CLASS if rng.random() < 0.1 else c` |
| Trộn bằng CFG | `eps_cfg = (1 + w) * eps_cond - w * eps_uncond` |
| Mục tiêu flow matching | `target = x1 - x0` |
| Bước Euler, flow | `x -= dt * net_forward(x, t)` |
| Chia ô phần giải mã VAE | `pipe.vae.enable_tiling()` |

## DDPM schedule, noise and reverse loop
type: annotated-code
lang: python
from: phases/08-generative-ai/06-diffusion-ddpm-from-scratch/code/main.py

```python
betas = [1e-4 + (0.02 - 1e-4) * t / (T - 1) for t in range(T)]  # linear
alphas = [1 - b for b in betas]
alpha_bars, cum = [], 1.0
for a in alphas:
    cum *= a
    alpha_bars.append(cum)                      # cumulative product
eps = rng.gauss(0, 1)                           # training noise
x_t = math.sqrt(a_bar) * x0 + math.sqrt(1 - a_bar) * eps  # one shot
x = rng.gauss(0, 1)                             # sampling starts at noise
for t in range(T - 1, -1, -1):                  # T-1 down to 0
    eps_hat, _ = forward([x], t_emb, net)       # predicted noise
    mean = (x - beta_t / math.sqrt(1 - alpha_bars[t]) * eps_hat[0]) / math.sqrt(alphas[t])
    x = mean + math.sqrt(beta_t) * rng.gauss(0, 1)  # only when t > 0
```

## Samplers and steps
type: command-table
from: phases/08-generative-ai/06-diffusion-ddpm-from-scratch/docs/en.md, phases/08-generative-ai/13-flow-matching-rectified-flows/docs/en.md, phases/08-generative-ai/02-autoencoders-vae/docs/en.md, phases/08-generative-ai/03-gans-generator-discriminator/docs/en.md

| Bộ lấy mẫu | Số bước |
|---|---|
| DDPM | 1000 bước đảo ngược trong bài báo |
| DDIM | 20 đến 50, cùng mục tiêu huấn luyện |
| DPM-Solver++ | 10 đến 20 |
| UniPC | 8 đến 16 |
| Flow matching, Euler | 4 đến 8 trên các đường thẳng |
| Rectified flow, 2 reflow | 2 đến 4 |
| Chưng cất, nhất quán | 1 đến 4, cần huấn luyện lại |
| VAE hoặc GAN | một lượt lan truyền xuôi |

## Defaults and numbers
type: defaults
from: phases/08-generative-ai/06-diffusion-ddpm-from-scratch/docs/en.md, phases/08-generative-ai/06-diffusion-ddpm-from-scratch/code/main.py, phases/08-generative-ai/07-latent-diffusion-stable-diffusion/docs/en.md, phases/08-generative-ai/08-controlnet-lora-conditioning/docs/en.md, phases/08-generative-ai/14-evaluation-fid-clip-score/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| $\beta$ bắt đầu | 1e-4 | lịch trình tuyến tính |
| $\beta$ kết thúc | 0.02 | $x_T$ gần với $\mathcal{N}(0, I)$ |
| Số bước $T$ | 1000 | mã minh họa dùng 40 |
| Thang CFG $w$ | 3 | 3 đến 7 là khoảng tối ưu |
| Dropout nhãn CFG | 10% | token null trong huấn luyện |
| Hệ số tỷ lệ VAE SD 1.x | 0.18215 | được áp dụng sau mã hóa |
| Hạng LoRA $r$ | 4-16 | các lớp attention, 64 đến 128 cho các lần fine-tuning nặng |
| Số mẫu FID | 10k | N thấp cho FID thấp giả tạo |

## Troubleshooting
type: troubleshooting
from: phases/08-generative-ai/02-autoencoders-vae/docs/en.md, phases/08-generative-ai/03-gans-generator-discriminator/docs/en.md, phases/08-generative-ai/07-latent-diffusion-stable-diffusion/docs/en.md, phases/08-generative-ai/08-controlnet-lora-conditioning/docs/en.md, phases/08-generative-ai/14-evaluation-fid-clip-score/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| $z$ không mang thông tin về $x$ | posterior collapse, KL thắng | anneal $\beta$ từ 0 đến 1, hoặc free bits |
| GAN chỉ tạo một mode | mode collapse | nhiễu trên các đầu vào D, minibatch discrimination hoặc WGAN-GP |
| G ngừng cải thiện, D có độ chính xác trên 95% | D quá mạnh | giảm tốc độ học D 2-5x |
| Ảnh bão hòa, bóng dầu | CFG quá cao | giữ $w$ ở 3 đến 7 |
| Bộ khử nhiễu huấn luyện trên phương sai latent sai | Thiếu hệ số tỷ lệ VAE | áp dụng hệ số tỷ lệ checkpoint |
| NaN từ VAE SD 1.x ở 1024² | ép kiểu fp16 | dùng VAE fp16-fix hoặc bf16 |
| LoRA không có tác dụng | được huấn luyện trên một mô hình nền khác | dùng mô hình nền khớp |
| FID có vẻ quá tốt | N dưới 10k | dùng 10k mẫu trở lên và 3 seed |

## Abbreviations
type: glossary
from: phases/08-generative-ai/02-autoencoders-vae/docs/en.md, phases/08-generative-ai/03-gans-generator-discriminator/docs/en.md, phases/08-generative-ai/06-diffusion-ddpm-from-scratch/docs/en.md, phases/08-generative-ai/07-latent-diffusion-stable-diffusion/docs/en.md, phases/08-generative-ai/08-controlnet-lora-conditioning/docs/en.md, phases/08-generative-ai/14-evaluation-fid-clip-score/docs/en.md

- **VAE**: Autoencoder biến phân. Encoder xuất một phân phối, một số hạng KL định hình không gian mã.
- **ELBO**: Cận dưới bằng chứng. Tái tạo trừ KL, một cận dưới của $\log p(x)$.
- **GAN**: Bộ sinh $G(z)$ và bộ phân biệt $D(x)$ trong một trò chơi minimax.
- **DDPM**: Ho và cộng sự 2020. $\beta$ tuyến tính, 1000 bước, U-Net.
- **DDIM**: Bộ lấy mẫu phi Markov. 20 đến 50 bước, cùng mục tiêu huấn luyện.
- **CFG**: Hướng dẫn không dùng bộ phân loại. Trộn các dự đoán có điều kiện và không điều kiện.
- **DiT**: Diffusion Transformer. Một transformer trên các patch latent thay cho U-Net.
- **FID**: Khoảng cách Fréchet Inception. Khoảng cách giữa các phép khớp Gaussian với các đặc trưng thật và được sinh.

## Questions
type: qa
from: phases/08-generative-ai/02-autoencoders-vae/docs/en.md, phases/08-generative-ai/07-latent-diffusion-stable-diffusion/docs/en.md, phases/08-generative-ai/13-flow-matching-rectified-flows/docs/en.md, phases/08-generative-ai/14-evaluation-fid-clip-score/docs/en.md, phases/08-generative-ai/03-gans-generator-discriminator/docs/en.md

- **Tại sao xuất log σ² mà không phải σ?** Đầu ra vẫn không bị ràng buộc. Các gradient chết tại σ gần 0 với softplus.
- **Tại sao các mẫu VAE bị mờ?** Tái tạo MSE cho trung bình của các đầu ra có thể xảy ra.
- **Tại sao khuếch tán trong không gian latent?** Latent 64×64×4 cần ít FLOP hơn khoảng 64x cho chất lượng tương đương.
- **Flow matching và DDPM có khác nhau không?** Đối với các đường Gaussian, chúng tương đương về đại số.
- **FID được tính như thế nào?** $\lVert \mu_r - \mu_g \rVert^2 + \mathop{\mathrm{Tr}}(\Sigma_r + \Sigma_g - 2 (\Sigma_r \Sigma_g)^{0.5})$ trên các đặc trưng Inception-v3. Thấp hơn là tốt hơn.

## Tips
type: tips
from: phases/08-generative-ai/02-autoencoders-vae/docs/en.md, phases/08-generative-ai/03-gans-generator-discriminator/docs/en.md, phases/08-generative-ai/06-diffusion-ddpm-from-scratch/docs/en.md, phases/08-generative-ai/08-controlnet-lora-conditioning/docs/en.md, phases/08-generative-ai/14-evaluation-fid-clip-score/docs/en.md

- Dùng KL dạng đóng. KL Monte Carlo chậm hơn 3x.
- Cho G các mẫu giả mới ở mỗi bước, nếu không các gradient của nó bị lỗi thời.
- Dùng một embedding thời gian phù hợp cho ảnh. $t$ thô thất bại.
- Thử lịch trình cosine khi chất lượng chững lại.
- Giữ tổng các trọng số ControlNet gần 1.0. Giữ LoRA $\alpha \le 1.5$.
- Báo cáo FID, điểm CLIP và ưu tiên của con người cùng nhau.
