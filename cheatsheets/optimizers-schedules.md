---
id: optimizers-schedules
title: Optimizers and Learning Rate Schedules
code: OL
subtitle: Chọn SGD, Adam hoặc AdamW, định hình learning rate, rồi clip, scale và tích lũy các gradient an toàn.
hue: 28
sources: phases/03-deep-learning-core/06-optimizers, phases/03-deep-learning-core/09-learning-rate-schedules, phases/19-capstone-projects/44-cosine-lr-warmup, phases/19-capstone-projects/45-gradient-clipping-amp, phases/19-capstone-projects/46-gradient-accumulation
source_hash: 6af6a467fef2cb6e
---

## Optimizers side by side
type: comparison
span: 2
from: phases/03-deep-learning-core/06-optimizers/docs/en.md, phases/03-deep-learning-core/06-optimizers/code/main.py

| Optimizer | Các giá trị mặc định | Hành vi |
|---|---|---|
| `SGD` | `lr=0.01` | Một mức cho tất cả các trọng số. Dao động qua một thung lũng |
| `SGDMomentum` | `lr=0.01, beta=0.9` | Giữ khoảng 10 gradient gần nhất. 3,000-5,000 bước, không phải 10,000 |
| RMSProp | `epsilon=1e-8` | Chia mỗi gradient cho RMS chạy |
| `Adam` | `lr=0.001, beta1=0.9, beta2=0.999` | Momentum cộng RMSProp cộng hiệu chỉnh độ chệch |
| `AdamW` | `weight_decay=0.01` | Giống Adam. Decay không được nhân tỷ lệ bởi hệ số thích nghi |

## Update rules
type: concepts
from: phases/03-deep-learning-core/06-optimizers/docs/en.md

- **SGD**: $w = w - \text{lr} \cdot g$
- **Momentum**: $m_t = \beta m_{t-1} + g$, rồi $w = w - \text{lr} \cdot m_t$
- **RMSProp**: $s_t = \beta s_{t-1} + (1 - \beta) g^2$, bước $\text{lr} \cdot g / (\sqrt{s_t} + \epsilon)$
- **Các moment Adam**: $m_t = \beta_1 m_{t-1} + (1 - \beta_1) g$ và $v_t = \beta_2 v_{t-1} + (1 - \beta_2) g^2$
- **Hiệu chỉnh độ chệch**: $\hat{m} = m_t / (1 - \beta_1^t)$. Nó quan trọng cho ~10 bước đầu tiên.
- **Bước Adam**: $w = w - \text{lr} \cdot \hat{m} / (\sqrt{\hat{v}} + \epsilon)$
- **Bước AdamW**: bước Adam, rồi $- \text{lr} \cdot \lambda w$ trên các trọng số.

## Use each optimizer when
type: tips
from: phases/03-deep-learning-core/06-optimizers/docs/en.md

- Sử dụng AdamW cho một transformer hoặc LLM: lr=1e-4, wd=0.01-0.1.
- Sử dụng SGD + Momentum cho một CNN hoặc ResNet: lr=0.1, momentum=0.9, weight_decay=1e-4.
- Sử dụng Adam cho một GAN: lr=2e-4, beta1=0.5.
- Sử dụng AdamW cho fine-tuning: lr=2e-5, wd=0.01.
- Sử dụng AdamW với lr=3e-4, wd=0.01 khi bạn chưa biết.
- Khi các giá trị mặc định thất bại, thay đổi lr trước. Rồi $\beta_2$. Gần như không bao giờ thay đổi $\beta_1$ hoặc $\epsilon$.

## Schedules side by side
type: command-table
span: 2
from: phases/03-deep-learning-core/09-learning-rate-schedules/docs/en.md, phases/03-deep-learning-core/09-learning-rate-schedules/code/main.py, phases/19-capstone-projects/44-cosine-lr-warmup/code/main.py

| Lệnh | Chức năng |
|---|---|
| `constant_schedule(step, lr=0.01)` | Cùng mức mỗi bước. Sử dụng nó cho các mô hình nhỏ và gỡ lỗi |
| `step_decay_schedule(step, lr=0.1, step_size=100, gamma=0.1)` | Giảm lr theo gamma tại các bước cố định. Các lần giảm đột ngột có thể làm loss tăng vọt |
| `cosine_schedule(step, lr=0.01, total_steps=1000, lr_min=1e-5)` | Cosine từ lr đến lr_min. Mặc định an toàn cho một ngân sách vừa phải |
| `warmup_cosine_schedule(step, lr=0.01, total_steps=1000, warmup_steps=100, lr_min=1e-5)` | Tăng tuyến tính, rồi cosine. Sử dụng nó cho một ngân sách lớn |
| `one_cycle_schedule(step, lr=0.01, total_steps=1000)` | Tăng từ lr/25, rồi giảm về lr/10000. Sử dụng nó cho một ngân sách nhỏ |
| `CosineWithWarmup(warmup_steps, total_steps, lr_max, lr_min)` | Warmup cộng cosine với các ranh giới được kiểm tra. Ghim tại `lr_min` |
| `InverseSqrtWarmup(warmup_steps, lr_max)` | Warmup tuyến tính, rồi `lr_max * sqrt(warmup_steps / step)` |
| `LinearWarmupConstant(warmup_steps, lr_max)` | Warmup tuyến tính, rồi một `lr_max` phẳng. Một baseline ablation |

## Pick a schedule
type: flow
from: phases/03-deep-learning-core/09-learning-rate-schedules/docs/en.md

1. **Không biết tổng số bước**: sử dụng LR hằng với giảm thủ công.
2. **Ngân sách lớn, nhiều ngày hoặc tuần**: sử dụng warmup cộng giảm cosine. Warmup = 1-5% số bước.
3. **Ngân sách vừa phải**: sử dụng cosine annealing. Đặt lr_min = lr_max / 10.
4. **Ngân sách nhỏ, nhiều giờ**: sử dụng 1cycle. Tìm lr_max với kiểm thử phạm vi LR.
5. **Fine-tuning một mô hình Llama hoặc GPT**: sử dụng `get_cosine_schedule_with_warmup` với warmup = 3-5% tổng số bước.

## Cosine with linear warmup
type: annotated-code
lang: python
from: phases/19-capstone-projects/44-cosine-lr-warmup/code/main.py

```python
def lr(self, step: int) -> float:
    if step < 0:
        raise ValueError(f"step must be non-negative, got {step}")
    if self.warmup_steps > 0 and step <= self.warmup_steps:
        return self.lr_max * (step / self.warmup_steps)   # 0 at step 0
    if step >= self.total_steps:
        return self.lr_min                                 # floor, no extrapolation
    decay_span = max(1, self.total_steps - self.warmup_steps)
    progress = (step - self.warmup_steps) / decay_span
    cosine = 0.5 * (1.0 + math.cos(math.pi * progress))
    return self.lr_min + (self.lr_max - self.lr_min) * cosine
```

## Clip and scale in one step
type: annotated-code
lang: python
from: phases/19-capstone-projects/45-gradient-clipping-amp/code/main.py, phases/19-capstone-projects/45-gradient-clipping-amp/docs/en.md

```python
self.optimizer.zero_grad(set_to_none=True)
with torch.amp.autocast(device_type=self.device_type, dtype=self.amp_dtype):
    predictions = self.model(inputs)
    loss = self._loss_fn(predictions, targets)
if not torch.isfinite(loss).all().item():   # skip, do not call update()
    return self._record_skip(...)
self.scaler.scale(loss).backward()
self.scaler.unscale_(self.optimizer)        # clip after unscale
if has_non_finite_grad(self.model.parameters()):
    self.scaler.update()                     # skip, the scaler halves
pre_clip, post_clip = clip_global_l2_norm(list(self.model.parameters()), self.max_norm)
self.scaler.step(self.optimizer)
self.scaler.update()                         # doubles or halves the factor
```

## Accumulate gradients
type: annotated-code
lang: python
from: phases/19-capstone-projects/46-gradient-accumulation/docs/en.md, phases/19-capstone-projects/46-gradient-accumulation/code/main.py

```python
accumulation_steps = effective_batch // (micro_batch * world_size)
for x, y in chunks(x_full, y_full, n):    # n micro-batches
    scaled = criterion(model(x), y) / n     # divide before backward
    scaled.backward()                       # grads sum in param.grad
opt.step()                                  # once per effective batch
with no_sync_context(model):                # all micro-batches but the last
    loss.backward()
```

## Numbers to know
type: defaults
from: phases/03-deep-learning-core/06-optimizers/docs/en.md, phases/03-deep-learning-core/09-learning-rate-schedules/docs/en.md, phases/19-capstone-projects/44-cosine-lr-warmup/docs/en.md, phases/19-capstone-projects/45-gradient-clipping-amp/docs/en.md, phases/19-capstone-projects/46-gradient-accumulation/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Adam/AdamW lr | 1e-4 đến 3e-4 | Fine-tuning sử dụng 1e-5 đến 5e-5 |
| Warmup | 1-5% | Bài học 44 nói 1-3 phần trăm tổng số bước |
| `lr_min` | 10 phần trăm | Của `lr_max`. Giá trị không để huấn luyện chưa hoàn tất |
| Step decay | $\gamma = 0.1$ | step_size = 30 giảm lr 10x mỗi 30 epoch |
| `max_norm` | 1.0 | Mặc định cho huấn luyện mô hình ngôn ngữ |
| Hệ số scaling | `2^17` | Một lần chạy khỏe mạnh bão hòa gần `2^17` hoặc `2^18` |
| Cảnh báo tỷ lệ bỏ qua | 5 phần trăm | Trên một cửa sổ cuộn 1,000 bước |
| Kiểm tra tích lũy | `max_abs_diff < 1e-4` | Batch đầy đủ đối chiếu với các micro-batch |

## Troubleshooting
type: troubleshooting
from: phases/03-deep-learning-core/06-optimizers/docs/en.md, phases/03-deep-learning-core/09-learning-rate-schedules/docs/en.md, phases/19-capstone-projects/44-cosine-lr-warmup/docs/en.md, phases/19-capstone-projects/45-gradient-clipping-amp/docs/en.md, phases/19-capstone-projects/46-gradient-accumulation/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Loss bùng nổ, các trọng số NaN | lr quá cao (lr > 0.01) | Giảm lr. Thêm warmup |
| Loss giảm chậm | lr quá thấp (lr < 0.00001) | Tăng lr. Quét `lr_max` trước |
| Loss dao động gần một cực tiểu | lr hằng quá lớn về cuối | Giảm với cosine hoặc các bước |
| Loss đi thẳng đứng trên một batch | Norm gradient tăng vọt | Clip norm L2 toàn cục về 1.0 |
| Hệ số scaling không bao giờ thay đổi | Không có `update()` trên đường bỏ qua | Gọi `scaler.update()` mỗi bước |
| Bước optimizer lớn gấp 16 lần | Loss được cộng trên các micro-batch | Chia mỗi loss cho `accum_steps` |
| Các lỗi lịch tinh vi | `scheduler.step()` trước | Gọi `optimizer.step()` trước |
| Warmup dài không mở rộng theo quy mô | Warmup đặt như một số đếm tuyệt đối | Đặt warmup như một phần của tổng số bước |

## Questions
type: qa
from: phases/03-deep-learning-core/06-optimizers/docs/en.md, phases/03-deep-learning-core/09-learning-rate-schedules/docs/en.md, phases/19-capstone-projects/45-gradient-clipping-amp/docs/en.md, phases/19-capstone-projects/46-gradient-accumulation/docs/en.md

- **Tại sao warmup cho Adam?** Các ước lượng moment của nó bắt đầu tại không. Các bước đầu sử dụng các thống kê tệ.
- **Tại sao AdamW thay vì Adam cộng L2?** Mọi tham số nhận cùng sự co lại theo tỷ lệ.
- **Tại sao SGD cho CNN?** SGD tìm các cực tiểu phẳng hơn. Chúng thường khái quát hóa tốt hơn.
- **1cycle cần gì?** Tổng số bước được biết trước.
- **Tích lũy có tiết kiệm thời gian không?** Không. Tăng gấp đôi `accum_steps` tăng gấp đôi thời gian thực mỗi bước optimizer.
- **Autocast CPU có cần loss scaling không?** Không. Autocast CPU mặc định sử dụng BF16.
