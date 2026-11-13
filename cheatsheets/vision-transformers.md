---
id: vision-transformers
title: Vision Transformers and Patch Tokens
code: VT
subtitle: Chia patch, nhúng, thêm CLS và vị trí, chạy các block pre-LN. Số lượng token, toán tham số và đóng gói độ phân giải bất kỳ.
hue: 220
sources: phases/04-computer-vision/14-vision-transformers, phases/07-transformers-deep-dive/09-vision-transformers, phases/12-multimodal-ai/01-vision-transformer-patch-tokens, phases/12-multimodal-ai/06-any-resolution-patch-n-pack, phases/19-capstone-projects/58-vision-encoder-patches, phases/19-capstone-projects/59-vit-transformer
source_hash: 75419a9d2b4e8c01
---

## ViT pipeline
type: architecture
from: phases/04-computer-vision/14-vision-transformers/docs/en.md

```arch
node | img | 1,1 | Image | (3, 224, 224) | client
node | patch | 2,1 | Patch embedding | conv 16x16 s=16 | process
node | flat | 3,1 | Flatten | (196, 768) tokens | process
node | cls | 4,1 | Prepend [CLS] | 197 tokens | store
node | pos | 4,2 | Add learned position | (197, 768) | store
node | enc | 3,2 | N encoder blocks | pre-LN | gpu
node | take | 2,2 | Take [CLS] output | | process
node | head | 1,2 | MLP classifier | | model
edge | img | patch |
edge | patch | flat |
edge | flat | cls |
edge | cls | pos |
edge | pos | enc |
edge | enc | take |
edge | take | head |
```

## Shape and cost math
type: concepts
from: phases/12-multimodal-ai/01-vision-transformer-patch-tokens/docs/en.md, phases/19-capstone-projects/58-vision-encoder-patches/docs/en.md, phases/19-capstone-projects/59-vit-transformer/docs/en.md, phases/04-computer-vision/14-vision-transformers/docs/en.md

- **Lưới**: $(H/P) \times (W/P)$ patch. 224 với patch 16 cho 14x14 = 196 token.
- **Vector patch**: $3P^2$ giá trị. Với P = 16 đó là 768.
- **Phép chiếu**: `nn.Conv2d(3, D, kernel_size=P, stride=P)` tương đương unfold rồi linear.
- **Chuỗi**: patch + 1 CLS + register. ViT-B/16 ở 224 là 197.
- **Chi phí attention**: $n^2$. 196 token cho 38,416 điểm. 150,528 pixel cho 22.6 tỷ.
- **Chiều head**: `head_dim = hidden / num_heads`. 768 / 12 = 64.
- **Tham số block**: $12 D^2$ + 3k. Khoảng 7.1M ở D = 768. 12 block là 85M.
- **Tham số patch embed**: `3 * P * P * hidden + hidden`. 590,592 cho ViT-Base/16.

## Tiny ViT forward
type: annotated-code
lang: python
from: phases/04-computer-vision/14-vision-transformers/code/main.py, phases/04-computer-vision/14-vision-transformers/docs/en.md

```python
vit = ViT(image_size=64, patch_size=16, num_classes=10, dim=192, depth=6, num_heads=3)
x = self.patch(x)                                 # (N, 16, 192)
cls = self.cls_token.expand(x.size(0), -1, -1)
x = torch.cat([cls, x], dim=1)                    # (N, 17, 192)
x = x + self.pos_embed                            # learned, trunc_normal std=0.02
for blk in self.blocks:
    x = blk(x)                                    # pre-LN attention, then MLP
return self.head(self.ln(x[:, 0]))                # classify from [CLS] only
```

## Pre-LN block at ViT-B scale
type: annotated-code
lang: python
from: phases/19-capstone-projects/59-vit-transformer/code/main.py, phases/19-capstone-projects/59-vit-transformer/docs/en.md

```python
cfg = ViTConfig()                                 # 224, 16, hidden 768, depth 12, heads 12
qkv = self.qkv(x).reshape(b, n, 3, h, hd).permute(2, 0, 3, 1, 4)
q, k, v = qkv[0], qkv[1], qkv[2]
scores = (q @ k.transpose(-2, -1)) * self.scale   # scale = 1 / sqrt(head_dim)
attn = F.softmax(scores, dim=-1)                  # no mask. Encoder is bidirectional
x = x + self.attn(self.ln1(x), store_attn=store_attn)
x = x + self.ffn(self.ln2(x))                     # hidden to 4 * hidden to hidden
tokens, cls = encoder(img)                        # (1, 197, 768) and (1, 768)
```

## Tasks in code
type: task-table
from: phases/04-computer-vision/14-vision-transformers/docs/en.md, phases/19-capstone-projects/58-vision-encoder-patches/code/main.py, phases/12-multimodal-ai/01-vision-transformer-patch-tokens/code/main.py, phases/12-multimodal-ai/06-any-resolution-patch-n-pack/code/main.py, phases/07-transformers-deep-dive/09-vision-transformers/code/main.py

| Tác vụ | Mã |
|---|---|
| ViT-B/16 tiền huấn luyện | `timm.create_model("vit_base_patch16_224")` |
| Patch phẳng, stdlib | `patchify(image, patch_size)` |
| Bảng vị trí 2D cố định | `sinusoidal_2d(grid_h, grid_w, dim)` |
| Kiểm tra toán Conv2d | `unfold_then_linear(x, weight, bias, patch_size)` |
| Độ dài chuỗi | `seq_length(cfg)` |
| FLOPs mỗi lượt forward | `flops_per_forward(cfg)` |
| Đóng gói kích thước hỗn hợp | `pack_batch(images, patch)` |
| Mask chéo khối | `build_dense_mask(pack)` |

## Commands
type: command-table
from: phases/19-capstone-projects/58-vision-encoder-patches/docs/en.md, phases/19-capstone-projects/59-vit-transformer/docs/en.md, phases/12-multimodal-ai/01-vision-transformer-patch-tokens/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `python3 code/main.py` (19.58) | Front end cho (1, 197, 768) |
| `python3 code/main.py` (19.59) | Bộ mã hóa đầy đủ. Khoảng 86M tham số |
| `python3 -m unittest code/test_main.py` | Chạy kiểm thử hình dạng và tính tương đương |
| `code/main.py` (12.01) | Bộ tokenize patch và bộ tính hình học |

## Model sizes
type: defaults
from: phases/04-computer-vision/14-vision-transformers/docs/en.md, phases/07-transformers-deep-dive/09-vision-transformers/docs/en.md, phases/19-capstone-projects/59-vit-transformer/docs/en.md, phases/12-multimodal-ai/01-vision-transformer-patch-tokens/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| ViT-B/16 | 86M | dim=768, depth=12, heads=12 |
| ViT-Large | ~307M | hidden=1024, depth=24, heads=16 |
| ViT-Huge | ~632M | Chiều đặc trưng 1280 |
| SigLIP So400M | 400M | hidden=1152, depth=27, heads=16 |
| Tiny ViT (bài học 4.14) | 2.8M | dim=192, depth=6, CPU |
| Mở rộng MLP | 4x | 2x underfit, 8x overfit |
| Token register | 4 | DINOv2 và SigLIP 2 |
| Mask MAE | 75% | Bộ mã hóa thấy 25% nhìn thấy được |

## Patch size and token count
type: defaults
from: phases/04-computer-vision/14-vision-transformers/docs/en.md, phases/12-multimodal-ai/01-vision-transformer-patch-tokens/docs/en.md, phases/12-multimodal-ai/06-any-resolution-patch-n-pack/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| 224, patch 16 | 196 token | Tiêu chuẩn |
| 224, patch 32 | 49 token | Nhanh hơn, độ phân giải thấp hơn |
| 224, patch 8 | 784 token | Chi tiết hơn, chi phí bậc hai |
| SigLIP 2 SO400m/14 ở 384 | 729 token patch | Tháp VLM mặc định năm 2026 |
| Ngân sách NaFlex | 256, 729, 1024 | Một checkpoint, chọn khi suy luận |
| AnyRes 672x672, 2x2 + ảnh thu nhỏ | 2880 | 4 * 576 + 576 |
| OCR và tài liệu | 1024-4096 token | Ảnh tự nhiên cần 256-576 |

## Patch-n'-pack a mixed batch
type: flow
from: phases/12-multimodal-ai/06-any-resolution-patch-n-pack/docs/en.md, phases/12-multimodal-ai/06-any-resolution-patch-n-pack/code/main.py

1. **Lưới**: tính từng lưới patch gốc ở kích thước patch 14.
2. **Làm phẳng**: mỗi ảnh trở thành chuỗi có độ dài biến đổi riêng.
3. **Nối**: ghép tất cả chuỗi thành một. Offset cho `cu_seqlens`.
4. **Mask**: tạo mask chéo khối. Patch chỉ attention bên trong ảnh của chúng.
5. **Vị trí**: cấp cho mỗi patch RoPE 2D hoặc vị trí phân số.
6. **Kết quả**: 576 + 256 + 768 token cho một chuỗi 1600 token. Không padding.

## Pooling and position choices
type: concepts
from: phases/12-multimodal-ai/01-vision-transformer-patch-tokens/docs/en.md, phases/07-transformers-deep-dive/09-vision-transformers/docs/en.md, phases/19-capstone-projects/58-vision-encoder-patches/docs/en.md, phases/12-multimodal-ai/06-any-resolution-patch-n-pack/docs/en.md

- **Token [CLS]**: hidden state cuối của nó là ảnh. ViT gốc và CLIP dùng nó.
- **Mean pool**: trung bình các đầu ra patch. SigLIP và DINOv2 dùng nó.
- **Token register**: 4 đến 16 token bổ sung hấp thụ artifact norm cao. Bỏ chúng trước LLM.
- **Vị trí 1D được học**: gắn mô hình với độ phân giải huấn luyện.
- **Sinusoidal 2D**: cố định, 0 tham số. Một nửa chiều là hàng, một nửa là cột.
- **2D-RoPE, M-RoPE**: quay q và k theo (hàng, cột). Không có bảng vị trí.
- **Chuyển giao VLM**: bỏ qua pooling. Mỗi patch trở thành một token đầu vào LLM.

## Troubleshooting
type: troubleshooting
from: phases/04-computer-vision/14-vision-transformers/docs/en.md, phases/12-multimodal-ai/01-vision-transformer-patch-tokens/docs/en.md, phases/12-multimodal-ai/06-any-resolution-patch-n-pack/docs/en.md, phases/19-capstone-projects/58-vision-encoder-patches/code/main.py, phases/19-capstone-projects/59-vit-transformer/code/main.py

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| ViT thua ResNet trên ImageNet-1k | Không có tiên nghiệm CNN, quá ít dữ liệu | Công thức DeiT hoặc tiền huấn luyện MAE |
| Stack sâu không huấn luyện được | Post-LN vượt 6-8 lớp | Dùng pre-LN |
| Độ phân giải mới làm hỏng vị trí | Bảng 1D được học | Nội suy, hoặc dùng 2D-RoPE |
| Chữ bị ép, mất nhãn biểu đồ | Đổi kích thước vuông | Mã hóa ở độ phân giải gốc |
| 50%+ token là padding | Pad đến cạnh dài nhất | Patch-n'-pack với mask |
| Patch artifact norm cao | Không có token sink | Thêm token register |
| ValueError trên lưới | `patch_size` không là ước của `image_size` | Chọn kích thước patch chia hết kích thước ảnh |
| `sinusoidal_2d` phát sinh lỗi | dim không chia hết cho 4 | Dùng dim là bội của 4 |

## Questions
type: qa
from: phases/04-computer-vision/14-vision-transformers/docs/en.md, phases/07-transformers-deep-dive/09-vision-transformers/docs/en.md, phases/12-multimodal-ai/01-vision-transformer-patch-tokens/docs/en.md, phases/19-capstone-projects/58-vision-encoder-patches/docs/en.md

- **Tại sao patch, không phải pixel?** Một ảnh 224x224 là 150,528 token pixel. Attention có độ phức tạp bậc hai.
- **Tại sao pre-LN?** Nó huấn luyện stack sâu ổn định mà không warmup.
- **Patch 14 hay 16?** Patch 14 cho nhiều token hơn. Tốt hơn cho OCR và tác vụ dense, chậm hơn.
- **Backbone nào cho đặc trưng dense?** DINOv2. Dùng CLIP hoặc SigLIP để khớp văn bản.
- **Vị trí được học hay sinusoidal?** Được học thắng ở độ phân giải cố định. Sinusoidal thắng khi độ phân giải thay đổi.
