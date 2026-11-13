# Evidence: cheatsheets/self-supervised-clip.md

Abbreviations: P04 = phases/04-computer-vision. L17 = P04/17-self-supervised-vision, L18 = P04/18-open-vocab-clip, L20 = P04/20-image-retrieval-metric, M02 = phases/12-multimodal-ai/02-clip-contrastive-pretraining. d = docs/en.md, c = code/main.py, s = outputs/skill-clip-zero-shot.md.

## Families and models (concepts, 8)
- Contrastive SimCLR, MoCo, CLIP, các positive cùng nhau, các negative tách nhau: L17/d:31, 42
- Teacher-student DINO, BYOL, iBOT, teacher EMA, không có negative rõ ràng: L17/d:32, 57
- Masked MAE, BEiT, SimMIM, mask 75%, tái tạo các pixel: L17/d:33, 72
- CLIP hai tháp, 400M cặp, số nhãn giám sát bằng không: L18/d:21, M02/d:3
- SigLIP sigmoid mỗi cặp, không all-gather, tốt hơn tại batch nhỏ: L18/d:59-68, M02/d:72
- Linear probe encoder đóng băng + bộ phân loại tuyến tính, chất lượng đặc trưng: L17/d:99, 106
- Probe top-1 SimCLR ~71%, DINO ~77%, MAE ~76%, DINOv2 ~86%: L17/d:101-104
- Cấp danh mục hoạt động có sẵn, cấp cá thể cần metric learning: L20/d:100-101

## CLIP two towers (architecture, 8 nodes)
- Hình ảnh, batch N cặp: M02/d:38
- Encoder hình ảnh ViT hoặc ResNet: M02/d:33
- Hình ảnh chuẩn hóa L2 về độ dài đơn vị, D chiều: M02/d:36, L18/d:41
- Chú thích, N chú thích: M02/d:38
- Encoder văn bản transformer nhỏ: M02/d:34, L18/d:32
- Văn bản chuẩn hóa L2 về độ dài đơn vị, D chiều: M02/d:36, L18/d:41
- Độ tương đồng S (N, N) chia cho tau: M02/d:38-42
- CE đối xứng (i2t + t2i) / 2, các mục tiêu đường chéo: L18/d:47-55, M02/d:50-54

## Formulas (concepts, 8)
- InfoNCE L_ij: L17/d:45-51
- CLIP S[i, j] = cos / tau, shape (N, N): M02/d:38-42
- CLIP loss các hàng và cột trên 2: L18/d:50-52
- SigLIP log(1 + exp(-y sim)), y = +1 hoặc -1: L18/d:61-66
- Cập nhật teacher DINO EMA: L17/d:63
- Triplet loss với biên: L20/d:57-59
- ||a - b||^2 = 2 - 2 cos(a, b) cho các vector đơn vị: L20/d:72
- định nghĩa Recall@K: L20/d:78-80

## InfoNCE and MAE masking (annotated-code, 10 lines)
- thân info_nce với tau=0.1, mask eye, điền -inf, các mục tiêu, cross_entropy: L17/d:151-163, L17/c:5
- Chuẩn hóa L2 trước khi gọi: L17/d:166
- num_patches = 196, random_mask_indices(num_patches, mask_ratio=0.75): L17/d:194-195, L17/c:15
- giữ 1 - mask_ratio các patch: L17/d:187

## CLIP loss and zero-shot (annotated-code, 8 lines)
- sim = logit_scale * image_emb @ text_emb.T, các mục tiêu arange, hai cross_entropy, trung bình: L18/d:127-133, L18/c:25-31
- loss khởi tạo ngẫu nhiên gần log(N): L18/d:169
- zero-shot chuẩn hóa image_proj và text_proj, i @ t.T, argmax: L18/d:147-150

## Triplet loss and recall@K (annotated-code, 10 lines)
- triplet_loss với margin=0.2, pairwise_distance p=2, trung bình relu: L20/d:117-120, L20/c:6
- semi_hard_negatives(emb, y), positive khó nhất, negative bán khó: L20/d:155, 202
- triplet_loss(emb, emb[pos_idx], emb[neg_idx]): L20/d:203
- sim, topk, matches, float().mean().item(): L20/d:161-164
- tích trong trên các vector đã chuẩn hóa L2 bằng cosine: L20/d:167

## Zero-shot classification (flow, 7 steps)
1. "một bức ảnh của một {class}" mỗi lớp: L18/d:74
2. lấy trung bình các template, thêm 1-3% top-1: L18/d:80
3. T shape (C, d): L18/d:75
4. I shape (1, d): L18/d:76
5. chuẩn hóa cả hai phía về độ dài đơn vị: M02/s:15
6. I @ T.T shape (1, C): L18/d:77
7. argmax lớp được dự đoán: L18/d:78; cảnh báo khi top-1 dưới 0.2: M02/s:18

## Tasks in code (task-table, 8)
- info_nce(z1, z2, tau=0.1): L17/c:5
- DinoHead teacher temp=0.04 với centre: L17/c:24, 39-41
- clip_loss(i, t, logit_scale): L18/c:25
- zero_shot_classify(model, image_feats, class_text_feats, class_names): L18/c:35
- semi_hard_negatives(emb, labels, margin=0.2): L20/c:12
- recall_at_k(query_emb, gallery_emb, query_labels, gallery_labels, k=1): L20/c:39
- infonce_loss(S): M02/c:43
- sigmoid_loss(S, bias=0.0): M02/c:64

## Defaults and numbers (defaults, 8)
- SimCLR tau 0.1, thấp hơn cần nhiều negative hơn: L17/d:50, 166
- CLIP tau khởi tạo 0.07, logit_scale 2.6592 = ln(1/0.07): L18/d:55, 114, L18/c:11
- SimCLR batch 512-8192: L17/d:53
- mask_ratio 0.75, BERT 15%: L17/d:90, 185
- Decoder MAE 8 lớp, 512 chiều, encoder chỉ thấy các patch nhìn thấy được: L17/d:83
- DINO m 0.996: L17/d:63
- teacher temp 0.04, student temp 0.1: L17/c:36, 39
- triplet margin 0.2, semi-hard margin 0.2: L20/c:6, 12

## Pick a FAISS index (command-table, 8)
- IndexFlatIP / IndexFlatL2 vét cạn, chính xác, không huấn luyện, tối đa ~1M: L20/d:90
- IndexFlatIP trên cosine cho 100k vector: L20/d:94
- IndexIVFFlat K ô, cần huấn luyện, 10M: L20/d:91, 94
- IndexHNSW đồ thị, nhanh nhất cho nhiều truy vấn, chỉ mục lớn: L20/d:92
- IndexIVFPQ product quantisation, 100M+: L20/d:94
- DINOv2 + FAISS truy xuất chung: L20/d:213
- CLIP + FAISS các truy vấn văn bản: L20/d:214
- DINOv2 được fine-tune + FAISS cá thể, re-ID, thương mại điện tử: L20/d:215

## Troubleshooting (troubleshooting, 8)
- batch quan trọng, SimCLR 512-8192, hàng đợi momentum MoCo: L17/d:13, 53
- sụp đổ được ngăn bằng centring và sharpening: L17/d:66, 248
- mask 75% để ngoại suy không thể giải nó: L17/d:82, 95
- recall@10 > 0.95, recall@1 < 0.5, fine-tune lâu hơn hoặc re-rank: L20/d:82
- trộn cosine và L2 thay đổi lân cận gần nhất: L20/d:72
- cấp cá thể cần fine-tuning với metric learning: L20/d:101
- các triplet dễ cho loss bằng không, khai thác bán khó: L20/d:63
- softmax cần all-gather, sigmoid không cần: M02/d:64, 72

## Questions (qa, 6)
- 75% so với 15%, các patch entropy thấp: L17/d:88-95
- các cặp ngẫu nhiên log(2N - 1) khoảng 3.4 cho 16 cặp: L17/d:180
- log(8) = 2.08 khi khởi tạo ngẫu nhiên: L18/d:169
- fine-tuning thêm 2-5 điểm: L17/d:106
- outputs.last_hidden_state[:, 0], token CLS, 768 chiều: L17/d:218-221
- probe đánh bại zero-shot trong miền, fine-tune có thể làm hại zero-shot: M02/d:88
