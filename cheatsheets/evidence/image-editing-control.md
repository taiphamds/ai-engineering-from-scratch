# Evidence: cheatsheets/image-editing-control.md

Abbreviations: CL = phases/08-generative-ai/08-controlnet-lora-conditioning, IP = phases/08-generative-ai/09-inpainting-outpainting-editing, SD = phases/04-computer-vision/11-stable-diffusion. d = docs/en.md, c = code/main.py.

## Control signals into the U-Net (architecture, 9 nodes, 8 edges)
- Ảnh điều kiện: chiều sâu, tư thế, các cạnh: CL/d:26
- ControlNet clone encoder, huấn luyện bản clone: CL/d:26, 134
- Zero conv, 1×1 khởi tạo bằng không, được thêm vào decoder: CL/d:26, 29
- Prompt: SD/d:31
- Encoder văn bản CLIP-L hoặc T5: SD/d:31
- U-Net SD được đóng băng với cross-attention đến văn bản: SD/d:34, 50, CL/d:26
- Ảnh tham chiếu: CL/d:54
- IP-Adapter, các token ảnh CLIP vào cross-attention: CL/d:54
- LoRA W + BA trên các trọng số attention: CL/d:16, 136

## Text to image (annotated-code, 12 lines)
- StableDiffusionPipeline.from_pretrained với runwayml/stable-diffusion-v1-5, float16, cuda: SD/d:121-124
- float16 giảm một nửa VRAM: SD/d:135
- DPMSolverMultistepScheduler.from_config(pipe.scheduler.config): SD/d:142, SD/c:54
- guidance_scale=7.5, w mặc định SD=7.5: SD/d:62, 128
- num_inference_steps=25 khớp 50 với DDIM: SD/d:129, 135
- torch.Generator("cuda").manual_seed(42), images[0], image.save("dog.png"): SD/d:130-132

## Img2img, inpaint and LoRA (annotated-code, 10 lines)
- img2img với image=init_image, strength=0.6, guidance_scale=7.5: SD/d:160-165
- strength 0.0 không đổi, 1.0 tái sinh đầy đủ: SD/d:168
- mask từ Image.open("dog_mask.png").convert("L").resize((512, 512)): SD/d:181
- inpaint với mask_image=mask, các pixel trắng tái sinh: SD/d:183-191
- pipe.load_lora_weights với weight_name: SD/d:196-199
- pipe.fuse_lora(lora_scale=0.8), gắn cố định, ngăn hoán đổi: SD/d:200, 205
- pipe.unfuse_lora() trước một adapter khác: SD/d:205
- pipe.set_adapters([...], adapter_weights=[...]) mỗi yêu cầu: CL/d:147

## Tasks in code (task-table, 8)
- pip install diffusers transformers accelerate: SD/c:44
- StableDiffusionImg2ImgPipeline: SD/d:151
- StableDiffusionInpaintPipeline: SD/d:173, IP/d:40
- FluxFillPipeline: IP/d:40
- EulerAncestralDiscreteScheduler: SD/d:140, 143, ngẫu nhiên: SD/d:101
- pipe.image_processor.preprocess(img): IP/d:148
- latents=... bỏ qua một lần mã hóa VAE: IP/d:148
- latent_dist.sample() * 0.18215: SD/d:215, SD/c:67

## Mask-aware reverse loop (flow, 7 steps)
1. x từ N(0, I): IP/c:142
2. các chiều không có mask nhận sqrt(a_bar) sạch cộng nhiễu: IP/c:144-147
3. eps_hat từ bộ khử nhiễu: IP/c:148-149
4. trung bình DDPM, chỉ thêm nhiễu khi t > 0: IP/c:150-156
5. vòng lặp từ T - 1 xuống 0: IP/c:143
6. các chiều không có mask được ghim về sạch ở cuối: IP/c:157-159
7. outpainting đảo mask, cùng mục tiêu: IP/d:95

## Formulas and numbers (concepts, 8)
- công thức CFG: SD/d:59
- LoRA W' = W + alpha BA, 2·d·r thay vì d²: CL/d:45, 48, 50
- d=640, r=16 cho 20k thay vì 410k: CL/d:48
- công thức kết hợp ControlNet: CL/d:37
- giảm tính toán 48x từ 3x512x512 thành 4x64x64: SD/d:21
- 9 kênh đầu vào, 4 + 4 + 1: IP/d:32-35
- SDEdit t/T 0.3, 0.6, 0.9: IP/d:46-48
- khởi tạo zero-conv bắt đầu như đồng nhất, không gây hại: CL/d:32

## Editing methods side by side (comparison, 5 rows)
- Đầu vào: ảnh, mask, prompt: IP/d:16, 32-38. SDEdit ảnh, mức nhiễu, prompt: IP/d:44. InstructPix2Pix ảnh và chỉ dẫn: IP/d:52. RePaint ảnh và mask: IP/d:56
- Huấn luyện: U-Net 9 kênh: IP/d:32. SDEdit không có: IP/d:44. InstructPix2Pix fine-tuning trên các bộ ba: IP/d:52. RePaint không có, mô hình không điều kiện: IP/d:56
- Giữ: ngoài mask: IP/d:16. SDEdit cấu trúc thô: IP/d:47. InstructPix2Pix độ trung thực cấu trúc: IP/d:18. RePaint ngoài mask: IP/d:56
- Núm điều chỉnh chính: mask và CFG: IP/d:16, 101. SDEdit t/T hoặc strength: IP/d:44; SD/d:168. InstructPix2Pix thang ảnh và văn bản: IP/d:52. RePaint các bước lấy mẫu lại: IP/d:56
- Dùng cho: loại đối tượng, thay bầu trời: IP/d:109-110. Phong cách của một vùng: IP/d:113. Làm thành hoàng hôn: IP/d:114. RePaint không có mô hình inpaint: IP/d:56

## Conditioning tools side by side (comparison, 4 rows)
- Điều khiển: CL/d:60-64
- Kích thước: CL/d:60-64
- Cơ chế: CL/d:134, 136, 139, 140
- Dùng khi: CL/d:60-64

## Defaults (defaults, 8)
- guidance_scale 7.5: SD/d:62, SD/c:24
- num_inference_steps 25 với DPM-Solver++: SD/d:129, 135
- strength 0.6, 0.5-0.7 cho chuyển phong cách: SD/d:163, 168
- c bị bỏ 10% số lần: SD/d:56
- thang VAE 0.18215, SDXL 0.13025: SD/c:23
- hạng 4-16, 64-128 cho các lần fine-tuning nặng: CL/d:48
- tổng các trọng số ControlNet 1.0 mặc định an toàn: CL/d:102
- giãn mask thêm 8-16 pixel: IP/d:99

## Troubleshooting (troubleshooting, 8)
- alpha 2 hoặc 3 quá cách điệu, giữ alpha ≤ 1.5: CL/d:101
- hai ControlNet tại 1.0 vượt mức: CL/d:102
- LoRA SDXL không có tác dụng trên SD 1.5: CL/d:103
- fuse_lora ngăn hoán đổi, unfuse_lora: SD/d:205
- các đường nối từ cách tiếp cận ngây thơ, giãn hoặc mô hình phù hợp: IP/d:99
- CFG cao trên mask nhỏ, giảm CFG: IP/d:101
- vách độ trung thực SDEdit 0.5 đến 0.6: IP/d:102
- prompt nên mô tả toàn bộ ảnh: IP/d:103

## Use X when (tips, 7)
- ControlNet-Openpose + SDXL + văn bản: CL/d:113
- ControlNet-Scribble hoặc ControlNet-Canny: CL/d:116
- LoRA trên ~30 ảnh được tuyển chọn ở hạng 32: CL/d:111
- SD-Inpaint hoặc Flux-Fill để loại bỏ bằng mask nhỏ: IP/d:109
- mask SAM rồi SD-Inpaint: IP/d:115
- InstructPix2Pix hoặc Flux-Kontext: IP/d:114, không có mask riêng biệt: IP/d:150
- LCM-LoRA dưới 1s: SD/d:237

## Questions (qa, 6)
- cổng bằng không, đầu ra giống hệt mô hình nền tại bước 0: CL/d:97
- hoán đổi nóng, gộp nhanh hơn ~3-5% nhưng đóng băng alpha và mô hình nền: CL/d:147
- strength 1.0 tái sinh đầy đủ: SD/d:168, 253
- mô hình 9 kênh thấy xung quanh: IP/d:38, 91
- scheduler được tách rời khỏi các trọng số U-Net: SD/d:146
- ~1.5× chi phí bước mỗi ControlNet hoạt động: CL/d:148
