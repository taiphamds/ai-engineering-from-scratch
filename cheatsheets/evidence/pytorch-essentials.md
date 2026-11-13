# Evidence: cheatsheets/pytorch-essentials.md

Abbreviations: P = phases/03-deep-learning-core/11-intro-to-pytorch/docs/en.md, D = phases/03-deep-learning-core/13-debugging-neural-networks/docs/en.md, G = phases/00-setup-and-tooling/03-gpu-setup-and-cloud/docs/en.md, X = phases/00-setup-and-tooling/12-debugging-and-profiling/docs/en.md.

## Tasks (task-table, 8)
- device = torch.device("cuda" if ... else "cpu"): P:67, 245, G:94
- torch.randn(3, 4, device=device): P:68
- model = model.to(device): P:246, di chuyển đệ quy P:249
- sum(p.numel() for p in model.parameters()): P:429
- torch.save(model.state_dict(), "model.pt"): P:475
- model.load_state_dict(torch.load("model.pt", weights_only=True)): P:478
- model.eval() rồi torch.no_grad(): P:385-390, 402
- torch.cuda.get_device_name(0): G:66, 86

## Training step (flow, 7)
1. DataLoader trả ra batch: P:192, 206
2. inputs.to(device), targets.to(device): P:207
3. optimizer.zero_grad(): P:208
4. outputs = model(inputs): P:209
5. criterion(outputs, targets): P:210
6. loss.backward() phát lại băng theo chiều ngược: P:103, 211
7. optimizer.step(): P:212

## Training pipeline (architecture, 6 nodes)
- Dataset __len__, __getitem__: P:219
- DataLoader batch, shuffle, workers: P:219, 235
- nn.Module forward(), parameters(): P:27, 121, 140
- Hàm loss các logit và mục tiêu: P:164, 194
- Autograd loss.backward(): P:88, 103, 195
- Optimizer step(), zero_grad(): P:196-197
- các cạnh: trình tự P:186-198

## Train and evaluate (annotated-code, 14 lines)
- nn.CrossEntropyLoss(), các logit thô: P:426, 169
- torch.optim.Adam(model.parameters(), lr=1e-3): P:427
- các dòng vòng lặp: P:204-212
- model.eval() / torch.no_grad() / outputs = model(images): P:386, 390, 393
- chế độ huấn luyện cho dropout và batch norm: D:187

## Data and mixed precision (annotated-code, 14 lines)
- MNISTDataset __len__ / __getitem__: P:224-233
- DataLoader(dataset, batch_size=64, shuffle=True, num_workers=4): P:235
- GradScaler từ torch.amp, autocast(device_type="cuda"), scaler.scale/step/update, zero_grad: P:258-268
- truyền xuôi float16: P:255

## Tensor ops (command-table, 8)
- x.view(2, 12), liên tục: P:79
- x.reshape(6, 4), luôn hoạt động: P:80
- x.permute(2, 0, 1): P:81
- x.unsqueeze(0), (1, 2, 3, 4): P:82
- x.squeeze(), loại bỏ các chiều kích thước 1: P:83
- x.to("cuda") / x.cpu(): P:69-70
- .detach(): D:190
- labels.long(): D:193

## Modules (command-table, 8)
- nn.Linear(in, out), Wx + b, in*out + out: P:146
- nn.Conv2d(in_ch, out_ch, k), tích chập 2D: P:147
- nn.BatchNorm1d(features), 2 * features: P:148
- nn.LayerNorm(dim), 2 * dim: P:153
- nn.Dropout(p), 0 tham số: P:149
- nn.ReLU(): P:150
- nn.Embedding(vocab, dim), vocab * dim: P:152
- nn.Sequential chạy các mô-đun theo thứ tự: P:343-351, 462

## Defaults and numbers (defaults, 8)
- float32 huấn luyện mặc định: P:59
- bfloat16 huấn luyện LLM, phạm vi float32: P:61
- Adam 1e-3: P:176, D:57
- SGD 1e-2 hoặc 1e-1: D:57
- batch_size 64: P:235, 419
- num_workers 4: P:235, 238
- Dropout 0.2: P:346, 349
- fp16 byte mỗi tham số 2, khoảng dự phòng: G:139

## Key concepts (concepts, 8)
- Tensor shape, dtype, thiết bị: P:43
- quy tắc cùng thiết bị: P:73
- băng Autograd: P:88, 103
- lá requires_grad=True: P:115
- tích lũy, zero_grad: P:116
- đăng ký nn.Parameter trong __init__, parameters(): P:140
- state_dict có thể chuyển: P:482, 523
- độ chính xác hỗn hợp float16 cộng các trọng số chính float32: P:255, 527

## Troubleshooting (troubleshooting, 8)
- RuntimeError: expected CUDA tensor, .to(device): D:189
- RuntimeError: modified by in-place operation, x += 1: D:191
- không có zero_grad, loss dao động: D:186
- không có model.eval(), độ chính xác kiểm thử thay đổi: D:187
- OOM, đồ thị chưa được giải phóng, detach hoặc no_grad: D:190, 208
- các nhãn Float, labels.long(): D:193
- softmax vào CrossEntropyLoss, các gradient sai âm thầm: P:169
- NaN từ bùng nổ gradient, clip_grad_norm_ hoặc LR thấp hơn: D:63

## Debug probes (task-table, 4)
- torch.autograd.detect_anomaly(): D:610
- torch.isnan(loss): X:67, 262
- clip_grad_norm_(model.parameters(), float("inf")) như bộ đọc norm gradient: D:632
- torch.cuda.memory_allocated() / 1e9: X:209

## Tips (tips, 6)
- overfit một batch trước: D:659, 700
- 3 learning rate cách nhau 10x: D:57
- in các shape, broadcasting âm thầm: D:188
- chuẩn hóa trung bình 0 độ lệch chuẩn 1: D:192
- loss tại -log(1/num_classes) nghĩa là đồng đều: D:199
- num_workers có thể tăng gấp đôi tốc độ trên dữ liệu phụ thuộc đĩa: P:238
