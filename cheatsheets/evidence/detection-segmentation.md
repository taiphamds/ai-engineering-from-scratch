# Evidence: cheatsheets/detection-segmentation.md

Abbreviations: P04 = phases/04-computer-vision. L06 = P04/06-object-detection-yolo, L07 = P04/07-semantic-segmentation-unet, L08 = P04/08-instance-segmentation-mask-rcnn, L21 = P04/21-keypoint-pose, L24 = P04/24-sam3-open-vocab-segmentation. d = docs/en.md, c = code/main.py.

## Side by side (defaults, 5 rows)
- Đầu ra phát hiện (N, H, W, num_anchors, 5 + C), các thước đo mAP@0.5:0.95 và AP@0.5: L06/d:137-138, 251
- Đầu ra ngữ nghĩa (N, C, H, W), IoU theo lớp, mIoU, Dice: L07/d:90, 124-125
- Các mặt nạ thực thể (N, 1, H, W), mask AP và box mAP: L08/d:200, 266, 290
- Đầu ra tư thế (N, K, H, W), OKS và PCK: L21/d:80, 137
- SAM 3 các hộp + nhãn + điểm số + mặt nạ + ID, mask IoU: L24/d:105, 274

## Use X when (concepts, 8)
- YOLO một lượt lan truyền xuôi, thời gian thực: L06/d:23
- Ngữ nghĩa, hai xe gộp thành một khối: L07/d:40
- Thực thể, một mặt nạ mỗi đối tượng ngay cả khi chung một lớp: L08/d:19
- Panoptic, mỗi pixel một lớp, mỗi thực thể một id duy nhất: L07/d:42
- Từ trên xuống có độ chính xác cao nhất, tăng tuyến tính theo số người: L21/d:44
- Từ dưới lên, thời gian không đổi bất kể quy mô đám đông: L21/d:45
- SAM 3 cụm danh từ, mọi mặt nạ và ID thực thể trong một lượt: L24/d:21
- Grounded SAM 2 cho sự linh hoạt của bộ phát hiện hoặc giấy phép, các hộp YOLO-World ở fps cao: L24/d:79-81, 88, 241

## Mask R-CNN (architecture, 8 nodes)
- Đầu vào, backbone ResNet tại các stride 4, 8, 16, 32: L08/d:50
- FPN từ trên xuống + ngang: L08/d:51
- RPN ~1000 đề xuất, NMS tại IoU 0.7: L08/d:52, 77
- RoIAlign song tuyến tính, không làm tròn: L08/d:53, 67-71
- Head hộp phân lớp + tinh chỉnh: L08/d:36, 54
- Head mặt nạ 28x28 mỗi lớp: L08/d:54, 81
- Đầu ra các hộp + lớp + mặt nạ: L08/d:40
- Các cạnh top-K đề xuất, NMS: L08/d:35, 38-40; 7 cho head hộp, 14 cho head mặt nạ: L08/d:133

## YOLO inference: postprocess (flow, 7 steps)
1. head conv 1x1, đầu ra (N, H, W, num_anchors, 5 + C): L06/d:230, 251
2. tx, ty, tw, th, obj và các logit lớp: L06/c:163-165
3. score = sigmoid(obj) * sigmoid lớp tốt nhất: L06/c:166-167
4. score < conf_threshold, continue: L06/c:168-169
5. tâm (sigmoid + cell) * stride, kích thước anchor * np.exp: L06/d:343-346
6. nms(boxes, scores, iou_threshold): L06/c:185
7. return boxes[keep], scores[keep], classes[keep]: L06/c:186

## Formulas (concepts, 8)
- S x S x (5 + C), B * (5 + C), VOC S=13, B=2, C=20 cho 50: L06/d:29, 53
- Giải mã sigmoid(t_x) + cell_x nhân stride, anchor_w * exp(t_w): L06/d:77-84
- IoU giao trên hợp, TP tại IoU >= 0.5: L06/d:92-96
- mAP@0.5:0.95 trên 0.5, 0.55, ..., 0.95, thước đo COCO: L06/d:138
- Công thức Dice, loss 1 - Dice: L07/d:104-109
- Dice = 2 IoU / (1 + IoU): L07/d:125
- Loss Mask R-CNN rpn_cls + rpn_box + box_cls + box_reg + mask: L08/d:89-91
- Mục tiêu heatmap Gaussian: L21/d:53-55

## Non-max suppression (annotated-code, 11 lines)
- thân nms, argsort giảm dần, box_iou, giữ ious <= iou_threshold: L06/d:179-190, L06/c:30-41

## U-Net losses (annotated-code, 12 lines)
- thân dice_loss, dims (0, 2, 3), eps, 1 - dice.mean(): L07/d:244-251, L07/c:75-82
- eps ngăn phép chia cho không trên các lớp vắng mặt, macro Dice: L07/d:260
- combined_loss với lam=1.0, F.cross_entropy, trả về dict: L07/d:254-257, L07/c:85-88
- đầu ra (N, C, H, W), mục tiêu (N, H, W): L07/d:90

## Fine-tune Mask R-CNN (annotated-code, 10 lines)
- maskrcnn_resnet50_fpn_v2 weights DEFAULT, thay box_predictor và mask_predictor với 256 ẩn: L08/d:215-220, L08/c:61-65
- num_classes bao gồm nền: L08/d:227
- đóng băng model.backbone.parameters(), bao gồm FPN: L08/d:234-240, L08/c:69-73
- loss_dict = model(images, targets), tổng các giá trị: L08/d:256-257
- binary_masks = (p['masks'] > 0.5).squeeze(1), (N, H, W): L08/d:203
- dict các loss trong train, các dự đoán trong eval: L08/d:264

## Tasks in code (task-table, 8)
- box_iou(boxes_a, boxes_b): L06/c:11
- postprocess(pred_tensor, anchors, stride, ...): L06/c:155
- iou_per_class(logits, targets, num_classes): L07/c:92
- roi_align_single(feature, box, ...): L08/c:6
- heatmap_to_coords(heatmaps): L21/c:29
- subpixel_refine(heatmaps): L21/c:38
- split_concepts(sentence): L24/c:17
- processor.set_text_prompt(inputs, "yellow school bus"): L24/d:219

## Defaults (defaults, 8)
- iou_threshold 0.45: L06/c:30, 155; 0.45 điển hình cho phát hiện: L06/d:112
- conf_threshold 0.25, objectness nhân lớp tốt nhất: L06/c:155, 167
- lambda_coord 5.0: L06/c:122; tỷ lệ YOLOv1: L06/d:322
- lambda_noobj 0.5, các ô trống chiếm ưu thế: L06/c:122, L06/d:127
- RPN NMS IoU 0.7 sau khoảng ~1,000 đứng đầu: L08/d:77
- Ngưỡng mặt nạ 0.5: L08/d:109
- sigma 2.0: L21/c:7
- lam 1.0, ce + lam * dc: L07/c:85, 88

## Troubleshooting (troubleshooting, 8)
- mAP@0.5:0.95 yếu, định vị thô, loss hộp tốt hơn: L06/d:140; CIoU / DIoU: L06/d:129
- precision cao recall thấp, quá thận trọng, hạ ngưỡng độ tin cậy: L06/d:140
- cùng đối tượng nhiều lần, các anchor liền kề, NMS: L06/d:21, 100, 112
- độ chính xác 99% khi dự đoán nền, Dice: L07/d:100-102, 113
- mIoU che khuất một lớp ở 15%: L07/d:128
- bàn cờ từ conv chuyển vị, song tuyến tính + conv 3x3: L07/d:83-84
- num_classes bao gồm nền, 4 lớp dùng 5: L08/d:227
- đóng băng backbone và FPN trên các tập dữ liệu 500 ảnh: L08/d:231, 247

## Questions (qa, 6)
- RoIPool làm tròn, RoIAlign nâng mask AP thêm 3-4 điểm: L08/d:58, 73
- các heatmap căn chỉnh với cấu trúc không gian: L21/d:59
- các anchor dự đoán các delta nhỏ từ các tiên nghiệm: L06/d:59
- các kết nối skip trao trả các bản đồ độ phân giải cao: L07/d:77
- đầu vào chia hết cho 16, giảm một nửa bốn lần: L07/d:132
- độ trễ SAM 3 tổng thể không thay đổi hoặc tăng tốc nhẹ: L24/d:237
