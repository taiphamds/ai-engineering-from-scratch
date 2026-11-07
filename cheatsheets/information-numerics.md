---
id: information-numerics
title: Information Theory and Numerical Stability
code: IT
subtitle: Entropy, cross-entropy và KL, softmax ổn định và log-sum-exp, các định dạng float, PCA và lựa chọn khoảng cách.
hue: 280
sources: phases/01-math-foundations/09-information-theory, phases/01-math-foundations/10-dimensionality-reduction, phases/01-math-foundations/13-numerical-stability, phases/01-math-foundations/14-norms-and-distances
source_hash: d0a4a6ec261cbebc
---

## Information formulas
type: concepts
from: phases/01-math-foundations/09-information-theory/docs/en.md

- **Độ bất ngờ**: $I(x) = -\log p(x)$. Cơ số 2 cho bit. Cơ số e cho nat.
- **Entropy**: $H(P) = -\sum_x p(x) \log p(x)$. Đồng xu công bằng 1 bit. Một đồng xu 99% là 0.08 bit.
- **Cross-entropy**: $H(P,Q) = -\sum_x p(x) \log q(x)$. Một nhãn one-hot cho $-\log q(\text{true class})$.
- **Phân kỳ KL**: $D_{KL}(P \Vert Q) = H(P,Q) - H(P)$. Nó không đối xứng.
- **Thông tin tương hỗ**: $I(X;Y) = H(X) + H(Y) - H(X,Y)$. Bằng không nghĩa là độc lập.
- **Entropy có điều kiện**: $H(Y \mid X) = H(X,Y) - H(X)$. Các phép chia cây quyết định tối thiểu hóa nó.
- **Perplexity**: $e^{H(P,Q)}$ theo nat. Perplexity 50 là một lựa chọn đều từ 50 token.
- **Làm trơn nhãn**: $(1-\epsilon)\,\text{hard} + \epsilon / K$. Với 0.1 và 4 lớp, lớp thật nhận 0.925.
- **Các đơn vị**: 1 nat là 1.4427 bit. PyTorch và TensorFlow dùng nat.

## Stable loss path
type: architecture
from: phases/01-math-foundations/13-numerical-stability/docs/en.md, phases/01-math-foundations/13-numerical-stability/code/numerical.py, phases/01-math-foundations/09-information-theory/docs/en.md

```arch
node | logits | 1,1 | Logits | raw scores z
node | max | 2,1 | Subtract max | c = max(x)
node | lse | 3,1 | Log-sum-exp | largest term is exp(0) = 1
node | lsm | 4,1 | log_softmax_stable | z minus lse
node | ce | 4,2 | Cross-entropy | minus log prob of true class
node | kl | 3,2 | KL divergence | CE minus entropy
node | ppl | 2,2 | Perplexity | exp of mean CE
edge | logits | max |
edge | max | lse | shifted
edge | lse | lsm |
edge | lsm | ce | log probs
edge | ce | kl |
edge | ce | ppl |
```

## Stable softmax, LSE and cross-entropy
type: annotated-code
lang: python
from: phases/01-math-foundations/13-numerical-stability/code/numerical.py

```python
def logsumexp_stable(values):
    c = max(values)                                # largest exponent becomes 0
    return c + math.log(sum(math.exp(v - c) for v in values))

def log_softmax_stable(logits):
    c = max(logits)
    lse = c + math.log(sum(math.exp(z - c) for z in logits))
    return [z - lse for z in logits]               # log probs, no overflow

def cross_entropy_stable(true_class, logits):
    log_probs = log_softmax_stable(logits)
    return -log_probs[true_class]                  # never calls log(0)
```

## Tasks in code
type: task-table
from: phases/01-math-foundations/09-information-theory/code/information_theory.py, phases/01-math-foundations/13-numerical-stability/code/numerical.py

| Tác vụ | Mã |
|---|---|
| Entropy theo bit | `entropy(probs, base=2)` |
| Phân kỳ KL | `kl_divergence(p, q, base=2)` |
| Perplexity từ CE trung bình | `perplexity(avg_cross_entropy, base="e")` |
| Softmax an toàn | `softmax_stable(logits)` |
| Gradient số | `numerical_gradient(f, x, h=1e-5)` |
| So sánh với backprop | `check_gradient(analytical, numerical)` |
| Cắt chuẩn gradient | `clip_by_norm(gradients, max_norm)` |
| Phương sai với một trung bình lớn | `welford_variance(values)` |

## Float formats and limits
type: defaults
from: phases/01-math-foundations/13-numerical-stability/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| float64 lớn nhất | 1.8e308 | 11 bit số mũ, ~15-16 chữ số |
| float32 lớn nhất | 3.4028235e+38 | 8 bit số mũ, ~7-8 chữ số |
| float32 chuẩn nhỏ nhất | 1.175e-38 | Các số dưới chuẩn đạt 1.401e-45 |
| Tràn trên exp float32 | exp(89.0) | Cho inf. exp(88.7) vẫn vừa |
| Tràn dưới exp float32 | exp(-104) | Cho 0.0 |
| float16 lớn nhất | 65,504 | Các gradient dưới ~6e-8 trở thành 0 |
| bfloat16 lớn nhất | 3.4e38 | 8 bit số mũ, 7 bit phần định trị |
| Epsilon máy float32 | 1.19e-7 | e nhỏ nhất với 1.0 + e != 1.0 |

## Mixed precision with loss scaling
type: flow
from: phases/01-math-foundations/13-numerical-stability/docs/en.md

1. **Các trọng số chính**: giữ một bản sao float32 của các trọng số.
2. **Lượt lan truyền xuôi**: chạy nó ở float16 để có tốc độ.
3. **Loss**: tính nó ở float32 để ngăn tràn trên.
4. **Đổi tỷ lệ**: nhân loss với một hệ số, ví dụ 1024.
5. **Lượt lan truyền ngược**: chạy nó ở float16. Các gradient lớn hơn 1024x.
6. **Bỏ tỷ lệ**: chia các gradient cho 1024 trước cập nhật.
7. **Cập nhật**: thay đổi các trọng số chính float32.
8. **Thang động**: bắt đầu ở 65536. Giảm một nửa khi có inf. Tăng gấp đôi sau N bước sạch.

## Numerical bugs
type: troubleshooting
from: phases/01-math-foundations/13-numerical-stability/docs/en.md, phases/01-math-foundations/13-numerical-stability/code/numerical.py

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Loss là NaN sau một vài epoch | Các logit quá lớn, softmax tràn trên | Softmax ổn định, LR thấp hơn, cắt các gradient |
| Loss kẹt ở log(num_classes) | Các đầu ra gần đều, không học | Kiểm tra các nhãn, loss và các ReLU chết |
| Độ chính xác xác thực thấp 1-3% | Độ chính xác hỗn hợp không có loss scaling | Loss scaling động hoặc bfloat16 |
| Chuẩn gradient 0.0 trong một số lớp | Các ReLU chết hoặc tràn dưới float16 | LeakyReLU hoặc GELU, đổi tỷ lệ gradient |
| Các kết quả khác nhau giữa các GPU | Phép cộng float không có tính kết hợp | `torch.use_deterministic_algorithms(True)` |
| `exp()` trả về inf trong loss | Các logit thô không trừ cực đại | `torch.nn.functional.log_softmax()` |
| Phân kỳ sau khi chuyển float16 | Các gradient dưới 6e-8, các giá trị trên 65,504 | AMP với loss scaling, hoặc bfloat16 |
| Phương sai sai cho các giá trị lớn | Triệt tiêu thảm họa | `welford_variance` hoặc định tâm dữ liệu |

## Knobs and thresholds
type: defaults
from: phases/01-math-foundations/13-numerical-stability/docs/en.md, phases/01-math-foundations/10-dimensionality-reduction/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Kiểm tra gradient `h` | 1e-5 | Khoảng thông thường từ 1e-5 đến 1e-7 |
| Đạt kiểm tra gradient | 1e-7 | Trên 1e-3 có điều gì đó sai |
| `max_norm` | 1.0 | Các transformer. 0.5 cho RL, 5.0 cho các mạng đơn giản |
| LayerNorm `epsilon` | 1e-5 | Ngăn phép chia cho không |
| Epsilon trong log và chia | 1e-8 | `log(x + 1e-8)` |
| Perplexity t-SNE | 5-50 | Bài học dùng 30 |
| UMAP `n_neighbors` | 15 | Với `min_dist` 0.1 |
| Phương sai tích lũy PCA | 0.95 | Hoặc một ngưỡng 90-95% |

## Pick a distance
type: command-table
from: phases/01-math-foundations/14-norms-and-distances/docs/en.md, phases/01-math-foundations/14-norms-and-distances/code/distances.py

| Lệnh | Chức năng |
|---|---|
| `cosine_similarity(a, b)` | Văn bản và các embedding. Bỏ qua độ lớn |
| `dot_product(a, b)` | Đề xuất. Độ lớn mã hóa sự phổ biến |
| `l2_distance(a, b)` | Các pixel và dữ liệu không gian ở thang tương đương |
| `l1_distance(a, b)` | Các đặc trưng thưa nhiều chiều. Bền vững với các ngoại lệ |
| `linf_distance(a, b)` | Độ lệch trường hợp xấu nhất trong một chiều |
| `mahalanobis_distance(x, y, cov_matrix)` | Các ngoại lệ với các đặc trưng tương quan |
| `jaccard_similarity(set_a, set_b)` | Các tập và thẻ. IoU cho phân đoạn |
| `edit_distance(s1, s2)` | Các chuỗi. Chèn, xóa hoặc thay thế |

## Reduce dimensions
type: concepts
from: phases/01-math-foundations/10-dimensionality-reduction/docs/en.md, phases/01-math-foundations/10-dimensionality-reduction/code/dim_reduction.py

- **Lời nguyền số chiều**: ở 1000 chiều tỷ lệ khoảng cách lớn nhất/nhỏ nhất là ~1.02.
- **PCA**: định tâm, hiệp phương sai, `np.linalg.eigh`, sắp xếp theo trị riêng, giữ top k.
- **Tỷ lệ được giải thích**: một trị riêng chia cho tổng mọi trị riêng.
- **Chọn k**: giữ 90-95% phương sai, tìm điểm khuỷu, hoặc quét k trên tác vụ.
- **Sai số tái tạo**: tổng của các trị riêng bị loại. Sai số cao đánh dấu một ngoại lệ.
- **t-SNE**: giữ các láng giềng cục bộ. Ngẫu nhiên và $O(n^2)$. Các khoảng trống cụm không có ý nghĩa gì.
- **UMAP**: nhanh hơn t-SNE. Nó giữ nhiều cấu trúc toàn cục hơn.
- **Kernel PCA**: PCA trong một không gian đặc trưng kernel. RBF phân tách các đường tròn đồng tâm.

## Questions
type: qa
from: phases/01-math-foundations/13-numerical-stability/docs/en.md, phases/01-math-foundations/14-norms-and-distances/docs/en.md, phases/01-math-foundations/09-information-theory/docs/en.md

- **Tại sao trừ cực đại?** Số hạng lớn nhất trở thành exp(0) = 1. Tổng ít nhất là 1.
- **Tại sao bfloat16 cho huấn luyện?** Nó có khoảng float32. Loss scaling thường không cần thiết.
- **Tại sao tối thiểu hóa cross-entropy?** Nó bằng log-likelihood âm. H(P) là hằng số.
- **Tại sao KL không phải một khoảng cách?** Nó không đối xứng và không thỏa bất đẳng thức tam giác.
- **Tại sao Wasserstein cho các GAN?** Nó cho các gradient khi các phân phối không chồng lấp.
- **Tại sao L1 cho các trọng số thưa?** Các đường đồng mức loss chạm hình thoi L1 tại một góc.
- **Tại sao sai phân trung tâm?** Sai số là $O(h^2)$. Sai phân tiến cho $O(h)$.

## Tips
type: tips
from: phases/01-math-foundations/13-numerical-stability/docs/en.md, phases/01-math-foundations/14-norms-and-distances/docs/en.md

- Không so sánh các float bằng `==`. Dùng `math.isclose()`.
- Kiểm tra nan và inf sau mỗi lượt lan truyền xuôi trong khi bạn gỡ lỗi: `math.isfinite(x)`.
- Chặn các đầu vào cho exp: `exp(clamp(x, -80, 80))`.
- Cắt theo chuẩn bằng `torch.nn.utils.clip_grad_norm_()`. Nó giữ hướng gradient.
- Kiểm tra từng lớp hoặc loss mới bằng `torch.autograd.gradcheck()`.
- Với các embedding được chuẩn hóa L2, cosine và tích vô hướng cho cùng kết quả.
