# Evidence: cheatsheets/vlm-model-families.md

Abbreviations: P = phases/12-multimodal-ai. L05 = P/05-llava-visual-instruction-tuning, L06 = P/06-any-resolution-patch-n-pack, L08 = P/08-llava-onevision-single-multi-video, L09 = P/09-qwen-vl-family-dynamic-fps, L10 = P/10-internvl3-native-multimodal. d = docs/en.md, c = code/main.py.

## Families side by side (comparison, 7 rows)
- Thị giác sang LLM: LLaVA MLP 2 lớp với GELU L05/d:37. OneVision cùng projector L05/d:95. Qwen2-VL MLP trên token patch đã gộp L09/d:47. InternVL3 không tiền huấn luyện căn chỉnh, không giai đoạn đóng băng projector L10/d:44.
- Công thức: danh sách hậu kỳ (LLaVA, Qwen-VL) L10/d:19, L10/c:73. Tiền huấn luyện gốc L10/d:37, L10/c:73.
- Độ phân giải cao: crop AnyRes 336 cộng ảnh thu nhỏ L05/d:89. AnyRes-9 và AnyRes-4 với tile 384 L08/d:37. Độ phân giải gốc chia hết cho 28 L09/d:45. Các mức ViR L10/d:62-64.
- Video: nối từng khung hình L05/d:106. 32 khung hình, 196 token L08/d:39. FPS động và M-RoPE thời gian tuyệt đối L09/d:56-57. 5% video-văn bản L10/d:42.
- Token thị giác: 576 và 2880 L05/d:101. 6000-9000 mỗi mẫu L08/d:35. Ngân sách tăng theo đầu vào L08/d:83. 256, 576, 2048+ L10/d:64.
- Huấn luyện: hai giai đoạn L05/d:53-61. Các giai đoạn SI, OV, TT L08/d:45-49. Các giai đoạn nhấn mạnh OCR, định vị, hành vi agent L09/d:3. Một giai đoạn rồi tinh chỉnh chỉ dẫn L10/d:46.
- Đổi LLM: huấn luyện lại projector L05/d:78. Hậu kỳ chỉ huấn luyện lại adapter, gốc từ bỏ lựa chọn L10/d:90. Không thể đổi LLM nền với gốc L10/c:72.

## LLaVA forward pass (architecture, 6 nodes, 5 edges)
- Ảnh 336x336, CLIP ViT-L/14 @ 336: L05/d:36.
- 576 patch chiều 1024: L05/d:43.
- MLP 2 lớp 1024 → 4096 → 4096, GELU: L05/d:37, 44.
- Prompt với system + <image> + user: L05/d:45.
- Thay <image> bằng 576 token đã chiếu: L05/d:46.
- LLM Vicuna-13B, sau đó Llama-3.1-8B: L05/d:38. Đưa vào toàn bộ chuỗi: L05/d:47.

## Qwen-VL lineage (flow, 5 steps)
1. Qwen-VL độ phân giải 448, định vị dạng văn bản, Q-Former với 256 truy vấn: L09/d:33-36, L09/c:168.
2. Qwen2-VL M-RoPE, độ phân giải động gốc, projector MLP: L09/d:41-47, L09/c:169.
3. Qwen2.5-VL FPS động, M-RoPE thời gian tuyệt đối, attention cửa sổ: L09/d:52-58.
4. Lời gọi công cụ JSON, ScreenSpot 55% đến 84%: L09/d:59, 112.
5. Qwen3-VL nền Qwen3, chế độ suy nghĩ, OCR, ViT và M-RoPE giữ nguyên: L09/d:66, L09/c:171.

## Use each family when (tips, 6)
- LLaVA ~20 giờ trên 8xA100: L05/d:127.
- OneVision một mô hình cho ba kịch bản, khả năng dự đoán: L08/d:41, 83.
- Qwen2.5-VL dấu thời gian, đầu ra agent JSON, min_pixels/max_pixels: L09/d:56-59, 153.
- InternVL3 mất ít điểm benchmark văn bản hơn, chi phí tính toán gốc: L10/d:76, 88.
- Hậu kỳ đổi LLM và rẻ hơn: L10/d:90, 92.
- AnyRes khi bộ mã hóa đóng băng ở 336x336: L06/c:175-176, L06/d:58.

## Toy code by lesson (task-table, 8)
- MLPProjector(PATCH_DIM, HIDDEN_DIM, LLM_DIM): L05/c:98.
- build_llava_prompt(system, user, image_tokens=576): L05/c:67, 116.
- pack_batch(images, patch): L06/c:42.
- build_dense_mask(pack): L06/c:52.
- anyres_cost(img, tile=336, thumb=336): L06/c:64.
- square_cost(img, side=336, patch=14): L06/c:92.
- plan_video(budget): L08/c:77.
- vir_sim(tiers): L10/c:46.

## M-RoPE, dynamic FPS, tool calls (annotated-code, 10 lines)
- MRoPEConfig(hidden=48, temporal_dim=16, height_dim=16, width_dim=16): L09/c:110.
- mrope_angles cho ảnh (0, 5, 7) và video t=3: L09/c:27, 114-115.
- mrope_rotate quay mỗi dải theo trục của nó: L09/c:40-59.
- VideoPlan(duration_s, tokens_per_frame=81, budget=32768, motion): L09/c:62-67, 132-135. 600.0 chuyển động thấp: L09/c:129.
- plan.fps() ứng viên đầu tiên <= fps_max: L09/c:69-80.
- plan.frame_times(): L09/c:82-86.
- plan.total_tokens() khung hình nhân tokens_per_frame: L09/c:88-89.
- parse_tool_call json.loads rồi cắt từ { đến }: L09/c:92-104.

## Token math (concepts, 8)
- 576 token, còn 1472 ở 2048: L05/d:51.
- 4 * 576 + 576 = 2880: L06/d:56.
- 1344x1344 ở 4x4 là 9216 + 576 ≈ 9800: L06/d:58.
- 1120x672 là 40x24 patch đã gộp, 960 token: L09/d:45.
- AnyRes-9, pool 2x2, 9 * 182 + 182 = 1820: L08/d:37.
- 32 * 196 = 6272: L08/d:39.
- fps_max = B / (T * tokens_per_frame): L09/d:92.
- 60 s ở 4 FPS với 81 token mỗi khung hình = 19440: L09/d:97.

## Training recipes (comparison, 5 rows)
- Đầu tiên: chỉ huấn luyện MLP trên 558k cặp L05/d:55. SI một ảnh AnyRes L08/d:47. Tiền huấn luyện gốc L10/d:37, 46.
- Thứ hai: 158k lượt GPT-4, projector + LLM L05/d:61. Hỗn hợp OV 0.5 / 0.3 / 0.2 L08/c:109. Tinh chỉnh chỉ dẫn theo sau L10/d:46.
- Thứ ba: TT hỗn hợp tác vụ mục tiêu L08/d:49.
- Đóng băng: ViT và LLM đóng băng trong giai đoạn 1 L05/d:55. Không đặt lại trọng số L08/d:48. Không giai đoạn đóng băng projector L10/d:44.
- Dữ liệu: LAION-CC-SBU L05/d:55, LLaVA-Instruct L05/d:166. Dữ liệu LLaVA-NeXT cộng dữ liệu OneVision L08/d:47. Hỗn hợp 40/35/20/5 L10/d:39-42.

## Defaults in the lessons (defaults, 8)
- anyres_cost tile và thumb 336: L06/c:64. 576 mỗi tile 336: L05/c:131, L06/d:56.
- square_cost side 336: L06/c:92.
- image_tokens=576: L05/c:116.
- MRoPEConfig base 10000.0: L09/c:24.
- Video Qwen2-VL mặc định 1-2 FPS, số khung hình bất kỳ: L09/d:48.
- Ngân sách bộ lập kế hoạch đồ chơi OneVision = 4096: L08/c:125.
- Ngân sách FPS động = 32768, 81 token sau pool 3x: L09/c:124, 132.
- dvd_throughput llm_tokens 128: L10/c:52-53.

## Troubleshooting (troubleshooting, 6)
- Đổi kích thước vuông làm biến dạng chữ và nhãn biểu đồ: L06/d:25. Giới hạn pixel tối đa, tỷ lệ gốc: L06/d:94.
- AnyRes 4x4 khoảng 9800 token, M-RoPE không có chi phí tile: L06/d:58, 66.
- Mask chéo khối, cu_seqlens: L06/d:40, 76-83.
- Thứ tự chương trình học sai làm giảm hiệu suất ảnh: L08/d:51.
- GSM8K giảm 5-10 điểm từ hậu kỳ: L10/d:27. Sàn văn bản 40%: L10/c:92.
- Co giãn MRoPE-v2 cho phạm vi tần số video dài: L09/d:60.

## Abbreviations (glossary, 6)
- M-RoPE: L06/d:137, L09/d:148.
- V2PE: L10/d:50-56, 129.
- NaFlex 256/729/1024: L06/d:70, 136.
- ViR: L10/d:62, 130.
- DvD: L10/d:68, 131.
- SI, OV, TT: L08/d:47-49.

## Questions (qa, 5)
- MLP thắng Q-Former, loss LM, đổi LLM, context 32k-128k+: L05/d:76-78, 109.
- OneVision cố định ngân sách và điều chỉnh pooling, Qwen2.5-VL tăng theo đầu vào: L08/d:83.
- M-RoPE (t, h, w), t = 0 cho ảnh, không bảng: L09/d:46, 84.
- Chi phí gốc: tính toán, khan hiếm dữ liệu, không tái sử dụng LLM: L10/d:88-90.
- DvD 8B + bộ mã hóa 400M tăng thông lượng gần gấp đôi: L10/d:70.
