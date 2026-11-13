---
id: video-language
title: Video-Language Models and Long Video
code: VV
subtitle: Lấy mẫu khung hình, phân bổ token, mã hóa thời gian, định vị sự kiện và lập chỉ mục video dài với câu trả lời có dấu thời gian.
hue: 320
sources: phases/12-multimodal-ai/17-video-language-temporal-grounding, phases/12-multimodal-ai/18-long-video-million-token, phases/04-computer-vision/12-video-understanding, phases/19-capstone-projects/12-video-understanding-pipeline
source_hash: 196574547a8febbc
---

## Scene index pipeline (capstone)
type: architecture
from: phases/19-capstone-projects/12-video-understanding-pipeline/docs/en.md

```arch
node | video | 1,1 | Video file | YouTube URL or local MP4 | client
node | scene | 2,1 | Scene segmentation | TransNetV2 or PySceneDetect | process
node | cap | 3,1 | VLM caption | caption + frame embedding | model
node | index | 4,1 | Multi-vector Qdrant | three named vectors | store
node | asr | 3,2 | ASR pass | Whisper-v3-turbo, word timestamps | model
node | query | 1,3 | Question | natural language | client
node | rrf | 2,3 | RRF merge | top-k=5 scenes | process
node | ground | 3,3 | Temporal grounding | refine start, end in scene | process
node | synth | 4,3 | VLM synth | answer + timestamps | model
edge | video | scene |
edge | scene | cap | keyframe
edge | scene | asr | audio
edge | cap | index |
edge | asr | index |
edge | query | rrf |
edge | index | rrf | three queries
edge | rrf | ground | top scene
edge | ground | synth | window
```

## Video VLM designs
type: comparison
span: 2
from: phases/12-multimodal-ai/17-video-language-temporal-grounding/docs/en.md, phases/12-multimodal-ai/17-video-language-temporal-grounding/code/main.py

| Yếu tố | Video-LLaMA | Video-LLaVA | Qwen2.5-VL |
|---|---|---|---|
| Khung hình | Clip 16 khung hình ở 2 FPS | 8 khung hình | FPS động |
| Bộ nén | Video Q-former, 32 truy vấn | MLP | M-RoPE căn chỉnh theo thời gian cho mỗi token |
| Vị trí thời gian | RoPE thời gian 1D | Embedding thời gian được học | Dấu thời gian tuyệt đối (t, h, w) |
| Ghi chú | Nhánh âm thanh, ImageBind | Bộ mã hóa ảnh+video dùng chung | Mở tốt nhất năm 2025 |
| Trả lời "khi nào" | "ở đầu clip" | Hệ thống 8-16 khung hình | "tại 4.2 giây" |
| Điểm yếu | Độ dài clip cố định | Không có video dài | Không được nêu |

## Long video: four paths
type: comparison
span: 2
from: phases/12-multimodal-ai/18-long-video-million-token/docs/en.md, phases/12-multimodal-ai/18-long-video-million-token/code/main.py

| Yếu tố | Context vét cạn | Ring attention | Nén token | Truy xuất agentic |
|---|---|---|---|---|
| Ví dụ | Gemini 1.5, Gemini 2.5 Pro | LWM, LongVILA | Video-XL, LongVA | VideoAgent |
| Cơ chế | Tất cả token trong một lượt | Các chunk luân chuyển qua thiết bị | Một token tóm tắt mỗi clip | LLM truy vấn công cụ clip |
| Chi phí | Hàng triệu token | Tuyến tính theo context | Context nhỏ | Chỉ các clip liên quan |
| Điểm yếu | Đóng, không mã nguồn mở | Trải trên nhiều thiết bị | Bỏ lỡ khung hình chính xác | Chất lượng truy xuất |
| Chọn cho | >1h QA tổng quát | 15-60 phút | 15-60 phút | >1h truy vấn cụ thể |

## VideoAgent loop
type: flow
from: phases/12-multimodal-ai/18-long-video-million-token/docs/en.md, phases/12-multimodal-ai/18-long-video-million-token/code/main.py

1. **LLM**: đọc câu hỏi.
2. **LLM**: gọi `find_clips(keyword='<word>')` để lấy clip liên quan.
3. **Công cụ**: trả về dấu thời gian của các clip phù hợp.
4. **VLM**: mã hóa 3 x 30s clip (~7290 token tổng cộng).
5. **LLM**: soạn câu trả lời hoặc hỏi các truy vấn tiếp theo.

## Token math
type: concepts
from: phases/12-multimodal-ai/17-video-language-temporal-grounding/docs/en.md, phases/12-multimodal-ai/18-long-video-million-token/docs/en.md, phases/12-multimodal-ai/18-long-video-million-token/code/main.py

- **Ngân sách**: `tokens(duration_s, fps, per_frame)` là thời lượng nhân FPS nhân token mỗi khung hình.
- **Thô**: 1 phút ở 30 FPS và 196 token mỗi khung hình là 352k token.
- **Pool 3x3**: 64 token mỗi khung hình. 5 phút ở 1 FPS là 19,200 token.
- **384 gốc**: ~729 token mỗi khung hình. Pooling 3x3 cho 81.
- **30 phút**: 1 FPS ở 81 token là 145,800 token. 2 FPS là 291,600.
- **2 giờ**: 1 FPS ở 81 token là 583k token.
- **Truy xuất**: `3 * 30 * 81 + 200` token cho 3 clip. Rẻ hơn 99%.

## Video model families (vision)
type: concepts
from: phases/04-computer-vision/12-video-understanding/docs/en.md

- **2D + pool**: CNN 2D mỗi khung hình, lấy trung bình theo thời gian. Không thể mô hình hóa chuyển động.
- **Conv 3D**: kernel trên (T, H, W). C3D, I3D, SlowFast.
- **Mở rộng I3D**: sao chép kernel 2D dọc theo thời gian. 3x3 trở thành 3x3x3.
- **(2+1)D**: conv không gian 2D, rồi conv thời gian 1D. Ít tham số hơn.
- **Attention chung**: một attention trên (t, h, w). Bậc hai theo `T*H*W`.
- **Attention chia tách**: một attention theo thời gian, một theo không gian, mỗi block.
- **Attention phân tách**: attention thời gian và không gian luân phiên qua các block.

## Functions in code
type: task-table
span: 2
from: phases/12-multimodal-ai/17-video-language-temporal-grounding/code/main.py, phases/04-computer-vision/12-video-understanding/code/main.py, phases/19-capstone-projects/12-video-understanding-pipeline/code/main.py

| Tác vụ | Mã |
|---|---|
| Dấu thời gian đồng đều | `uniform_sample(duration, n)` |
| Dấu thời gian nhận biết chuyển động | `dynamic_sample(motion, fps_cap=4, total_budget=32)` |
| Chấm điểm định vị | `evaluate_grounding(predictions, ground_truth, tol_iou=0.3)` |
| Độ chồng lấp khoảng | `iou(a_start, a_end, b_start, b_end)` |
| Chỉ số khung hình đồng đều | `sample_uniform(num_frames_total, T)` |
| Cửa sổ liên tiếp ngẫu nhiên | `sample_dense(num_frames_total, T, rng=None)` |
| Nâng conv 2D lên 3D | `inflate_2d_to_3d(conv2d, time_kernel=3)` |
| Tìm kiếm ba vector | `multi_vector_search(query, scenes, k=5)` |

## Sample, ground, inflate
type: annotated-code
lang: python
span: 2
from: phases/12-multimodal-ai/17-video-language-temporal-grounding/code/main.py, phases/04-computer-vision/12-video-understanding/code/main.py

```python
uni = uniform_sample(duration, 8)                          # step * (i + 0.5)
dyn = dynamic_sample(motion, fps_cap=4, total_budget=12)   # 1 to fps_cap per second
result = evaluate_grounding(predictions, ground)           # hit when IoU >= tol_iou
result["recall"]                                           # hits over ground truth events
model = FramePool(num_classes=10, pretrained=False)        # ResNet-18 per frame, mean over T
c3d = inflate_2d_to_3d(c2d, time_kernel=3)                 # repeat on time, divide by time_kernel
c21 = Conv2Plus1D(3, 16)                                   # spatial, BN, ReLU, temporal
```

## Run the capstone
type: command-table
from: phases/19-capstone-projects/12-video-understanding-pipeline/code/main.py, phases/19-capstone-projects/12-video-understanding-pipeline/code/ts/README.md, phases/19-capstone-projects/12-video-understanding-pipeline/code/ts/src/server.ts, phases/19-capstone-projects/12-video-understanding-pipeline/code/ts/src/types.ts

| Lệnh | Chức năng |
|---|---|
| `python main.py` | Demo lập chỉ mục: tìm kiếm RRF, cửa sổ được định vị |
| `npm run typecheck` | Kiểm tra kiểu phần UI |
| `npm test` | Kiểm thử trạng thái job và store |
| `npm start` | Demo tự kết thúc |
| `npm run serve` | Máy chủ HTTP trên :8123 |
| `GET /jobs` | Tóm tắt job dưới dạng JSON |
| `GET /job/:id` | Timeline giai đoạn, 404 khi không xác định |
| Giai đoạn | chunk, embed, index, qa |

## Defaults
type: defaults
span: 1
from: phases/12-multimodal-ai/17-video-language-temporal-grounding/code/main.py, phases/12-multimodal-ai/17-video-language-temporal-grounding/docs/en.md, phases/04-computer-vision/12-video-understanding/code/main.py, phases/04-computer-vision/12-video-understanding/docs/en.md, phases/19-capstone-projects/12-video-understanding-pipeline/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `fps_cap` | 4 | Số mẫu tối đa mỗi giây |
| `total_budget` | 32 | Tổng số mẫu động |
| `tol_iou` | 0.3 | IoU cho một lần định vị đúng |
| `time_kernel` | 3 | Độ sâu thời gian mở rộng |
| Hằng số RRF | 60 | Cộng `1.0 / (60 + rank + 1)` |
| `k` trong tìm kiếm | 5 | Các cảnh hàng đầu sau hợp nhất |
| Độ dài clip T | 8 | Cũng có 16, 32 hoặc 64 |

## Troubleshooting
type: troubleshooting
span: 2
from: phases/04-computer-vision/12-video-understanding/docs/en.md, phases/12-multimodal-ai/17-video-language-temporal-grounding/docs/en.md, phases/12-multimodal-ai/18-long-video-million-token/docs/en.md, phases/19-capstone-projects/12-video-understanding-pipeline/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| "mở cửa" bằng "đóng cửa" | Pooling thời gian bất biến theo thứ tự | Dùng conv 3D hoặc transformer |
| Gần mức ngẫu nhiên trên các lớp chuyển động | Chỉ ngoại hình là không đủ | Huấn luyện R(2+1)D, không phải FramePool |
| Mô hình mở rộng làm hỏng batch norm | Tỷ lệ activation tăng | Chia cho `time_kernel` |
| Thời gian chạy attention chung phình to | Bậc hai theo `T*H*W` | Dùng attention chia tách |
| Lấy mẫu đồng đều bỏ lỡ hành động | Mất các đỉnh chuyển động | Dùng FPS động với giới hạn khung hình tối đa |
| Câu trả lời nói "ở đầu clip" | Không có vị trí thời gian tuyệt đối | Dùng M-RoPE căn chỉnh theo thời gian và đầu ra JSON |
| Tràn context trên video 2h | 583k token ở 1 FPS | Pool nhiều hơn hoặc dùng VideoAgent |
| Đếm sai "bao nhiêu X" | Ảo giác đếm | Báo cáo độ chính xác đếm riêng |

## Questions
type: qa
from: phases/12-multimodal-ai/17-video-language-temporal-grounding/docs/en.md, phases/12-multimodal-ai/18-long-video-million-token/docs/en.md, phases/04-computer-vision/12-video-understanding/docs/en.md, phases/19-capstone-projects/12-video-understanding-pipeline/docs/en.md

- **M-RoPE căn chỉnh theo thời gian thêm gì?** Thời gian tuyệt đối cho mỗi token. Nó xử lý khoảng cách FPS động không đều.
- **Định dạng đầu ra nào?** JSON có cấu trúc với các trường thời gian và sự kiện.
- **Pooling nào?** Song tuyến tính 3x3 cho hầu hết tác vụ. 6x6 cho workflow agent.
- **Hướng nào cho clip 15 phút?** Mô hình mở 72B với context gốc.
- **Hướng nào cho 2+ giờ?** VideoAgent hoặc tóm tắt phân cấp.
- **78% clip, 82% video?** Mô hình dựa vào lấy trung bình lúc kiểm thử.
- **Tại sao ba vector mỗi cảnh?** Một vector đã pool gây suy giảm truy xuất.

## Benchmarks
type: concepts
from: phases/12-multimodal-ai/17-video-language-temporal-grounding/docs/en.md, phases/12-multimodal-ai/18-long-video-million-token/docs/en.md

- **VideoMME**: video ngắn, trung bình và dài. 2500+ mẫu.
- **TempCompass**: câu hỏi thứ tự "trước" / "sau".
- **EgoSchema**: video góc nhìn người thứ nhất với thời hạn dài.
- **Needle-in-a-haystack**: giấu một dấu đánh dấu tại điểm ngẫu nhiên. Chấm điểm Recall@k.
