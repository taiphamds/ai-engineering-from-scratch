---
id: vlm-model-families
title: Open VLM Families: LLaVA, Qwen-VL, InternVL
code: OV
subtitle: LLaVA, LLaVA-OneVision, Qwen-VL và InternVL3 cạnh nhau: bộ kết nối, độ phân giải, video, token và huấn luyện.
hue: 265
sources: phases/12-multimodal-ai/05-llava-visual-instruction-tuning, phases/12-multimodal-ai/06-any-resolution-patch-n-pack, phases/12-multimodal-ai/08-llava-onevision-single-multi-video, phases/12-multimodal-ai/09-qwen-vl-family-dynamic-fps, phases/12-multimodal-ai/10-internvl3-native-multimodal
source_hash: 854d13f0d4ee45ed
---

## Families side by side
type: comparison
span: 2
from: phases/12-multimodal-ai/05-llava-visual-instruction-tuning/docs/en.md, phases/12-multimodal-ai/08-llava-onevision-single-multi-video/docs/en.md, phases/12-multimodal-ai/09-qwen-vl-family-dynamic-fps/docs/en.md, phases/12-multimodal-ai/10-internvl3-native-multimodal/docs/en.md, phases/12-multimodal-ai/10-internvl3-native-multimodal/code/main.py

| Yếu tố | LLaVA-NeXT | LLaVA-OneVision | Họ Qwen-VL | InternVL3 |
|---|---|---|---|---|
| Thị giác sang LLM | MLP 2 lớp, GELU | Cùng projector MLP | Qwen2-VL: MLP 2 lớp trên patch đã gộp | Gốc, không có giai đoạn căn chỉnh |
| Công thức | Hậu kỳ trên LLM văn bản | Hậu kỳ trên LLM văn bản | Hậu kỳ trên LLM văn bản | Tiền huấn luyện đa phương thức gốc |
| Độ phân giải cao | AnyRes: tile 336 cộng ảnh thu nhỏ | AnyRes-9 hoặc AnyRes-4, tile 384 | Qwen2-VL: H và W bất kỳ chia hết cho 28 | ViR chọn thấp, trung bình hoặc cao |
| Video | Nối theo từng khung hình | 32 khung hình, mỗi khung 196 token | FPS động, M-RoPE thời gian tuyệt đối | 5% video-văn bản trong tiền huấn luyện |
| Token thị giác | 576 cơ sở, 2880 AnyRes | 6000-9000 mỗi mẫu, cân bằng | Tăng theo đầu vào | 256, 576 hoặc 2048+ qua ViR |
| Huấn luyện | Căn chỉnh, rồi chỉ dẫn | Các giai đoạn SI, OV, TT | Qwen3-VL: các giai đoạn nhấn mạnh OCR, định vị, agent | Một giai đoạn tiền huấn luyện, rồi chỉ dẫn |
| Đổi LLM | Huấn luyện lại projector | Huấn luyện lại projector | Huấn luyện lại adapter | Không thể về sau |

## LLaVA forward pass
type: architecture
from: phases/12-multimodal-ai/05-llava-visual-instruction-tuning/docs/en.md

```arch
node | img | 1,1 | Image | 336x336 | client
node | vit | 2,1 | CLIP ViT-L/14 @ 336 | 576 patches, dim 1024 | model
node | mlp | 3,1 | 2-layer MLP | 1024 → 4096 → 4096, GELU | process
node | prompt | 1,2 | Prompt | system + <image> + user | client
node | splice | 2,2 | Replace <image> | 576 projected tokens | process
node | llm | 3,2 | LLM | Vicuna-13B, later Llama-3.1-8B | model
edge | img | vit |
edge | vit | mlp | patches
edge | mlp | splice | 576 tokens
edge | prompt | splice |
edge | splice | llm | full sequence
```

## Qwen-VL lineage
type: flow
from: phases/12-multimodal-ai/09-qwen-vl-family-dynamic-fps/docs/en.md, phases/12-multimodal-ai/09-qwen-vl-family-dynamic-fps/code/main.py

1. **Qwen-VL (2023)**: độ phân giải 448, box định vị dạng văn bản, Q-Former với 256 truy vấn.
2. **Qwen2-VL (2024)**: M-RoPE, độ phân giải động gốc, projector MLP.
3. **Qwen2.5-VL (2025)**: FPS động, M-RoPE thời gian tuyệt đối, attention cửa sổ trong ViT.
4. **Agent Qwen2.5-VL**: lời gọi công cụ JSON. ScreenSpot tăng từ 55% lên 84%.
5. **Qwen3-VL (2025)**: nền Qwen3, chế độ suy nghĩ, nhiều dữ liệu OCR hơn. ViT và M-RoPE giữ nguyên.

## Use each family when
type: tips
from: phases/12-multimodal-ai/05-llava-visual-instruction-tuning/docs/en.md, phases/12-multimodal-ai/06-any-resolution-patch-n-pack/docs/en.md, phases/12-multimodal-ai/06-any-resolution-patch-n-pack/code/main.py, phases/12-multimodal-ai/08-llava-onevision-single-multi-video/docs/en.md, phases/12-multimodal-ai/09-qwen-vl-family-dynamic-fps/docs/en.md, phases/12-multimodal-ai/10-internvl3-native-multimodal/docs/en.md

- **LLaVA**: bạn cần công thức rẻ, có thể tái lập. Giai đoạn 2 mất ~20 giờ trên 8xA100.
- **LLaVA-OneVision**: một mô hình phục vụ một ảnh, nhiều ảnh và video với chi phí dự đoán được.
- **Qwen2.5-VL**: video với dấu thời gian, agent GUI với đầu ra JSON, giới hạn `min_pixels` và `max_pixels`.
- **InternVL3**: kỹ năng văn bản không được suy giảm và bạn có thể trả cho tiền huấn luyện gốc.
- **Công thức hậu kỳ**: bạn muốn đổi sang LLM mới về sau. Nó vẫn rẻ hơn cho hầu hết dự án.
- **Chia tile AnyRes**: bộ mã hóa đóng băng ở 336x336, nhưng bạn cần chi tiết.

## Toy code by lesson
type: task-table
from: phases/12-multimodal-ai/05-llava-visual-instruction-tuning/code/main.py, phases/12-multimodal-ai/06-any-resolution-patch-n-pack/code/main.py, phases/12-multimodal-ai/08-llava-onevision-single-multi-video/code/main.py, phases/12-multimodal-ai/10-internvl3-native-multimodal/code/main.py

| Tác vụ | Mã |
|---|---|
| Chiếu patch ViT | `MLPProjector(PATCH_DIM, HIDDEN_DIM, LLM_DIM)` |
| Tạo prompt LLaVA | `build_llava_prompt(system, user, 576)` |
| Đóng gói batch hỗn hợp | `pack_batch(images, patch)` |
| Mask dense chéo khối | `build_dense_mask(pack)` |
| Chi phí token AnyRes | `anyres_cost(img, tile=336, thumb=336)` |
| Chi phí đổi kích thước vuông | `square_cost(img, side=336, patch=14)` |
| Kế hoạch video OneVision | `plan_video(budget)` |
| Token trung bình ViR | `vir_sim(tiers)` |

## M-RoPE, dynamic FPS, tool calls
type: annotated-code
lang: python
from: phases/12-multimodal-ai/09-qwen-vl-family-dynamic-fps/code/main.py

```python
cfg = MRoPEConfig(hidden=48, temporal_dim=16, height_dim=16, width_dim=16)
mrope_angles(cfg, 0, 5, 7)      # image patch: t=0, h=row, w=col
mrope_angles(cfg, 3, 5, 7)      # video frame t=3
mrope_rotate(cfg, vec, 3, 5, 7) # rotates each band by its axis
plan = VideoPlan(duration_s=600.0, tokens_per_frame=81,
                 budget=32768, motion="low")
plan.fps()                      # first candidate <= fps_max
plan.frame_times()              # one timestamp per frame
plan.total_tokens()             # frames times tokens_per_frame
parse_tool_call(raw)            # json.loads, then slice { to }
```

## Token math
type: concepts
from: phases/12-multimodal-ai/05-llava-visual-instruction-tuning/docs/en.md, phases/12-multimodal-ai/06-any-resolution-patch-n-pack/docs/en.md, phases/12-multimodal-ai/08-llava-onevision-single-multi-video/docs/en.md, phases/12-multimodal-ai/09-qwen-vl-family-dynamic-fps/docs/en.md

- **LLaVA cơ sở**: 576 token mỗi ảnh. Với context 2048, còn 1472 token cho văn bản.
- **AnyRes 2x2**: 4 * 576 + 576 = 2880 token thị giác.
- **AnyRes 4x4**: một ảnh 1344x1344 cho 9216 + 576, khoảng 9800 token.
- **Qwen2-VL gốc**: 1120x672 cho 40x24 patch đã gộp, 960 token.
- **Ảnh OneVision**: AnyRes-9 với pool 2x2, 9 * 182 + 182 = 1820 token.
- **Video OneVision**: 32 khung hình với pool 2x2, 32 * 196 = 6272 token.
- **Giới hạn FPS động**: $fps_{max} = B / (T \cdot \text{tokens per frame})$
- **Video Qwen2.5-VL**: 60 s ở 4 FPS với 81 token mỗi khung hình là 19440 token.

## Training recipes
type: comparison
from: phases/12-multimodal-ai/05-llava-visual-instruction-tuning/docs/en.md, phases/12-multimodal-ai/08-llava-onevision-single-multi-video/docs/en.md, phases/12-multimodal-ai/08-llava-onevision-single-multi-video/code/main.py, phases/12-multimodal-ai/10-internvl3-native-multimodal/docs/en.md

| Bước | LLaVA | OneVision | InternVL3 |
|---|---|---|---|
| Đầu tiên | Chỉ huấn luyện MLP, 558k chú thích | SI: một ảnh, AnyRes | Tiền huấn luyện gốc |
| Thứ hai | MLP + LLM, 158k lượt GPT-4 | OV: hỗn hợp 0.5 / 0.3 / 0.2 | Tinh chỉnh chỉ dẫn |
| Thứ ba | Không có | TT: hỗn hợp tác vụ mục tiêu | Không có |
| Đóng băng | ViT và LLM trong giai đoạn 1 | Không đặt lại trọng số | Không có giai đoạn đóng băng |
| Dữ liệu | LAION-CC-SBU, LLaVA-Instruct | Dữ liệu LLaVA-NeXT cộng dữ liệu riêng | 40/35/20/5 văn bản, xen kẽ, chú thích, video |

## Defaults in the lessons
type: defaults
from: phases/12-multimodal-ai/05-llava-visual-instruction-tuning/code/main.py, phases/12-multimodal-ai/06-any-resolution-patch-n-pack/code/main.py, phases/12-multimodal-ai/08-llava-onevision-single-multi-video/code/main.py, phases/12-multimodal-ai/09-qwen-vl-family-dynamic-fps/docs/en.md, phases/12-multimodal-ai/09-qwen-vl-family-dynamic-fps/code/main.py, phases/12-multimodal-ai/10-internvl3-native-multimodal/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| tile, thumb của `anyres_cost` | 336 | 576 token mỗi tile ở patch 14 |
| side của `square_cost` | 336 | Cố định 576 token mỗi ảnh |
| image_tokens prompt LLaVA | 576 | Thay thế placeholder ảnh |
| base của `MRoPEConfig` | 10000.0 | Cơ số tần số RoPE mỗi dải |
| Lấy mẫu video Qwen2-VL | 1-2 FPS | Chấp nhận số khung hình bất kỳ |
| Ngân sách bộ lập kế hoạch đồ chơi OneVision | 4096 | Token thị giác mỗi mẫu trong mã bài học |
| Ngân sách demo FPS động | 32768 | 81 token mỗi khung hình sau pool 3x |
| llm_tokens của `dvd_throughput` | 128 | Token đầu ra mỗi yêu cầu |

## Troubleshooting
type: troubleshooting
from: phases/12-multimodal-ai/06-any-resolution-patch-n-pack/docs/en.md, phases/12-multimodal-ai/08-llava-onevision-single-multi-video/docs/en.md, phases/12-multimodal-ai/09-qwen-vl-family-dynamic-fps/docs/en.md, phases/12-multimodal-ai/10-internvl3-native-multimodal/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Chữ bị ép, mất nhãn biểu đồ | Đổi kích thước vuông thành 336 | Tỷ lệ khung hình gốc với giới hạn pixel tối đa |
| Ảnh lớn lấp đầy context | AnyRes 4x4 là khoảng 9800 token | Đóng gói gốc hoặc M-RoPE, không có chi phí tile |
| Patch attention qua các ảnh | Không mask chéo khối | Mask từ offset tích lũy, hoặc dùng hướng `cu_seqlens` |
| Kỹ năng ảnh yếu sau huấn luyện | Thứ tự video trước hoặc nhiều ảnh trước | Huấn luyện SI, rồi OV, rồi TT |
| GSM8K giảm 5-10 điểm | Nợ căn chỉnh hậu kỳ | Tiền huấn luyện gốc với sàn văn bản 40% |
| Video dài vượt phạm vi tần số | Scale vị trí cố định | Co giãn MRoPE-v2 với kích thước đầu vào tối đa |

## Abbreviations
type: glossary
from: phases/12-multimodal-ai/06-any-resolution-patch-n-pack/docs/en.md, phases/12-multimodal-ai/08-llava-onevision-single-multi-video/docs/en.md, phases/12-multimodal-ai/09-qwen-vl-family-dynamic-fps/docs/en.md, phases/12-multimodal-ai/10-internvl3-native-multimodal/docs/en.md

- **M-RoPE**: RoPE Đa phương thức. Các dải thời gian, chiều cao và chiều rộng trong chiều hidden.
- **V2PE**: mã hóa vị trí thị giác biến đổi. Phân chia dải được học cho mỗi phương thức.
- **NaFlex**: chế độ native-flex của SigLIP 2. Một checkpoint phục vụ 256, 729 hoặc 1024 token.
- **ViR**: Bộ định tuyến Độ phân giải Thị giác. Chọn độ phân giải tối thiểu trước mã hóa.
- **DvD**: triển khai Thị giác-Ngôn ngữ Tách rời. Bộ mã hóa và LLM trên các GPU riêng.
- **SI, OV, TT**: các giai đoạn OneVision. Một ảnh, hỗn hợp OneVision, chuyển giao tác vụ.

## Questions
type: qa
from: phases/12-multimodal-ai/05-llava-visual-instruction-tuning/docs/en.md, phases/12-multimodal-ai/08-llava-onevision-single-multi-video/docs/en.md, phases/12-multimodal-ai/09-qwen-vl-family-dynamic-fps/docs/en.md, phases/12-multimodal-ai/10-internvl3-native-multimodal/docs/en.md

- **Tại sao MLP thắng Q-Former?** Chỉ loss LM và dễ đổi LLM. Context tăng lên 32k-128k+, nên 576 token trở nên rẻ.
- **Ngân sách OneVision hay Qwen2.5-VL?** OneVision cố định ngân sách và điều chỉnh pooling. Ngân sách Qwen2.5-VL tăng theo đầu vào.
- **Tại sao M-RoPE không cần bảng vị trí?** Mỗi token quay theo vị trí (t, h, w) của nó. Ảnh dùng t = 0.
- **Tại sao không luôn tiền huấn luyện gốc?** Tính toán giống LLM văn bản. Dữ liệu xen kẽ hiếm. LLM không thể thay đổi về sau.
- **DvD mang lại gì?** Với LLM 8B cùng bộ mã hóa 400M, thông lượng mỗi node khoảng 2x.
