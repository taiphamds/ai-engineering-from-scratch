---
id: calculus-optimization
title: Calculus, Gradients and Convex Optimization
code: CG
subtitle: Đạo hàm, autodiff, GD, momentum, Adam, Newton và kiểm thử tính lồi. Python từ đầu và PyTorch.
hue: 30
sources: phases/01-math-foundations/04-calculus-for-ml, phases/01-math-foundations/05-chain-rule-and-autodiff, phases/01-math-foundations/08-optimization, phases/01-math-foundations/18-convex-optimization
source_hash: e8999348285411d1
---

## Forward and backward through one neuron
type: architecture
from: phases/01-math-foundations/04-calculus-for-ml/docs/en.md

```arch
node | x | 1,1 | x | input
node | z1 | 2,1 | z1 = w*x | multiply
node | z2 | 3,1 | z2 = w*x + b | add bias
node | a | 4,1 | a = sigmoid(z2) | activation
node | dw | 1,2 | dL/dw | dL/dz2 * x
node | db | 2,2 | dL/db | dL/dz2 * 1
node | dz2 | 3,2 | dL/dz2 | dL/da * a(1-a)
node | loss | 4,2 | L | cross-entropy loss
edge | x | z1 | *w
edge | z1 | z2 | +b
edge | z2 | a |
edge | a | loss |
edge | loss | dz2 | backward
edge | dz2 | dw | x
edge | dz2 | db | 1
```

## Reverse-mode autodiff in Value.backward
type: flow
from: phases/01-math-foundations/05-chain-rule-and-autodiff/docs/en.md, phases/01-math-foundations/05-chain-rule-and-autodiff/code/autodiff.py

1. **Ghi lại**: mỗi phép toán tạo `Value` mới với các con của nó và closure `_backward`.
2. **Sắp xếp**: `build_topo` đặt mọi node sau các node nó phụ thuộc.
3. **Khởi tạo**: đặt `self.grad = 1.0` trên đầu ra. Đây là dy/dy = 1.
4. **Đi ngược**: gọi `v._backward()` cho mỗi node theo thứ tự tô pô đảo ngược.
5. **Tích lũy**: mỗi closure cộng vào `.grad` bằng `+=`. Giá trị được dùng hai lần nhận tổng.
6. **Đặt lại**: đặt `p.grad = 0.0` cho mọi tham số trước `loss.backward()` tiếp theo.
7. **Cập nhật**: `p.data -= lr * p.grad` cho mỗi tham số.

## Tasks in code
type: task-table
from: phases/01-math-foundations/04-calculus-for-ml/code/derivatives.py, phases/01-math-foundations/05-chain-rule-and-autodiff/code/autodiff.py, phases/01-math-foundations/05-chain-rule-and-autodiff/docs/en.md, phases/01-math-foundations/08-optimization/code/optimizers.py, phases/01-math-foundations/18-convex-optimization/code/convex.py

| Tác vụ | Mã |
|---|---|
| Sai phân trung tâm | `numerical_derivative(f, x, h=1e-7)` |
| Gradient của nhiều đầu vào | `numerical_gradient(f, point, h=1e-7)` |
| Hessian của f(x, y) | `hessian_2d(f, x, y, h=1e-5)` |
| Kiểm tra gradient autodiff | `gradient_check(build_expr, x_val, h=1e-7)` |
| Mạng XOR, 4 ẩn | `model = MLP([2, 4, 1])` |
| Chạy optimizer | `optimize(optimizer, func, grad_func, start)` |
| Kiểm thử tính lồi bằng lấy mẫu | `check_convexity(f, dim)` |
| Bước Newton trong 2D | `newtons_method(grad_f, hessian_f, x0)` |

## Optimizers from scratch
type: annotated-code
lang: python
from: phases/01-math-foundations/08-optimization/docs/en.md, phases/01-math-foundations/08-optimization/code/optimizers.py

```python
GradientDescent(lr=0.001)  # w = w - lr * gradient
SGDMomentum(lr=0.001, momentum=0.9)  # v = beta * v + gradient
Adam(lr=0.001, beta1=0.9, beta2=0.999, epsilon=1e-8)  # two moments per weight
m_hat = [m / (1 - self.beta1 ** self.t) for m in self.m]  # bias correction
p - self.lr * mh / (vh ** 0.5 + self.epsilon)  # per-weight step size
adam_history = optimize(Adam(lr=0.01), rosenbrock, rosenbrock_gradient, start)
```

## Autograd and optimizers in PyTorch
type: annotated-code
lang: python
from: phases/01-math-foundations/05-chain-rule-and-autodiff/docs/en.md, phases/01-math-foundations/08-optimization/docs/en.md

```python
x = torch.tensor(2.0, requires_grad=True)
y = x ** 2 + 3 * x + 1
y.backward()  # reverse mode through the recorded graph
print(x.grad)  # 7.0 = 2*x + 3
sgd = torch.optim.SGD(model.parameters(), lr=0.01, momentum=0.9)
adam = torch.optim.Adam(model.parameters(), lr=0.001)
adamw = torch.optim.AdamW(model.parameters(), lr=0.001, weight_decay=0.01)
scheduler = torch.optim.lr_scheduler.CosineAnnealingLR(adam, T_max=100)
```

## Key formulas
type: concepts
from: phases/01-math-foundations/04-calculus-for-ml/docs/en.md, phases/01-math-foundations/05-chain-rule-and-autodiff/docs/en.md, phases/01-math-foundations/08-optimization/docs/en.md, phases/01-math-foundations/18-convex-optimization/docs/en.md

- **Sai phân trung tâm**: $f'(x) \approx \frac{f(x + h) - f(x - h)}{2h}$.
- **Quy tắc dây chuyền**: $\frac{dy}{dx} = f'(g(x)) \cdot g'(x)$. Cộng các đường đi nơi đồ thị phân nhánh.
- **Gradient descent**: $w = w - \text{lr} \cdot \text{gradient}$.
- **Momentum**: $v = \beta \cdot v + \text{gradient}$, rồi $w = w - \text{lr} \cdot v$.
- **Adam**: $w = w - \text{lr} \cdot \hat{m} / (\sqrt{\hat{v}} + \epsilon)$ với moment được hiệu chỉnh bias.
- **Newton**: $x_{\text{new}} = x - H^{-1} \cdot \text{gradient}$.
- **Lồi**: $f(tx + (1-t)y) \le t f(x) + (1-t) f(y)$ cho $t \in [0, 1]$.
- **Lagrangian**: $L(x, \lambda) = f(x) + \lambda g(x)$. Đặt gradient của nó bằng không.

## Derivatives to know
type: command-table
from: phases/01-math-foundations/04-calculus-for-ml/docs/en.md, phases/01-math-foundations/05-chain-rule-and-autodiff/docs/en.md

| Lệnh | Chức năng |
|---|---|
| x^2 | 2x. MSE loss |
| wx + b | x cho w, 1 cho b, w cho x. Lớp tuyến tính |
| e^x | e^x. Softmax, attention |
| ln(x) | 1/x. Cross-entropy loss |
| sigmoid | f(x)(1-f(x)). Hàm kích hoạt sigmoid |
| tanh | 1 - tanh^2. Hàm kích hoạt cổ điển |
| x^n | n x^(n-1). Được `__pow__` dùng |
| sin(x^2) | cos(x^2) * 2x. Ví dụ quy tắc dây chuyền |

## Pick a method
type: command-table
from: phases/01-math-foundations/04-calculus-for-ml/docs/en.md, phases/01-math-foundations/08-optimization/docs/en.md, phases/01-math-foundations/18-convex-optimization/docs/en.md

| Lệnh | Chức năng |
|---|---|
| Gradient descent | Đạo hàm bậc nhất. Bộ nhớ O(n). Mức cơ sở |
| SGD với momentum | Độ chính xác cuối tốt nhất với tinh chỉnh nhiều hơn |
| Adam | Độ cong đường chéo từ moment gradient. Mặc định học sâu |
| AdamW | Adam với weight decay tách rời. Transformer |
| Phương pháp Newton | Hessian đầy đủ. O(n^3) mỗi bước. Bài toán lồi nhỏ |
| L-BFGS | m sai khác gradient cuối. Bài toán lồi trung bình |
| K-FAC | Fisher phân tích nhân tử Kronecker. Huấn luyện batch lớn |

## Numbers and defaults
type: defaults
from: phases/01-math-foundations/04-calculus-for-ml/code/derivatives.py, phases/01-math-foundations/05-chain-rule-and-autodiff/docs/en.md, phases/01-math-foundations/08-optimization/docs/en.md, phases/01-math-foundations/08-optimization/code/optimizers.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Adam `lr` | 0.001 | Bắt đầu ở đây cho phần lớn bài toán |
| Adam `beta2` | 0.999 | `beta1` là 0.9. Tốc độ suy giảm moment |
| Adam `epsilon` | 1e-8 | Ngăn chia cho không |
| SGD momentum `lr` | 0.01 | Với momentum 0.9 |
| AdamW `weight_decay` | 0.01 | Tách rời bước gradient |
| Kích thước mini-batch | 32-256 | Ước lượng gradient tốt, nhiễu vừa phải |
| Sai phân hữu hạn `h` | 1e-7 | Trong `numerical_derivative` |
| Sai khác kiểm tra gradient | < 1e-5 | Autodiff so với số |

## Troubleshooting
type: troubleshooting
from: phases/01-math-foundations/04-calculus-for-ml/docs/en.md, phases/01-math-foundations/05-chain-rule-and-autodiff/docs/en.md, phases/01-math-foundations/08-optimization/docs/en.md, phases/01-math-foundations/18-convex-optimization/docs/en.md

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| Loss tăng hoặc thành nan | Learning rate quá lớn | Giảm learning rate |
| Huấn luyện quá chậm | Learning rate quá nhỏ | Tăng nó. Thêm lịch |
| Zigzag trong thung lũng hẹp | Số điều kiện Hessian cao | Thêm momentum, hoặc dùng Newton |
| Gradient gần 0, không tiến triển | Điểm yên ngựa | Momentum và nhiễu mini-batch |
| Gradient tăng mỗi bước | `.grad` cộng bằng `+=` | Đặt `p.grad = 0.0` trước `backward` |
| Autodiff không khớp phương pháp số | Lỗi trong quy tắc `_backward` | Chạy `gradient_check` |
| Đạo hàm bậc hai nhiễu | Bước h quá nhỏ | Dùng `h=1e-4` cho cả hai lời gọi |
| Newton quá tốn cho mô hình lớn | Bộ nhớ O(n^2), nghịch đảo O(n^3) | Dùng L-BFGS hoặc Adam |

## Questions
type: qa
from: phases/01-math-foundations/05-chain-rule-and-autodiff/docs/en.md, phases/01-math-foundations/18-convex-optimization/docs/en.md

- **Tại sao chế độ ngược cho mạng?** Nhiều đầu vào và một loss. Một lượt truyền ngược cho mọi gradient.
- **Làm sao kiểm thử tính lồi?** f'' >= 0 trong 1D. Hessian bán xác định dương trong nhiều chiều.
- **Tại sao SGD hoạt động trên loss không lồi?** Phần lớn điểm tới hạn là điểm yên ngựa. Phần lớn cực tiểu tốt.
- **Tại sao L1 cho trọng số thưa?** Hình thoi có góc trên các trục.
- **Điều kiện bù trừ là gì?** $\lambda_i \, g_i(x) = 0$. Vector hỗ trợ có $\lambda > 0$.

## Tips
type: tips
from: phases/01-math-foundations/04-calculus-for-ml/docs/en.md, phases/01-math-foundations/05-chain-rule-and-autodiff/docs/en.md, phases/01-math-foundations/08-optimization/docs/en.md, phases/01-math-foundations/18-convex-optimization/docs/en.md

- Dùng lịch learning rate cho lượt chạy dài hơn vài epoch.
- Cosine annealing và warmup phù hợp transformer và mô hình lớn.
- Phương pháp Newton giải hàm bậc hai trong một bước.
- Kiểm tra gradient tốn 2 lượt truyền xuôi mỗi tham số. Không chạy chúng trong huấn luyện production.
- Hessian có dấu trị riêng hỗn hợp tại điểm tới hạn đánh dấu điểm yên ngựa.
- Cực tiểu phẳng tổng quát hóa tốt hơn cực tiểu nhọn.
