# Evidence: cheatsheets/computer-vision.md

Abbreviations: P04 = phases/04-computer-vision. L01 = P04/01-image-fundamentals, L02 = P04/02-convolutions-from-scratch, L03 = P04/03-cnns-lenet-to-resnet, L04 = P04/04-image-classification, L05 = P04/05-transfer-learning, L06 = P04/06-object-detection-yolo, L07 = P04/07-semantic-segmentation-unet, L08 = P04/08-instance-segmentation-mask-rcnn, L14 = P04/14-vision-transformers. All docs paths are docs/en.md unless code/main.py is named.

## Architecture: Mask R-CNN pipeline (8 nodes)
- img "Ảnh đầu vào, danh sách (3, H, W)": L08/docs/en.md:31, 191-192 (model([x]) với x = torch.randn(3, 400, 600))
- bb "Backbone ResNet, stride 4, 8, 16, 32": L08/docs/en.md:32, 50
- fpn "FPN, từ trên xuống + bên": L08/docs/en.md:32, 51
- rpn "RPN, khoảng 1000 đề xuất": L08/docs/en.md:33, 52
- roi "RoIAlign, song tuyến tính, không làm tròn": L08/docs/en.md:34, 53, 67-70
- box "Head box, lớp + tinh chỉnh": L08/docs/en.md:36, 54
- mask "Head mask, 28x28 mỗi lớp": L08/docs/en.md:37, 54, 81
- nms "NMS, box, nhãn, mask": L08/docs/en.md:38-40, 104-110
- các cạnh: L08/docs/en.md:31-40 (cạnh "top K" L08/docs/en.md:35, "đặc trưng" L08/docs/en.md:34)

## Flow: Preprocess for a pretrained model (7 steps)
1. giải mã uint8 HWC [0, 255]: L01/docs/en.md:33, 231
2. RGB, BGR mất mười điểm: L01/docs/en.md:19, 34
3. chia cho 255, HWC sang NCHW: L01/docs/en.md:37, 39-40, 385, 413
4. đổi kích thước cạnh ngắn hơn 256, song tuyến tính: L01/docs/en.md:388, 394, 413
5. cắt giữa 224x224: L01/docs/en.md:399-401, 413
6. chuẩn hóa trung bình và std ImageNet: L01/docs/en.md:147, 403-405, 413
7. đầu vào khớp đầu vào huấn luyện: L01/docs/en.md:29, 413

## Key formulas (concepts, 8)
- kích thước đầu ra: L02/docs/en.md:77-79
- same padding P = (K - 1) / 2: L02/docs/en.md:91
- tham số conv C_out * C_in * K * K + C_out: L02/docs/en.md:146
- trường tiếp nhận 1 + L * (K - 1): L02/docs/en.md:176
- residual y = F(x) + x: L03/docs/en.md:123-127
- IoU: L06/docs/en.md:92-94
- Dice và Dice = 2 IoU / (1 + IoU): L07/docs/en.md:104-108, 125
- giải mã YOLO: L06/docs/en.md:77-84

## Tasks in code (task-table, 8)
- img_hwc.permute(2, 0, 1): L01/docs/en.md:116
- nn.Conv2d(in_channels=3, out_channels=64, kernel_size=3, stride=1, padding=1): L02/docs/en.md:349
- nn.CrossEntropyLoss(label_smoothing=0.1): L04/docs/en.md:103
- model.fc = nn.Linear(model.fc.in_features, num_classes): L05/docs/en.md:294
- timm.create_model("resnet50", pretrained=True, num_classes=10): L05/docs/en.md:300
- nms(boxes, scores, iou_threshold=0.45): L06/docs/en.md:179
- smp.Unet(encoder_name="resnet34", encoder_weights="imagenet", in_channels=3, classes=3): L07/docs/en.md:359-364 (nối thành một dòng)
- timm.create_model("vit_base_patch16_224", pretrained=True, num_classes=10): L14/docs/en.md:237

## Annotated code: ViT forward (13 lines)
- self.proj conv k=s=patch_size: L14/code/main.py:9
- cls_token, pos_embed: L14/code/main.py:45-46
- proj, flatten(2).transpose(1, 2): L14/code/main.py:13-14. Hình dạng (768, 14, 14), (196, 768): L14/docs/en.md:50-55
- cls expand, torch.cat, + pos_embed: L14/code/main.py:55-57. (197, 768): L14/docs/en.md:64
- normed = self.ln1(x), attn, x + a, mlp: L14/code/main.py:32-35. Pre-LN: L14/docs/en.md:84-85. MLP d sang 4d sang d với GELU: L14/docs/en.md:87
- return self.head(self.ln(x[:, 0])): L14/code/main.py:60. Đầu ra [CLS]: L14/docs/en.md:67
- Ghi chú: các dòng từ PatchEmbedding, Block và ViT được nối thành một listing forward.

## Shapes (command-table, 7)
- đã giải mã (H, W, 3) uint8: L01/docs/en.md:231
- đầu vào mô hình (N, 3, 224, 224) float32: L01/docs/en.md:401, 407-408, 413
- trọng số conv (C_out, C_in, K, K): L02/docs/en.md:143
- head YOLO (N, H, W, num_anchors, 5 + C): L06/docs/en.md:251
- logits phân đoạn (N, C, H, W), mục tiêu (N, H, W): L07/docs/en.md:90
- mask Mask R-CNN (N, 1, H, W) trong [0, 1]: L08/docs/en.md:109
- token ViT (197, 768): L14/docs/en.md:64

## Defaults and numbers (defaults, 8)
- Trung bình ImageNet 0.485, 0.456, 0.406 trên [0, 1]: L01/docs/en.md:147
- Std ImageNet 0.229, 0.224, 0.225: L01/docs/en.md:147
- iou_threshold NMS 0.45: L06/docs/en.md:112, 179. NMS RPN 0.7: L08/docs/en.md:77
- conf_threshold 0.25, objectness nhân điểm lớp: L06/docs/en.md:329, 339
- lambda_noobj 0.5, lambda_coord 5.0: L06/docs/en.md:291, 322
- mixup alpha 0.2, Beta(alpha, alpha): L04/docs/en.md:90, 218
- kích thước patch 16, 196 token: L14/docs/en.md:48, 98
- mask MAE 75%, encoder thấy 25%: L14/docs/en.md:124

## Backbones (command-table, 6)
- LeNet-5 61,706: L03/docs/en.md:195
- AlexNet 60M, ReLU, dropout, độ sâu: L03/docs/en.md:60-62
- VGG-16 138M, chỉ 3x3: L03/docs/en.md:68, 77, 352
- ResNet-18 11.7M, 69.8%: L03/docs/en.md:352
- ViT-B/16 86M, 12 khối, 12 head, 768: L14/docs/en.md:90, 266
- Mask R-CNN 46M, 91 lớp: L08/docs/en.md:185

## Troubleshooting (8)
- uint8 thô vào mô hình: L01/docs/en.md:19, 147
- kênh cuối làm conv đầu xem chiều cao là kênh: L01/docs/en.md:19, cách sửa L01/docs/en.md:116
- softmax trước CE: L04/docs/en.md:49, 68
- thiếu zero_grad: L04/docs/en.md:49, 295
- fine-tune dưới linear probe, lỗi LR hoặc BN: L05/docs/en.md:116. freeze_bn_stats: L05/docs/en.md:199
- độ chính xác 99% vô dụng, Dice: L07/docs/en.md:100-102, 113-119
- artifact bàn cờ, song tuyến tính + conv 3x3: L07/docs/en.md:83-84
- num_classes gồm nền: L08/docs/en.md:227

## Abbreviations (glossary, 8)
- IoU: L06/docs/en.md:400
- NMS: L06/docs/en.md:401
- mAP@0.5:0.95: L06/docs/en.md:138, 406
- mIoU: L07/docs/en.md:124, 397
- FPN: L08/docs/en.md:51, 286
- RPN: L08/docs/en.md:52, 287
- ViT: L14/docs/en.md:1, 266
- MAE: L14/docs/en.md:124, 268

## Questions (qa, 5)
- tham số 3x3 so với 5x5: L02/docs/en.md:181, L03/docs/en.md:75
- đồng nhất residual: L03/docs/en.md:130
- RoIAlign 3 đến 4 mask AP: L08/docs/en.md:58, 73
- anchor dự đoán delta: L06/docs/en.md:59
- pre-LN không warmup: L14/docs/en.md:94

## Tips (6)
- trung bình và std riêng tập dữ liệu: L04/docs/en.md:394
- láng giềng gần nhất cho mask và nhãn: L01/docs/en.md:191, 197
- in chỉ pretrained và fine-tune: L05/docs/en.md:111-116
- xây lại optimizer khi tập huấn luyện được thay đổi: L05/docs/en.md:284
- IoU mỗi lớp: L07/docs/en.md:128
- báo cáo bốn con số phát hiện: L06/docs/en.md:135-140

## Dropped facts
- Các bài học 12, 13 và 15 đến 28 (video, 3D, edge, CLIP, OCR, theo dõi và các nội dung khác): không bao phủ, bỏ ra để vừa hai trang.
- Các bài học Diffusion, GAN và Stable Diffusion (L09 đến L11, L23): dành cho chủ đề diffusion-models.
