# Evidence: cheatsheets/deep-learning-training.md

Abbreviations: L03 = phases/03-deep-learning-core/03-backpropagation/docs/en.md, L06 = phases/03-deep-learning-core/06-optimizers/docs/en.md, L07 = phases/03-deep-learning-core/07-regularization/docs/en.md, L08 = phases/03-deep-learning-core/08-weight-initialization/docs/en.md, L09 = phases/03-deep-learning-core/09-learning-rate-schedules/docs/en.md, L13 = phases/03-deep-learning-core/13-debugging-neural-networks/docs/en.md.

## One AdamW step (architecture, 8 nodes)
- Nút loss, đầu ra lan truyền xuôi: L06:417
- nút loss.backward(): L06:418
- clip_grad_norm_ max_norm=1.0: L06:419, L06:458
- moment thứ nhất m_t, trung bình, beta1 0.9: L06:85, L06:107
- moment thứ hai v_t, phương sai, beta2 0.999: L06:86, L06:107
- hiệu chỉnh độ chệch 1 - beta^t: L06:92-95, L06:455
- cập nhật Adam lr · m̂ / (√v̂ + ε): L06:103-104
- suy giảm tách rời lr · λ · w, cạnh AdamW: L06:115-120

## The training step (flow, 7)
- 1 zero_grad: L06:415
- 2 lan truyền xuôi: L06:416
- 3 loss: L06:417
- 4 backward: L06:418
- 5 cắt, tùy chọn: L06:419, L06:424
- 6 step: L06:420
- 7 scheduler.step() sau optimizer.step(): L06:421, L06:424

## Training loop with AdamW and cosine (annotated-code, 13 lines)
- AdamW lr=3e-4 weight_decay=0.01: L06:410
- CosineAnnealingLR T_max=100: L06:412
- thân vòng lặp zero_grad, forward, cross_entropy, backward, clip, step, scheduler.step: L06:414-421
- get_cosine_schedule_with_warmup num_warmup_steps=2000 num_training_steps=100000, HuggingFace: L09:380-389 (các đối số được nối vào một dòng)

## Key formulas (concepts, 8)
- quy tắc dây chuyền: L03:29
- các moment Adam: L06:85-86
- hiệu chỉnh độ chệch: L06:94-95
- cập nhật AdamW: L06:118
- suy giảm cosine: L09:56
- warmup tuyến tính: L09:72
- phương sai Kaiming và Xavier: L08:62, L08:86
- inverted dropout trong huấn luyện: L07:58

## Pick by situation (command-table, 8)
- Transformer AdamW lr=1e-4 wd=0.01-0.1: L06:168
- CNN SGD + Momentum lr=0.1 momentum=0.9: L06:169
- GAN Adam lr=2e-4 beta1=0.5: L06:170
- Fine-tuning AdamW lr=2e-5 wd=0.01: L06:171
- chưa chắc chắn AdamW lr=3e-4 wd=0.01: L06:172
- sigmoid hoặc tanh Xavier: L08:153
- ReLU, GELU, Swish Kaiming: L08:154-155
- residual transformer 1/sqrt(2N): L08:156

## Init, norm and regularization in code (task-table, 8)
- kaiming_normal_: L08:337
- xavier_uniform_: L08:333
- BatchNorm1d(256): L07:458
- LayerNorm(d_model): L07:484
- Dropout(0.3): L07:460
- CosineAnnealingLR T_max=1000 eta_min=1e-5: L09:373
- detect_anomaly: L13:610
- clip_grad_norm_ với float("inf") để đo: L13:632

## Optimizer defaults (defaults, 8)
- Adam lr 0.001, thay đổi lr trước: L06:107
- beta1 0.9, gần như không bao giờ thay đổi: L06:107
- beta2 0.999, thay đổi thứ hai: L06:107
- epsilon 1e-8: L06:107 (10^{-8}), L06:216 (epsilon=1e-8)
- AdamW weight_decay 0.01, không được đổi tỷ lệ theo tốc độ thích nghi: L06:121, L06:246
- SGD momentum 0.9, 10 gradient cuối: L06:56, L06:426
- weight decay của SGD 1e-4 trên các CNN, bậc thang hoặc cosine: L06:426
- cắt max_norm 1.0: L06:419

## Regularization and schedule defaults (defaults, 8)
- dropout các transformer 0.1: L07:65, L07:501
- dropout các MLP 0.5: L07:50, L07:65
- BatchNorm momentum 0.1, 90% cũ 10% mới: L07:104, L07:258
- BatchNorm eps 1e-5: L07:258
- tỷ phần warmup 3-5%: L09:392
- ngưỡng sàn cosine eta_min 1e-5: L09:373
- hệ số suy giảm bậc thang 0.1: L09:419
- log clamp eps 1e-7: L13:81

## Troubleshooting (8)
- loss kẹt ở -log(1/num_classes): L13:199
- loss NaN sau một vài bước, giảm lr 10x: L13:200
- loss NaN ngay lập tức, log(0), chặn [eps, 1-eps]: L13:81, L13:201
- loss dao động, zero_grad trước backward: L13:186
- độ chính xác kiểm thử thay đổi, model.eval() và torch.no_grad(): L13:187
- huấn luyện cao kiểm thử thấp, overfitting: L13:204
- các gradient đều bằng không, LeakyReLU, .requires_grad: L13:207
- các lớp đầu ngừng học, đạo hàm sigmoid 0.25: L03:87, L03:91; khắc phục bằng ReLU hoặc GELU với Kaiming: L08:154-155

## Glossary (8)
- SGD: L06:450
- AdamW: L06:454
- BatchNorm trên mini-batch: L07:95, L07:104
- LayerNorm mỗi mẫu: L07:123
- RMSNorm: L07:129 (LayerNorm không có phép trừ trung bình)
- 1cycle: L09:420
- SGDR: L09:407
- kiểm thử khoảng LR: L09:421

## Questions (5)
- AdamW so với Adam cộng L2: L06:111-121
- warmup: L09:66-69
- hiệu chỉnh độ chệch 0.1 lần gradient: L06:90
- LayerNorm trong các transformer: L07:123
- Kaiming cho ReLU, 2/fan_in: L08:372, L08:154

## Tips (6)
- overfit một batch, loss gần không: L13:151
- 3 tốc độ học cách nhau 10x: L13:57
- tinh chỉnh tốc độ học: L06:142
- in các kích thước sau mỗi thao tác: L13:188
- độ lớn gradient tương tự nhau giữa các lớp: L13:131
- .to(device) trên mô hình và dữ liệu: L13:189
