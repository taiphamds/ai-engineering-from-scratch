---
id: deep-learning-training
title: Training Neural Networks
code: TN
subtitle: Chọn bộ tối ưu hóa, khởi tạo, chuẩn hóa, regularization và lịch trình. Sau đó gỡ lỗi lượt chạy khi loss hoạt động bất thường.
hue: 270
sources: phases/03-deep-learning-core/03-backpropagation, phases/03-deep-learning-core/04-activation-functions, phases/03-deep-learning-core/06-optimizers, phases/03-deep-learning-core/07-regularization, phases/03-deep-learning-core/08-weight-initialization, phases/03-deep-learning-core/09-learning-rate-schedules, phases/03-deep-learning-core/13-debugging-neural-networks
source_hash: 1b7829256d417a05
---

## One AdamW step
type: architecture
from: phases/03-deep-learning-core/06-optimizers/docs/en.md

```arch
node | loss | 1,1 | Loss | forward pass output
node | bwd | 2,1 | loss.backward() | chain rule fills grads
node | clip | 3,1 | clip_grad_norm_ | max_norm=1.0
node | m | 1,2 | First moment m_t | mean, beta1 0.9
node | v | 2,2 | Second moment v_t | variance, beta2 0.999
node | hat | 3,2 | Bias correction | divide by 1 - beta^t
node | upd | 2,3 | Adam update | lr · m̂ / (√v̂ + ε)
node | wd | 3,3 | Decoupled decay | minus lr · λ · w
edge | loss | bwd |
edge | bwd | clip |
edge | clip | m |
edge | clip | v |
edge | m | hat |
edge | v | hat |
edge | hat | upd |
edge | upd | wd | AdamW
```

## The training step
type: flow
from: phases/03-deep-learning-core/06-optimizers/docs/en.md

1. **zero_grad**: xóa các gradient từ batch trước.
2. **Lan truyền xuôi**: chạy mô hình trên batch.
3. **Loss**: so sánh đầu ra với các mục tiêu.
4. **backward**: tính gradient của mọi tham số.
5. **Cắt**: giới hạn chuẩn gradient toàn cục. Bước này là tùy chọn.
6. **step**: bộ tối ưu hóa cập nhật các trọng số.
7. **Lịch trình**: `scheduler.step()` đến sau `optimizer.step()`.

## Training loop with AdamW and cosine
type: annotated-code
lang: python
from: phases/03-deep-learning-core/06-optimizers/docs/en.md, phases/03-deep-learning-core/09-learning-rate-schedules/docs/en.md

```python
optimizer = optim.AdamW(model.parameters(), lr=3e-4, weight_decay=0.01)
scheduler = optim.lr_scheduler.CosineAnnealingLR(optimizer, T_max=100)
for epoch in range(100):
    optimizer.zero_grad()                  # clear old gradients
    output = model(torch.randn(32, 784))   # forward pass
    loss = torch.nn.functional.cross_entropy(output, torch.randint(0, 10, (32,)))
    loss.backward()                        # fill .grad by chain rule
    torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
    optimizer.step()                       # update the weights
    scheduler.step()                       # after optimizer.step()
# Warmup then cosine, from the HuggingFace library
scheduler = get_cosine_schedule_with_warmup(
    optimizer, num_warmup_steps=2000, num_training_steps=100000)
```

## Key formulas
type: concepts
from: phases/03-deep-learning-core/03-backpropagation/docs/en.md, phases/03-deep-learning-core/06-optimizers/docs/en.md, phases/03-deep-learning-core/07-regularization/docs/en.md, phases/03-deep-learning-core/08-weight-initialization/docs/en.md, phases/03-deep-learning-core/09-learning-rate-schedules/docs/en.md

- **Quy tắc dây chuyền**: $\frac{dy}{dx} = f'(g(x)) \cdot g'(x)$
- **Các moment Adam**: $m_t = \beta_1 m_{t-1} + (1 - \beta_1) \cdot \text{gradient}$ và $v_t = \beta_2 v_{t-1} + (1 - \beta_2) \cdot \text{gradient}^2$
- **Hiệu chỉnh độ chệch**: $\hat{m} = \frac{m_t}{1 - \beta_1^t}$ và $\hat{v} = \frac{v_t}{1 - \beta_2^t}$
- **Cập nhật AdamW**: $w = w - \text{lr} \cdot \frac{\hat{m}}{\sqrt{\hat{v}} + \epsilon} - \text{lr} \cdot \lambda w$
- **Suy giảm cosine**: $\text{lr}(t) = \text{lr}_{\min} + 0.5 \cdot (\text{lr}_{\max} - \text{lr}_{\min}) \cdot \left(1 + \cos\left(\frac{\pi t}{T}\right)\right)$
- **Warmup tuyến tính**: $\text{lr}(t) = \text{lr}_{\max} \cdot \frac{t}{\text{warmup\_steps}} \quad \text{for } t < \text{warmup\_steps}$
- **Phương sai khởi tạo**: Kaiming $\mathrm{Var}(w) = \frac{2}{\text{fan}_{\text{in}}}$, Xavier $\mathrm{Var}(w) = \frac{2}{\text{fan}_{\text{in}} + \text{fan}_{\text{out}}}$
- **Inverted dropout**: $\text{output} = \text{activation}(z) \cdot \text{mask} / (1 - p)$ trong quá trình huấn luyện

## Pick by situation
type: command-table
from: phases/03-deep-learning-core/06-optimizers/docs/en.md, phases/03-deep-learning-core/08-weight-initialization/docs/en.md

| Tình huống | Lựa chọn |
|---|---|
| Transformer hoặc LLM | AdamW, lr=1e-4, wd=0.01-0.1 |
| CNN hoặc ResNet | SGD + Momentum, lr=0.1, momentum=0.9 |
| GAN | Adam, lr=2e-4, beta1=0.5 |
| Fine-tuning | AdamW, lr=2e-5, wd=0.01 |
| Chưa chắc chắn | AdamW, lr=3e-4, wd=0.01 |
| Các lớp sigmoid hoặc tanh | Khởi tạo Xavier |
| Các lớp ReLU, GELU hoặc Swish | Khởi tạo Kaiming |
| Các lớp residual của transformer | đổi tỷ lệ theo 1/sqrt(2N), N lớp |

## Init, norm and regularization in code
type: task-table
from: phases/03-deep-learning-core/08-weight-initialization/docs/en.md, phases/03-deep-learning-core/07-regularization/docs/en.md, phases/03-deep-learning-core/09-learning-rate-schedules/docs/en.md, phases/03-deep-learning-core/13-debugging-neural-networks/docs/en.md

| Tác vụ | Mã |
|---|---|
| Khởi tạo Kaiming cho ReLU | `nn.init.kaiming_normal_(layer.weight, nonlinearity='relu')` |
| Khởi tạo Xavier | `nn.init.xavier_uniform_(layer.weight)` |
| BatchNorm sau một Linear | `nn.BatchNorm1d(256)` |
| LayerNorm trong một transformer | `nn.LayerNorm(d_model)` |
| Dropout trong một MLP | `nn.Dropout(0.3)` |
| Suy giảm cosine đến một ngưỡng sàn | `CosineAnnealingLR(optimizer, T_max=1000, eta_min=1e-5)` |
| Tìm NaN hoặc Inf đầu tiên | `with torch.autograd.detect_anomaly():` |
| Đo chuẩn gradient | `torch.nn.utils.clip_grad_norm_(model.parameters(), float("inf"))` |

## Optimizer defaults
type: defaults
from: phases/03-deep-learning-core/06-optimizers/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Adam lr | 0.001 | thay đổi lr trước |
| beta1 | 0.9 | gần như không bao giờ thay đổi |
| beta2 | 0.999 | thay đổi thứ hai nếu cần |
| epsilon | 1e-8 | gần như không bao giờ thay đổi |
| AdamW weight_decay | 0.01 | không được đổi tỷ lệ theo tốc độ thích nghi |
| SGD momentum | 0.9 | khoảng 10 gradient cuối |
| Weight decay của SGD trên các CNN | 1e-4 | với lịch trình bậc thang hoặc cosine |
| Cắt gradient max_norm | 1.0 | cắt theo chuẩn toàn cục |

## Regularization and schedule defaults
type: defaults
from: phases/03-deep-learning-core/07-regularization/docs/en.md, phases/03-deep-learning-core/09-learning-rate-schedules/docs/en.md, phases/03-deep-learning-core/13-debugging-neural-networks/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Dropout, các transformer | 0.1 | Các mô hình LayerNorm |
| Dropout, các MLP | 0.5 | tắt một nửa số neuron |
| BatchNorm momentum | 0.1 | 90% cũ cộng 10% mới |
| BatchNorm eps | 1e-5 | được cộng vào phương sai |
| Tỷ phần warmup | 3-5% | của tổng số bước |
| Ngưỡng sàn cosine eta_min | 1e-5 | lr thấp nhất |
| Hệ số suy giảm bậc thang | 0.1 | tại các epoch cố định |
| Log clamp eps | 1e-7 | giữ log(p) hữu hạn |

## Troubleshooting
type: troubleshooting
from: phases/03-deep-learning-core/13-debugging-neural-networks/docs/en.md, phases/03-deep-learning-core/03-backpropagation/docs/en.md, phases/03-deep-learning-core/08-weight-initialization/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Loss kẹt ở -log(1/num_classes) | mô hình dự đoán một phân phối đều | kiểm tra pipeline dữ liệu và các nhãn |
| Loss NaN sau một vài bước | tốc độ học quá cao | giảm lr 10x |
| Loss NaN ngay lập tức | log(0) hoặc phép chia cho không | chặn các dự đoán vào [eps, 1-eps] |
| Loss dao động | không có `optimizer.zero_grad()` | gọi nó trước `loss.backward()` |
| Độ chính xác kiểm thử thay đổi giữa các lượt chạy | không có `model.eval()` | thêm `model.eval()` và `torch.no_grad()` |
| Độ chính xác huấn luyện cao, độ chính xác kiểm thử thấp | overfitting | dropout, weight decay, thêm dữ liệu |
| Các gradient đều bằng không | các ReLU chết hoặc đồ thị bị tách rời | LeakyReLU, kiểm tra `.requires_grad` |
| Các lớp đầu ngừng học | đạo hàm sigmoid tối đa là 0.25 | ReLU hoặc GELU với khởi tạo Kaiming |

## Glossary
type: glossary
from: phases/03-deep-learning-core/06-optimizers/docs/en.md, phases/03-deep-learning-core/07-regularization/docs/en.md, phases/03-deep-learning-core/09-learning-rate-schedules/docs/en.md, phases/03-deep-learning-core/13-debugging-neural-networks/docs/en.md

- **SGD**: hạ gradient ngẫu nhiên trên một mini-batch.
- **AdamW**: Adam với weight decay tách rời.
- **BatchNorm**: chuẩn hóa từng đặc trưng trên mini-batch.
- **LayerNorm**: chuẩn hóa từng mẫu trên các đặc trưng của nó.
- **RMSNorm**: LayerNorm không có phép trừ trung bình.
- **1cycle**: lr tăng, rồi giảm, trong một chu kỳ.
- **SGDR**: cosine annealing với các lần khởi động lại ấm.
- **Kiểm thử khoảng LR**: tăng lr trong một lượt chạy ngắn và tìm nơi loss phân kỳ.

## Questions
type: qa
from: phases/03-deep-learning-core/06-optimizers/docs/en.md, phases/03-deep-learning-core/09-learning-rate-schedules/docs/en.md, phases/03-deep-learning-core/07-regularization/docs/en.md, phases/03-deep-learning-core/08-weight-initialization/docs/en.md

- **Tại sao AdamW mà không phải Adam cộng L2?** Adam đổi tỷ lệ số hạng L2 theo tốc độ thích nghi của nó. AdamW thu nhỏ mọi trọng số theo cùng một tỷ lệ.
- **Tại sao warmup?** Các moment Adam bắt đầu ở không. Những bước đầu lớn đi theo các thống kê kém.
- **Tại sao hiệu chỉnh độ chệch?** Ở bước 1 với beta1 0.9, m bằng 0.1 lần gradient.
- **Tại sao LayerNorm trong các transformer?** Nó không phụ thuộc vào kích thước batch hoặc độ dài chuỗi.
- **Tại sao Kaiming cho ReLU?** ReLU đặt một nửa các activation về không, nên phương sai là 2/fan_in.

## Tips
type: tips
from: phases/03-deep-learning-core/13-debugging-neural-networks/docs/en.md, phases/03-deep-learning-core/06-optimizers/docs/en.md

- Chạy kiểm thử overfit một batch trước. Loss phải về gần không.
- Thử 3 tốc độ học cách nhau 10x trước khi bạn đổ lỗi cho bất cứ điều gì khác.
- Nếu bạn tinh chỉnh một siêu tham số, hãy tinh chỉnh tốc độ học.
- In kích thước tensor sau mỗi thao tác trong khi bạn gỡ lỗi.
- Kiểm tra rằng độ lớn gradient tương tự nhau giữa các lớp.
- Dùng `.to(device)` trên mô hình và dữ liệu.
