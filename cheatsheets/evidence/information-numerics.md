# Evidence: cheatsheets/information-numerics.md

Abbreviations: P1 = phases/01-math-foundations. L09 = P1/09-information-theory, L10 = P1/10-dimensionality-reduction, L13 = P1/13-numerical-stability, L14 = P1/14-norms-and-distances. d = docs/en.md. c09 = L09/code/information_theory.py, c10 = L10/code/dim_reduction.py, c13 = L13/code/numerical.py, c14 = L14/code/distances.py.

## Information formulas (concepts)
- Độ bất ngờ -log p, bit và nat: L09/d:33-37
- Công thức entropy, đồng xu công bằng 1 bit, đồng xu 99% là 0.08 bit: L09/d:53-62
- Công thức cross-entropy và dạng one-hot: L09/d:72-82
- KL = H(P,Q) - H(P), không đối xứng: L09/d:90-99
- Thông tin tương hỗ, bằng không khi độc lập: L09/d:105-112
- Entropy có điều kiện, các cây quyết định tối thiểu hóa nó: L09/d:120-121, 134
- Perplexity e^H, perplexity 50 như 50 lựa chọn bằng nhau: L09/d:277-284
- Công thức làm trơn nhãn, 0.1 và 4 lớp cho 0.925: L09/d:217-223
- 1 nat = 1.4427 bit, PyTorch và TensorFlow dùng nat: L09/d:271

## Stable loss path (architecture)
- Các logit là các điểm thô z: L13/d:173
- Trừ cực đại, c = max(x): L13/d:142-145, 162
- Log-sum-exp, số hạng lớn nhất exp(0) = 1: L13/d:148
- log_softmax_stable, z - lse: c13:28-31
- Cross-entropy là log xác suất âm của lớp thật: c13:39-41, L09/d:81
- Phân kỳ KL = CE trừ entropy: L09/d:93
- Perplexity = exp của cross-entropy trung bình: L09/d:275, c09:69-71

## Stable softmax, LSE and cross-entropy (annotated-code)
- các dòng logsumexp_stable: c13:23-25
- các dòng log_softmax_stable: c13:28-31
- các dòng cross_entropy_stable: c13:39-41
- số mũ lớn nhất trở thành 0, không tràn trên: L13/d:148

## Tasks in code (task-table)
- entropy(probs, base=2): c09:13
- kl_divergence(p, q, base=2): c09:30
- perplexity(avg_cross_entropy, base="e"): c09:69
- softmax_stable(logits): c13:12
- numerical_gradient(f, x, h=1e-5): c13:66
- check_gradient(analytical, numerical, ...): c13:77
- clip_by_norm(gradients, max_norm): c13:94
- welford_variance(values): c13:141

## Float formats and limits (defaults)
- float64 1.8e308, 11 bit số mũ, ~15-16 chữ số: L13/d:44
- float32 3.4028235e+38, 8 bit số mũ, ~7-8 chữ số: L13/d:45, 111
- float32 chuẩn nhỏ nhất 1.175e-38, dưới chuẩn 1.401e-45: L13/d:112-113
- exp(89.0) = inf, exp(88.7) vừa: L13/d:121-122
- exp(-104) = 0.0: L13/d:124
- float16 lớn nhất 65,504, tràn dưới dưới ~6e-8: L13/d:46, 282
- bfloat16 3.4e38, 8 số mũ, 7 phần định trị: L13/d:47, 300
- epsilon máy 1.19e-7, 1.0 + e != 1.0: L13/d:600

## Mixed precision with loss scaling (flow)
1. bản sao chính float32: L13/d:274
2. lan truyền xuôi ở float16: L13/d:275
3. loss ở float32, ngăn tràn trên: L13/d:276
4. nhân loss với 1024: L13/d:287
5. lan truyền ngược ở float16, các gradient lớn hơn 1024x: L13/d:277, 288-289
6. chia các gradient cho 1024 trước cập nhật: L13/d:290
7. cập nhật các trọng số chính float32: L13/d:279
8. đổi tỷ lệ động, 65536, giảm một nửa khi có inf, tăng gấp đôi sau N bước: L13/d:294

## Numerical bugs (troubleshooting)
- Loss NaN sau một vài epoch: L13/d:365-367
- Loss kẹt ở log(num_classes): L13/d:369-371
- Độ chính xác xác thực thấp 1-3%: L13/d:373-375
- Các chuẩn gradient 0.0: L13/d:377-379
- Các kết quả khác trên một GPU khác, torch.use_deterministic_algorithms(True): L13/d:381-383
- exp() trả về inf, torch.nn.functional.log_softmax(): L13/d:385-387
- Phân kỳ sau khi chuyển float16, 6e-8 và 65,504: L13/d:389-391
- Phương sai với một trung bình lớn, triệt tiêu, Welford hoặc định tâm: L13/d:99, 103, c13:141

## Knobs and thresholds (defaults)
- h = 1e-5, thông thường từ 1e-5 đến 1e-7: L13/d:253
- sai số tương đối < 1e-7 hoàn hảo, > 1e-3 sai: L13/d:262-264
- max_norm 1.0 các transformer, 0.5 RL, 5.0 đơn giản hơn: L13/d:336
- LayerNorm epsilon 1e-5, ngăn phép chia cho không: L13/d:359
- epsilon 1e-8, log(x + 1e-8): L13/d:235-236
- perplexity t-SNE 5-50, bài học dùng 30: L10/d:102, 297
- UMAP n_neighbors 15, min_dist 0.1: L10/d:308
- phương sai tích lũy 0.95, ngưỡng 90-95%: L10/d:83, 89

## Pick a distance (command-table)
- cosine_similarity, văn bản và các embedding: c14:44, L14/d:157-163, 355
- dot_product, đề xuất, sự phổ biến: c14:40, L14/d:182, 364
- l2_distance, các pixel, thang tương đương: c14:27, L14/d:80-84, 356
- l1_distance, thưa nhiều chiều, bền vững: c14:23, L14/d:53-54, 357
- linf_distance, độ lệch trường hợp xấu nhất: c14:36, L14/d:133, 366
- mahalanobis_distance(x, y, cov_matrix), các ngoại lệ, các tương quan: c14:57, L14/d:224-225, 360
- jaccard_similarity(set_a, set_b), các tập, IoU: c14:98, L14/d:251, 255
- edit_distance(s1, s2), chèn, xóa, thay thế: c14:110, L14/d:259

## Reduce dimensions (concepts)
- tỷ lệ ~1.02 tại 1000 chiều: L10/d:34-38
- các bước PCA, np.linalg.eigh: L10/d:52-56, c10:18-20
- công thức tỷ lệ được giải thích: L10/d:185
- chọn k: ngưỡng 90-95%, điểm khuỷu, quét hạ nguồn: L10/d:89-91
- sai số tái tạo = tổng các trị riêng bị loại, phát hiện bất thường: L10/d:176, 193
- t-SNE các láng giềng cục bộ, ngẫu nhiên, O(n^2), các khoảng cách cụm không có ý nghĩa: L10/d:99-104
- UMAP nhanh hơn, cấu trúc toàn cục tốt hơn: L10/d:108-110
- Kernel PCA, RBF, các đường tròn đồng tâm: L10/d:135, 161

## Questions (qa)
- trừ cực đại, exp(0) = 1, tổng ít nhất là 1: L13/d:148
- khoảng bfloat16, loss scaling thường không cần thiết: L13/d:303, 308
- cross-entropy = NLL, entropy hằng số: L09/d:97, 257
- KL không đối xứng, không thỏa bất đẳng thức tam giác: L14/d:298-304
- các gradient Wasserstein không có chồng lấp: L14/d:331
- góc hình thoi L1 cho tính thưa: L14/d:406
- sai phân trung tâm O(h^2), tiến O(h): L13/d:251

## Tips (tips)
- không bao giờ ==, math.isclose(): L13/d:81
- kiểm tra nan/inf sau lượt lan truyền xuôi, math.isfinite(x): L13/d:229, 239
- exp(clamp(x, -80, 80)): L13/d:234
- torch.nn.utils.clip_grad_norm_() giữ hướng: L13/d:334
- torch.autograd.gradcheck() cho một lớp hoặc loss mới: L13/d:267
- các embedding được chuẩn hóa L2, lựa chọn không quan trọng: L14/d:197
