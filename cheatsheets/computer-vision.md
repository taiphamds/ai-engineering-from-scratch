---
id: computer-vision
title: Computer Vision
code: CV
subtitle: Tiền xử lý, tích chập, phân loại, fine-tune, phát hiện, phân đoạn và chia ảnh thành patch. PyTorch và NumPy từ bài học.
hue: 5
sources: phases/04-computer-vision/01-image-fundamentals, phases/04-computer-vision/02-convolutions-from-scratch, phases/04-computer-vision/03-cnns-lenet-to-resnet, phases/04-computer-vision/04-image-classification, phases/04-computer-vision/05-transfer-learning, phases/04-computer-vision/06-object-detection-yolo, phases/04-computer-vision/07-semantic-segmentation-unet, phases/04-computer-vision/08-instance-segmentation-mask-rcnn, phases/04-computer-vision/14-vision-transformers
source_hash: 39d79137b3c784bf
---

## Mask R-CNN pipeline
type: architecture
from: phases/04-computer-vision/08-instance-segmentation-mask-rcnn/docs/en.md

```arch
node | img | 1,1 | Input image | list of (3, H, W)
node | bb | 2,1 | ResNet backbone | strides 4, 8, 16, 32
node | fpn | 3,1 | FPN | top down + lateral
node | rpn | 4,1 | RPN | about 1000 proposals
node | roi | 3,2 | RoIAlign | bilinear, no rounding
node | box | 2,2 | Box head | class + refine
node | mask | 4,2 | Mask head | 28x28 per class
node | nms | 1,2 | NMS | boxes, labels, masks
edge | img | bb |
edge | bb | fpn |
edge | fpn | rpn |
edge | fpn | roi | features
edge | rpn | roi | top K
edge | roi | box |
edge | roi | mask |
edge | box | nms |
```

## Preprocess for a pretrained model
type: flow
from: phases/04-computer-vision/01-image-fundamentals/docs/en.md

1. **Giải mã**: file trở thành HWC `uint8` trong `[0, 255]`.
2. **Màu**: chuyển thành RGB. Đầu vào BGR mất khoảng mười điểm.
3. **Float và bố cục**: chia cho 255, rồi HWC sang NCHW.
4. **Đổi kích thước**: cạnh ngắn hơn thành 256, song tuyến tính.
5. **Cắt**: cắt giữa thành 224x224.
6. **Chuẩn hóa**: trừ trung bình ImageNet, chia cho std.
7. **Mô hình**: đầu vào giờ khớp đầu vào huấn luyện.

## Key formulas
type: concepts
from: phases/04-computer-vision/02-convolutions-from-scratch/docs/en.md, phases/04-computer-vision/03-cnns-lenet-to-resnet/docs/en.md, phases/04-computer-vision/06-object-detection-yolo/docs/en.md, phases/04-computer-vision/07-semantic-segmentation-unet/docs/en.md, phases/04-computer-vision/04-image-classification/docs/en.md

- **Kích thước đầu ra**: $H_{\text{out}} = \left\lfloor \frac{H - K + 2P}{S} \right\rfloor + 1$
- **Same padding**: $P = (K - 1) / 2$ cho $K$ lẻ và $S = 1$
- **Tham số conv**: $C_{\text{out}} \cdot C_{\text{in}} \cdot K \cdot K + C_{\text{out}}$
- **Trường tiếp nhận**: $1 + L \cdot (K - 1)$ cho $L$ conv xếp chồng, stride 1
- **Residual**: $y = F(x) + x$
- **IoU**: $\mathrm{IoU}(A, B) = \frac{\mathop{\mathrm{area}}(A \cap B)}{\mathop{\mathrm{area}}(A \cup B)}$
- **Dice**: $\frac{2 \sum (p \cdot y)}{\sum p + \sum y + \epsilon}$, và $\text{Dice} = 2 \cdot \text{IoU} / (1 + \text{IoU})$
- **Giải mã YOLO**: $x = (\sigma(t_x) + \text{cell}_x) \cdot \text{stride}$, $w = \text{anchor}_w \cdot \exp(t_w)$

## Tasks in code
type: task-table
from: phases/04-computer-vision/01-image-fundamentals/docs/en.md, phases/04-computer-vision/02-convolutions-from-scratch/docs/en.md, phases/04-computer-vision/04-image-classification/docs/en.md, phases/04-computer-vision/05-transfer-learning/docs/en.md, phases/04-computer-vision/06-object-detection-yolo/docs/en.md, phases/04-computer-vision/07-semantic-segmentation-unet/docs/en.md, phases/04-computer-vision/14-vision-transformers/docs/en.md

| Tác vụ | Mã |
|---|---|
| HWC sang CHW | `img_hwc.permute(2, 0, 1)` |
| Conv 3x3 cùng kích thước | `nn.Conv2d(in_channels=3, out_channels=64, kernel_size=3, stride=1, padding=1)` |
| Loss với label smoothing | `nn.CrossEntropyLoss(label_smoothing=0.1)` |
| Thay head ResNet | `model.fc = nn.Linear(model.fc.in_features, num_classes)` |
| Backbone pretrained, mọi họ | `timm.create_model("resnet50", pretrained=True, num_classes=10)` |
| Khử box trùng | `nms(boxes, scores, iou_threshold=0.45)` |
| U-Net với encoder pretrained | `smp.Unet(encoder_name="resnet34", encoder_weights="imagenet", in_channels=3, classes=3)` |
| ViT pretrained | `timm.create_model("vit_base_patch16_224", pretrained=True, num_classes=10)` |

## ViT forward
type: annotated-code
lang: python
from: phases/04-computer-vision/14-vision-transformers/code/main.py, phases/04-computer-vision/14-vision-transformers/docs/en.md

```python
self.proj = nn.Conv2d(in_channels, dim, kernel_size=patch_size, stride=patch_size)
self.cls_token = nn.Parameter(torch.zeros(1, 1, dim))  # one learned token
self.pos_embed = nn.Parameter(torch.zeros(1, num_patches + 1, dim))  # learned
x = self.proj(x)                                 # (N, dim, 14, 14) at 224 px
x = x.flatten(2).transpose(1, 2)                 # (N, 196, dim) tokens
cls = self.cls_token.expand(x.size(0), -1, -1)
x = torch.cat([cls, x], dim=1)                   # (N, 197, dim)
x = x + self.pos_embed                           # add position
normed = self.ln1(x)                             # pre-LN
a, _ = self.attn(normed, normed, normed, need_weights=False)
x = x + a                                        # residual
x = x + self.mlp(self.ln2(x))                    # D to 4D to D, GELU
return self.head(self.ln(x[:, 0]))               # classify from [CLS]
```

## Shapes
type: command-table
from: phases/04-computer-vision/01-image-fundamentals/docs/en.md, phases/04-computer-vision/02-convolutions-from-scratch/docs/en.md, phases/04-computer-vision/06-object-detection-yolo/docs/en.md, phases/04-computer-vision/07-semantic-segmentation-unet/docs/en.md, phases/04-computer-vision/08-instance-segmentation-mask-rcnn/docs/en.md, phases/04-computer-vision/14-vision-transformers/docs/en.md

| Tensor | Hình dạng |
|---|---|
| Ảnh đã giải mã | `(H, W, 3)`, uint8 |
| Đầu vào mô hình | `(N, 3, 224, 224)`, float32 |
| Trọng số conv | `(C_out, C_in, K, K)` |
| Đầu ra head YOLO | `(N, H, W, num_anchors, 5 + C)` |
| Logits phân đoạn | `(N, C, H, W)`, mục tiêu `(N, H, W)` |
| Mask Mask R-CNN | `(N, 1, H, W)` trong [0, 1] |
| Token ViT tại 224 px | `(197, 768)` với [CLS] |

## Defaults and numbers
type: defaults
from: phases/04-computer-vision/01-image-fundamentals/docs/en.md, phases/04-computer-vision/06-object-detection-yolo/docs/en.md, phases/04-computer-vision/04-image-classification/docs/en.md, phases/04-computer-vision/14-vision-transformers/docs/en.md, phases/04-computer-vision/08-instance-segmentation-mask-rcnn/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Trung bình ImageNet | 0.485, 0.456, 0.406 | trên pixel [0, 1] |
| Std ImageNet | 0.229, 0.224, 0.225 | mỗi kênh |
| iou_threshold NMS | 0.45 | RPN dùng 0.7 |
| conf_threshold | 0.25 | objectness nhân điểm lớp |
| lambda_noobj | 0.5 | lambda_coord là 5.0, tỷ lệ YOLOv1 |
| alpha Mixup | 0.2 | lam từ Beta(alpha, alpha) |
| Kích thước patch ViT | 16 | 196 token tại 224 px |
| Tỷ lệ mask MAE | 75% | encoder thấy 25% |

## Backbones
type: command-table
from: phases/04-computer-vision/03-cnns-lenet-to-resnet/docs/en.md, phases/04-computer-vision/14-vision-transformers/docs/en.md, phases/04-computer-vision/08-instance-segmentation-mask-rcnn/docs/en.md

| Mô hình | Kích thước và ý tưởng |
|---|---|
| LeNet-5 | 61,706 tham số. Conv, pool, dense |
| AlexNet | 60M. ReLU, dropout, độ sâu |
| VGG-16 | 138M. Chỉ conv 3x3 |
| ResNet-18 | 11.7M. Skip đồng nhất, 69.8% top-1 |
| ViT-B/16 | 86M. 12 khối, 12 head, chiều 768 |
| Mask R-CNN R50 FPN | 46M. 91 lớp COCO |

## Troubleshooting
type: troubleshooting
from: phases/04-computer-vision/01-image-fundamentals/docs/en.md, phases/04-computer-vision/04-image-classification/docs/en.md, phases/04-computer-vision/05-transfer-learning/docs/en.md, phases/04-computer-vision/07-semantic-segmentation-unet/docs/en.md, phases/04-computer-vision/08-instance-segmentation-mask-rcnn/docs/en.md

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| Đầu ra rác, không lỗi | uint8 thô vào mô hình | chia cho 255, rồi chuẩn hóa |
| Conv đầu thấy chiều cao là kênh | Đầu vào HWC | `permute(2, 0, 1)` sang CHW |
| Gradient sai, không lỗi | softmax trước cross-entropy | truyền logits thô |
| Loss không ổn định | không `zero_grad()` mỗi bước | gọi nó trước `backward()` |
| Fine-tune kém hơn linear probe | Lỗi LR hoặc BN | LR phân biệt, `freeze_bn_stats` |
| Độ chính xác pixel 99%, mask vô dụng | mất cân bằng lớp | thêm Dice vào loss |
| Artifact bàn cờ | conv chuyển vị | upsample song tuyến tính + conv 3x3 |
| Head thiếu một lớp | không đếm nền | `num_classes` = số lớp + 1 |

## Abbreviations
type: glossary
from: phases/04-computer-vision/06-object-detection-yolo/docs/en.md, phases/04-computer-vision/07-semantic-segmentation-unet/docs/en.md, phases/04-computer-vision/08-instance-segmentation-mask-rcnn/docs/en.md, phases/04-computer-vision/14-vision-transformers/docs/en.md

- **IoU**: Intersection over Union. Độ chồng lấp của hai box hoặc mask.
- **NMS**: Non-maximum suppression. Giữ box cao nhất, bỏ chồng lấp.
- **mAP@0.5:0.95**: COCO AP. Trung bình trên IoU 0.5 đến 0.95, bước 0.05.
- **mIoU**: IoU trung bình qua các lớp. Chỉ số phân đoạn.
- **FPN**: Feature Pyramid Network. Đặc trưng ngữ nghĩa tại mọi stride.
- **RPN**: Region Proposal Network. Có đối tượng hoặc không có trên mỗi anchor.
- **ViT**: Vision Transformer. Patch làm token.
- **MAE**: Masked Autoencoder. Che 75% patch, tái tạo.

## Questions
type: qa
from: phases/04-computer-vision/02-convolutions-from-scratch/docs/en.md, phases/04-computer-vision/03-cnns-lenet-to-resnet/docs/en.md, phases/04-computer-vision/08-instance-segmentation-mask-rcnn/docs/en.md, phases/04-computer-vision/06-object-detection-yolo/docs/en.md, phases/04-computer-vision/14-vision-transformers/docs/en.md

- **Tại sao 3x3 khắp nơi?** Hai conv 3x3 thấy 5x5 với $18C^2$ tham số, không phải $25C^2$.
- **Tại sao residual?** Khối có thể học đồng nhất, nên độ sâu ngừng gây hại.
- **Tại sao RoIAlign thay vì RoIPool?** Không làm tròn. Nó thêm 3 đến 4 mask AP trên COCO.
- **Tại sao anchor?** Head dự đoán delta nhỏ từ box tiên nghiệm.
- **Tại sao pre-LN trong ViT?** Nó huấn luyện chồng sâu không cần warmup.

## Tips
type: tips
from: phases/04-computer-vision/04-image-classification/docs/en.md, phases/04-computer-vision/05-transfer-learning/docs/en.md, phases/04-computer-vision/07-semantic-segmentation-unet/docs/en.md, phases/04-computer-vision/06-object-detection-yolo/docs/en.md, phases/04-computer-vision/01-image-fundamentals/docs/en.md

- Tính trung bình và std trên tập huấn luyện riêng.
- Dùng đổi kích thước láng giềng gần nhất cho mask và bản đồ nhãn.
- In độ chính xác linear probe và fine-tune cho mọi lượt transfer.
- Xây lại optimizer khi tập tham số huấn luyện được thay đổi.
- Báo cáo IoU mỗi lớp, không chỉ mIoU.
- Báo cáo precision, recall, AP@0.5 và mAP@0.5:0.95 cùng nhau.
