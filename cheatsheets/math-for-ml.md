---
id: math-for-ml
title: Math for Machine Learning
code: MM
subtitle: Các gradient, xác suất, thông tin, bộ tối ưu hóa, phép phân rã và an toàn float. NumPy, SciPy và PyTorch.
hue: 260
sources: phases/01-math-foundations/02-vectors-matrices-operations, phases/01-math-foundations/04-calculus-for-ml, phases/01-math-foundations/05-chain-rule-and-autodiff, phases/01-math-foundations/06-probability-and-distributions, phases/01-math-foundations/07-bayes-theorem, phases/01-math-foundations/08-optimization, phases/01-math-foundations/09-information-theory, phases/01-math-foundations/10-dimensionality-reduction, phases/01-math-foundations/11-singular-value-decomposition, phases/01-math-foundations/12-tensor-operations, phases/01-math-foundations/13-numerical-stability, phases/01-math-foundations/14-norms-and-distances, phases/01-math-foundations/16-sampling-methods, phases/01-math-foundations/17-linear-systems
source_hash: 9cf5b9af88d8d2f2
---

## Computational graph, forward and backward
type: architecture
from: phases/01-math-foundations/05-chain-rule-and-autodiff/docs/en.md

```arch
node | x1 | 1,1 | x1 = 2 | dy/dx1 = 3
node | x2 | 1,2 | x2 = 3 | dy/dx2 = 2
node | mul | 2,1 | Multiply | a = 6
node | b | 2,2 | b = 1 | dy/db = 1
node | add | 3,1 | Add | c = 7
node | relu | 4,1 | relu | y = 7
node | seed | 4,2 | Seed | dy/dy = 1
edge | x1 | mul |
edge | x2 | mul |
edge | mul | add | a
edge | b | add |
edge | add | relu | c
edge | relu | seed | backward
```

## Key formulas
type: concepts
from: phases/01-math-foundations/05-chain-rule-and-autodiff/docs/en.md, phases/01-math-foundations/07-bayes-theorem/docs/en.md, phases/01-math-foundations/09-information-theory/docs/en.md, phases/01-math-foundations/13-numerical-stability/docs/en.md, phases/01-math-foundations/14-norms-and-distances/docs/en.md, phases/01-math-foundations/11-singular-value-decomposition/docs/en.md

- **Quy tắc dây chuyền**: $\frac{dy}{dx} = f'(g(x)) \cdot g'(x)$
- **Bayes**: $P(A \mid B) = \frac{P(B \mid A) \cdot P(A)}{P(B)}$
- **Entropy**: $H(P) = -\sum_{x} p(x) \log(p(x))$
- **Cross-entropy**: $H(P, Q) = -\sum_{x} p(x) \log(q(x))$
- **Phân kỳ KL**: $D_{KL}(P \,\|\, Q) = H(P, Q) - H(P)$. Không đối xứng.
- **Log-sum-exp**: $\log \sum_i e^{x_i} = \max(x) + \log \sum_i e^{x_i - \max(x)}$
- **Độ tương tự cosine**: $\frac{a \cdot b}{\lVert a \rVert_2 \, \lVert b \rVert_2}$, từ -1 đến +1
- **SVD**: $A = U \Sigma V^T$. Hạng $k$: $A_k = U_k \Sigma_k V_k^T$

## Update rules
type: concepts
from: phases/01-math-foundations/08-optimization/docs/en.md, phases/01-math-foundations/04-calculus-for-ml/docs/en.md, phases/01-math-foundations/16-sampling-methods/docs/en.md

- **Hạ gradient**: $w = w - \text{lr} \cdot \text{gradient}$
- **Momentum**: $v = \beta v + \text{gradient}$, rồi $w = w - \text{lr} \cdot v$
- **Các moment Adam**: $m = \beta_1 m + (1 - \beta_1) g$, $v = \beta_2 v + (1 - \beta_2) g^2$
- **Hiệu chỉnh độ chệch**: $\hat{m} = m / (1 - \beta_1^t)$, $\hat{v} = v / (1 - \beta_2^t)$
- **Bước Adam**: $w = w - \text{lr} \cdot \hat{m} / (\sqrt{\hat{v}} + \epsilon)$
- **Lịch trình cosine**: $\text{lr}_{\min} + 0.5 (\text{lr}_{\max} - \text{lr}_{\min})(1 + \cos(\pi t / T))$
- **Bước Newton**: $w_{\text{new}} = w_{\text{old}} - H^{-1} \cdot \text{gradient}$
- **Temperature**: $p_i = e^{z_i / T} / \sum_j e^{z_j / T}$

## Tasks in NumPy
type: task-table
from: phases/01-math-foundations/02-vectors-matrices-operations/docs/en.md, phases/01-math-foundations/11-singular-value-decomposition/docs/en.md, phases/01-math-foundations/17-linear-systems/docs/en.md, phases/01-math-foundations/14-norms-and-distances/docs/en.md, phases/01-math-foundations/12-tensor-operations/docs/en.md

| Tác vụ | Mã |
|---|---|
| Lớp dense | `np.maximum(0, weights @ inputs + bias)` |
| Giải một hệ vuông | `np.linalg.solve(A, b)` |
| Bình phương tối thiểu | `np.linalg.lstsq(X, y, rcond=None)[0]` |
| SVD mỏng | `U, S, Vt = np.linalg.svd(A, full_matrices=False)` |
| Xấp xỉ hạng k | `U[:, :k] @ np.diag(S[:k]) @ Vt[:k, :]` |
| Giải bằng nghịch đảo giả | `np.linalg.pinv(A) @ b` |
| Các chuẩn hàng | `np.linalg.norm(X, axis=1, keepdims=True)` |
| Matmul theo batch | `np.einsum("bij,bjk->bik", batch_A, batch_B)` |

## Tasks in PyTorch and SciPy
type: task-table
from: phases/01-math-foundations/08-optimization/docs/en.md, phases/01-math-foundations/13-numerical-stability/docs/en.md, phases/01-math-foundations/16-sampling-methods/docs/en.md, phases/01-math-foundations/10-dimensionality-reduction/docs/en.md

| Tác vụ | Mã |
|---|---|
| AdamW cho các transformer | `torch.optim.AdamW(model.parameters(), lr=0.001, weight_decay=0.01)` |
| Lịch trình cosine | `torch.optim.lr_scheduler.CosineAnnealingLR(adam, T_max=100)` |
| Cắt theo chuẩn | `torch.nn.utils.clip_grad_norm_()` |
| Kiểm tra một lượt lan truyền ngược | `torch.autograd.gradcheck()` |
| Log ổn định của softmax | `torch.nn.functional.log_softmax()` |
| CDF nghịch đảo của N(0, 1) | `stats.norm(loc=0, scale=1).ppf(0.975)` |
| PCA về 2D | `SklearnPCA(n_components=2).fit_transform(X)` |
| t-SNE về 2D | `TSNE(n_components=2, perplexity=30, random_state=42)` |

## Autograd in a few lines
type: annotated-code
lang: python
from: phases/01-math-foundations/05-chain-rule-and-autodiff/docs/en.md

```python
x = torch.tensor(2.0, requires_grad=True)  # record operations on x
y = x ** 2 + 3 * x + 1                     # builds the graph
y.backward()                               # reverse mode pass
print(x.grad)                              # 7.0 = 2*x + 3
def __mul__(self, other):
    out = Value(self.data * other.data, (self, other), '*')
    def _backward():
        self.grad += other.data * out.grad  # local grad times upstream
        other.grad += self.data * out.grad  # += sums over all uses
    out._backward = _backward
    return out
self.grad = 1.0                            # seed dy/dy = 1
for v in reversed(topo):                   # output to inputs
    v._backward()                          # chain rule at each node
```

## Stable softmax and cross-entropy
type: annotated-code
lang: python
from: phases/01-math-foundations/13-numerical-stability/docs/en.md

```python
def softmax_stable(logits):
    max_logit = max(logits)                           # subtract the max first
    exps = [math.exp(z - max_logit) for z in logits]  # largest term is 1
    total = sum(exps)
    return [e / total for e in exps]
def cross_entropy_stable(true_class, logits):
    max_logit = max(logits)
    shifted = [z - max_logit for z in logits]
    log_sum_exp = math.log(sum(math.exp(s) for s in shifted))
    log_prob = shifted[true_class] - log_sum_exp     # stay in log space
    return -log_prob
```

## PCA with SVD
type: flow
from: phases/01-math-foundations/10-dimensionality-reduction/docs/en.md, phases/01-math-foundations/11-singular-value-decomposition/docs/en.md

1. **Định tâm**: trừ trung bình khỏi từng đặc trưng.
2. **Hiệp phương sai**: $C = \frac{1}{n-1} X^T X$ cho X đã định tâm.
3. **Phân rã**: gọi `np.linalg.svd(A)` trên dữ liệu. Tránh eig của $A^T A$.
4. **Các thành phần**: các vector kỳ dị phải V là các thành phần chính.
5. **Phương sai**: thành phần i giải thích $\sigma_i^2 / (n-1)$.
6. **Chọn k**: giữ các thành phần đến 90 đến 95% phương sai tích lũy.
7. **Chiếu**: giữ top k hướng và loại phần còn lại.

## Defaults and numbers
type: defaults
from: phases/01-math-foundations/08-optimization/docs/en.md, phases/01-math-foundations/13-numerical-stability/docs/en.md, phases/01-math-foundations/16-sampling-methods/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Adam lr | 0.001 | bắt đầu ở đây cho phần lớn bài toán |
| Adam beta2 | 0.999 | beta1 là 0.9 |
| Adam epsilon | 1e-8 | tránh phép chia cho không |
| SGD momentum lr | 0.01 | với momentum 0.9 |
| Kiểm tra gradient h | 1e-5 | 1e-5 đến 1e-7 là thông thường |
| Transformer max_norm | 1.0 | 0.5 cho RL, 5.0 cho các mạng đơn giản hơn |
| Thang loss động bắt đầu | 65536 | giảm một nửa khi có inf, tăng gấp đôi sau N bước sạch |
| Top-p | 0.9 | với temperature 0.7 cho sử dụng chung |

## Troubleshooting
type: troubleshooting
from: phases/01-math-foundations/13-numerical-stability/docs/en.md, phases/01-math-foundations/17-linear-systems/docs/en.md, phases/01-math-foundations/07-bayes-theorem/docs/en.md, phases/01-math-foundations/08-optimization/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Loss là NaN sau một vài epoch | tràn trên softmax hoặc lr quá cao | softmax ổn định, lr thấp hơn, cắt các gradient |
| Loss kẹt ở log(num_classes) | các đầu ra gần đều | kiểm tra các nhãn, hàm loss, các ReLU chết |
| Độ chính xác thấp 1 đến 3% với float16 | tràn dưới gradient | loss scaling động hoặc bfloat16 |
| Chuẩn gradient 0.0 trong một số lớp | ReLU chết hoặc tràn dưới float16 | LeakyReLU hoặc GELU, đổi tỷ lệ gradient |
| Các kết quả khác nhau giữa các GPU | phép cộng float không có tính kết hợp | `torch.use_deterministic_algorithms(True)` |
| `0.1 + 0.2 == 0.3` là False | 0.1 không chính xác trong nhị phân | `math.isclose()` hoặc một dung sai |
| Nghiệm thay đổi nhiều khi đầu vào thay đổi nhỏ | số điều kiện lớn | thêm $\lambda I$ hoặc loại các đặc trưng cộng tuyến |
| Một từ chưa thấy đặt Naive Bayes về không | MLE cho xác suất không | Làm trơn Laplace, thêm 1 vào các số đếm |

## Questions
type: qa
from: phases/01-math-foundations/05-chain-rule-and-autodiff/docs/en.md, phases/01-math-foundations/09-information-theory/docs/en.md, phases/01-math-foundations/13-numerical-stability/docs/en.md, phases/01-math-foundations/11-singular-value-decomposition/docs/en.md, phases/01-math-foundations/16-sampling-methods/docs/en.md

- **Tại sao chế độ ngược?** Nhiều đầu vào và một loss. Một lượt lan truyền ngược cho mọi gradient.
- **Tại sao cross-entropy?** Tối thiểu hóa nó tối đa hóa likelihood của dữ liệu.
- **Tại sao bfloat16 cho huấn luyện?** Nó có khoảng float32, nên các giá trị trên 65,504 không tràn trên.
- **Tại sao SVD mà không phải các vector riêng của A.T @ A?** Tích đó bình phương số điều kiện.
- **Tại sao thủ thuật tái tham số hóa?** $z = \mu + \sigma \epsilon$ cho phép các gradient chảy qua $\mu$ và $\sigma$.

## Tips
type: tips
from: phases/01-math-foundations/02-vectors-matrices-operations/docs/en.md, phases/01-math-foundations/13-numerical-stability/docs/en.md, phases/01-math-foundations/07-bayes-theorem/docs/en.md, phases/01-math-foundations/09-information-theory/docs/en.md, phases/01-math-foundations/08-optimization/docs/en.md

- Kiểm tra các kích thước: `(m x n) @ (n x p) = (m x p)`.
- Cộng các log xác suất. Không nhân nhiều xác suất nhỏ.
- Không bao giờ so sánh các float bằng `==`.
- Kiểm tra các gradient khi bạn viết một lớp hoặc loss mới.
- Perplexity là hàm mũ của cross-entropy theo nat.
- Trong một phép kiểm tra gradient, sai số tương đối dưới 1e-5 là chấp nhận được.
