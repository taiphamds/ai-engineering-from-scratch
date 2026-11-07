---
id: image-editing-control
title: ControlNet, Inpainting and Image Editing
code: CI
subtitle: Các lần gọi Diffusers cho văn bản thành ảnh, img2img, inpainting, LoRA và ControlNet. Các núm điều chỉnh, mặc định và cách khắc phục.
hue: 265
sources: phases/08-generative-ai/08-controlnet-lora-conditioning, phases/08-generative-ai/09-inpainting-outpainting-editing, phases/04-computer-vision/11-stable-diffusion
source_hash: a2512a00213a927e
---

## Control signals into the U-Net
type: architecture
from: phases/08-generative-ai/08-controlnet-lora-conditioning/docs/en.md, phases/04-computer-vision/11-stable-diffusion/docs/en.md

```arch
node | cond | 1,1 | Condition image | depth, pose, edges | client
node | cn | 2,1 | ControlNet | cloned encoder, trainable | model
node | zc | 3,1 | Zero conv | 1×1, starts at zero | process
node | txt | 1,2 | Prompt | | client
node | te | 2,2 | Text encoder | CLIP-L or T5 | model
node | unet | 3,2 | Frozen SD U-Net | cross-attention to text | gpu
node | ref | 1,3 | Reference image | | client
node | ip | 2,3 | IP-Adapter | CLIP image tokens | model
node | lora | 3,3 | LoRA | W + BA in attention | store
edge | cond | cn |
edge | cn | zc | features
edge | zc | unet | added to decoder
edge | txt | te |
edge | te | unet | text tokens
edge | ref | ip |
edge | ip | unet | image tokens
edge | lora | unet | low-rank delta
```

## Text to image
type: annotated-code
lang: python
from: phases/04-computer-vision/11-stable-diffusion/docs/en.md, phases/04-computer-vision/11-stable-diffusion/code/main.py

```python
pipe = StableDiffusionPipeline.from_pretrained(
    "runwayml/stable-diffusion-v1-5",
    torch_dtype=torch.float16,            # halves VRAM
).to("cuda")
pipe.scheduler = DPMSolverMultistepScheduler.from_config(pipe.scheduler.config)
image = pipe(
    prompt="<prompt>",
    guidance_scale=7.5,                   # CFG scale w, SD default
    num_inference_steps=25,               # matches 50 steps of DDIM
    generator=torch.Generator("cuda").manual_seed(42),
).images[0]
image.save("dog.png")
```

## Img2img, inpaint and LoRA
type: annotated-code
lang: python
from: phases/04-computer-vision/11-stable-diffusion/docs/en.md, phases/08-generative-ai/08-controlnet-lora-conditioning/docs/en.md

```python
out = img2img(prompt="<prompt>", image=init_image,
              strength=0.6, guidance_scale=7.5).images[0]     # 0.0 unchanged, 1.0 new
mask = Image.open("dog_mask.png").convert("L").resize((512, 512))
out = inpaint(prompt="<prompt>", image=image,
              mask_image=mask, guidance_scale=7.5).images[0]  # white pixels regenerate
pipe.load_lora_weights("<repo>", weight_name="<file>")
pipe.fuse_lora(lora_scale=0.8)                                # bakes in, no swap
pipe.unfuse_lora()                                            # before another adapter
pipe.set_adapters([...], adapter_weights=[...])               # per-request LoRA mix
```

## Tasks in code
type: task-table
from: phases/04-computer-vision/11-stable-diffusion/docs/en.md, phases/04-computer-vision/11-stable-diffusion/code/main.py, phases/08-generative-ai/09-inpainting-outpainting-editing/docs/en.md

| Tác vụ | Mã |
|---|---|
| Cài đặt stack | `pip install diffusers transformers accelerate` |
| Ảnh sang ảnh | `StableDiffusionImg2ImgPipeline` |
| Inpaint với SD | `StableDiffusionInpaintPipeline` |
| Inpaint với Flux | `FluxFillPipeline` |
| Bộ lấy mẫu ngẫu nhiên | `EulerAncestralDiscreteScheduler` |
| Mã hóa thành các latent | `pipe.image_processor.preprocess(img)` |
| Tái sử dụng các latent cũ | truyền `latents=...` và bỏ qua một lần mã hóa VAE |
| Đổi tỷ lệ các latent VAE | `latent_dist.sample() * 0.18215` |

## Mask-aware reverse loop
type: flow
from: phases/08-generative-ai/09-inpainting-outpainting-editing/code/main.py, phases/08-generative-ai/09-inpainting-outpainting-editing/docs/en.md

1. **Bắt đầu**: lấy mẫu `x` từ N(0, I) cho mọi chiều.
2. **Chèn lại**: thêm nhiễu vào nguồn sạch đến bước t. Ghi nó vào từng chiều không có mask.
3. **Dự đoán**: bộ khử nhiễu cho `eps_hat` đối với `x` tại bước t.
4. **Đảo ngược**: tính trung bình DDPM. Thêm nhiễu khi t > 0.
5. **Lặp lại**: đi từ t = T - 1 xuống 0.
6. **Ghim**: sao chép các giá trị sạch vào các chiều không có mask ở cuối.
7. **Outpaint**: đảo mask. Mục tiêu huấn luyện giữ nguyên.

## Formulas and numbers
type: concepts
from: phases/04-computer-vision/11-stable-diffusion/docs/en.md, phases/08-generative-ai/08-controlnet-lora-conditioning/docs/en.md, phases/08-generative-ai/09-inpainting-outpainting-editing/docs/en.md

- **CFG**: $\epsilon = \epsilon_{\text{uncond}} + w \cdot (\epsilon_{\text{cond}} - \epsilon_{\text{uncond}})$
- **LoRA**: $W' = W + \alpha \cdot B A$ với $r \ll d$. Các tham số mới: $2 \cdot d \cdot r$ thay vì $d^2$.
- **Kích thước LoRA**: $d=640$, $r=16$ cho 20k tham số thay vì 410k.
- **Trộn ControlNet**: `features += weight_a * control_a(depth) + weight_b * control_b(pose)`
- **Latent diffusion**: 3x512x512 thành 4x64x64 giảm tính toán 48x.
- **U-Net inpaint**: 9 kênh đầu vào. Latent có nhiễu 4, ảnh được mã hóa 4, mask 1.
- **SDEdit t/T**: 0.3 gần như nguồn. 0.6 giữ cấu trúc thô. 0.9 gần nhiễu.
- **Zero conv**: ControlNet bắt đầu như đồng nhất. Nó không gây hại trước huấn luyện.

## Editing methods side by side
type: comparison
from: phases/08-generative-ai/09-inpainting-outpainting-editing/docs/en.md, phases/04-computer-vision/11-stable-diffusion/docs/en.md
span: 2

| Yếu tố | Mô hình inpaint | SDEdit hoặc img2img | InstructPix2Pix | RePaint |
|---|---|---|---|---|
| Đầu vào | ảnh, mask, prompt | ảnh, mức nhiễu, prompt | ảnh và chỉ dẫn | ảnh và mask |
| Huấn luyện | U-Net 9 kênh | không có | fine-tuning trên các bộ ba | không có, mô hình không điều kiện |
| Giữ | các pixel ngoài mask | cấu trúc thô | cấu trúc của đầu vào | các pixel ngoài mask |
| Núm điều chỉnh chính | mask và CFG | `t/T` hoặc `strength` | thang ảnh và thang văn bản | các bước lấy mẫu lại |
| Dùng cho | loại đối tượng, thay bầu trời | phong cách của một vùng | "làm thành hoàng hôn" | không có sẵn mô hình inpaint |

## Conditioning tools side by side
type: comparison
from: phases/08-generative-ai/08-controlnet-lora-conditioning/docs/en.md
span: 2

| Yếu tố | ControlNet | LoRA | IP-Adapter | DreamBooth |
|---|---|---|---|---|
| Điều khiển | cấu trúc không gian | phong cách, chủ thể, khái niệm | diện mạo của một ảnh tham chiếu | một chủ thể |
| Kích thước | 70-360MB | 20-200MB | 20MB | 2-5GB |
| Cơ chế | encoder được clone, các skip zero-conv | delta hạng thấp trên attention | các token ảnh CLIP trong cross-attention | fine-tuning đầy đủ |
| Dùng khi | bố cục hoặc sắp đặt chính xác | cá nhân hóa hoặc phong cách | không văn bản nào mô tả diện mạo | danh tính mạnh, tính toán cao |

## Defaults
type: defaults
from: phases/04-computer-vision/11-stable-diffusion/docs/en.md, phases/04-computer-vision/11-stable-diffusion/code/main.py, phases/08-generative-ai/08-controlnet-lora-conditioning/docs/en.md, phases/08-generative-ai/09-inpainting-outpainting-editing/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `guidance_scale` | 7.5 | Thang CFG mặc định SD |
| `num_inference_steps` | 25 | Với DPM-Solver++ |
| img2img `strength` | 0.6 | 0.5-0.7 cho chuyển phong cách |
| Bỏ prompt trong huấn luyện CFG | 10% | Cho nhánh không điều kiện |
| Hệ số tỷ lệ VAE | 0.18215 | SDXL dùng 0.13025 |
| Hạng LoRA `r` | 4-16 | 64-128 cho các lần fine-tuning nặng |
| Tổng các trọng số ControlNet | 1.0 | Mặc định an toàn |
| Giãn mask tính bằng pixel | 8-16 | Che các đường nối |

## Troubleshooting
type: troubleshooting
from: phases/08-generative-ai/08-controlnet-lora-conditioning/docs/en.md, phases/08-generative-ai/09-inpainting-outpainting-editing/docs/en.md, phases/04-computer-vision/11-stable-diffusion/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Đầu ra quá cách điệu hoặc hỏng | LoRA α ở 2 hoặc 3 | Giữ α ở 1.5 hoặc thấp hơn |
| Tư thế cộng chiều sâu vượt mức | Hai ControlNet ở trọng số 1.0 | Làm các trọng số có tổng bằng 1.0 |
| LoRA không có tác dụng | LoRA SDXL trên SD 1.5 | Khớp mô hình nền |
| Không thể nạp một LoRA khác | `fuse_lora` đã gắn cố định nó | Gọi `pipe.unfuse_lora()` trước |
| Các đường nối nhìn thấy ở mask | Chèn lại ngây thơ | Giãn mask hoặc dùng một mô hình 9 kênh |
| Mảng bão hòa | CFG cao trên một mask nhỏ | Giảm CFG cho các chỉnh sửa nhỏ |
| Chủ thể mất danh tính | SDEdit `t/T` từ 0.5 đến 0.6 | Quét và checkpoint |
| Phần lấp bỏ qua cảnh | Prompt chỉ nêu nội dung mới | Mô tả toàn bộ ảnh |

## Use X when
type: tips
from: phases/08-generative-ai/08-controlnet-lora-conditioning/docs/en.md, phases/08-generative-ai/09-inpainting-outpainting-editing/docs/en.md, phases/04-computer-vision/11-stable-diffusion/docs/en.md

- **ControlNet-Openpose + SDXL + văn bản**: một tư thế cụ thể với một prompt.
- **ControlNet-Scribble hoặc ControlNet-Canny**: một bố cục chính xác.
- **LoRA trên ~30 ảnh được tuyển chọn ở hạng 32**: một phong cách nghệ thuật thương hiệu.
- **SD-Inpaint hoặc Flux-Fill**: loại một đối tượng dưới một mask nhỏ.
- **Mask SAM, rồi SD-Inpaint**: thay nền.
- **InstructPix2Pix hoặc Flux-Kontext**: một chỉnh sửa theo chỉ dẫn không có mask.
- **LCM-LoRA**: độ trễ dưới 1s.

## Questions
type: qa
from: phases/08-generative-ai/08-controlnet-lora-conditioning/docs/en.md, phases/08-generative-ai/09-inpainting-outpainting-editing/docs/en.md, phases/04-computer-vision/11-stable-diffusion/docs/en.md

- **Tại sao khởi tạo cổng ControlNet ở không?** Ở bước 0 đầu ra giống hệt mô hình nền.
- **Gộp các LoRA hay hoán đổi nóng chúng?** Hoán đổi nóng. Một lần gộp nhanh hơn 3-5% nhưng đóng băng α và mô hình nền.
- **Tại sao strength 1.0 bỏ qua đầu vào?** Nó thêm nhiễu đầy đủ. Kết quả là một lần tái sinh đầy đủ.
- **Tại sao dùng một mô hình 9 kênh, không phải chèn lại?** Mô hình thấy ngữ cảnh quanh mask.
- **Tôi có thể đổi scheduler sau huấn luyện không?** Có. Trạng thái scheduler được tách rời khỏi các trọng số U-Net.
- **Một ControlNet bổ sung tốn gì?** Dự trù khoảng 1.5× chi phí bước cho mỗi ControlNet hoạt động.
