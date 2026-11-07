# Evidence: cheatsheets/image-generation-compared.md

Abbreviations: G = phases/04-computer-vision/09-image-generation-gans, D = phases/04-computer-vision/10-image-generation-diffusion, S = phases/04-computer-vision/11-stable-diffusion, R = phases/04-computer-vision/23-diffusion-transformers-rectified-flow, F = phases/08-generative-ai/13-flow-matching-rectified-flows, V = phases/08-generative-ai/19-visual-autoregressive-var. d = docs/en.md, c = code/main.py.

## Sampling cost side by side (defaults, 7 rows)
- GAN một lượt lan truyền xuôi, nhanh và khó huấn luyện: D/d:19
- DDPM 1000 bước, lịch trình tuyến tính: D/d:35, 103, 318
- DDIM 50 bước, cùng huấn luyện, tất định: D/d:107
- DPM-Solver++ 2M Karras 20-30 bước, mặc định production: S/d:102
- Rectified flow 20-30 bước Euler, SD3, FLUX, Z-Image: R/d:68
- Được chưng cất 1-4 bước: R/d:68, 99
- VAR K = 10 thang, 10 lượt so với DiT 28-50 tại 256x256: V/d:69

## Training target side by side (defaults, 6 rows)
- D xuất P(thật), BCE trên thật và giả: G/d:35, 42, G/c:60-61
- G muốn D(G(z)) cao, không bão hòa: G/d:52, 63, 67
- DDPM epsilon_theta(x_t, t), MSE: D/d:82-83, 315
- Mục tiêu rectified flow epsilon - x0, MSE: R/d:234, 237
- Mục tiêu flow matching x1 - x0, x1 nhiễu, x0 dữ liệu: F/d:30, 94
- VAR cross-entropy trên các mã VQ: V/d:55

## Use X when (tips, 6 bullets)
- GAN độ trễ <10 ms, chuyển phong cách, Pix2Pix, CycleGAN: G/d:283
- SD 1.5 cho các bản fine-tuning cộng đồng: S/d:236, phân phối LoRA: S/d:96
- DiT + rectified flow tiên tiến nhất, FLUX.1-schnell mặc định: R/d:21, 115
- LCM-LoRA dưới 1s: S/d:237, 1-4 các bước: F/d:128
- Flow matching cho âm thanh, video, khoa học: F/d:130-132
- VAR ImageNet có điều kiện lớp, ít lượt hơn, mở rộng: V/d:80, 89

## Stable Diffusion pipeline (architecture, 8 nodes, 7 edges)
- Prompt văn bản: S/d:31
- Encoder văn bản, CLIP-L hoặc T5: S/d:31
- Nhiễu 4x64x64: S/d:34
- UNet với cross-attention đến văn bản: S/d:34
- Scheduler DPM-Solver++, Euler: S/d:37
- Latent sạch 4x64x64: S/d:38
- Decoder VAE: S/d:39
- Ảnh 512x512 RGB: S/d:40
- Cạnh embedding văn bản từ encoder đến UNet: S/d:32

## Tasks in code (task-table, 7 rows)
- build_sn_discriminator(): G/d:262, 274
- linear_beta_schedule(T=1000): D/c:9
- sample_ddpm(model, schedule, shape, ...): D/c:83
- sample_ddim(..., steps=50, ..., eta=0.0): D/c:103
- rectified_flow_train_step(model, x0, optimizer, device): R/c:88
- rectified_flow_sample(model, shape, steps=20, ...): R/c:105
- tokenize_multiscale(img, codebooks): V/c:106, 210

## diffusers calls (task-table, 7 rows)
- guidance_scale=7.5, num_inference_steps=25: S/d:128-129
- DPMSolverMultistepScheduler.from_config(pipe.scheduler.config): S/d:142
- img2img với image=init_image, strength=0.6: S/d:160-164
- inpaint với mask_image=mask, các pixel trắng tái sinh: S/d:183-186, 191
- pipe.fuse_lora(lora_scale=0.8): S/d:200
- FLUX.1-schnell guidance_scale=0.0, num_inference_steps=4: R/d:302-303
- SD 3.5 Large guidance_scale=3.5, num_inference_steps=28: R/d:315, 318

## DDPM against rectified flow (annotated-code, 13 lines)
- torch.randint(0, T, (bs,), device=device): D/c:71
- q_sample: D/c:73
- F.mse_loss(pred, noise): D/c:74-75
- torch.rand(n, device=device): R/c:92
- x_t nội suy đường thẳng: R/c:94
- target_v = epsilon - x0, vận tốc từ dữ liệu đến nhiễu: R/c:95, R/d:244
- F.mse_loss(pred_v, target_v): R/c:97
- Vòng lặp Euler dt = 1.0 / steps, x = x - dt * v, t = t - dt, steps=20: R/c:105-113

## One GAN training step (annotated-code, 13 lines)
- Bước D với G(z).detach(): G/c:57-63, không có gradient vào G: G/d:202
- Bước G với các mục tiêu ones_like: G/c:65-69, không bão hòa: G/d:63
- Adam lr=2e-4, betas=(0.5, 0.999), mặc định DCGAN: G/c:107, G/d:239

## Key formulas (concepts, 6 bullets)
- Minimax GAN: G/d:49
- Dạng đóng DDPM và alpha gạch trên: D/d:44-46
- CFG: S/d:59
- Nội suy rectified flow: R/d:63
- v-CFG: F/d:121, 157
- tiết kiệm latent 48x: S/d:21

## VAR next-scale generation (flow, 6 steps)
1. VQ residual đa thang, được huấn luyện một lần và đóng băng: V/d:40, 42
2. z_1 là 1 token: V/d:61
3. z_2 4 token song song: V/d:62
4. z_3 16 token song song: V/d:63
5. Tổng của embedding và upsample, decoder VAE: V/d:65-66
6. SCALES = (1, 2, 4, 8), CODEBOOK = 16, 4 lượt: V/c:36-37, 220

## Troubleshooting (troubleshooting, 5 rows)
- Mode collapse, spectral norm hoặc điều kiện hóa nhãn: G/d:85, 94
- D thắng, độ chính xác D ~100%, D nhỏ hơn, lr D thấp hơn: G/d:86, 95
- Dao động, TTUR 2-4x: G/d:87, 96
- eval trước lấy mẫu, các thống kê chạy BN: G/d:253
- Các artifact tại guidance cao, SD 7.5, RF 3.5-5: S/c:36, S/d:62, R/d:89

## Questions (qa, 4 bullets)
- Loss MSE, không có trò chơi đối kháng: D/d:85
- Đường đi thẳng, ít bước hơn: R/d:66
- VAR song song trong thang, độ dài log-thang: V/d:75
- schnell được huấn luyện không có CFG: R/d:302
