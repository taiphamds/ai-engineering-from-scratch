---
id: detection-segmentation
title: Detection and Segmentation Compared
code: DC
subtitle: Các hộp, mặt nạ pixel, mặt nạ thực thể, các điểm chính và mặt nạ được nhắc bằng văn bản. Đầu ra, loss, thước đo và cách khắc phục đặt cạnh nhau.
hue: 355
sources: phases/04-computer-vision/06-object-detection-yolo, phases/04-computer-vision/07-semantic-segmentation-unet, phases/04-computer-vision/08-instance-segmentation-mask-rcnn, phases/04-computer-vision/21-keypoint-pose, phases/04-computer-vision/24-sam3-open-vocab-segmentation
source_hash: e1f1a8ff6ce84643
---

## Side by side
type: comparison
from: phases/04-computer-vision/06-object-detection-yolo/docs/en.md, phases/04-computer-vision/07-semantic-segmentation-unet/docs/en.md, phases/04-computer-vision/08-instance-segmentation-mask-rcnn/docs/en.md, phases/04-computer-vision/21-keypoint-pose/docs/en.md, phases/04-computer-vision/24-sam3-open-vocab-segmentation/docs/en.md

| Tác vụ | Đầu ra | Thước đo |
|---|---|---|
| Phát hiện (YOLO) | `(N, H, W, num_anchors, 5 + C)` | mAP@0.5:0.95, AP@0.5 |
| Ngữ nghĩa (U-Net) | `(N, C, H, W)` | IoU theo lớp, mIoU, Dice |
| Thực thể (Mask R-CNN) | `(N, 1, H, W)` | Mask AP và box mAP |
| Tư thế (heatmap) | `(N, K, H, W)` | OKS, PCK |
| Từ vựng mở (SAM 3) | các hộp + nhãn + điểm số + mặt nạ + ID | Mask IoU |

## Use X when
type: concepts
from: phases/04-computer-vision/06-object-detection-yolo/docs/en.md, phases/04-computer-vision/07-semantic-segmentation-unet/docs/en.md, phases/04-computer-vision/08-instance-segmentation-mask-rcnn/docs/en.md, phases/04-computer-vision/21-keypoint-pose/docs/en.md, phases/04-computer-vision/24-sam3-open-vocab-segmentation/docs/en.md

- **Bộ phát hiện kiểu YOLO**: các hộp và lớp trong một lượt lan truyền xuôi, trong thời gian thực.
- **Ngữ nghĩa U-Net**: một lớp mỗi pixel. Hai xe chạm nhau trở thành một khối.
- **Thực thể Mask R-CNN**: một mặt nạ mỗi đối tượng, kể cả khi các đối tượng có chung một lớp.
- **Panoptic**: mỗi pixel nhận một lớp. Mỗi thực thể nhận một id duy nhất.
- **Tư thế từ trên xuống**: độ chính xác cao nhất. Chi phí tăng theo số người.
- **Tư thế từ dưới lên**: đám đông. Thời gian không đổi cho bất kỳ quy mô đám đông nào.
- **SAM 3**: các mặt nạ và ID thực thể cho một cụm danh từ trong một lượt lan truyền xuôi.
- **Grounded SAM 2 hoặc YOLO-World**: thay bộ phát hiện hoặc giấy phép khác. YOLO-World cho các hộp ở fps cao.

## Mask R-CNN
type: architecture
from: phases/04-computer-vision/08-instance-segmentation-mask-rcnn/docs/en.md

```arch
node | img | 1,1 | Input | image tensor | client
node | bb | 2,1 | ResNet backbone | strides 4, 8, 16, 32 | model
node | fpn | 3,1 | FPN | top-down + lateral
node | rpn | 4,1 | RPN | ~1000 proposals, NMS 0.7
node | ra | 4,2 | RoIAlign | bilinear, no rounding
node | bh | 3,2 | Box head | class + refine
node | mh | 2,2 | Mask head | 28x28 per class
node | out | 1,2 | Output | boxes + classes + masks
edge | img | bb |
edge | bb | fpn |
edge | fpn | rpn |
edge | rpn | ra | top-K proposals
edge | ra | bh | 7x7
edge | ra | mh | 14x14
edge | bh | out | NMS
edge | mh | out |
```

## YOLO inference: postprocess
type: flow
from: phases/04-computer-vision/06-object-detection-yolo/docs/en.md, phases/04-computer-vision/06-object-detection-yolo/code/main.py

1. **Head**: một conv 1x1 cho `(N, H, W, num_anchors, 5 + C)`.
2. **Giải nén**: mỗi anchor chứa `tx, ty, tw, th, obj` và C logit lớp.
3. **Điểm số**: `sigmoid(obj)` nhân sigmoid lớp tốt nhất.
4. **Ngưỡng**: loại bỏ hộp khi điểm số dưới `conf_threshold`.
5. **Giải mã**: tâm là độ lệch sigmoid cộng ô, nhân `stride`. Kích thước là anchor nhân `np.exp`.
6. **NMS**: `nms(boxes, scores, iou_threshold)` giữ một hộp mỗi đối tượng.
7. **Trả về**: `boxes[keep], scores[keep], classes[keep]`.

## Formulas
type: concepts
from: phases/04-computer-vision/06-object-detection-yolo/docs/en.md, phases/04-computer-vision/07-semantic-segmentation-unet/docs/en.md, phases/04-computer-vision/08-instance-segmentation-mask-rcnn/docs/en.md, phases/04-computer-vision/21-keypoint-pose/docs/en.md

- **Đầu ra YOLO**: $S \times S \times B(5 + C)$. VOC với S=13, B=2, C=20 cho 50 mỗi ô.
- **Giải mã**: $c_x = (\sigma(t_x) + \mathrm{cell}_x) \cdot \mathrm{stride}$, $w = a_w e^{t_w}$
- **IoU**: diện tích phần giao trên diện tích phần hợp. Một lần trúng cần IoU >= 0.5.
- **mAP@0.5:0.95**: AP trung bình trên IoU 0.5, 0.55, ..., 0.95. Thước đo COCO.
- **Dice**: $2 \sum p y / (\sum p + \sum y + \epsilon)$. Loss là 1 - Dice.
- **Dice từ IoU**: $\mathrm{Dice} = 2 \cdot \mathrm{IoU} / (1 + \mathrm{IoU})$
- **Loss Mask R-CNN**: rpn_cls + rpn_box + box_cls + box_reg + mask.
- **Mục tiêu heatmap**: $\exp(-((x - c_x)^2 + (y - c_y)^2) / 2\sigma^2)$

## Non-max suppression
type: annotated-code
lang: python
from: phases/04-computer-vision/06-object-detection-yolo/docs/en.md, phases/04-computer-vision/06-object-detection-yolo/code/main.py

```python
def nms(boxes, scores, iou_threshold=0.45):
    order = np.argsort(-scores)                  # best score first
    keep = []
    while len(order) > 0:
        i = order[0]
        keep.append(i)
        if len(order) == 1:
            break
        rest = order[1:]
        ious = box_iou(boxes[[i]], boxes[rest])[0]
        order = rest[ious <= iou_threshold]      # drop the overlaps
    return np.array(keep, dtype=np.int64)
```

## U-Net losses
type: annotated-code
lang: python
from: phases/04-computer-vision/07-semantic-segmentation-unet/docs/en.md, phases/04-computer-vision/07-semantic-segmentation-unet/code/main.py

```python
def dice_loss(logits, targets, num_classes, eps=1e-6):
    probs = F.softmax(logits, dim=1)
    targets_one_hot = F.one_hot(targets, num_classes).permute(0, 3, 1, 2).float()
    dims = (0, 2, 3)                                    # batch, H, W
    intersection = (probs * targets_one_hot).sum(dim=dims)
    denom = probs.sum(dim=dims) + targets_one_hot.sum(dim=dims)
    dice = (2 * intersection + eps) / (denom + eps)     # eps for absent classes
    return 1 - dice.mean()                              # macro Dice
def combined_loss(logits, targets, num_classes, lam=1.0):
    ce = F.cross_entropy(logits, targets)               # (N, C, H, W) and (N, H, W)
    dc = dice_loss(logits, targets, num_classes)
    return ce + lam * dc, {"ce": ce.item(), "dice": dc.item()}
```

## Fine-tune Mask R-CNN
type: annotated-code
lang: python
from: phases/04-computer-vision/08-instance-segmentation-mask-rcnn/docs/en.md, phases/04-computer-vision/08-instance-segmentation-mask-rcnn/code/main.py

```python
model = maskrcnn_resnet50_fpn_v2(weights=MaskRCNN_ResNet50_FPN_V2_Weights.DEFAULT)
in_features = model.roi_heads.box_predictor.cls_score.in_features
model.roi_heads.box_predictor = FastRCNNPredictor(in_features, num_classes)  # counts background
in_features_mask = model.roi_heads.mask_predictor.conv5_mask.in_channels
model.roi_heads.mask_predictor = MaskRCNNPredictor(in_features_mask, 256, num_classes)
for p in model.backbone.parameters():
    p.requires_grad = False                      # freezes the FPN too
loss_dict = model(images, targets)               # train mode: dict of losses
losses = sum(loss for loss in loss_dict.values())
binary_masks = (p['masks'] > 0.5).squeeze(1)     # eval mode: (N, H, W)
```

## Tasks in code
type: task-table
from: phases/04-computer-vision/06-object-detection-yolo/code/main.py, phases/04-computer-vision/07-semantic-segmentation-unet/code/main.py, phases/04-computer-vision/08-instance-segmentation-mask-rcnn/code/main.py, phases/04-computer-vision/21-keypoint-pose/code/main.py, phases/04-computer-vision/24-sam3-open-vocab-segmentation/code/main.py, phases/04-computer-vision/24-sam3-open-vocab-segmentation/docs/en.md

| Tác vụ | Mã |
|---|---|
| IoU hộp theo từng cặp | `box_iou(boxes_a, boxes_b)` |
| Đầu ra head thành các hộp | `postprocess(pred_tensor, anchors, stride)` |
| IoU cho từng lớp | `iou_per_class(logits, targets, num_classes)` |
| Cắt một hộp từ một bản đồ đặc trưng | `roi_align_single(feature, box)` |
| Các heatmap thành (x, y) | `heatmap_to_coords(heatmaps)` |
| Các điểm chính dưới pixel | `subpixel_refine(heatmaps)` |
| Chia một câu thành các khái niệm | `split_concepts(sentence)` |
| Prompt văn bản SAM 3 | `processor.set_text_prompt(inputs, "<concept>")` |

## Defaults
type: defaults
from: phases/04-computer-vision/06-object-detection-yolo/code/main.py, phases/04-computer-vision/07-semantic-segmentation-unet/code/main.py, phases/04-computer-vision/08-instance-segmentation-mask-rcnn/docs/en.md, phases/04-computer-vision/21-keypoint-pose/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `iou_threshold` | 0.45 | NMS cho phát hiện đối tượng |
| `conf_threshold` | 0.25 | Objectness nhân lớp tốt nhất |
| `lambda_coord` | 5.0 | Trọng số loss hộp, tỷ lệ YOLOv1 |
| `lambda_noobj` | 0.5 | Nếu không, các ô trống chiếm ưu thế |
| RPN NMS IoU | 0.7 | Sau khoảng ~1,000 hộp đứng đầu |
| Ngưỡng mặt nạ | 0.5 | Mặt nạ float thành mặt nạ nhị phân |
| Heatmap `sigma` | 2.0 | Khối Gaussian mỗi điểm chính |
| Trọng số Dice `lam` | 1.0 | Loss là ce cộng lam nhân dice |

## Troubleshooting
type: troubleshooting
from: phases/04-computer-vision/06-object-detection-yolo/docs/en.md, phases/04-computer-vision/07-semantic-segmentation-unet/docs/en.md, phases/04-computer-vision/08-instance-segmentation-mask-rcnn/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Chỉ mAP@0.5:0.95 yếu | Định vị hộp thô | Loss hộp tốt hơn, CIoU hoặc DIoU |
| Precision cao, recall thấp | Bộ phát hiện quá thận trọng | Hạ ngưỡng độ tin cậy |
| Một đối tượng, nhiều hộp | Các anchor liền kề chồng lấn | Chạy NMS ở 0.45 |
| Độ chính xác pixel 99%, mặt nạ trống | Nền chiếm ưu thế | Thêm Dice vào cross-entropy |
| mIoU có vẻ ổn | Một lớp ở 15% bị che khuất | Báo cáo IoU theo lớp |
| Các artifact bàn cờ | Conv chuyển vị | Upsample song tuyến tính + conv 3x3 |
| Các nhãn lệch một | `num_classes` không có nền | 4 lớp dùng `num_classes=5` |
| Overfit trên 500 ảnh | Backbone và FPN được huấn luyện | Đóng băng `model.backbone` |

## Questions
type: qa
from: phases/04-computer-vision/06-object-detection-yolo/docs/en.md, phases/04-computer-vision/07-semantic-segmentation-unet/docs/en.md, phases/04-computer-vision/08-instance-segmentation-mask-rcnn/docs/en.md, phases/04-computer-vision/21-keypoint-pose/docs/en.md, phases/04-computer-vision/24-sam3-open-vocab-segmentation/docs/en.md

- **Tại sao RoIAlign, không phải RoIPool?** RoIPool làm tròn các tọa độ. RoIAlign nâng mask AP thêm 3-4 điểm.
- **Tại sao heatmap, không phải (x, y) trực tiếp?** Bản đồ conv căn chỉnh với đầu ra không gian.
- **Tại sao các anchor?** Head dự đoán các delta nhỏ từ các hình dạng hộp tiên nghiệm.
- **Tại sao các skip trong U-Net?** Encoder mất chi tiết cạnh. Các skip trả lại các bản đồ độ phân giải cao.
- **Tại sao đầu vào U-Net phải chia hết cho 16?** Encoder giảm một nửa độ phân giải bốn lần.
- **SAM 3 có nhanh hơn Grounded SAM 2 không?** Thường tổng thể không thay đổi hoặc tăng tốc nhẹ.
