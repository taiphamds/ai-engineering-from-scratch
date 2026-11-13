---
id: nn-debugging
title: Debugging Neural Network Training
code: DN
subtitle: Tìm các lỗi huấn luyện âm thầm từ triệu chứng. Các kiểm tra, ngưỡng, quy tắc khởi tạo, thứ tự clipping và AMP, các profiler.
hue: 12
sources: phases/03-deep-learning-core/08-weight-initialization, phases/03-deep-learning-core/13-debugging-neural-networks, phases/00-setup-and-tooling/12-debugging-and-profiling, phases/19-capstone-projects/45-gradient-clipping-amp
source_hash: af3f0a481904da40
---

## Symptom, cause, first fix
type: troubleshooting
from: phases/03-deep-learning-core/13-debugging-neural-networks/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Loss kẹt tại -log(1/num_classes) | Mô hình dự đoán một phân phối đồng đều | Kiểm tra pipeline dữ liệu và các nhãn |
| Loss NaN sau vài bước | Learning rate quá cao | Giảm LR 10x |
| Loss NaN ngay lập tức | log(0) hoặc chia cho không | Thêm epsilon vào log và phép chia |
| Loss dao động mạnh | LR quá cao hoặc batch quá nhỏ | Giảm LR, tăng kích thước batch |
| Loss giảm, rồi đi ngang | LR quá cao cho giai đoạn fine-tuning | Thêm một lịch giảm cosine hoặc step |
| Độ chính xác huấn luyện cao, độ chính xác kiểm thử thấp | Overfitting | Thêm dropout, weight decay, nhiều dữ liệu hơn |
| Độ chính xác huấn luyện = độ chính xác kiểm thử = ngẫu nhiên | Mô hình không học được gì | Chạy kiểm thử overfit một batch |
| Các gradient đều bằng không | Các ReLU chết hoặc một đồ thị đã detach | Chuyển sang LeakyReLU, kiểm tra `.requires_grad` |

## Common PyTorch bugs
type: troubleshooting
from: phases/03-deep-learning-core/13-debugging-neural-networks/docs/en.md, phases/00-setup-and-tooling/12-debugging-and-profiling/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Loss dao động, các gradient tích lũy | Không có `optimizer.zero_grad()` | Gọi nó trước `loss.backward()` |
| Độ chính xác kiểm thử thay đổi giữa các lần chạy | Không có `model.eval()` tại thời điểm kiểm thử | Thêm `model.eval()` và `torch.no_grad()` |
| Các kết quả sai, không có lỗi | Broadcasting shape âm thầm | In các shape sau mỗi phép toán |
| `RuntimeError: expected CUDA tensor` | CPU và GPU không khớp | Sử dụng `.to(device)` trên mô hình VÀ dữ liệu |
| Đồ thị tăng mãi, OOM | Các tensor chưa được detach | Sử dụng `.detach()` hoặc `with torch.no_grad()` |
| `RuntimeError: modified by in-place operation` | Phép toán tại chỗ phá autograd | Thay `x += 1` bằng `x = x + 1` |
| Loss kẹt ở mức ngẫu nhiên | Các đầu vào chưa được chuẩn hóa | Chuẩn hóa các đầu vào về mean=0, std=1 |
| Cross-entropy yêu cầu `Long`, nhận `Float` | Các nhãn có dtype sai | Ép kiểu các nhãn: `labels.long()` |

## Loss not decreasing: check in this order
type: flow
from: phases/03-deep-learning-core/13-debugging-neural-networks/docs/en.md

1. **Learning rate**: quá cao, loss dao động hoặc bùng nổ. Quá thấp, loss hầu như không đổi.
2. **Learning rate**: thử 3 mức cách nhau 10x, ví dụ 1e-2, 1e-3, 1e-4.
3. **Các gradient**: tất cả bằng không nghĩa là các ReLU chết hoặc tiêu biến gradient.
4. **Các gradient**: NaN hoặc Inf nghĩa là bùng nổ gradient.
5. **Pipeline dữ liệu**: các nhãn bị xáo trộn cho độ chính xác ngẫu nhiên.
6. **Pipeline dữ liệu**: một lỗi tiền xử lý khiến mô hình học nhiễu.
7. **Kiến trúc**: quá nhỏ underfit. Quá sâu khó tối ưu.

## Diagnostic functions
type: task-table
from: phases/00-setup-and-tooling/12-debugging-and-profiling/code/debug_tools.py, phases/03-deep-learning-core/13-debugging-neural-networks/code/debug_neural_nets.py

| Tác vụ | Mã |
|---|---|
| Shape, dtype, thiết bị, NaN của một tensor | `debug_print(name, tensor)` |
| Ánh xạ shape mọi lớp | `check_shapes(model, sample_input)` |
| Tìm các gradient NaN hoặc Inf | `detect_nan(model, loss, step)` |
| Tìm các tensor trên một thiết bị khác | `check_devices(model, *tensors)` |
| Norm tổng, các gradient lớn hoặc bằng không | `check_gradient_health(model)` |
| Chứng minh vòng lặp có thể học | `overfit_one_batch(model, x_batch, y_batch, criterion)` |
| Quét learning rate | `find_learning_rate(model, x_data, y_data, criterion)` |
| So sánh backprop với sai phân hữu hạn | `gradient_check(model, x, y, criterion, eps=1e-4)` |

## Hook a debugger into a model
type: annotated-code
lang: python
from: phases/03-deep-learning-core/13-debugging-neural-networks/code/debug_neural_nets.py, phases/03-deep-learning-core/13-debugging-neural-networks/docs/en.md

```python
debugger1 = NetworkDebugger(model1)        # hooks Linear, Conv2d, ReLU, LeakyReLU
debugger1.record_loss(loss.item())          # call once per step
debugger1.print_report()                    # loss, activation, gradient checks
debugger1.remove_hooks()
with torch.autograd.detect_anomaly():       # built-in NaN and Inf detection
    loss.backward()
```

## Thresholds the checks use
type: defaults
from: phases/03-deep-learning-core/13-debugging-neural-networks/code/debug_neural_nets.py, phases/03-deep-learning-core/13-debugging-neural-networks/docs/en.md, phases/00-setup-and-tooling/12-debugging-and-profiling/code/debug_tools.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `fraction_zero` | > 0.5 | Các neuron chết. Sử dụng LeakyReLU hoặc LR thấp hơn |
| `std` activation | < 1e-6 | Các activation sụp đổ |
| `abs_mean` gradient | < 1e-7 | Tiêu biến gradient trong lớp đó |
| `abs_mean` gradient | > 100 | Bùng nổ gradient trong lớp đó |
| Tỷ lệ gradient đầu / cuối | > 100 | Tiêu biến gradient qua độ sâu |
| `rel_diff` | < 1e-5 | Kiểm tra gradient đạt. > 1e-3 là một lỗi |
| Overfit `final_loss` | > 0.1 | FAIL: mô hình hoặc vòng lặp bị hỏng |
| `start_lr` | 1e-7 | Bộ tìm LR quét lên đến `end_lr=10` |

## Initialization by activation
type: concepts
from: phases/03-deep-learning-core/08-weight-initialization/docs/en.md, phases/03-deep-learning-core/08-weight-initialization/code/main.py

- **Khởi tạo bằng không**: tất cả các neuron giữ nguyên giống hệt. Một neuron hiệu dụng cho bất kỳ độ rộng nào.
- **Quy tắc phương sai**: $\mathrm{Var}(z) = \text{fan}_{\text{in}} \cdot \mathrm{Var}(w) \cdot \mathrm{Var}(x)$
- **Xavier**: $\mathrm{Var}(w) = 2/(\text{fan}_{\text{in}} + \text{fan}_{\text{out}})$ cho sigmoid và tanh.
- **Kaiming**: $\mathrm{Var}(w) = 2/\text{fan}_{\text{in}}$ cho ReLU, Leaky ReLU, GELU và Swish.
- **Điều chỉnh tỷ lệ residual**: nhân tỷ lệ các lớp residual với $1/\sqrt{2N}$ cho $N$ lớp.
- **Ngẫu nhiên N(0,1)**: bùng nổ tại lớp 5. **N(0,0.01)**: tiêu biến tại lớp 10.
- **Kiểm tra**: độ lớn activation giữ trong khoảng 0.5 và 2.0 qua tất cả các lớp.
- **PyTorch**: `nn.Linear(512, 256)` mặc định là Kaiming uniform.

## Clip and scale step order
type: architecture
from: phases/19-capstone-projects/45-gradient-clipping-amp/docs/en.md

```arch
node | fwd | 1,1 | Forward in autocast | loss in FP32 | process
node | fin | 2,1 | isfinite loss? | no: skip step | process
node | bwd | 3,1 | scale(loss).backward | FP16 grads | gpu
node | uns | 4,1 | unscale_ optimizer | true gradients | process
node | nan | 4,2 | NaN or Inf grad? | yes: skip, update halves | process
node | clip | 3,2 | clip_grad_norm_ | max_norm 1.0 | process
node | step | 2,2 | scaler.step | optimizer step | process
node | upd | 1,2 | scaler.update | doubles or halves | store
edge | fwd | fin |
edge | fin | bwd | finite
edge | bwd | uns |
edge | uns | nan |
edge | nan | clip | clean
edge | clip | step |
edge | step | upd |
```

## One AMP training step
type: annotated-code
lang: python
from: phases/19-capstone-projects/45-gradient-clipping-amp/code/main.py, phases/19-capstone-projects/45-gradient-clipping-amp/docs/en.md

```python
self.optimizer.zero_grad(set_to_none=True)
with torch.amp.autocast(device_type=self.device_type, dtype=self.amp_dtype):
    loss = self._loss_fn(self.model(inputs), targets)
if not torch.isfinite(loss).all().item():   # skip, no scaler.update()
    ...
self.scaler.scale(loss).backward()
self.scaler.unscale_(self.optimizer)        # before the clip
if has_non_finite_grad(self.model.parameters()):
    self.scaler.update()                    # halves the scale
pre_clip, post_clip = clip_global_l2_norm(list(self.model.parameters()), self.max_norm)
self.scaler.step(self.optimizer)
self.scaler.update()                        # every step
scale = self.scaler.get_scale()             # log next to lr and norm
```

## Profile and inspect
type: command-table
from: phases/00-setup-and-tooling/12-debugging-and-profiling/docs/en.md, phases/19-capstone-projects/45-gradient-clipping-amp/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `python -m cProfile -s cumtime train.py` | Mọi lần gọi hàm, sắp xếp theo thời gian tích lũy |
| `kernprof -l -v train.py` | Thời gian từng dòng cho các hàm `@profile` |
| `python -m memory_profiler your_script.py` | Sử dụng bộ nhớ từng dòng |
| `tracemalloc.take_snapshot()` | Bộ nhớ CPU theo dòng sau `tracemalloc.start()` |
| `torch.cuda.memory_summary()` | Bộ nhớ GPU đã cấp phát và cache |
| `tensorboard --logdir=runs` | Các đường cong loss, histogram trọng số và gradient |
| `breakpoint()` | Dừng trong pdb. `p outputs.shape`, `c` tiếp tục, `q` thoát |
| `python3 code/main.py` | Bản demo clip và AMP. Ít nhất một hàng là một `SKIP` |

## Numbers to watch
type: qa
from: phases/19-capstone-projects/45-gradient-clipping-amp/docs/en.md, phases/00-setup-and-tooling/12-debugging-and-profiling/docs/en.md, phases/03-deep-learning-core/13-debugging-neural-networks/docs/en.md

- **Scale của GradScaler khỏe mạnh làm gì?** Nó tăng theo các lũy thừa của hai đến gần `2^17` hoặc `2^18`.
- **Khi nào tỷ lệ bỏ qua là một cảnh báo?** Trên 5 phần trăm trên một cửa sổ cuộn 1,000 bước.
- **Scale không bao giờ thay đổi?** Đường bỏ qua quên `scaler.update()`.
- **Tải dữ liệu chiếm 60% thời gian?** Đặt `num_workers > 0` trong DataLoader.
- **Hết bộ nhớ?** Giảm kích thước batch trước. Rồi sử dụng `torch.cuda.empty_cache()`.
- **Độ chính xác kiểm thử là 99%?** Kiểm tra rò rỉ dữ liệu. Chia trước, tiền xử lý sau.
- **Loss huấn luyện giảm và loss xác thực tăng?** Mô hình overfit.

## Checklist before full training
type: tips
from: phases/03-deep-learning-core/13-debugging-neural-networks/docs/en.md, phases/00-setup-and-tooling/12-debugging-and-profiling/docs/en.md

- Chạy kiểm thử overfit một batch. Nếu nó thất bại, dừng.
- In tóm tắt mô hình. Xác minh số tham số.
- Chạy một lượt truyền xuôi với dữ liệu ngẫu nhiên. Kiểm tra shape đầu ra.
- Huấn luyện trong 5 epoch. Xác minh rằng loss giảm.
- Kiểm tra các thống kê activation và luồng gradient.
- In 5 mẫu ngẫu nhiên với các nhãn.
- Ghi log loss, learning rate và các norm gradient trong quá trình huấn luyện.
