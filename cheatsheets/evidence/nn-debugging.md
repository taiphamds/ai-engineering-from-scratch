# Evidence: cheatsheets/nn-debugging.md

Abbreviations: L08 = phases/03-deep-learning-core/08-weight-initialization, L13 = phases/03-deep-learning-core/13-debugging-neural-networks, P12 = phases/00-setup-and-tooling/12-debugging-and-profiling, L45 = phases/19-capstone-projects/45-gradient-clipping-amp. d = docs/en.md. L13/c = L13/code/debug_neural_nets.py. P12/c = P12/code/debug_tools.py. L45/c = L45/code/main.py.

## Symptom, cause, first fix (troubleshooting, 8)
- Loss kẹt tại -log(1/num_classes), phân phối đồng đều, kiểm tra pipeline và các nhãn: L13/d:199
- Loss NaN sau vài bước, LR quá cao, giảm LR 10x: L13/d:200
- Loss NaN ngay lập tức, log(0) hoặc chia cho không, thêm epsilon: L13/d:201
- Loss dao động mạnh, LR quá cao hoặc batch quá nhỏ: L13/d:202
- Loss giảm rồi đi ngang, thêm giảm cosine hoặc step: L13/d:203
- Độ chính xác huấn luyện cao, độ chính xác kiểm thử thấp, overfitting, dropout, weight decay, nhiều dữ liệu hơn: L13/d:204
- Độ chính xác huấn luyện = độ chính xác kiểm thử = ngẫu nhiên, chạy overfit một batch: L13/d:205
- Các gradient đều bằng không, các ReLU chết hoặc đồ thị đã detach, LeakyReLU, `.requires_grad`: L13/d:207

## Common PyTorch bugs (troubleshooting, 8)
- Thiếu `optimizer.zero_grad()` trước `loss.backward()`: L13/d:186
- Thiếu `model.eval()`, thêm `torch.no_grad()`: L13/d:187
- Broadcasting âm thầm, in các shape: L13/d:188
- `RuntimeError: expected CUDA tensor`, `.to(device)` trên mô hình VÀ dữ liệu: L13/d:189
- Không detach, OOM, `.detach()` hoặc `with torch.no_grad()`: L13/d:190
- `RuntimeError: modified by in-place operation`, `x = x + 1`: L13/d:191
- Dữ liệu chưa chuẩn hóa, loss ngẫu nhiên, mean=0, std=1: L13/d:192
- Yêu cầu `Long`, nhận `Float`, `labels.long()`: L13/d:193

## Loss not decreasing: check in this order (flow, 7)
1. LR quá cao dao động hoặc bùng nổ, quá thấp hầu như không đổi: L13/d:39-42, 57
2. Ba mức cách nhau 10x, 1e-2, 1e-3, 1e-4: L13/d:57
3. Tất cả bằng không, các ReLU chết hoặc tiêu biến gradient: L13/d:43
4. NaN/Inf, bùng nổ gradient: L13/d:44
5. Các nhãn bị xáo trộn, độ chính xác ngẫu nhiên: L13/d:46
6. Lỗi tiền xử lý, mô hình học nhiễu: L13/d:47
7. Quá nhỏ underfitting, quá sâu khó tối ưu: L13/d:48-50

## Diagnostic functions (task-table, 8)
- `debug_print(name, tensor)`: P12/c:20, in shape, dtype, thiết bị, has_nan: P12/d:47-52
- `check_shapes(model, sample_input)`: P12/c:42
- `detect_nan(model, loss, step)`: P12/c:64, in gradient NaN và Inf: P12/d:261-271
- `check_devices(model, *tensors)`: P12/c:77
- `check_gradient_health(model)` norm tổng, > 100 lớn, == 0 bằng không: P12/c:85-97
- `overfit_one_batch(model, x_batch, y_batch, criterion, ...)`: L13/c:140
- `find_learning_rate(model, x_data, y_data, criterion, ...)`: L13/c:174-176
- `gradient_check(model, x, y, criterion, eps=1e-4)`: L13/c:235

## Hook a debugger into a model (annotated-code, 6 lines)
- `debugger1 = NetworkDebugger(model1)`: L13/c:307. Hook Linear, Conv2d, ReLU, LeakyReLU: L13/c:18
- `debugger1.record_loss(loss.item())` mỗi bước: L13/c:313
- `debugger1.print_report()` in các kiểm tra loss, activation và gradient: L13/c:316, 109-133
- `debugger1.remove_hooks()`: L13/c:317
- `with torch.autograd.detect_anomaly():` rồi `loss.backward()`: L13/d:610-613, 711

## Thresholds the checks use (defaults, 8)
- `fraction_zero` > 0.5: L13/c:73. LeakyReLU hoặc LR thấp hơn: L13/d:59
- `std` < 1e-6 sụp đổ: L13/c:81-83
- `abs_mean` < 1e-7 tiêu biến: L13/c:92-94
- `abs_mean` > 100 bùng nổ: L13/c:96-98
- tỷ lệ đầu/cuối > 100: L13/c:103-105
- `rel_diff` < 1e-5 đạt, > 1e-3 lỗi: L13/d:103, L13/c:288-293
- `final_loss` > 0.1 FAIL: L13/c:164
- `start_lr=1e-7`, `end_lr=10`: L13/c:175

## Initialization by activation (concepts, 8)
- Khởi tạo bằng không, các neuron giống hệt, 1 neuron hiệu dụng: L08/d:19, 112-114
- Var(z) = fan_in Var(w) Var(x): L08/d:48
- Xavier 2/(fan_in + fan_out) cho sigmoid và tanh: L08/d:62, 153
- Kaiming 2/fan_in cho ReLU, Leaky ReLU, GELU, Swish: L08/d:86, 154-155
- Điều chỉnh tỷ lệ residual 1/sqrt(2N): L08/d:105, 156
- N(0,1) bùng nổ tại lớp 5, N(0,0.01) tiêu biến tại lớp 10: L08/d:140-141
- Các độ lớn giữa 0.5 và 2.0: L08/d:158
- `nn.Linear(512, 256)` mặc định là Kaiming uniform: L08/d:342

## Clip and scale step order (architecture, 8 nodes, 7 edges)
- Truyền xuôi trong autocast, loss trong FP32: L45/d:29
- kiểm tra loss isfinite trước truyền ngược, bỏ qua: L45/d:55
- scaler.scale loss, truyền ngược các gradient FP16: L45/d:30-31, 23
- scaler.unscale optimizer: L45/d:32, 23
- Kiểm tra NaN hoặc Inf, bỏ qua, update giảm một nửa: L45/d:34-35
- clip_grad_norm_ về max_norm 1.0: L45/d:23, 36, 89
- scaler.step optimizer: L45/d:37
- scaler.update tăng gấp đôi hoặc giảm một nửa: L45/d:38

## One AMP training step (annotated-code, 13 lines)
- `zero_grad(set_to_none=True)`: L45/c:207
- autocast với device_type và amp_dtype: L45/c:209
- `torch.isfinite(loss).all().item()` bỏ qua không update: L45/c:213-215
- `scaler.scale(loss).backward()`: L45/c:224
- `scaler.unscale_(self.optimizer)`: L45/c:227, trước clip: L45/d:23
- `has_non_finite_grad` rồi `scaler.update()`: L45/c:229-231, giảm một nửa: L45/d:93
- `clip_global_l2_norm(...)`: L45/c:255
- `scaler.step`, `scaler.update()`: L45/c:257-258, mỗi bước: L45/d:93
- `get_scale()` được ghi log bên cạnh lr và norm: L45/c:267, L45/d:59

## Profile and inspect (command-table, 8)
- `python -m cProfile -s cumtime train.py`: P12/d:144-147
- `kernprof -l -v train.py` với `@profile`: P12/d:154, 161
- `python -m memory_profiler your_script.py`: P12/d:199
- `tracemalloc.take_snapshot()` sau `tracemalloc.start()`: P12/d:171-177, 405
- `torch.cuda.memory_summary()`: P12/d:207
- `tensorboard --logdir=runs`: P12/d:335
- `breakpoint()`, `p outputs.shape`, `c`, `q`: P12/d:59, 76, 80
- `python3 code/main.py`, ít nhất một hàng `SKIP`: L45/d:78, 81

## Numbers to watch (qa, 7)
- Scale tăng theo các lũy thừa của hai gần 2^17 hoặc 2^18: L45/d:59
- Cảnh báo tỷ lệ bỏ qua trên 5 phần trăm, cửa sổ 1,000 bước: L45/d:87
- Scale không bao giờ thay đổi, quên update khi bỏ qua: L45/d:93
- Tải dữ liệu 60%, `num_workers > 0`: P12/d:137
- OOM, giảm kích thước batch trước, `torch.cuda.empty_cache()`: P12/d:215-216
- Độ chính xác kiểm thử 99% là một lỗi: P12/d:276. Chia trước, tiền xử lý sau: L13/d:71
- Loss huấn luyện giảm, loss xác thực tăng, overfitting: P12/d:343

## Checklist before full training (tips, 7)
- Overfit một batch, dừng nếu thất bại: L13/d:659
- Tóm tắt mô hình, số tham số: L13/d:660
- Một lượt truyền xuôi, shape đầu ra: L13/d:661
- 5 epoch, loss giảm: L13/d:662
- Các thống kê activation và luồng gradient: L13/d:663-664
- 5 mẫu ngẫu nhiên với các nhãn: L13/d:665
- Ghi log loss, learning rate và các norm gradient: P12/d:377
