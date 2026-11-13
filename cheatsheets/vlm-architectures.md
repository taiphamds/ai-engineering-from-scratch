---
id: vlm-architectures
title: Vision-Language Model Architectures
code: VL
subtitle: ViT, cầu nối, LLM. Projector, Q-Former, Perceiver, cross-attention có cổng, các giai đoạn huấn luyện và số liệu công thức.
hue: 265
sources: phases/04-computer-vision/25-vision-language-models, phases/12-multimodal-ai/03-blip2-qformer-bridge, phases/12-multimodal-ai/04-flamingo-gated-cross-attention, phases/12-multimodal-ai/05-llava-visual-instruction-tuning, phases/12-multimodal-ai/07-open-weight-vlm-recipes, phases/19-capstone-projects/60-projection-layer-modality-align, phases/19-capstone-projects/61-cross-attention-fusion
source_hash: b92752a01ece3c9a
---

## The ViT-MLP-LLM pattern
type: architecture
from: phases/04-computer-vision/25-vision-language-models/docs/en.md

```arch
node | img | 1,1 | Image | H x W x 3 | client
node | vit | 2,1 | Vision encoder | CLIP-L, SigLIP, DINOv3 | model
node | proj | 3,1 | Projector | 2-4 layer MLP or Q-former | process
node | txt | 1,2 | Text prompt | | client
node | tok | 2,2 | LLM tokenizer | text tokens (M, d_llm) | process
node | cat | 3,2 | Interleave or concat | image tokens in LLM space | process
node | llm | 4,2 | Decoder LLM | generates the text answer | model
edge | img | vit |
edge | vit | proj | (N, d_vit)
edge | proj | cat | (N, d_llm)
edge | txt | tok |
edge | tok | cat |
edge | cat | llm |
```

## Bridge mechanisms
type: concepts
from: phases/04-computer-vision/25-vision-language-models/docs/en.md, phases/12-multimodal-ai/03-blip2-qformer-bridge/docs/en.md, phases/12-multimodal-ai/04-flamingo-gated-cross-attention/docs/en.md, phases/19-capstone-projects/60-projection-layer-modality-align/docs/en.md, phases/19-capstone-projects/61-cross-attention-fusion/docs/en.md

- **Projector MLP**: Linear, GELU, Linear. Ánh xạ `(N_patches, d_vit)` sang `(N_patches, d_llm)`.
- **Q-Former**: 32 truy vấn học được cross-attend tới các patch ViT đóng băng. Đầu ra là 32 token thị giác.
- **Perceiver resampler**: K = 64 latent học được. Bất kỳ số lượng patch nào cũng xuất ra 64 token.
- **Cross-attention có cổng**: $y = \tanh(\alpha) \cdot \mathrm{cross} + x$. Alpha bắt đầu ở 0.
- **Cross-attention**: Q đến từ luồng văn bản. K và V đến từ luồng ảnh.
- **Loss căn chỉnh cosine**: $1 - \cos(\mathrm{image}, \mathrm{text})$. 0 là căn chỉnh, 2 là đối nghịch.
- **DeepStack**: xếp chồng đặc trưng từ nhiều độ sâu ViT, không chỉ lớp cuối.
- **CMER**: tỷ lệ đầu ra có độ tin cậy văn bản cao và độ tương đồng ảnh-văn bản thấp.

## Three training stages
type: flow
from: phases/04-computer-vision/25-vision-language-models/docs/en.md, phases/12-multimodal-ai/05-llava-visual-instruction-tuning/docs/en.md

1. **Căn chỉnh**: đóng băng ViT và LLM. Chỉ huấn luyện projector trên cặp ảnh-chú thích.
2. **LLaVA giai đoạn 1**: 558k cặp ảnh-chú thích, loss LM trên chú thích, vài giờ.
3. **Tiền huấn luyện**: mở đóng băng tất cả. Huấn luyện trên 500M+ cặp ảnh-văn bản xen kẽ.
4. **Tinh chỉnh chỉ dẫn**: fine-tune trên bộ ba (ảnh, câu hỏi, câu trả lời).
5. **LLaVA giai đoạn 2**: projector và LLM huấn luyện trên 158k lượt chỉ dẫn thị giác.

## Tasks in code
type: task-table
span: 2
from: phases/04-computer-vision/25-vision-language-models/docs/en.md, phases/04-computer-vision/25-vision-language-models/code/main.py, phases/12-multimodal-ai/04-flamingo-gated-cross-attention/code/main.py, phases/12-multimodal-ai/05-llava-visual-instruction-tuning/code/main.py, phases/19-capstone-projects/61-cross-attention-fusion/code/main.py

| Tác vụ | Mã |
|---|---|
| Tạo projector | `Projector(vit_dim=768, llm_dim=4096, hidden=4096)` |
| Xếp chồng độ sâu ViT | `deepstack_features(per_layer_features)` |
| Đo CMER | `cross_modal_error_rate(image_emb, text_emb, text_confidence)` |
| Lấy mẫu lại patch thành latent cố định | `perceiver_resampler(patches, num_latents=8, num_blocks=2)` |
| Bước có cổng, cổng đóng | `gated_cross_attention_step(text_hidden, visual, alpha=0.0)` |
| Một ảnh cho mỗi token văn bản | `interleaved_mask(seq)` |
| Prompt LLaVA với 576 token | `build_llava_prompt(system, user, image_tokens=576)` |
| Mask self-attention | `causal_mask(length)` |

## Merge image tokens into the text
type: annotated-code
lang: python
from: phases/04-computer-vision/25-vision-language-models/docs/en.md

```python
vision_tokens = self.vit(image)                 # (B, N_patches, d_vit)
vision_embeds = self.projector(vision_tokens)   # (B, N_patches, d_llm)
text_embeds = self.llm.get_input_embeddings()(input_ids)  # (B, M, d_llm)
out = text_embeds.clone()                       # copy, then fill
for b in range(input_ids.size(0)):              # one sample at a time
    positions = (input_ids[b] == self.image_token_id).nonzero(as_tuple=True)[0]
    out[b, positions] = vision_embeds[b]        # <image> slots get vision
```

## Train only the projection
type: annotated-code
lang: python
from: phases/19-capstone-projects/60-projection-layer-modality-align/code/main.py

```python
cfg = AlignConfig()                    # 768 -> 1024 -> 512, 200 steps
encoder = VisionEncoder(encoder_cfg).eval()
freeze(encoder)                        # requires_grad_(False)
projector = MLPProjector(cfg.vision_hidden, cfg.projection_hidden, cfg.text_hidden)
with torch.no_grad():
    _, cls = encoder(img)              # CLS pool, no encoder grads
    text_emb = text(ids)               # frozen MockTextEmbedding
image_emb = projector(cls)
loss = cosine_alignment_loss(image_emb, text_emb)
```

## Bridge numbers
type: defaults
from: phases/12-multimodal-ai/03-blip2-qformer-bridge/docs/en.md, phases/12-multimodal-ai/04-flamingo-gated-cross-attention/docs/en.md, phases/12-multimodal-ai/05-llava-visual-instruction-tuning/docs/en.md, phases/12-multimodal-ai/07-open-weight-vlm-recipes/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Truy vấn Q-Former | 32 | 188M tham số được huấn luyện trong BLIP-2 |
| Latent Perceiver K | 64 | Sau 6 block resampler |
| Block có cổng mỗi M lớp | 4 | Flamingo, alpha khởi tạo 0 |
| Token LLaVA mỗi ảnh | 576 | Lưới 24x24, MLP `1024 → 4096 → 4096` |
| Token AnyRes mỗi ảnh | 2880 | Tile 336x336 cộng một ảnh thu nhỏ |
| Mức token tối ưu | 576-1024 | 64 là quá ít cho OCR |
| Độ phân giải động | tối thiểu 256, tối đa 1280 | Pixel mỗi cạnh dài |

## Troubleshooting
type: troubleshooting
from: phases/04-computer-vision/25-vision-language-models/docs/en.md, phases/12-multimodal-ai/04-flamingo-gated-cross-attention/docs/en.md, phases/12-multimodal-ai/07-open-weight-vlm-recipes/docs/en.md, phases/12-multimodal-ai/03-blip2-qformer-bridge/docs/en.md, phases/19-capstone-projects/61-cross-attention-fusion/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `ValueError` trên token ảnh | Số placeholder khác số patch | Pad trước mỗi mẫu đến cùng số lượng |
| Đối tượng sai với độ tin cậy cao | 12% cặp thu thập không được neo theo ảnh | Theo dõi CMER, chuyển CMER cao sang rà soát |
| Trên, dưới, số lượng sai | VLM đạt 50-60% trên kiểm thử không gian | Dùng mô hình tư thế, độ sâu hoặc phát hiện |
| Kỹ năng văn bản giảm sau tinh chỉnh | Cổng mở quá rộng quá nhanh | Bắt đầu alpha ở 0, kiểm tra lịch cổng |
| OCR yếu | Quá ít token thị giác | Dùng 576-1024 token hoặc AnyRes |
| Context đầy nhanh | 576 token mỗi ảnh, nhiều hơn mỗi khung hình | Dùng Q-Former ở 32 token |

## Abbreviations
type: glossary
from: phases/04-computer-vision/25-vision-language-models/docs/en.md, phases/12-multimodal-ai/03-blip2-qformer-bridge/docs/en.md, phases/12-multimodal-ai/05-llava-visual-instruction-tuning/docs/en.md, phases/19-capstone-projects/61-cross-attention-fusion/docs/en.md

- **VLM**: Mô hình Thị giác-Ngôn ngữ. Bộ mã hóa ảnh cộng mô hình ngôn ngữ đầy đủ.
- **ITC**: tương phản ảnh-văn bản. Loss kiểu CLIP trên các truy vấn đã pool và CLS văn bản.
- **ITM**: ghép ảnh-văn bản. Bộ phân loại nhị phân trên hard negative.
- **ITG**: sinh văn bản được neo theo ảnh. Loss LM nhân quả trên các truy vấn.
- **CMER**: Tỷ lệ Lỗi Xuyên Phương thức. KPI ảo giác.
- **AnyRes**: chia ảnh độ phân giải cao thành tile và nối các token của chúng.

## Questions
type: qa
from: phases/12-multimodal-ai/03-blip2-qformer-bridge/docs/en.md, phases/12-multimodal-ai/04-flamingo-gated-cross-attention/docs/en.md, phases/12-multimodal-ai/07-open-weight-vlm-recipes/docs/en.md, phases/19-capstone-projects/61-cross-attention-fusion/docs/en.md, phases/19-capstone-projects/60-projection-layer-modality-align/docs/en.md

- **Q-Former hay MLP?** Q-Former khi ngân sách token quan trọng. MLP khi chất lượng mỗi token quan trọng.
- **BLIP-2 hay Flamingo?** BLIP-2 cho VQA một ảnh với ngân sách hạn chế. Flamingo cho few-shot và nhiều ảnh.
- **Tại sao khởi tạo alpha ở 0?** Ở bước 0 mô hình là LLM tiền huấn luyện trên văn bản.
- **Tại sao không có mask trên cross-attention?** Toàn bộ ảnh được nhìn thấy trước bất kỳ văn bản nào.
- **Tại sao hai lớp, không phải một?** GELU cho một chỗ uốn phi tuyến. Một lớp linear chỉ quay và co giãn.
- **Loại bỏ để kiểm tra gì trước?** Số lượng token thị giác giải thích ~60% phương sai. Bộ mã hóa ~20%. Bộ kết nối ~5%.

## Default open-VLM recipe
type: tips
from: phases/12-multimodal-ai/07-open-weight-vlm-recipes/docs/en.md

- Bộ mã hóa: SigLIP 2 SO400m/14. Thêm DINOv2 ViT-g/14 cho phân đoạn hoặc định vị.
- Bộ kết nối: MLP 2 lớp trên token patch. Bỏ qua Q-Former trừ khi bạn bị hạn chế token.
- LLM: 7B cho chi phí, 70B cho chất lượng. Kích thước LLM đặt mức trần.
- Dữ liệu: PixMo + ShareGPT4V + Cauldron. Chú thích dày đặc của con người thắng distillation.
- Huấn luyện Giai đoạn 1 ở 384 cố định. Tăng lên độ phân giải động đến 1280 cho OCR.
- Đổi bộ mã hóa trước bộ kết nối. SigLIP thay CLIP thêm 3+ điểm MMMU.
