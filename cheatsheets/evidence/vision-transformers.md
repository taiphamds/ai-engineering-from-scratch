# Evidence: cheatsheets/vision-transformers.md

Abbreviations: V414 = phases/04-computer-vision/14-vision-transformers, V709 = phases/07-transformers-deep-dive/09-vision-transformers, M01 = phases/12-multimodal-ai/01-vision-transformer-patch-tokens, M06 = phases/12-multimodal-ai/06-any-resolution-patch-n-pack, C58 = phases/19-capstone-projects/58-vision-encoder-patches, C59 = phases/19-capstone-projects/59-vit-transformer. d = docs/en.md, c = code/main.py.

## ViT pipeline (architecture, 8 nodes, 7 edges)
- Ảnh (3, 224, 224): V414/d:31
- Conv patch embedding 16x16 s=16: V414/d:31
- Làm phẳng thành (196, 768) token: V414/d:32
- Thêm [CLS] vào đầu, 197 token: V414/d:33, 64
- Thêm positional embed được học, (197, 768): V414/d:34, 74
- N block mã hóa transformer, pre-LN: V414/d:35, 81, 94
- Lấy đầu ra token [CLS]: V414/d:36
- Bộ phân loại MLP: V414/d:37

## Shape and cost math (concepts, 8 bullets)
- Lưới (H/P) x (W/P), 224 ở 16 cho 14x14 = 196: M01/d:31, 34
- 3 P^2 giá trị, 16 x 16 x 3 = 768: M01/d:31, 35
- nn.Conv2d(3, D, kernel_size=P, stride=P), giống unfold rồi linear: M01/d:38, C58/d:46
- chuỗi 197 với CLS, register cộng thêm vào nó: M01/d:36, M01/c:49-52
- 196 * 196 = 38,416 so với 150,528 * 150,528 = 22.6 tỷ: C58/d:38
- head_dim = hidden / num_heads, 768 / 12 = 64: C59/d:52
- block = 12 * 768^2 + 3k = 7.1M, 12 block = 85M: M01/d:83-85
- 3 * P * P * hidden + hidden, 590,592: C58/d:54, 58

## Tiny ViT forward (annotated-code, 8 lines)
- ViT(image_size=64, patch_size=16, num_classes=10, dim=192, depth=6, num_heads=3): V414/c:65
- thân forward: V414/c:53-60
- hình dạng (N, 16, 192) và (N, 17, 192): V414/d:253
- khởi tạo trunc_normal_ std=0.02 cho pos_embed: V414/c:50
- block pre-LN: V414/c:31-36, V414/d:157

## Pre-LN block at ViT-B scale (annotated-code, 8 lines)
- mặc định ViTConfig 224, 16, 768, depth 12, heads 12: C59/c:49-55
- reshape và permute qkv, tách q, k, v: C59/c:91-92
- điểm với self.scale = 1.0 / math.sqrt(cfg.head_dim): C59/c:81, 94
- F.softmax, không mask, bộ mã hóa hai chiều: C59/c:95, C59/d:72
- các dòng residual pre-LN: C59/c:131-132
- FFN hidden -> 4 * hidden -> hidden: C59/d:56
- tokens, cls = encoder(img), (1, 197, 768): C59/c:195, C59/c:165, C59/d:99

## Tasks in code (task-table, 8 rows)
- timm.create_model("vit_base_patch16_224", ...): V414/d:237
- patchify(image, patch_size): V709/c:17
- sinusoidal_2d(grid_h, grid_w, dim): C58/c:42
- unfold_then_linear(x, weight, bias, patch_size): C58/c:149
- seq_length(cfg): M01/c:49
- flops_per_forward(cfg): M01/c:88
- pack_batch(images, patch): M06/c:42
- build_dense_mask(pack): M06/c:52

## Commands (command-table, 4 rows)
- python3 code/main.py (19.58), đầu ra (1, 197, 768): C58/d:81, 84
- python3 code/main.py (19.59), khoảng 86M tham số: C59/d:96, 99
- python3 -m unittest code/test_main.py: C58/d:103, C59/d:125
- code/main.py (12.01) bộ tokenize patch và bộ tính hình học: M01/d:109

## Model sizes (defaults, 8 rows)
- ViT-B/16 86M, dim=768, depth=12, heads=12: V414/d:90, 266
- ViT-Large ~307M: V709/d:105. hidden=1024, depth=24, heads=16: C59/d:105
- ViT-Huge ~632M: V709/d:105. 1280 chiều đặc trưng: V414/d:57
- SigLIP So400M 400M, hidden=1152, depth=27, heads=16: C59/d:68, 105, M01/d:95
- Tiny ViT 2.8M, dim=192, depth=6, CPU: V414/d:212, 218
- MLP 4x, 2x underfit, 8x overfit: C59/d:56
- 4 token register, DINOv2 và SigLIP 2: M01/d:52, 98, C59/d:108
- Mask MAE 75%, bộ mã hóa thấy 25%: V414/d:124

## Patch size and token count (defaults, 7 rows)
- patch 16 cho 196 token: V414/d:98
- patch 32 cho 49 token: V414/d:99
- patch 8 cho 784 token, chi phí bậc hai: V414/d:100
- SigLIP 2 SO400m/14 ở 384, 729 token patch: M01/d:94, 96
- NaFlex 256, 729, 1024: M06/d:70, 136
- AnyRes 672x672 2x2 + ảnh thu nhỏ = 2880: M06/d:56
- OCR 1024-4096 token, ảnh 256-576: M06/d:89, 91

## Patch-n'-pack a mixed batch (flow, 6 steps)
1. Lưới gốc ở patch 14: M06/d:37
2. Làm phẳng từng ảnh: M06/d:38
3. Nối, offset, cu_seqlens: M06/d:39, 79, M06/c:46-49
4. Mask chéo khối: M06/d:40, 76
5. RoPE 2D hoặc vị trí phân số: M06/d:41
6. 576 + 256 + 768 = chuỗi 1600 token, không padding: M06/d:43

## Pooling and position choices (concepts, 7 bullets)
- [CLS], ViT gốc, CLIP: M01/d:50
- Mean pool, SigLIP, DINOv2: M01/d:51
- Token register 4-16, artifact, bỏ trước chuyển giao: M01/d:52, 54
- Vị trí 1D được học gắn với độ phân giải huấn luyện: M01/d:42
- Sinusoidal 2D cố định, 0 tham số, nửa hàng nửa cột: C58/d:50, 55
- 2D-RoPE quay q và k theo (hàng, cột), không có bảng: M01/d:44, M06/d:137
- Chuyển giao VLM bỏ qua pooling: M01/d:54

## Troubleshooting (troubleshooting, 8 rows)
- ViT thua ResNet trên ImageNet-1k, DeiT, MAE: V414/d:21, 106, 126
- Post-LN gặp khó khăn vượt 6-8 lớp, pre-LN: V414/d:94
- Bảng được học cần nội suy, 2D-RoPE xử lý mọi lưới: M01/d:42, 44
- Đổi kích thước vuông ép chữ và phá hủy nhãn: M06/d:25
- Pad lãng phí 50%+ token: M06/d:27
- Patch artifact norm cao, register: M01/d:52
- patch_size phải là ước của image_size: C58/c:31-34
- sinusoidal_2d dim phải chia hết cho 4: C58/c:49-50

## Questions (qa, 5 bullets)
- 150,528 token, attention bậc hai: M01/d:19, C58/d:19
- pre-LN huấn luyện stack sâu không warmup: V414/d:94
- patch 14 nhiều token hơn, OCR, chậm hơn: M01/d:71, 148
- DINOv2 dense, CLIP/SigLIP cho khớp văn bản: M01/d:65
- được học thắng ở độ phân giải cố định, sinusoidal khi độ phân giải thay đổi: C58/d:108
