# Evidence: cheatsheets/vision-edge-deployment.md

Abbreviations: L15 = phases/04-computer-vision/15-real-time-edge, L16 = phases/04-computer-vision/16-vision-pipeline-capstone, L1712 = phases/17-infrastructure-and-production/12-edge-inference. d = docs/en.md, c = code/main.py, r = code/main.rs.

## Vision pipeline stages (architecture, 8 nodes, 7 edges)
- Yêu cầu HTTP + byte ảnh: L16/d:31
- Giải mã + tiền xử lý: L16/d:31
- Bộ phát hiện (YOLO / Mask R-CNN): L16/d:32
- Crop + đổi kích thước từng phát hiện: L16/d:33
- Bộ phân loại (ConvNeXt-Tiny): L16/d:34
- Tổng hợp phát hiện + lớp: L16/d:35
- Kiểm tra Pydantic: L16/d:36
- Phản hồi JSON: L16/d:37
- Bảy giai đoạn theo thứ tự: L16/d:31-37, 46

## Tasks in code (task-table, 8 rows)
- measure_latency(model, input_shape, ...): L15/c:6, L15/d:117
- parameter_count(model): L15/c:32
- flops_estimate(model, input_shape): L15/c:36
- quantise_ptq(model, calibration_loader, backend="x86"): L15/d:183
- export_onnx(model, sample_input, path="model.onnx"): L15/d:200
- compare_backbones(resolution=160), bốn ứng viên: L15/c:64-73, 95
- pipe.run(img, image_id="demo"): L16/c:200
- benchmark(pipe, num_runs=10): L16/c:206

## Measure latency correctly (annotated-code, 11 lines)
- model.to(device).eval(): L15/c:7
- torch.no_grad và vòng lặp warmup: L15/c:9-11
- warmup=5 trong mã: L15/c:6. warmup=10 trong tài liệu: L15/d:117
- torch.cuda.synchronize trên cuda: L15/c:12-21
- time.perf_counter và ms: L15/c:18-22
- times.sort, p50, p95: L15/c:23-26
- báo cáo các phân vị, không chỉ trung bình: L15/d:143

## Quantise and export (annotated-code, 11 lines)
- import torch.ao.quantization as tq: L15/d:184
- model.qconfig = tq.get_default_qconfig(backend), backend="x86": L15/d:183, 186
- tq.prepare(model, inplace=True), chèn observer: L15/d:187, 195
- vòng lặp hiệu chuẩn: L15/d:188-190, hiệu chuẩn bằng dữ liệu thực: L15/d:195
- tq.convert(model, inplace=True), hợp nhất + lượng tử hóa: L15/d:191, 195
- torch.onnx.export với input_names, output_names, dynamic_axes: L15/d:202-208
- dynamic_axes cho kích thước batch tùy ý: L15/d:214
- opset_version=17, mặc định an toàn năm 2026: L15/d:209, 214

## Serve and run (command-table, 6 rows)
- uvicorn main:app --host 0.0.0.0 --port 8000: L16/d:268
- curl -F 'file=@dog.jpg' http://localhost:8000/detect: L16/d:268
- rustc --edition 2021 -O code/main.rs: L15/r:9
- code/main.py tính mức trần giải mã cho mỗi mục tiêu: L1712/d:96
- trtexec (TensorRT) số liệu CLI độc lập: L15/d:241
- benchmark_app (OpenVINO) số liệu CLI độc lập: L15/d:241

## Measurement discipline (flow, 6 steps)
1. Khởi động 5-10 lượt giả: L15/d:54
2. torch.cuda.synchronize() trước và sau: L15/d:55
3. Cố định kích thước đầu vào, 224x224 không phải 512x512: L15/d:56
4. time.perf_counter(): L15/d:143
5. p50, p95, p99, trung bình che giấu phần đuôi: L15/d:44, 143
6. FLOPs cho tìm kiếm kiến trúc, độ trễ trên thiết bị cho triển khai: L15/d:62

## Defaults and numbers (defaults, 8 rows)
- opset_version 17: L15/d:209, 214
- warmup=10, iters=50 trong tài liệu, 5 và 20 trong mã: L15/d:117, L15/c:6
- min_crop 32 trong tài liệu, 16 trong mã: L16/d:139, L16/c:71. Bỏ qua box nhỏ: L16/d:84
- đổi kích thước crop 224 trong tài liệu, 64 trong mã: L16/d:192, L16/c:128
- backend x86: L15/d:183
- cửa sổ micro-batch 20ms: L16/d:92
- Mất độ chính xác INT8 0.1-1 điểm phần trăm: L15/d:66
- CPU phát hiện 300-500 ms, tiền xử lý ~3 ms: L16/d:309

## Edge targets and formats (concepts, 6 bullets)
- Apple ANE 38 TOPS, bộ nhớ hợp nhất, trọng số INT4 + activation FP16, Core ML: L1712/d:33, 36, 67
- Qualcomm Hexagon 45 TOPS, QNN INT8 / INT4, bộ chuyển đổi AI Hub: L1712/d:40, 68
- WebGPU / WebLLM Q4 MLC (q4f16_1), mlc_llm convert_weight, GGUF không được hỗ trợ: L1712/d:69
- Jetson Orin Nano Q4 GGUF hoặc TRT-LLM INT4, bị giới hạn bởi bộ nhớ: L1712/d:70
- Jetson AGX / Thor NVFP4 + KV FP8, hướng Edge-LLM: L1712/d:71
- PyTorch sang ONNX, rồi chọn runtime: L15/d:91, 237-239

## Bandwidth sets the decode ceiling (concepts, 7 bullets)
- mức trần = băng thông / kích thước mô hình, giải mã đọc toàn bộ trọng số mỗi token: L1712/d:27, L1712/c:34-36
- 3.5 GB ở 50 GB/s mất 70 ms, ~14 tok/s: L1712/d:27
- HBM3 3 TB/s, 1.2 ms, 830 tok/s: L1712/d:29
- Khoảng cách 30-50x: L1712/d:87
- Mô hình 4 GB + KV 2 GB cho 32K trên 8 GB = OOM, giữ 4K-8K: L1712/d:75
- FLOPs conv 2 * c_in * c_out * kh * kw * h * w: L15/d:160
- INT8 kích thước và băng thông giảm 4x, tính toán 2-4x: L15/d:66

## Troubleshooting (troubleshooting, 8 rows)
- Cache lạnh và JIT, khởi động 5-10: L15/d:54
- Không synchronize thì bạn đo điều phối: L15/d:55
- Box (cx, cy, w, h) không qua Pydantic tại ranh giới, crop rỗng: L16/d:68
- Box vượt giới hạn, chặn: L16/d:83
- Tải lên hỏng, 400 với mã cụ thể, không phải 500: L16/d:85
- Lỗi tải mô hình, thất bại khi khởi động: L16/d:86
- Điện thoại OOM trên context dài, giữ 4K-8K: L1712/d:75
- QAT khi mất mát PTQ không thể chấp nhận, cần dữ liệu có nhãn: L15/d:72, 74

## Abbreviations (glossary, 7 bullets)
- PTQ: L15/d:263
- QAT: L15/d:264
- ONNX: L15/d:265
- FLOPs: L15/d:261
- ANE: L1712/d:114
- QNN: L1712/d:123
- Bộ nhớ hợp nhất: L1712/d:120

## Questions (qa, 5 bullets)
- < 3M tham số MobileNetV3-Small, biên dịch ở mọi nơi: L15/d:97
- 10-20M ConvNeXt-Tiny, thân thiện với CPU: L15/d:99
- Nhiều FLOPs hơn có thể nhanh hơn, depthwise so với 7x7: L15/d:60
- Tiền xử lý là block lớn nhất, bộ phát hiện chiếm 70-90% thời gian GPU: L16/d:74-75
- Giải mã bị giới hạn bởi bộ nhớ, tính toán thứ yếu: L1712/d:12, 3

## Tips (tips, 5 bullets)
- Lượng tử hóa tất cả sang INT8 trừ khi có lý do cụ thể: L15/d:103
- Đo mọi ô trên thiết bị mục tiêu: L15/d:48
- Ghi log tên mô hình và hash trọng số: L16/d:315
- Trace ID cho từng yêu cầu với thời gian các giai đoạn: L16/d:316
- Phương án dự phòng khi bộ phân loại hết thời gian chờ: L16/d:317
