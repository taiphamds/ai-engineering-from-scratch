# Evidence: cheatsheets/optimizers-schedules.md

Abbreviations: L06 = phases/03-deep-learning-core/06-optimizers, L09 = phases/03-deep-learning-core/09-learning-rate-schedules, L44 = phases/19-capstone-projects/44-cosine-lr-warmup, L45 = phases/19-capstone-projects/45-gradient-clipping-amp, L46 = phases/19-capstone-projects/46-gradient-accumulation. d = docs/en.md, c = code/main.py.

## Optimizers side by side (defaults, 5 rows)
- SGD lr=0.01, một mức cho tất cả các trọng số, dao động qua một thung lũng: L06/c:6, L06/d:21-25
- SGDMomentum lr=0.01, beta=0.9, khoảng 10 gradient gần nhất, 3,000-5,000 bước so với 10,000: L06/c:15, L06/d:56, 60
- RMSProp chia cho RMS chạy, epsilon 1e-8: L06/d:77, 452, L06/c:29
- Adam lr=0.001, beta1=0.9, beta2=0.999, momentum cộng RMSProp cộng hiệu chỉnh độ chệch: L06/c:29, L06/d:453
- AdamW weight_decay=0.01, decay không được nhân tỷ lệ bởi hệ số thích nghi: L06/c:56, L06/d:121

## Update rules (concepts, 7)
- SGD: L06/d:37-38
- Momentum: L06/d:49-54
- RMSProp: L06/d:66-71
- Các moment Adam: L06/d:83-88
- Hiệu chỉnh độ chệch, ~10 bước đầu tiên: L06/d:92-99
- Bước Adam: L06/d:103-105
- Bước AdamW: L06/d:115-121

## Use each optimizer when (tips, 6)
- AdamW transformer lr=1e-4, wd=0.01-0.1: L06/d:168
- SGD + Momentum CNN lr=0.1, momentum=0.9, weight_decay=1e-4: L06/d:169, 426
- Adam GAN lr=2e-4, beta1=0.5: L06/d:170
- AdamW fine-tuning lr=2e-5, wd=0.01: L06/d:171
- AdamW lr=3e-4, wd=0.01 khi chưa biết: L06/d:172
- Thay đổi lr trước, rồi beta2: L06/d:107

## Schedules side by side (command-table, 8)
- constant_schedule, các mô hình nhỏ và gỡ lỗi: L09/c:5, L09/d:37
- step_decay_schedule, các lần giảm đột ngột làm loss tăng vọt: L09/c:9, L09/d:49
- cosine_schedule, mặc định an toàn cho ngân sách vừa phải: L09/c:13, L09/d:136
- warmup_cosine_schedule, ngân sách lớn: L09/c:19, L09/d:134
- one_cycle_schedule lr/25 đến lr/10000, ngân sách nhỏ: L09/c:28-34, L09/d:98-99, 135
- CosineWithWarmup ghim tại lr_min: L44/c:40-52, L44/d:53
- InverseSqrtWarmup lr_max * sqrt(warmup_steps / step): L44/c:270-273
- LinearWarmupConstant baseline ablation: L44/c:242-247

## Pick a schedule (flow, 5)
1. Không biết tổng số bước, LR hằng với giảm thủ công: L09/d:129-132
2. Ngân sách lớn, warmup cộng cosine, warmup 1-5%: L09/d:134, 138
3. Ngân sách vừa phải, cosine, lr_min = lr_max / 10: L09/d:136, 140
4. Ngân sách nhỏ, 1cycle, kiểm thử phạm vi LR: L09/d:135, 139
5. Fine-tuning Llama và GPT, get_cosine_schedule_with_warmup, 3-5%: L09/d:380-392

## Cosine with linear warmup (annotated-code, 11 lines)
- thân phương thức lr: L44/c:68-78
- bước số không có giá trị chính xác bằng không, sàn sau total_steps: L44/c:43-46, L44/d:53

## Clip and scale in one step (annotated-code, 13 lines)
- zero_grad(set_to_none=True): L45/c:207
- khối autocast và loss: L45/c:209-211
- kiểm tra tính hữu hạn của loss, không update(): L45/c:213-221
- scaler.scale(loss).backward(): L45/c:224
- scaler.unscale_, clip sau unscale: L45/c:227, L45/d:23
- has_non_finite_grad rồi scaler.update(), scaler giảm một nửa: L45/c:229-231, L45/d:93
- clip_global_l2_norm: L45/c:255
- scaler.step và scaler.update, tăng gấp đôi hoặc giảm một nửa: L45/c:257-258, L45/d:93

## Accumulate gradients (annotated-code, 7 lines)
- công thức accumulation_steps: L46/d:115
- vòng lặp chunks, chia cho n, truyền ngược, opt.step một lần: L46/d:54-57, 38-39
- các gradient cộng trong param.grad: L46/d:38
- no_sync_context cho các micro-batch không phải cuối cùng: L46/c:114-118

## Numbers to know (defaults, 8)
- Adam/AdamW lr 1e-4 đến 3e-4, fine-tuning 1e-5 đến 5e-5: L06/d:145-146
- Warmup 1-5%: L09/d:75. 1-3 phần trăm: L44/d:100
- lr_min 10 phần trăm của lr_max, giá trị không để huấn luyện chưa hoàn tất: L44/d:101
- Step decay gamma 0.1, step_size = 30: L09/d:47
- max_norm 1.0 mặc định cho huấn luyện mô hình ngôn ngữ: L45/d:89
- Hệ số scaling gần 2^17 hoặc 2^18: L45/d:59
- Cảnh báo tỷ lệ bỏ qua 5 phần trăm trên cửa sổ 1,000 bước: L45/d:87
- max_abs_diff < 1e-4: L46/d:88

## Troubleshooting (8)
- lr > 0.01, loss bùng nổ, các trọng số NaN; sửa bằng giảm lr, thêm warmup: L06/d:129, 133, L09/d:69
- lr < 0.00001, loss giảm chậm; quét lr_max trước: L06/d:131, 135, L44/d:99
- lr hằng dao động gần cực tiểu; giảm với cosine hoặc các bước: L09/d:19, 37, L06/d:139
- Loss thẳng đứng từ một batch, norm tăng vọt, clip về 1.0: L45/d:19
- Hệ số scaling không bao giờ thay đổi, thiếu update() khi bỏ qua: L45/d:93
- Bước optimizer lớn gấp 16 lần, chia cho accum_steps: L46/d:21, 38
- scheduler.step() trước optimizer.step(): L06/d:424
- Warmup như số đếm tuyệt đối không mở rộng theo quy mô: L44/d:100

## Questions (qa, 6)
- Warmup cho Adam, các ước lượng khởi tạo bằng không: L09/d:67-69
- AdamW cùng sự co lại theo tỷ lệ: L06/d:121
- SGD các cực tiểu phẳng hơn: L06/d:426
- 1cycle cần biết trước tổng số bước: L09/d:102
- Tăng gấp đôi accum_steps tăng gấp đôi thời gian thực: L46/d:76
- Autocast CPU mặc định BF16, không loss scaling: L45/d:51
