---
id: pytorch-essentials
title: PyTorch Essentials
code: PT
subtitle: Tensor, autograd, nn.Module, vòng lặp huấn luyện, DataLoader và các thiết bị, từ các bài học.
hue: 60
sources: phases/03-deep-learning-core/11-intro-to-pytorch, phases/03-deep-learning-core/13-debugging-neural-networks, phases/00-setup-and-tooling/03-gpu-setup-and-cloud, phases/00-setup-and-tooling/12-debugging-and-profiling
source_hash: 37c75e06555d8bf9
---

## Tasks
type: task-table
from: phases/03-deep-learning-core/11-intro-to-pytorch/docs/en.md, phases/00-setup-and-tooling/03-gpu-setup-and-cloud/docs/en.md

| Tác vụ | Mã |
|---|---|
| Chọn một thiết bị | `device = torch.device("cuda" if torch.cuda.is_available() else "cpu")` |
| Tạo một tensor trên nó | `x = torch.randn(3, 4, device=device)` |
| Di chuyển mô hình và batch | `model = model.to(device)` |
| Đếm các tham số | `sum(p.numel() for p in model.parameters())` |
| Lưu các trọng số | `torch.save(model.state_dict(), "model.pt")` |
| Tải các trọng số | `model.load_state_dict(torch.load("model.pt", weights_only=True))` |
| Đánh giá không có đồ thị | `model.eval()` rồi `with torch.no_grad():` |
| Kiểm tra GPU | `torch.cuda.get_device_name(0)` |

## Training step
type: flow
from: phases/03-deep-learning-core/11-intro-to-pytorch/docs/en.md

1. **DataLoader**: trả ra một batch đầu vào và mục tiêu.
2. **Thiết bị**: `inputs.to(device), targets.to(device)` di chuyển batch.
3. **Optimizer**: `optimizer.zero_grad()` xóa các gradient cũ.
4. **Mô hình**: `outputs = model(inputs)` chạy lượt truyền xuôi.
5. **Hàm loss**: `criterion(outputs, targets)` cho một giá trị vô hướng.
6. **Autograd**: `loss.backward()` phát lại băng theo chiều ngược.
7. **Optimizer**: `optimizer.step()` cập nhật các tham số.

## Training pipeline
type: architecture
from: phases/03-deep-learning-core/11-intro-to-pytorch/docs/en.md

```arch
node | ds | 1,1 | Dataset | __len__, __getitem__
node | dl | 2,1 | DataLoader | batch, shuffle, workers
node | model | 3,1 | nn.Module | forward(), parameters()
node | loss | 3,2 | Loss fn | logits and targets
node | tape | 2,2 | Autograd | loss.backward()
node | opt | 1,2 | Optimizer | step(), zero_grad()
edge | ds | dl | samples
edge | dl | model | batch
edge | model | loss | outputs
edge | loss | tape | backward
edge | tape | opt | grads
edge | opt | model | update
```

## Train and evaluate
type: annotated-code
lang: python
from: phases/03-deep-learning-core/11-intro-to-pytorch/docs/en.md

```python
criterion = nn.CrossEntropyLoss()                 # takes raw logits
optimizer = torch.optim.Adam(model.parameters(), lr=1e-3)
for epoch in range(num_epochs):
    model.train()                                 # dropout and batch norm on
    for inputs, targets in train_loader:
        inputs, targets = inputs.to(device), targets.to(device)
        optimizer.zero_grad()                     # gradients accumulate
        outputs = model(inputs)                   # forward pass
        loss = criterion(outputs, targets)
        loss.backward()                           # compute gradients
        optimizer.step()                          # update weights
model.eval()                                      # eval mode for test
with torch.no_grad():                             # no graph, less memory
    outputs = model(images)
```

## Data and mixed precision
type: annotated-code
lang: python
from: phases/03-deep-learning-core/11-intro-to-pytorch/docs/en.md

```python
class MNISTDataset(Dataset):
    def __len__(self):
        return len(self.labels)                   # number of samples
    def __getitem__(self, idx):
        return self.images[idx], self.labels[idx] # one sample
loader = DataLoader(dataset, batch_size=64, shuffle=True, num_workers=4)
scaler = GradScaler()                             # from torch.amp
for inputs, targets in loader:
    with autocast(device_type="cuda"):            # float16 forward
        outputs = model(inputs)
        loss = criterion(outputs, targets)
    scaler.scale(loss).backward()                 # scaled backward
    scaler.step(optimizer)
    scaler.update()
    optimizer.zero_grad()
```

## Tensor ops
type: command-table
from: phases/03-deep-learning-core/11-intro-to-pytorch/docs/en.md, phases/03-deep-learning-core/13-debugging-neural-networks/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `x.view(2, 12)` | Đổi shape. Tensor phải liên tục |
| `x.reshape(6, 4)` | Đổi shape. Luôn hoạt động |
| `x.permute(2, 0, 1)` | Sắp xếp lại các chiều |
| `x.unsqueeze(0)` | Thêm một chiều, `(1, 2, 3, 4)` |
| `x.squeeze()` | Loại bỏ các chiều kích thước 1 |
| `x.to("cuda")` / `x.cpu()` | Di chuyển tensor giữa các thiết bị |
| `.detach()` | Cắt tensor khỏi đồ thị |
| `labels.long()` | Ép kiểu các nhãn cho cross-entropy |

## Modules
type: command-table
from: phases/03-deep-learning-core/11-intro-to-pytorch/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `nn.Linear(in, out)` | $Wx + b$, in*out + out tham số |
| `nn.Conv2d(in_ch, out_ch, k)` | Tích chập 2D |
| `nn.BatchNorm1d(features)` | Chuẩn hóa các activation, 2 * features |
| `nn.LayerNorm(dim)` | Chuẩn hóa mỗi mẫu, 2 * dim |
| `nn.Dropout(p)` | Đặt bằng không ngẫu nhiên, 0 tham số |
| `nn.ReLU()` | $\max(0, x)$ |
| `nn.Embedding(vocab, dim)` | Bảng tra cứu, vocab * dim |
| `nn.Sequential(...)` | Chạy các mô-đun theo thứ tự |

## Defaults and numbers
type: defaults
from: phases/03-deep-learning-core/11-intro-to-pytorch/docs/en.md, phases/03-deep-learning-core/13-debugging-neural-networks/docs/en.md, phases/00-setup-and-tooling/03-gpu-setup-and-cloud/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Dtype tensor | float32 | độ chính xác huấn luyện mặc định |
| Dtype huấn luyện LLM | bfloat16 | phạm vi float32, độ chính xác thấp hơn |
| Learning rate Adam | 1e-3 | điểm bắt đầu mặc định |
| Learning rate bắt đầu SGD | 1e-2 | hoặc 1e-1, theo bài học gỡ lỗi |
| DataLoader batch_size | 64 | loader huấn luyện bài học |
| num_workers | 4 | các tiến trình tải song song |
| Dropout trong MLP MNIST | 0.2 | sau mỗi ReLU ẩn |
| fp16 byte mỗi tham số | 2 | chia bộ nhớ GPU cho 2, giữ một khoảng dự phòng |

## Key concepts
type: concepts
from: phases/03-deep-learning-core/11-intro-to-pytorch/docs/en.md

- **Tensor**: mảng với một shape, một dtype và một thiết bị.
- **Quy tắc cùng thiết bị**: mọi phép toán cần tất cả các tensor trên một thiết bị.
- **Autograd**: ghi lại các phép toán trên một băng, rồi phát lại nó theo chiều ngược.
- **Tensor lá**: chỉ các lá với `requires_grad=True` tích lũy các gradient.
- **Tích lũy**: các gradient mặc định cộng dồn. Gọi `zero_grad` mỗi bước.
- **Đăng ký**: các mô-đun và `nn.Parameter` được đặt trong `__init__` được `parameters()` tìm thấy.
- **state_dict**: các tên ánh xạ đến các tensor. Có thể chuyển qua các thay đổi mã.
- **Độ chính xác hỗn hợp**: truyền xuôi và truyền ngược float16, các trọng số chính float32.

## Troubleshooting
type: troubleshooting
from: phases/03-deep-learning-core/13-debugging-neural-networks/docs/en.md, phases/03-deep-learning-core/11-intro-to-pytorch/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `RuntimeError: expected CUDA tensor` | mô hình và dữ liệu trên các thiết bị khác nhau | `.to(device)` trên mô hình và dữ liệu |
| `RuntimeError: modified by in-place operation` | phép toán tại chỗ phá autograd | thay `x += 1` bằng `x = x + 1` |
| Loss dao động | không có `optimizer.zero_grad()` | gọi nó trước `loss.backward()` |
| Độ chính xác kiểm thử thay đổi giữa các lần chạy | không có `model.eval()` tại thời điểm kiểm thử | thêm `model.eval()` và `torch.no_grad()` |
| Hết bộ nhớ | đồ thị chưa được giải phóng | `.detach()` hoặc `torch.no_grad()` |
| Lỗi dtype cross-entropy | các nhãn là Float | ép kiểu với `labels.long()` |
| Các gradient sai, không có lỗi | đầu ra softmax được truyền vào `CrossEntropyLoss` | truyền các logit thô |
| Loss nhảy đến NaN | bùng nổ gradient | `torch.nn.utils.clip_grad_norm_` hoặc LR thấp hơn |

## Debug probes
type: task-table
from: phases/03-deep-learning-core/13-debugging-neural-networks/docs/en.md, phases/00-setup-and-tooling/12-debugging-and-profiling/docs/en.md

| Tác vụ | Mã |
|---|---|
| Tìm phép toán tạo NaN | `with torch.autograd.detect_anomaly():` |
| Kiểm tra NaN trong loss | `torch.isnan(loss)` |
| Đọc norm gradient | `torch.nn.utils.clip_grad_norm_(model.parameters(), float("inf"))` |
| Đọc bộ nhớ GPU | `torch.cuda.memory_allocated() / 1e9` |

## Tips
type: tips
from: phases/03-deep-learning-core/13-debugging-neural-networks/docs/en.md, phases/03-deep-learning-core/11-intro-to-pytorch/docs/en.md

- Chạy kiểm thử overfit một batch trước. Nếu nó thất bại, thiết lập bị hỏng.
- Thử 3 learning rate, cách nhau 10x, trước khi bạn tìm các lỗi khác.
- In các shape sau mỗi phép toán. Broadcasting che giấu các lỗi shape.
- Chuẩn hóa các đầu vào về trung bình 0 và độ lệch chuẩn 1.
- Một loss kẹt tại -log(1/num_classes) nghĩa là các dự đoán đồng đều.
- Sử dụng `num_workers` trên dữ liệu phụ thuộc đĩa. Nó có thể tăng gấp đôi tốc độ.
