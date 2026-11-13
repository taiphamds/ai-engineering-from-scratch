---
id: vlm-from-scratch
title: Build a VLM from Scratch
code: BV
subtitle: Patch embed, bộ mã hóa ViT, projector MLP, decoder cross-attention, tiền huấn luyện InfoNCE cộng LM, R@K, EM và BLEU-4.
hue: 25
sources: phases/19-capstone-projects/58-vision-encoder-patches, phases/19-capstone-projects/59-vit-transformer, phases/19-capstone-projects/60-projection-layer-modality-align, phases/19-capstone-projects/61-cross-attention-fusion, phases/19-capstone-projects/62-vision-language-pretraining, phases/19-capstone-projects/63-multimodal-eval
source_hash: 70009b06f92fcb5f
---

## The VLM stack
type: architecture
from: phases/19-capstone-projects/58-vision-encoder-patches/docs/en.md, phases/19-capstone-projects/59-vit-transformer/docs/en.md, phases/19-capstone-projects/60-projection-layer-modality-align/docs/en.md, phases/19-capstone-projects/61-cross-attention-fusion/docs/en.md, phases/19-capstone-projects/62-vision-language-pretraining/docs/en.md

```arch
node | img | 1,1 | Image | 224x224x3 | client
node | patch | 2,1 | PatchEmbed | Conv2d, 196 tokens + CLS | process
node | vit | 3,1 | ViT | 12 blocks, 12 heads, pre-LN | model
node | proj | 4,1 | MLPProjector | linear, GELU, linear | process
node | text | 1,2 | Caption ids | mean-pooled text table | client
node | dec | 3,2 | Decoder | causal self + cross-attention | model
node | loss | 4,2 | Losses | InfoNCE + LM | process
edge | img | patch |
edge | patch | vit | 197 tokens
edge | vit | proj | CLS
edge | vit | dec | memory K, V
edge | text | dec | queries
edge | proj | loss | image_emb
edge | dec | loss | logits
```

## Run each lesson
type: command-table
span: 2
from: phases/19-capstone-projects/58-vision-encoder-patches/docs/en.md, phases/19-capstone-projects/59-vit-transformer/docs/en.md, phases/19-capstone-projects/60-projection-layer-modality-align/docs/en.md, phases/19-capstone-projects/61-cross-attention-fusion/docs/en.md, phases/19-capstone-projects/62-vision-language-pretraining/docs/en.md, phases/19-capstone-projects/63-multimodal-eval/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `python3 code/main.py` (58) | Token có hình dạng `(1, 197, 768)`. Unfold khớp Conv2d |
| `python3 code/main.py` (59) | Mã hóa thành `(1, 197, 768)`. Khoảng 86M tham số |
| `python3 code/main.py` (60) | 200 bước. Loss từ khoảng 1.07 đến khoảng 0.80 |
| `python3 code/main.py` (61) | Logit `(2, 10, text_vocab)`, mask `(10, 10)`, kiểm tra cache |
| `python3 code/main.py` (62) | 50 bước. Tương phản gần 2.77 đến 2.4. LM 6.24 đến 4.7 |
| `python3 code/main.py` (63) | Metric trước và sau 50 bước huấn luyện |
| `python3 -m unittest code/test_main.py` | Chạy kiểm thử của một bài học |

## Build and encode
type: annotated-code
lang: python
from: phases/19-capstone-projects/58-vision-encoder-patches/code/main.py, phases/19-capstone-projects/59-vit-transformer/code/main.py

```python
cfg = ViTConfig()                         # 224, 16, 768, depth 12, heads 12
encoder = VisionEncoder(cfg).eval()       # front end plus ViT stack
img = synthesize_image(seed=0)            # (1, 3, 224, 224) in [0, 1]
tokens, cls = encoder(img)                # (1, 197, 768) and (1, 768)
pos = sinusoidal_2d(grid_h, grid_w, dim)  # dim divisible by 4
ref = unfold_then_linear(img, weight, bias, cfg.patch_size)
nn.Conv2d(cfg.in_channels, cfg.hidden,
          kernel_size=cfg.patch_size, stride=cfg.patch_size)
x = x + self.attn(self.ln1(x))            # pre-LN residual
x = x + self.ffn(self.ln2(x))             # GELU MLP, 4x wide
```

## Align, fuse and pretrain
type: annotated-code
lang: python
from: phases/19-capstone-projects/60-projection-layer-modality-align/code/main.py, phases/19-capstone-projects/61-cross-attention-fusion/code/main.py, phases/19-capstone-projects/62-vision-language-pretraining/code/main.py

```python
projector = MLPProjector(cfg.vision_hidden, cfg.projection_hidden, cfg.text_hidden)
freeze(encoder)                                     # requires_grad_(False)
loss = cosine_alignment_loss(image_emb, text_emb)   # mean of 1 - cos
mask = causal_mask(10)                              # (10, 10) lower triangle
logits = decoder(text_ids, memory, use_cache=True)  # image K, V cached
contrast, sim = info_nce_loss(image_emb, text_emb, self.log_tau)
lm = lm_loss(logits, targets, padding_id=PAD_ID)    # PAD_ID is 0
total = contrast + cfg.lm_weight * lm
```

## Attention in a VLM
type: comparison
from: phases/19-capstone-projects/59-vit-transformer/docs/en.md, phases/19-capstone-projects/61-cross-attention-fusion/docs/en.md

| Yếu tố | Self-attention ViT | Self-attention decoder | Cross-attention |
|---|---|---|---|
| Query | Token ảnh | Token văn bản | Token văn bản |
| Key và value | Token ảnh | Token văn bản | Token bộ nhớ ảnh |
| Mask | Không mask | Nhân quả `(Nt, Nt)` | Không mask |
| Hình dạng đầu ra | `(B, 197, 768)` | `(B, Nt, hidden)` | `(B, Nt, hidden)` |
| Tại sao | Chỉ có encoder và hai chiều | Không nhìn trước trong tự hồi quy | Toàn bộ ảnh được nhìn thấy |
| Cache | Không được dùng | Không được dùng | K, V ảnh một lần mỗi ảnh |

## One pretraining step
type: flow
from: phases/19-capstone-projects/62-vision-language-pretraining/code/main.py, phases/19-capstone-projects/62-vision-language-pretraining/docs/en.md

1. **Bộ lấy mẫu**: chọn 16 cặp không hoàn lại từ corpus 200 cặp.
2. **Bộ mã hóa**: trả về token bộ nhớ và embedding ảnh đã chiếu.
3. **Phía văn bản**: mean-pool các id chú thích đã nhúng thành `text_emb`.
4. **InfoNCE**: chuẩn hóa L2 cả hai. Cross-entropy trên hàng và cột, rồi lấy trung bình.
5. **Decoder**: đọc `text_ids[:, :-1]` và dự đoán `text_ids[:, 1:]`.
6. **Loss LM**: cross-entropy bỏ qua id padding 0.
7. **Adam**: bước trên `contrast + lm_weight * lm`. In mỗi 5 bước.

## Shapes and numbers
type: concepts
from: phases/19-capstone-projects/58-vision-encoder-patches/docs/en.md, phases/19-capstone-projects/59-vit-transformer/docs/en.md, phases/19-capstone-projects/60-projection-layer-modality-align/docs/en.md, phases/19-capstone-projects/63-multimodal-eval/docs/en.md

- **Patch**: 224 / 16 cho lưới 14x14 gồm 196 patch với 768 giá trị.
- **Chi phí attention**: 196 token cho 38,416 điểm mỗi head mỗi lớp.
- **Phép chiếu**: 590,592 tham số cho ViT-Base/16. CLS thêm 768.
- **Chiều head**: 768 / 12 head cho 64.
- **Mỗi block**: khoảng 7.1M. 12 block khoảng 85M. Bộ mã hóa khoảng 86M.
- **Projector**: khoảng 1.3M cho head `768 -> 1024 -> 512`.
- **Loss cosine**: 0 khi căn chỉnh, 2 khi đối nghịch.
- **R@K ngẫu nhiên, N=50**: R@1 0.02, R@5 0.10, R@10 0.20.

## Evaluate the model
type: task-table
span: 2
from: phases/19-capstone-projects/63-multimodal-eval/code/main.py

| Tác vụ | Mã |
|---|---|
| Tạo bộ đánh giá | `build_eval_suite(seed, n_samples, vocab_size, max_len)` |
| Recall ảnh và văn bản | `i2t, t2i = recall_at_k(sim, k)` |
| Độ chính xác VQA | `vqa_exact_match(predictions, references)` |
| Điểm chú thích | `bleu4(generated, references, smoothing=True)` |
| Cả ba metric | `evaluate(model, suite)` |
| Huấn luyện giữa các lần đánh giá | `contrast, lm, _ = model(imgs, ids)` |

## Config defaults
type: defaults
from: phases/19-capstone-projects/58-vision-encoder-patches/code/main.py, phases/19-capstone-projects/59-vit-transformer/code/main.py, phases/19-capstone-projects/60-projection-layer-modality-align/code/main.py, phases/19-capstone-projects/61-cross-attention-fusion/code/main.py, phases/19-capstone-projects/62-vision-language-pretraining/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `image_size`, `patch_size` | 224 | Patch 16, hidden 768 |
| `depth`, `heads` | 12 | `mlp_ratio` 4.0, LayerNorm eps 1e-6 |
| `steps` căn chỉnh | 200 | 32 cặp, lr 3e-4 |
| `projection_hidden` | 1024 | `text_hidden` 512 |
| `hidden` decoder | 256 | 8 head, depth 4, 197 token thị giác |
| `batch_size` tiền huấn luyện | 16 | 50 bước, lr 5e-4 |
| `lm_weight` | 1.0 | Trọng số loss LM |
| `init_log_tau` | math.log(1.0 / 0.07) | Scale được chặn ở 1e-3 và 100.0 |

## Errors and fixes
type: troubleshooting
from: phases/19-capstone-projects/58-vision-encoder-patches/code/main.py, phases/19-capstone-projects/59-vit-transformer/code/main.py, phases/19-capstone-projects/60-projection-layer-modality-align/code/main.py, phases/19-capstone-projects/61-cross-attention-fusion/code/main.py, phases/19-capstone-projects/62-vision-language-pretraining/code/main.py, phases/19-capstone-projects/63-multimodal-eval/code/main.py

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `patch_size ... must divide image_size` | Lưới không nguyên | Chọn kích thước patch là ước của ảnh |
| `spatial mismatch` từ `PatchEmbed` | Kích thước đầu vào khác cấu hình | Đổi kích thước về `image_size` |
| `sinusoidal_2d dim must be divisible by 4` | Kích thước hidden không phải bội của 4 | Dùng kích thước hidden chia hết cho 4 |
| `hidden ... not divisible by heads` | Chiều head không nguyên | Chọn heads là ước của hidden |
| `could not load lesson 58 main.py` | Các thư mục bài học đã chuyển | Giữ các thư mục bài học ngang hàng tại chỗ |
| `causal mask shape ... does not match` | Mask không phải `(Nt, Nt)` | Tạo nó bằng `causal_mask(nt)` |
| `batch_size ... cannot exceed corpus size` | Lấy mẫu không hoàn lại | Giảm kích thước batch hoặc thêm cặp |
| `k ... not in [1, N]` | K lớn hơn tập ứng viên | Giữ k bằng hoặc dưới N |

## Questions
type: qa
from: phases/19-capstone-projects/58-vision-encoder-patches/docs/en.md, phases/19-capstone-projects/59-vit-transformer/docs/en.md, phases/19-capstone-projects/60-projection-layer-modality-align/docs/en.md, phases/19-capstone-projects/61-cross-attention-fusion/docs/en.md, phases/19-capstone-projects/62-vision-language-pretraining/docs/en.md

- **Tại sao patch, không phải pixel?** 150,528 token pixel khiến attention quá tốn kém.
- **Tại sao đóng băng bộ mã hóa lúc căn chỉnh?** Chỉ projector 1.3M phải học.
- **Tại sao hợp nhất muộn?** Văn bản giữ sạch. K, V ảnh chạy một lần mỗi ảnh.
- **Tại sao học temperature?** Quá nhỏ thì nhiễu. Quá lớn làm phẳng softmax.
