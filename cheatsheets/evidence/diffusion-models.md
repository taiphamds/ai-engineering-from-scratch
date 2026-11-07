# Evidence: cheatsheets/diffusion-models.md

Abbreviations: P08 = phases/08-generative-ai. VAE = P08/02-autoencoders-vae, GAN = P08/03-gans-generator-discriminator, DDPM = P08/06-diffusion-ddpm-from-scratch, LDM = P08/07-latent-diffusion-stable-diffusion, CN = P08/08-controlnet-lora-conditioning, FM = P08/13-flow-matching-rectified-flows, EV = P08/14-evaluation-fid-clip-score. doc = docs/en.md, code = code/main.py.

## Architecture: Latent diffusion with CFG (8 nodes)
- text "Text encoder, frozen, CLIP or T5": LDM/doc:28
- noise "Noisy latent, starts as N(0, I)": LDM/doc:26, DDPM/doc:44
- den "Denoiser, U-Net or DiT": LDM/doc:26, 127
- cfg "CFG mix, cond and uncond": LDM/doc:69-72
- lat "Clean latent 64 x 64 x 4": LDM/doc:16, VAE/doc:102
- dec "VAE decoder, latent to pixels": LDM/doc:26, VAE/doc:146
- img "Image 512 x 512 x 3": VAE/doc:102
- enc "VAE encoder, training and img2img": LDM/doc:26, VAE/doc:146
- cạnh "cross attn": LDM/doc:28, 82. "T steps": DDPM/doc:44. "add noise": LDM/doc:26, 30

## Flow: DDPM train and sample (7)
1. beta tuyến tính từ 1e-4 đến 0.02, alpha gạch trên: DDPM/doc:26, code:98-105
2. lấy mẫu x0, t, eps: DDPM/doc:42, code:114-117
3. dạng đóng x_t: DDPM/doc:42, code:118
4. embedding thời gian hình sin, eps_hat: DDPM/code:5-13, 119-120, doc:117
5. sai số bình phương, bước gradient: DDPM/doc:93, code:121-122
6. x_T ~ N(0, I): DDPM/doc:44, code:129
7. đảo ngược từ T đến 1, nhiễu trừ bước cuối: DDPM/doc:44, code:130-138

## Key formulas (8)
- Xuôi q(x_t | x_0): DDPM/doc:23
- Alpha gạch trên: DDPM/doc:26
- Loss đơn giản: DDPM/doc:39, 160
- Bước đảo ngược: DDPM/doc:31
- Loss VAE: VAE/doc:33-36
- Minimax GAN: GAN/doc:19
- CFG: LDM/doc:72, 124
- Flow matching x_t và L: FM/doc:27, 39

## Tasks in code (8)
- dạng đóng x_t: DDPM/code:118
- tái tham số hóa: VAE/doc:69
- loss G không bão hòa: GAN/doc:69-71
- dropout nhãn 0.1, NULL_CLASS: LDM/code:143
- eps_cfg: LDM/doc:72
- target = x1 - x0: FM/doc:94
- bước Euler x -= dt * net_forward(x, t): FM/doc:108
- pipe.vae.enable_tiling(): VAE/doc:148

## Annotated code: DDPM schedule, noise and reverse loop (13 lines)
- betas, alphas, alpha_bars: DDPM/code:99-104
- eps, x_t: DDPM/code:117-118
- x = rng.gauss(0, 1), vòng lặp: DDPM/code:129-130
- lan truyền xuôi eps_hat: DDPM/code:132
- trung bình: DDPM/code:134
- chỉ thêm nhiễu khi t > 0: DDPM/code:135-138 (if/else được gộp vào một chú thích)

## Samplers and steps (8)
- DDPM 1000: DDPM/doc:163, 169
- DDIM 20-50, cùng mục tiêu: DDPM/doc:164, 171
- DPM-Solver++ 10-20: DDPM/doc:171
- UniPC 8-16: DDPM/doc:171
- Flow Euler 4-8: FM/doc:71, code:143
- 2 reflow, 2-4 bước: FM/doc:63
- chưng cất 1-4, huấn luyện lại: DDPM/doc:128, 172
- VAE hoặc GAN một lượt: VAE/doc:41, GAN/doc:153

## Defaults and numbers (8)
- beta bắt đầu 1e-4: DDPM/doc:26
- beta kết thúc 0.02, x_T xấp xỉ N(0, I): DDPM/doc:26
- T 1000, minh họa 40: DDPM/doc:26, code:160
- CFG w 3, khoảng tối ưu 3-7: LDM/doc:75, 92
- dropout nhãn 10%: LDM/doc:69, DDPM/doc:150
- scaling_factor 0.18215 sau mã hóa: LDM/doc:89
- hạng LoRA 4-16, 64-128 nặng: CN/doc:48
- FID 10k: EV/doc:35, 140

## Troubleshooting (8)
- posterior collapse, beta từ 0 đến 1, free bits: VAE/doc:99
- các cách khắc phục mode collapse: GAN/doc:41, 106
- D quá mạnh, >95%, giảm lr 2-5x: GAN/doc:105
- CFG quá cao, bóng dầu, 3-7: LDM/doc:92
- Tỷ lệ VAE không khớp: LDM/doc:89
- NaN fp16 SD 1.x VAE ở 1024², fp16-fix hoặc bf16: VAE/doc:149
- LoRA trên mô hình nền sai không có tác dụng: CN/doc:103
- FID N thấp, 3 seed: EV/doc:35, 127, 129

## Abbreviations (8)
- VAE: VAE/doc:136
- ELBO: VAE/doc:137
- GAN G và D: GAN/doc:28-30, 142
- DDPM: DDPM/doc:163
- DDIM: DDPM/doc:164
- CFG: DDPM/doc:165
- DiT: LDM/doc:127
- FID: EV/doc:161

## Questions (5)
- log sigma2 không bị ràng buộc, bẫy softplus: VAE/doc:61
- các mẫu mờ, trung bình: VAE/doc:100
- latent diffusion ít FLOP hơn ~64x: LDM/doc:14
- FM và DDPM tương đương cho các đường Gaussian: FM/doc:75
- công thức FID, Inception-v3, thấp hơn là tốt hơn: EV/doc:28-32

## Tips (6)
- KL dạng đóng, Monte Carlo chậm hơn 3x: VAE/doc:85
- các mẫu giả mới cho G: GAN/doc:84, 88
- embedding thời gian phù hợp, t thô thất bại: DDPM/doc:125
- lịch trình cosine khi chất lượng chững lại: DDPM/doc:124
- tổng trọng số ControlNet gần 1.0, LoRA alpha <= 1.5: CN/doc:101-102
- báo cáo nhiều thước đo cùng nhau: EV/doc:73-80
