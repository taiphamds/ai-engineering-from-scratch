# Evidence: cheatsheets/video-language.md

Abbreviations: L17 = phases/12-multimodal-ai/17-video-language-temporal-grounding, L18 = phases/12-multimodal-ai/18-long-video-million-token, CV12 = phases/04-computer-vision/12-video-understanding, C12 = phases/19-capstone-projects/12-video-understanding-pipeline. d = docs/en.md, c = code/main.py, ts = code/ts.

## Scene index pipeline (capstone) (architecture, 9 nodes, 9 edges)
- File video, URL YouTube hoặc MP4 cục bộ: C12/d:28, 71
- Phân đoạn cảnh, TransNetV2 hoặc PySceneDetect: C12/d:31, 73
- Chú thích VLM + embedding khung hình từ khung hình chính: C12/d:33, 77
- Lượt ASR, Whisper-v3-turbo, dấu thời gian từ, kênh âm thanh: C12/d:36, 75
- Qdrant đa vector, ba vector có tên: C12/d:39, 79
- Câu hỏi, ngôn ngữ tự nhiên: C12/d:81
- Hợp nhất RRF, top-k=5 cảnh, ba truy vấn dense: C12/d:42, 81
- Định vị thời gian tinh chỉnh bắt đầu, kết thúc trong cảnh hàng đầu: C12/d:45, 83
- Tổng hợp VLM, câu trả lời + dấu thời gian: C12/d:48, 51, 85

## Video VLM designs (comparison, 6 rows)
- Khung hình: clip 16 khung hình ở 2 FPS L17/d:37, Video-LLaVA 8 khung hình L17/c:114, FPS động L17/c:116
- Bộ nén: Video Q-former, 32 truy vấn L17/d:38, MLP L17/c:114, phép quay M-RoPE căn chỉnh theo thời gian cho mỗi token L17/d:56, L17/c:116
- Vị trí thời gian: RoPE thời gian 1D, embedding thời gian được học, M-RoPE căn chỉnh theo thời gian: L17/d:29; dấu thời gian tuyệt đối (t, h, w) L17/d:51, 55
- Ghi chú: nhánh âm thanh với ImageBind L17/d:39, bộ mã hóa ảnh+video dùng chung L17/c:114, mở tốt nhất năm 2025 L17/c:116
- Trả lời "khi nào": "ở đầu clip", "tại 4.2 giây" L17/d:59, 8-16 hệ thống khung hình L17/d:47
- Điểm yếu: độ dài clip cố định L17/d:41, không có video dài L17/d:47

## Long video: four paths (comparison, 5 rows)
- Ví dụ: Gemini 1.5, Gemini 2.5 Pro L18/d:27, 31; LWM, LongVILA L18/d:35, 39, 41; Video-XL, LongVA L18/d:43, 47, 49; VideoAgent L18/d:53, 57
- Cơ chế: một lượt forward L18/d:29; vòng các chunk L18/d:37; một token tóm tắt mỗi clip L18/d:47; LLM truy vấn công cụ L18/d:55-60
- Chi phí: hàng triệu token L18/d:29; tuyến tính theo context L18/d:39; thu nhỏ context L18/d:47; chỉ mã hóa clip liên quan L18/d:65
- Điểm yếu: không mã nguồn mở L18/d:33; qua các thiết bị L18/d:37; bỏ lỡ khung hình chính xác L18/d:51; nút thắt chất lượng truy xuất L18/d:65
- Chọn cho: bộ chọn chiến lược L18/c:108-111

## VideoAgent loop (flow, 5 steps)
1. LLM đọc câu hỏi: L18/d:59, L18/c:75
2. find_clips(keyword=...): L18/d:60, L18/c:77
3. Công cụ trả về dấu thời gian clip: L18/d:61, L18/c:79
4. VLM mã hóa 3 x 30s clip (~7290 token tổng cộng): L18/d:62, L18/c:80
5. LLM soạn câu trả lời hoặc hỏi truy vấn tiếp theo: L18/d:63

## Token math (concepts, 7)
- tokens(duration_s, fps, per_frame): L18/c:15-16
- 1 phút ở 30 FPS, 196 token, 352k: L17/d:19
- pool 3x3 64 token, 19,200 cho 5 phút: L17/d:75
- ~729 token ở 384, 81 với 3x3: L18/d:19
- 30 phút 145,800, 2 FPS 291,600: L18/d:19
- 2 giờ 583k: L18/d:21
- 3 * 30 * 81 + 200, rẻ hơn 99%: L18/c:82, 94

## Video model families (vision) (concepts, 7)
- 2D + pool, không thể mô hình hóa chuyển động: CV12/d:46, 54
- Conv 3D (T, H, W), C3D, I3D, SlowFast: CV12/d:61
- Mở rộng I3D 3x3 thành 3x3x3: CV12/d:63
- (2+1)D ít tham số hơn: CV12/d:211
- Attention chung bậc hai theo T*H*W: CV12/d:80
- Attention chia tách: CV12/d:81
- Attention phân tách: CV12/d:82

## Functions in code (task-table, 8)
- uniform_sample(duration, n): L17/c:18
- dynamic_sample(motion, fps_cap=4, total_budget=32): L17/c:25-26
- evaluate_grounding(predictions, ground_truth, tol_iou=0.3): L17/c:56-57
- iou(a_start, a_end, b_start, b_end): L17/c:43
- sample_uniform(num_frames_total, T): CV12/c:7
- sample_dense(num_frames_total, T, rng=None): CV12/c:16
- inflate_2d_to_3d(conv2d, time_kernel=3): CV12/c:42
- multi_vector_search(query, scenes, k=5): C12/c:91

## Sample, ground, inflate (annotated-code, 7 lines)
- uni = uniform_sample(duration, 8), step * (i + 0.5): L17/c:80, 21-22
- dyn = dynamic_sample(motion, fps_cap=4, total_budget=12), chặn từ 1 đến fps_cap: L17/c:83, 34
- result = evaluate_grounding(predictions, ground), trúng khi best_iou >= tol_iou: L17/c:102, 69
- result["recall"] = hits / ground truth: L17/c:73, 103
- FramePool(num_classes=10, pretrained=False), ResNet-18, trung bình theo T: CV12/c:90, 26-39
- inflate_2d_to_3d(c2d, time_kernel=3), lặp lại và chia: CV12/c:99, 56
- Conv2Plus1D(3, 16), spatial, bn, act, temporal: CV12/c:106, 80

## Run the capstone (command-table, 8)
- python main.py: C12/c:9, 153-162
- npm run typecheck: C12/ts/README.md:24
- npm test: C12/ts/README.md:25, C12/ts/tests/stages.test.ts
- npm start, demo tự kết thúc: C12/ts/README.md:26
- npm run serve, :8123: C12/ts/README.md:27
- GET /jobs: C12/ts/src/server.ts:26
- GET /job/:id, 404: C12/ts/src/server.ts:28-31
- Giai đoạn chunk, embed, index, qa: C12/ts/src/types.ts:21

## Defaults (defaults, 7)
- fps_cap 4: L17/c:25
- total_budget 32: L17/c:26
- tol_iou 0.3: L17/c:57
- time_kernel 3: CV12/c:42
- RRF 1.0 / (60 + rank + 1): C12/c:104
- k 5 trong multi_vector_search: C12/c:91
- T 8, cũng có 16, 32 hoặc 64: CV12/d:103, CV12/c:86

## Troubleshooting (troubleshooting, 8)
- "mở cửa" và "đóng cửa", pooling bất biến theo thứ tự: CV12/d:55; khắc phục conv 3D hoặc transformer: CV12/d:66, 73
- Độ chính xác gần mức ngẫu nhiên trên chuyển động, huấn luyện R(2+1)D: CV12/d:255-256
- Batch norm và phép chia cho time_kernel: CV12/d:207
- Attention chung bậc hai, attention chia tách: CV12/d:80-81, 91
- Đồng đều mất đỉnh chuyển động, FPS động với giới hạn khung hình tối đa: L17/d:63, 103
- "ở đầu clip", M-RoPE căn chỉnh theo thời gian, đầu ra JSON: L17/d:59, 102, 105
- 2h ở 1 FPS 583k, pool nhiều hơn hoặc VideoAgent: L18/d:21, 83
- Ảo giác đếm, báo cáo riêng: C12/d:23, 138

## Questions (qa, 7)
- M-RoPE căn chỉnh theo thời gian thời gian tuyệt đối, khoảng cách FPS động: L17/d:55-57
- JSON có cấu trúc với trường thời gian và sự kiện: L17/d:105
- Song tuyến tính 3x3, 6x6 cho workflow agent: L17/d:75, 77
- Clip 15 phút, mô hình mở 72B + context gốc: L18/d:79
- 2+ giờ, VideoAgent hoặc tóm tắt phân cấp: L18/d:83
- 78% clip / 82% video, lấy trung bình lúc kiểm thử: CV12/d:111
- Một vector đã pool, suy giảm truy xuất: C12/d:121

## Benchmarks (concepts, 4)
- VideoMME ngắn, trung bình, dài, 2500+ mẫu: L17/d:81, 145
- TempCompass trước / sau: L17/d:82
- EgoSchema góc nhìn người thứ nhất với thời hạn dài: L17/d:83
- Dấu đánh dấu Needle-in-a-haystack, Recall@k: L18/d:69, 71
