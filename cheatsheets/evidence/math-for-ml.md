# Evidence: cheatsheets/math-for-ml.md

Abbreviation: P01 = phases/01-math-foundations. All paths are docs/en.md unless the line says otherwise.

## Architecture: Computational graph, forward and backward
- x1 "x1 = 2", "dy/dx1 = 3": P01/05-chain-rule-and-autodiff/docs/en.md:68, 83
- x2 "x2 = 3", "dy/dx2 = 2": P01/05-chain-rule-and-autodiff/docs/en.md:69, 84
- mul "Multiply", "a = 6": P01/05-chain-rule-and-autodiff/docs/en.md:68, 70
- b "b = 1", "dy/db = 1": P01/05-chain-rule-and-autodiff/docs/en.md:71, 82
- add "Add", "c = 7": P01/05-chain-rule-and-autodiff/docs/en.md:70, 72
- relu "relu", "y = 7": P01/05-chain-rule-and-autodiff/docs/en.md:72-73
- seed "Seed", "dy/dy = 1": P01/05-chain-rule-and-autodiff/docs/en.md:80, 106
- các cạnh a, c: P01/05-chain-rule-and-autodiff/docs/en.md:70, 72. cạnh "backward": P01/05-chain-rule-and-autodiff/docs/en.md:76-87 (đồ thị lượt lan truyền ngược)

## Key formulas
- Quy tắc dây chuyền: P01/05-chain-rule-and-autodiff/docs/en.md:34
- Bayes: P01/07-bayes-theorem/docs/en.md:49
- Entropy: P01/09-information-theory/docs/en.md:54
- Cross-entropy: P01/09-information-theory/docs/en.md:73
- KL = H(P, Q) - H(P), không đối xứng: P01/09-information-theory/docs/en.md:92-93, 99
- Log-sum-exp: P01/13-numerical-stability/docs/en.md:145 (exp được viết dưới dạng e^)
- Độ tương tự cosine, -1 đến +1: P01/14-norms-and-distances/docs/en.md:142, 145
- SVD và hạng k: P01/11-singular-value-decomposition/docs/en.md:52, 144

## Update rules
- Hạ gradient: P01/08-optimization/docs/en.md:42
- Momentum: P01/08-optimization/docs/en.md:99-100
- Các moment Adam: P01/08-optimization/docs/en.md:134-135 (gradient được viết là g)
- Hiệu chỉnh độ chệch: P01/08-optimization/docs/en.md:136-137
- Bước Adam: P01/08-optimization/docs/en.md:138
- Lịch trình cosine: P01/08-optimization/docs/en.md:156
- Bước Newton: P01/04-calculus-for-ml/docs/en.md:240
- Temperature: P01/16-sampling-methods/docs/en.md:247

## Tasks in NumPy
- Lớp dense: P01/02-vectors-matrices-operations/docs/en.md:293
- np.linalg.solve(A, b): P01/17-linear-systems/docs/en.md:565
- np.linalg.lstsq(X, y, rcond=None)[0]: P01/17-linear-systems/docs/en.md:532
- SVD mỏng: P01/11-singular-value-decomposition/docs/en.md:426, 439
- Xấp xỉ hạng k: P01/11-singular-value-decomposition/docs/en.md:440
- np.linalg.pinv(A) @ b: P01/11-singular-value-decomposition/docs/en.md:485
- Các chuẩn hàng: P01/14-norms-and-distances/docs/en.md:457
- Einsum theo batch: P01/12-tensor-operations/docs/en.md:232

## Tasks in PyTorch and SciPy
- AdamW, "cho các transformer": P01/08-optimization/docs/en.md:331, 340
- CosineAnnealingLR: P01/08-optimization/docs/en.md:333
- clip_grad_norm_: P01/13-numerical-stability/docs/en.md:334
- gradcheck: P01/13-numerical-stability/docs/en.md:267
- log_softmax: P01/13-numerical-stability/docs/en.md:387
- stats.norm(...).ppf(0.975): P01/16-sampling-methods/docs/en.md:624-626 (hai dòng được nối)
- SklearnPCA(n_components=2).fit_transform: P01/10-dimensionality-reduction/docs/en.md:288-289 (hai dòng được nối)
- TSNE(n_components=2, perplexity=30, random_state=42): P01/10-dimensionality-reduction/docs/en.md:297

## Annotated code: Autograd in a few lines
- torch.tensor, biểu thức, y.backward(), print(x.grad) 7.0: P01/05-chain-rule-and-autodiff/docs/en.md:152-155
- "xây dựng đồ thị", "chế độ ngược": P01/05-chain-rule-and-autodiff/docs/en.md:161-162
- __mul__, out = Value(...), _backward, grads, return: P01/05-chain-rule-and-autodiff/docs/en.md:203-213 (dòng isinstance được bỏ ra)
- "+= cộng tổng trên mọi lần sử dụng": P01/05-chain-rule-and-autodiff/docs/en.md:220
- self.grad = 1.0, reversed(topo), v._backward(): P01/05-chain-rule-and-autodiff/docs/en.md:236-238; seed dy/dy = 1: P01/05-chain-rule-and-autodiff/docs/en.md:241

## Annotated code: Stable softmax and cross-entropy
- softmax_stable: P01/13-numerical-stability/docs/en.md:418-422
- "số hạng lớn nhất là 1": P01/13-numerical-stability/docs/en.md:148
- cross_entropy_stable: P01/13-numerical-stability/docs/en.md:459-464
- "giữ trong không gian log": P01/13-numerical-stability/docs/en.md:103

## Flow: PCA with SVD
1. Định tâm: P01/10-dimensionality-reduction/docs/en.md:52
2. Hiệp phương sai C = X^T X / (n-1): P01/11-singular-value-decomposition/docs/en.md:341
3. np.linalg.svd(A), tránh eig của A^T A: P01/11-singular-value-decomposition/docs/en.md:332
4. Các vector kỳ dị phải V là các thành phần: P01/11-singular-value-decomposition/docs/en.md:351
5. Phương sai sigma_i^2 / (n-1): P01/11-singular-value-decomposition/docs/en.md:352
6. 90 đến 95% phương sai tích lũy: P01/10-dimensionality-reduction/docs/en.md:89
7. Chiếu top k: P01/10-dimensionality-reduction/docs/en.md:56

## Defaults and numbers
- Adam lr 0.001: P01/08-optimization/docs/en.md:75, 144
- Adam beta2 0.999, beta1 0.9: P01/08-optimization/docs/en.md:144
- Adam epsilon 1e-8: P01/08-optimization/docs/en.md:144
- SGD momentum lr 0.01, momentum 0.9: P01/08-optimization/docs/en.md:75, 339
- Kiểm tra gradient h 1e-5, 1e-5 đến 1e-7: P01/13-numerical-stability/docs/en.md:253
- max_norm 1.0, 0.5 RL, 5.0 đơn giản hơn: P01/13-numerical-stability/docs/en.md:336
- Thang loss động 65536, giảm một nửa và tăng gấp đôi: P01/13-numerical-stability/docs/en.md:294
- Top-p 0.9 với temperature 0.7: P01/16-sampling-methods/docs/en.md:306

## Troubleshooting
- Loss NaN: P01/13-numerical-stability/docs/en.md:365-367
- Loss kẹt ở log(num_classes): P01/13-numerical-stability/docs/en.md:369-371
- Độ chính xác thấp 1 đến 3%: P01/13-numerical-stability/docs/en.md:373-375
- Chuẩn gradient 0.0: P01/13-numerical-stability/docs/en.md:377-379
- Các kết quả khác nhau giữa các GPU, use_deterministic_algorithms: P01/13-numerical-stability/docs/en.md:381-383
- 0.1 + 0.2 == 0.3, math.isclose(): P01/13-numerical-stability/docs/en.md:56-81
- Số điều kiện, thêm lambda I, loại các đặc trưng: P01/17-linear-systems/docs/en.md:315-337, 394
- Xác suất không Naive Bayes, làm trơn Laplace: P01/07-bayes-theorem/docs/en.md:140-146

## Questions
- Chế độ ngược: P01/05-chain-rule-and-autodiff/docs/en.md:113
- Cross-entropy tối đa hóa likelihood: P01/09-information-theory/docs/en.md:257
- Khoảng bfloat16, 65,504: P01/13-numerical-stability/docs/en.md:303, 307
- SVD so với eig(A.T @ A), số điều kiện được bình phương: P01/11-singular-value-decomposition/docs/en.md:317, 332
- Thủ thuật tái tham số hóa: P01/16-sampling-methods/docs/en.md:329-335

## Tips
- (m x n) @ (n x p) = (m x p): P01/02-vectors-matrices-operations/docs/en.md:56
- Cộng các log xác suất: P01/07-bayes-theorem/docs/en.md:255
- Không bao giờ so sánh các float bằng ==: P01/13-numerical-stability/docs/en.md:81
- Kiểm tra các gradient cho một lớp hoặc loss mới: P01/13-numerical-stability/docs/en.md:267
- Perplexity là exp của cross-entropy theo nat: P01/09-information-theory/docs/en.md:275-280
- Sai số tương đối dưới 1e-5 là chấp nhận được: P01/13-numerical-stability/docs/en.md:263
