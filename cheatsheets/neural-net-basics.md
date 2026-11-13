---
id: neural-net-basics
title: Neural Network Basics
code: NN
subtitle: Perceptron, lượt truyền xuôi, backprop, lựa chọn loss và một framework nhỏ. Các công thức, shape, giá trị mặc định và cách khắc phục.
hue: 265
sources: phases/03-deep-learning-core/01-the-perceptron, phases/03-deep-learning-core/02-multi-layer-networks, phases/03-deep-learning-core/03-backpropagation, phases/03-deep-learning-core/05-loss-functions, phases/03-deep-learning-core/10-mini-framework
source_hash: 79fe5ec046db5770
---

## Forward and backward through a 2-layer net
type: architecture
from: phases/03-deep-learning-core/03-backpropagation/docs/en.md, phases/03-deep-learning-core/02-multi-layer-networks/docs/en.md

```arch
node | x | 1,1 | Input x | no computation | client
node | l1 | 2,1 | Hidden layer | a1 = sigmoid(W1 x + b1) | process
node | l2 | 3,1 | Output layer | a2 = sigmoid(W2 a1 + b2) | process
node | loss | 4,1 | Loss | L = (a2 - y)^2 | store
node | g2 | 4,2 | dL/dz2 | 2(a2 - y) a2 (1 - a2) |
node | w2 | 3,2 | dL/dW2 = dL/dz2 a1 | dL/da1 = dL/dz2 W2 |
node | g1 | 2,2 | dL/dz1 | dL/da1 a1 (1 - a1) |
node | w1 | 1,2 | dL/dW1 = dL/dz1 x | dL/db1 = dL/dz1 |
edge | x | l1 | forward
edge | l1 | l2 | a1
edge | l2 | loss | a2
edge | loss | g2 | backward
edge | g2 | w2 |
edge | w2 | g1 |
edge | g1 | w1 |
```

## One training step
type: flow
from: phases/03-deep-learning-core/10-mini-framework/docs/en.md, phases/03-deep-learning-core/03-backpropagation/docs/en.md

1. **DataLoader**: trả ra một batch đầu vào và mục tiêu. Xáo trộn mỗi epoch.
2. **Mô hình**: chạy lượt truyền xuôi từng lớp. Mỗi lớp lưu đầu vào và đầu ra của nó.
3. **Loss**: so sánh các dự đoán với các mục tiêu và cho một giá trị vô hướng.
4. **Optimizer**: `optimizer.zero_grad()` đặt lại mọi gradient về không.
5. **Loss**: `loss.backward()` gửi các gradient từ phải sang trái qua đồ thị.
6. **Optimizer**: `optimizer.step()` cập nhật mỗi tham số, với SGD `param -= lr * grad`.
7. **Mô hình**: `model.eval()` trước kiểm thử. Suy luận chỉ chạy lượt truyền xuôi.

## Formulas
type: concepts
from: phases/03-deep-learning-core/01-the-perceptron/docs/en.md, phases/03-deep-learning-core/02-multi-layer-networks/docs/en.md, phases/03-deep-learning-core/03-backpropagation/docs/en.md, phases/03-deep-learning-core/05-loss-functions/docs/en.md

- **Step**: $\text{step}(z) = 1$ nếu $z \ge 0$, nếu không 0.
- **Quy tắc perceptron**: `w_i = w_i + learning_rate * error * x_i`, với error = y_true trừ y_pred.
- **Sigmoid**: $\sigma(z) = \frac{1}{1 + e^{-z}}$, phạm vi (0, 1). Đạo hàm của nó là $a(1 - a)$.
- **Lớp**: $z = W x + b$, rồi $a = \text{sigmoid}(z)$.
- **MSE**: $\frac{1}{n} \sum (y_{\text{pred}} - y_{\text{true}})^2$, gradient $\frac{2}{n}(y_{\text{pred}} - y_{\text{true}})$.
- **BCE**: $-\left(y \log(p) + (1 - y) \log(1 - p)\right)$
- **CCE**: $-\sum_i y_i \log(p_i)$. Chỉ lớp đúng đóng góp.
- **Gradient softmax cộng CE**: xác suất trừ 1 cho lớp đúng, xác suất cho các lớp khác.

## Tasks in code
type: task-table
from: phases/03-deep-learning-core/01-the-perceptron/docs/en.md, phases/03-deep-learning-core/02-multi-layer-networks/docs/en.md, phases/03-deep-learning-core/03-backpropagation/docs/en.md, phases/03-deep-learning-core/05-loss-functions/docs/en.md, phases/03-deep-learning-core/10-mini-framework/docs/en.md

| Tác vụ | Mã |
|---|---|
| Huấn luyện một perceptron trên AND | `p_and = Perceptron(2)` rồi `p_and.train(and_data)` |
| Nối chuỗi các lớp | `Network([hidden, output])` |
| Mạng autograd, 2-4-1 | `net = Network([2, 4, 1])` |
| Backprop từ loss | `total_loss.backward()` |
| Loss đa lớp ổn định | `F.cross_entropy(logits, labels)` |
| Các mục tiêu được làm trơn | `label_smoothing=0.1` |
| Chọn một optimizer | `Adam(model.parameters(), lr=0.01)` |
| Chia dữ liệu thành batch | `DataLoader(train_data, batch_size=16, shuffle=True)` |

## Value node with backward
type: annotated-code
lang: python
from: phases/03-deep-learning-core/03-backpropagation/docs/en.md, phases/03-deep-learning-core/03-backpropagation/code/main.py

```python
out = Value(self.data + other.data, (self, other), '+')
self.grad += out.grad                 # add passes the gradient through
other.grad += out.grad
out = Value(self.data * other.data, (self, other), '*')
self.grad += other.data * out.grad    # mul swaps the inputs
other.grad += self.data * out.grad
self.grad += (s * (1 - s)) * out.grad # sigmoid reuses s
build_topo(self)                      # topological sort of the graph
self.grad = 1.0                       # dL/dL = 1
for v in reversed(topo):
    v._backward()                     # push gradients to children
```

## Mini framework training loop
type: annotated-code
lang: python
from: phases/03-deep-learning-core/10-mini-framework/docs/en.md, phases/03-deep-learning-core/10-mini-framework/code/main.py

```python
model = Sequential(Linear(2, 16), ReLU(), Linear(16, 16), ReLU(),
                   Linear(16, 8), ReLU(), Linear(8, 1), Sigmoid())
criterion = BCELoss()
optimizer = Adam(model.parameters(), lr=0.01)
model.train()                          # dropout and batch stats on
for batch_inputs, batch_targets in loader:
    for x, t in zip(batch_inputs, batch_targets):
        pred = model.forward(x)
        loss = criterion(pred, t)
        optimizer.zero_grad()
        grad = criterion.backward()    # dL/dpred
        model.backward(grad)           # modules in reverse
        optimizer.step()
model.eval()                           # running stats, no dropout
```

## Which loss
type: command-table
from: phases/03-deep-learning-core/05-loss-functions/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `F.mse_loss` | Hồi quy. Phạt các ngoại lệ theo bậc hai |
| MAE / Huber | Hồi quy vững với các ngoại lệ |
| `F.binary_cross_entropy` | Phân loại nhị phân trên các xác suất |
| `F.cross_entropy` | Đa lớp. Log-softmax và NLL trong một bước |
| Label smoothing | Thêm khi CE đa lớp quá tự tin |
| Focal Loss | Các lớp mất cân bằng. Giảm trọng số các ví dụ dễ |
| Triplet Loss | Anchor, positive, negative với một biên |
| InfoNCE | Các embedding tự giám sát batch lớn |

## Defaults in the lesson code
type: defaults
from: phases/03-deep-learning-core/01-the-perceptron/docs/en.md, phases/03-deep-learning-core/05-loss-functions/docs/en.md, phases/03-deep-learning-core/10-mini-framework/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Perceptron `learning_rate` | 0.1 | `epochs=100` |
| Adam `lr` | 0.001 | `beta1=0.9`, `beta2=0.999`, `eps=1e-8` |
| SGD `lr` | 0.01 | `param -= lr * grad` |
| Dropout `p` | 0.5 | Các phần tử sống sót được nhân tỷ lệ 1/(1-p) |
| BatchNorm | `momentum=0.1` | `eps=1e-5`, các thống kê chạy cho eval |
| BCE chặn `eps` | 1e-15 | `BCELoss` trong framework sử dụng 1e-7 |
| `alpha` | 0.1 | Label smoothing, mục tiêu 0.91 cho 10 lớp |
| `temperature` | 0.07 | Contrastive loss, mặc định SimCLR |

## Numbers to remember
type: tips
from: phases/03-deep-learning-core/03-backpropagation/docs/en.md, phases/03-deep-learning-core/05-loss-functions/docs/en.md, phases/03-deep-learning-core/02-multi-layer-networks/docs/en.md

- Đạo hàm sigmoid đạt đỉnh tại 0.25 khi $a = 0.5$.
- Mười lớp sigmoid nhân tỷ lệ gradient nhiều nhất $0.25^{10} = 0.000001$.
- MSE dự đoán 0.5 trên một tác vụ nhị phân 50/50 cho 0.25 và không học được gì.
- Cross-entropy cho $-\log(0.5) = 0.693$ và $-\log(0.99) = 0.01$.
- Một phỏng đoán sai tự tin $p = 0.01$ tốn $-\log(0.01) = 4.6$.
- Phỏng đoán ngẫu nhiên trên 10 lớp tốn $-\log(0.1) = 2.3$.
- Focal loss với $\gamma = 2$ gán trọng số một ví dụ dễ tại 0.01, một ví dụ khó tại 0.81.
- Một lượt truyền ngược cho tất cả các gradient. Nhích mỗi trọng số cần một lượt truyền xuôi mỗi trọng số.

## Troubleshooting
type: troubleshooting
from: phases/03-deep-learning-core/01-the-perceptron/docs/en.md, phases/03-deep-learning-core/02-multi-layer-networks/docs/en.md, phases/03-deep-learning-core/03-backpropagation/docs/en.md, phases/03-deep-learning-core/05-loss-functions/docs/en.md, phases/03-deep-learning-core/10-mini-framework/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Perceptron không bao giờ hội tụ trên XOR | XOR không thể phân tách tuyến tính | Thêm một lớp ẩn |
| Bộ phân loại xuất 0.5 cho tất cả | MSE loss trên phân loại | Sử dụng cross-entropy |
| Các lớp đầu không học | Sigmoid thu nhỏ các gradient mỗi lớp | ReLU (Bài học 04), khởi tạo có điều chỉnh tỷ lệ |
| Loss là inf hoặc NaN | $\log(0) = -\infty$ | Chặn p về [eps, 1 - eps] |
| `math.exp(1000)` tràn | Đầu vào lớn cho sigmoid | Chặn về [-500, 500] |
| Gradient sai cho một giá trị được dùng lại | `=` ghi đè các đường khác | Tích lũy với `+=` |
| Các gradient tăng mỗi bước | Các gradient cũ còn lại | Gọi `zero_grad()` trước |
| Các kết quả kiểm thử thay đổi mỗi lần chạy | Dropout vẫn bật | Gọi `model.eval()` |

## Questions
type: qa
from: phases/03-deep-learning-core/01-the-perceptron/docs/en.md, phases/03-deep-learning-core/02-multi-layer-networks/docs/en.md, phases/03-deep-learning-core/03-backpropagation/docs/en.md, phases/03-deep-learning-core/05-loss-functions/docs/en.md, phases/03-deep-learning-core/10-mini-framework/docs/en.md

- **W có shape gì?** Các hàng khớp lớp hiện tại. Các cột khớp lớp trước.
- **Tại sao sigmoid, không phải step, cho huấn luyện?** Sigmoid trơn, nên các gradient tồn tại.
- **Tại sao lưu các activation?** Lượt truyền ngược cần chúng. Bộ nhớ đổi lấy một lượt.
- **Tại sao sắp xếp topo?** Một nút nhận tất cả gradient của nó trước khi chuyển tiếp.
- **Tại sao `F.cross_entropy`, không phải softmax rồi log?** Một phép toán ổn định về số.
- **Tại sao `train()` và `eval()`?** Dropout và BatchNorm hoạt động khác nhau trong mỗi chế độ.
- **Tại sao `zero_grad` là một lần gọi riêng?** Các gradient tích lũy với `+=` cho đến khi bạn đặt lại chúng.
