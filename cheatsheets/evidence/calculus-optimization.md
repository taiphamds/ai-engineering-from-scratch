# Evidence: cheatsheets/calculus-optimization.md

Abbreviations: P = phases/01-math-foundations. L04 = P/04-calculus-for-ml, L05 = P/05-chain-rule-and-autodiff, L08 = P/08-optimization, L18 = P/18-convex-optimization. d = docs/en.md. L04/c = code/derivatives.py, L05/c = code/autodiff.py, L08/c = code/optimizers.py, L18/c = code/convex.py.

## Forward and backward through one neuron (architecture, 8 nodes, 7 edges)
- node đầu vào x: L04/d:340
- node z1 = w*x, cạnh *w: L04/d:340-341
- node z2 = w*x + b, cạnh +b: L04/d:341-342
- node kích hoạt a = sigmoid(z2): L04/d:342-343
- node cross-entropy loss L: L04/d:343
- dL/dz2 = dL/da * a(1-a): L04/d:351
- dL/dw = dL/dz2 * x: L04/d:352
- dL/db = dL/dz2 * 1: L04/d:353

## Reverse-mode autodiff in Value.backward (flow, 7 steps)
1. Value với các con và closure _backward: L05/d:178-183, 196-200
2. build_topo thứ tự tô pô: L05/d:228-234, 241
3. self.grad = 1.0 khởi tạo: L05/d:236, L05/c:102
4. v._backward() trong reversed(topo): L05/d:237-238, L05/c:103-104
5. tích lũy += cho giá trị dùng lại: L05/d:220, 523
6. p.grad = 0.0 trước loss.backward(): L05/d:370-372
7. p.data -= lr * p.grad: L05/d:375-376

## Tasks in code (task-table, 8 rows)
- numerical_derivative(f, x, h=1e-7): L04/c:5
- numerical_gradient(f, point, h=1e-7): L04/c:9
- hessian_2d(f, x, y, h=1e-5): L04/c:121
- gradient_check(build_expr, x_val, h=1e-7): L05/c:229
- model = MLP([2, 4, 1]), 4 neuron ẩn: L05/d:361
- optimize(optimizer, func, grad_func, start, steps=5000): L08/c:75
- check_convexity(f, dim, ...): L18/c:5
- newtons_method(grad_f, hessian_f, x0, ...): L18/c:87

## Optimizers from scratch (annotated-code, 6 lines)
- GradientDescent(lr=0.001), w = w - lr * gradient: L08/c:16-17, L08/d:42
- SGDMomentum(lr=0.001, momentum=0.9), v = beta * v + gradient: L08/c:24-25, L08/d:99
- Adam(lr=0.001, beta1=0.9, beta2=0.999, epsilon=1e-8), hai moment mỗi trọng số: L08/c:40-41, L08/d:127-130
- m_hat hiệu chỉnh bias: L08/c:66
- p - self.lr * mh / (vh ** 0.5 + self.epsilon): L08/c:69-70
- adam_history = optimize(Adam(lr=0.01), rosenbrock, rosenbrock_gradient, start): L08/d:310

## Autograd and optimizers in PyTorch (annotated-code, 8 lines)
- torch.tensor(2.0, requires_grad=True), y = x ** 2 + 3 * x + 1, y.backward(), x.grad 7.0: L05/d:152-155
- backward là chế độ ngược qua đồ thị được ghi: L05/d:162
- torch.optim.SGD, torch.optim.Adam, torch.optim.AdamW với weight_decay=0.01: L08/d:329-331
- torch.optim.lr_scheduler.CosineAnnealingLR(adam, T_max=100): L08/d:333

## Key formulas (concepts, 8 bullets)
- Sai phân trung tâm: L04/d:123-127
- Quy tắc dây chuyền, cộng các nhánh: L05/d:34, L04/d:356
- Gradient descent: L08/d:42
- Momentum: L08/d:99-100
- Cập nhật Adam với hiệu chỉnh bias: L08/d:134-138
- Cập nhật Newton: L18/d:164
- Bất đẳng thức hàm lồi: L18/d:52-55
- Lagrangian, gradient bằng không: L18/d:225-233

## Derivatives to know (command-table, 8 rows)
- x^2 sang 2x, MSE: L04/d:141
- wx + b: L04/d:142-144
- e^x: L04/d:145
- ln(x) sang 1/x: L04/d:146
- sigmoid f(x)(1-f(x)): L04/d:147
- tanh 1 - tanh^2: L05/d:309
- x^n sang n x^(n-1), __pow__: L05/d:305
- sin(x^2) sang cos(x^2) * 2x: L05/d:39-45

## Pick a method (command-table, 7 rows)
- Gradient descent O(n), mức cơ sở: L18/d:387
- SGD với momentum cho độ chính xác cuối tốt nhất: L08/d:339
- Adam xấp xỉ đường chéo, mặc định học sâu: L18/d:383, 390
- AdamW cho transformer: L08/d:340
- Newton O(n^3), bài toán lồi nhỏ: L18/d:388
- L-BFGS m sai khác gradient cuối, bài toán lồi trung bình: L18/d:377, 389
- K-FAC, huấn luyện batch lớn: L18/d:379, 391

## Numbers and defaults (defaults, 8 rows)
- Adam lr 0.001: L08/d:75, 144, 338
- beta2 0.999, beta1 0.9: L08/d:144
- epsilon 1e-8: L08/d:144
- SGD momentum lr 0.01, momentum 0.9: L08/d:75, 339
- AdamW weight_decay 0.01: L08/d:331
- Mini-batch 32-256: L08/d:89
- h = 1e-7 trong numerical_derivative: L04/c:5
- Sai khác kiểm tra gradient < 1e-5: L05/d:417

## Troubleshooting (troubleshooting, 8 rows)
- Phân kỳ và nan do learning rate lớn: L08/d:342, 362
- Quá chậm, tăng lr, dùng lịch: L08/d:341-342
- Thung lũng kéo dài do số điều kiện: L18/d:488, 560
- Điểm yên ngựa, momentum và nhiễu: L08/d:179
- Gradient tích lũy, đặt lại về 0.0: L05/d:164, 371
- Kiểm tra gradient bắt lỗi backward: L05/d:420, 427
- h=1e-4 cho đạo hàm bậc hai nhiễu: L04/d:617
- Newton bộ nhớ O(n^2), nghịch đảo O(n^3): L18/d:194-196

## Questions (qa, 5 bullets)
- Chế độ ngược cho nhiều đầu vào và một đầu ra: L05/d:113
- Kiểm thử tính lồi f'' >= 0 và Hessian PSD: L18/d:78, 84
- Điểm yên ngựa chiếm ưu thế, cực tiểu gần toàn cục: L18/d:356-358
- Góc hình thoi L1 cho độ thưa: L18/d:317
- Điều kiện bù trừ và vector hỗ trợ: L18/d:274, 280

## Tips (tips, 6 bullets)
- Lịch cho lượt chạy dài hơn: L08/d:341
- Cosine annealing cho transformer, warmup cho mô hình lớn: L08/d:156-157
- Newton giải hàm bậc hai trong một bước: L18/d:488, 542
- Kiểm tra gradient 2x lượt truyền xuôi mỗi tham số, không trong production: L05/d:428
- Dấu trị riêng hỗn hợp nghĩa là điểm yên ngựa: L04/d:209, L18/d:153
- Cực tiểu phẳng tổng quát hóa tốt hơn: L08/d:198, L18/d:371
