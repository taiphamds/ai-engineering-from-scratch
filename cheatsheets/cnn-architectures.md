---
id: cnn-architectures
title: CNN Architectures and Transfer Learning
code: CA
subtitle: Tính kích thước tích chập, xây LeNet đến ResNet, huấn luyện bộ phân loại và fine-tune backbone pretrained. PyTorch và NumPy.
hue: 15
sources: phases/04-computer-vision/02-convolutions-from-scratch, phases/04-computer-vision/03-cnns-lenet-to-resnet, phases/04-computer-vision/04-image-classification, phases/04-computer-vision/05-transfer-learning
source_hash: d153dcbc9565a455
---

## Formulas
type: concepts
from: phases/04-computer-vision/02-convolutions-from-scratch/docs/en.md, phases/04-computer-vision/03-cnns-lenet-to-resnet/docs/en.md, phases/04-computer-vision/04-image-classification/docs/en.md, phases/04-computer-vision/05-transfer-learning/docs/en.md

- **Kích thước đầu ra**: $H_{out} = \lfloor (H - K + 2P) / S \rfloor + 1$
- **Same padding**: $P = (K - 1) / 2$ cho $K$ lẻ và $S = 1$.
- **Tham số conv**: `C_out * C_in * K * K + C_out`. Số hạng cuối là bias.
- **Trường tiếp nhận**: $1 + L (K - 1)$ cho $L$ conv xếp chồng ở stride 1.
- **Hai 3x3 hoặc một 5x5**: cùng góc nhìn 5x5. $18C^2$ so với $25C^2$ tham số.
- **Khối residual**: $y = F(x) + x$. Khối học ánh xạ đồng nhất với $F(x) = 0$.
- **Cross-entropy**: $-z_y + \log \sum_j \exp(z_j)$ trên logits thô.
- **Suy giảm LR theo lớp**: $\mathrm{lr}_k = \mathrm{base} \cdot \mathrm{decay}^{L - k}$

## Four families
type: concepts
from: phases/04-computer-vision/03-cnns-lenet-to-resnet/docs/en.md

- **LeNet-5 (1998)**: conv, avg pool, dense, tanh. 60,000 tham số.
- **AlexNet (2012)**: ReLU, dropout, 5 lớp conv và 3 lớp dense. 60M tham số.
- **VGG (2014)**: chỉ conv 3x3, 16 hoặc 19 lớp. 138M tham số.
- **Inception (2014)**: 1x1, 3x3, 5x5 và pool song song, rồi nối.
- **ResNet (2015)**: kết nối skip đồng nhất. 100+ lớp huấn luyện được.
- **BasicBlock**: hai conv 3x3 với skip. ResNet-18 và ResNet-34.
- **Bottleneck**: 1x1 giảm, 3x3, 1x1 tăng. ResNet-50, -101, -152.
- **ResNet-18 hoặc VGG-16**: 11.7M hoặc 138M tham số. Top-1 69.8% hoặc 71.6%.

## TinyResNet for 32x32 input
type: architecture
from: phases/04-computer-vision/03-cnns-lenet-to-resnet/docs/en.md, phases/04-computer-vision/03-cnns-lenet-to-resnet/code/main.py

```arch
node | in | 1,1 | Input | (1, 3, 32, 32)
node | stem | 2,1 | stem | 3x3 conv, 32 ch, BN, ReLU
node | l1 | 3,1 | layer1 | 2 BasicBlocks, 32 ch
node | l2 | 4,1 | layer2 | stride 2, 64 ch
node | l3 | 4,2 | layer3 | stride 2, 128 ch
node | l4 | 3,2 | layer4 | stride 2, 256 ch
node | head | 2,2 | head | AdaptiveAvgPool2d, Linear
node | out | 1,2 | Logits | 10 classes
edge | in | stem |
edge | stem | l1 |
edge | l1 | l2 |
edge | l2 | l3 |
edge | l3 | l4 |
edge | l4 | head |
edge | head | out |
```

## ResNet BasicBlock
type: annotated-code
lang: python
from: phases/04-computer-vision/03-cnns-lenet-to-resnet/docs/en.md, phases/04-computer-vision/03-cnns-lenet-to-resnet/code/main.py

```python
self.conv1 = nn.Conv2d(in_c, out_c, kernel_size=3, stride=stride, padding=1, bias=False)  # BN beta holds the bias
self.conv2 = nn.Conv2d(out_c, out_c, kernel_size=3, stride=1, padding=1, bias=False)
if stride != 1 or in_c != out_c:
    self.shortcut = nn.Sequential(
        nn.Conv2d(in_c, out_c, kernel_size=1, stride=stride, bias=False),
        nn.BatchNorm2d(out_c))               # 1x1 conv matches the shape
else:
    self.shortcut = nn.Identity()            # no-op skip
out = F.relu(self.bn1(self.conv1(x)))
out = self.bn2(self.conv2(out))              # no ReLU before the add
out = out + self.shortcut(x)                 # F(x) + x
return F.relu(out)
```

## Tasks in code
type: task-table
from: phases/04-computer-vision/02-convolutions-from-scratch/code/main.py, phases/04-computer-vision/04-image-classification/code/main.py, phases/04-computer-vision/05-transfer-learning/code/main.py

| Tác vụ | Mã |
|---|---|
| Kích thước đầu ra của một conv | `output_size(h_in, k, p, s)` |
| Trường tiếp nhận của chồng | `receptive_field(layers)` |
| Conv dưới dạng một matmul | `conv2d_im2col(x, w, b, padding=1)` |
| Áp dụng kernel thủ công | `apply_kernel(x[0], KERNELS["sobel_x"])` |
| Trộn batch | `mixup_batch(x, y, num_classes, alpha=0.2)` |
| Loss trên nhãn mềm | `soft_cross_entropy(logits, soft_targets)` |
| Backbone đóng băng, head mới | `make_feature_extractor(num_classes=10)` |
| Giữ thống kê lũy tiến BN | `freeze_bn_stats(model)` |

## One training epoch
type: flow
from: phases/04-computer-vision/04-image-classification/docs/en.md

1. **Tăng cường**: `random_hflip()` và `random_crop(pad=4)` với reflect pad. Chỉ tập huấn luyện.
2. **Chuẩn hóa**: `standardize(mean, std)` với trung bình và std của tập huấn luyện của bạn.
3. **DataLoader**: `shuffle=True` cho train. `shuffle=False` cho val.
4. **Mô hình**: `model.train()` trước. Mô hình cho logits thô (N, C).
5. **Loss**: `soft_cross_entropy` với mixup, nếu không `cross_entropy` với `label_smoothing=0.1`.
6. **Bước**: `optimizer.zero_grad()`, `loss.backward()`, `optimizer.step()`.
7. **Chỉ số**: cộng `loss.item()`, để không đồ thị nào còn sống.
8. **Cuối epoch**: `scheduler.step()`. Rồi `model.eval()` và đánh giá dưới `torch.no_grad`.

## Fine-tune with discriminative LR
type: annotated-code
lang: python
from: phases/04-computer-vision/05-transfer-learning/docs/en.md, phases/04-computer-vision/05-transfer-learning/code/main.py

```python
model = resnet18(weights=ResNet18_Weights.IMAGENET1K_V1)
model.fc = nn.Linear(model.fc.in_features, 10)   # new head
groups = discriminative_param_groups(model, base_lr=1e-3, decay=0.3)
optimizer = SGD(groups, momentum=0.9, weight_decay=1e-4, nesterov=True)
scheduler = CosineAnnealingLR(optimizer, T_max=epochs)
for epoch in range(epochs):
    model.train()
    if freeze_bn:
        freeze_bn_stats(model)                    # after model.train()
start, unfreeze = progressive_unfreeze_schedule(model)
start()                                           # only fc trains
unfreeze(epoch)                                   # layer4 first, then layer3
```

## Pick a transfer recipe
type: concepts
from: phases/04-computer-vision/05-transfer-learning/docs/en.md

- **< 1k ảnh, gần ImageNet**: đóng băng backbone. Chỉ huấn luyện head.
- **1k-10k, gần**: đóng băng 2-3 giai đoạn đầu. Fine-tune phần còn lại.
- **10k-100k, mọi lĩnh vực**: fine-tune end-to-end với LR phân biệt.
- **100k+, lĩnh vực xa**: fine-tune mọi thứ. Cân nhắc huấn luyện từ đầu.
- **BN, >= 5k ví dụ**: giữ BN ở chế độ train. Nó cập nhật thống kê lũy tiến.
- **BN, tập dữ liệu nhỏ**: đóng băng BN ở chế độ eval. Giữ thống kê ImageNet.
- **Batch rất nhỏ mỗi GPU**: thay BN bằng GroupNorm.
- **Head cần thay**: `backbone.fc` (ResNet), `backbone.classifier[1]` (EfficientNet, MobileNet).

## Training defaults
type: defaults
span: 1
from: phases/04-computer-vision/04-image-classification/docs/en.md, phases/04-computer-vision/05-transfer-learning/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| SGD `lr` | 0.1 | TinyResNet từ đầu, cosine qua 10 epoch |
| `momentum` | 0.9 | Với `nesterov=True` |
| `weight_decay` | 5e-4 | Fine-tune dùng 1e-4 |
| `label_smoothing` | 0.1 | Mục tiêu 1-eps cho lớp đúng |
| `alpha` Mixup | 0.2 | lambda từ Beta(a, a) |
| `base_lr` | 1e-3 | Nhóm fc. Giai đoạn trước nhận ít hơn |
| `decay` | 0.3 | conv1 nhận khoảng 0.00243 lần `base_lr` |
| `batch_size` | 128 | Val loader dùng 256 |

## Troubleshooting
type: troubleshooting
from: phases/04-computer-vision/03-cnns-lenet-to-resnet/docs/en.md, phases/04-computer-vision/04-image-classification/docs/en.md, phases/04-computer-vision/05-transfer-learning/docs/en.md

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| Gradient sai, đường cong phẳng | Softmax trước loss | Truyền logits thô vào `CrossEntropyLoss` |
| Trông như LR không ổn định | Gradient tích lũy | Gọi `optimizer.zero_grad()` mỗi bước |
| Mất khoảng 1% độ chính xác | Trung bình và std ImageNet trên CIFAR-10 | Tính thống kê trên tập huấn luyện |
| Một "6" thành "9" | Tăng cường thay đổi nhãn | Dùng khoảng quay nhỏ hơn |
| Fine-tune thấp hơn chỉ pretrained | Lỗi LR hoặc BN | Dùng LR phân biệt, kiểm tra chế độ BN |
| Mất 5-15% độ chính xác âm thầm | Thống kê BN từ phân phối khác | Đóng băng thống kê BN hoặc dùng GroupNorm |
| Mọi ảnh nhận một lớp | LR phá hủy đặc trưng pretrained | Hạ LR backbone |
| Mạng thuần sâu huấn luyện kém hơn | Suy giảm sau ~20 lớp | Thêm kết nối residual |

## Questions
type: qa
from: phases/04-computer-vision/02-convolutions-from-scratch/docs/en.md, phases/04-computer-vision/03-cnns-lenet-to-resnet/docs/en.md, phases/04-computer-vision/04-image-classification/docs/en.md, phases/04-computer-vision/05-transfer-learning/docs/en.md

- **Tại sao kernel 3x3?** Nó là kernel lẻ nhỏ nhất có tâm.
- **Làm sao giảm mẫu không có pool?** Dùng conv với `stride=2`. Nó giảm H và W một nửa.
- **Tại sao mixup tăng training loss?** Mục tiêu mềm. Độ chính xác kiểm thử tăng.
- **Hai con số nào cho lượt transfer?** Chỉ pretrained là sàn. Fine-tune là trần.
- **Tại sao LR nhỏ hơn cho lớp đầu?** Chúng chứa đặc trưng biên và kết cấu tổng quát.
- **Khi nào xây lại optimizer?** Mỗi khi tập tham số huấn luyện được thay đổi.

## Conv layer shapes
type: annotated-code
lang: python
from: phases/04-computer-vision/02-convolutions-from-scratch/docs/en.md

```python
conv = nn.Conv2d(in_channels=3, out_channels=64, kernel_size=3, stride=1, padding=1)
tuple(conv.weight.shape)                    # (C_out, C_in, K, K)
sum(p.numel() for p in conv.parameters())   # 64 * 3 * 3 * 3 + 64 = 1,792
y = conv(torch.randn(8, 3, 224, 224))       # padding=0 gives 222x222
```
