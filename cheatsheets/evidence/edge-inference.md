# Evidence: cheatsheets/edge-inference.md

Abbreviations: E12 = phases/17-infrastructure-and-production/12-edge-inference. CV15 = phases/04-computer-vision/15-real-time-edge. Q11 = phases/10-llms-from-scratch/11-quantization.

## Four edge targets side by side (comparison)
- Đỉnh 38 TOPS ANE, 45 TOPS Hexagon, WebGPU không cài đặt, họ Jetson: E12/docs/en.md:33, 39-40, 51, 58-60
- Bộ nhớ hợp nhất không sao chép, miền riêng biệt, mức phạt trình duyệt ~25%, Nano bị giới hạn bởi bộ nhớ: E12/docs/en.md:33, 40, E12/code/main.py:29, E12/docs/en.md:70
- Truy cập Core ML hoặc MPS, QNN SDK và AI Hub, các compute shader WebGPU, vLLM và TensorRT Edge-LLM: E12/docs/en.md:34, 41, 51, 59, 61
- Các định dạng INT4 + FP16, QNN INT8/INT4, Q4 MLC q4f16_1, Q4 GGUF / TRT-LLM INT4 / NVFP4: E12/docs/en.md:67-71
- Quan sát được A18 8, 8 Gen 3 7, WebGPU M3 Max 41, AGX Orin ~40 gpt-oss-20b: E12/code/main.py:26, 27, 29, E12/docs/en.md:59
- Các giới hạn: ANE native cần Core ML, chuyển đổi từ PyTorch/ONNX, độ bao phủ ~70-75%, Nano chứa vừa 3B: E12/docs/en.md:35, 41, 54, 58

## Use each target when (concepts)
- iOS Core ML INT4 + FP16: E12/docs/en.md:36
- Hexagon QNN / AI Hub, laptop Windows ARM: E12/docs/en.md:41, E12/code/main.py:28
- WebGPU không cài đặt, dự phòng máy chủ cùng API tương thích OpenAI: E12/docs/en.md:51, 105
- Orin Nano Super 8GB, Llama 3.2 3B, Phi-3: E12/docs/en.md:58
- AGX / Thor NVFP4 + FP8 KV, EAGLE-3: E12/docs/en.md:60, 71
- GGUF Q4_K_M CPU và Apple Silicon: Q11/docs/en.md:163, 181
- GPTQ/AWQ suy luận GPU CUDA, ROCm: Q11/docs/en.md:175-180

## Decode ceiling (annotated-code)
- hàm trần: E12/code/main.py:34-36
- model_gb 4.7 Llama 3.1 8B Q4: E12/code/main.py:46-47
- Các hàng đích A18, 8 Gen 3, WebGPU M3 Max, AGX Orin: E12/code/main.py:26, 27, 29, 23

## Bandwidth math (concepts)
- Giải mã đọc toàn bộ các trọng số mỗi token: E12/docs/en.md:27
- 3.5 GB, 50 GB/s, 70 ms, ~14 tok/s: E12/docs/en.md:27
- 90 GB/s ~25 tok/s: E12/docs/en.md:27
- HBM3 3 TB/s 1.2 ms 830 tok/s: E12/docs/en.md:29
- khoảng cách 30-50x: E12/docs/en.md:3, 87
- điện thoại 8 GB, mô hình 4 GB + KV 2 GB tại 32K = OOM: E12/docs/en.md:75
- 4K-8K trừ khi Q4 KV: E12/docs/en.md:75

## Quantization formats, Llama 3 70B (comparison)
- Hàng kích thước 140GB, 70GB, 35GB, 40GB: Q11/docs/en.md:202-206
- Hàng perplexity 3.12, 3.14, 4.18, 4.25: Q11/docs/en.md:202-206
- Hàng MMLU 79.5, 79.3, 78.1, 77.9: Q11/docs/en.md:202-206
- Hàng token/giây 38, 55, 75 trên A100, 28 trên CPU: Q11/docs/en.md:202-206
- Tốt nhất cho: FP8 H100 Q11/docs/en.md:71, 212. AWQ/GPTQ GPU: Q11/docs/en.md:179-180. GGUF CPU + Metal: Q11/docs/en.md:171, 181

## Quantize and dequantize (annotated-code)
- scale / 127, clamp round -128 127: Q11/docs/en.md:100-101
- reconstructed = quantized * scale, sai số scale / 2: Q11/docs/en.md:95, 104
- zero_point bất đối xứng, ReLU: Q11/docs/en.md:108

## Tasks (task-table)
- code/main.py các trần: E12/docs/en.md:96
- measure_latency(model, input_shape, device="cpu", warmup=10, iters=50): CV15/docs/en.md:117
- torch.cuda.synchronize() trước và sau: CV15/docs/en.md:55
- model.qconfig = tq.get_default_qconfig(backend): CV15/docs/en.md:186
- torch.onnx.export, opset_version=17: CV15/docs/en.md:202, 209, 214
- GPTQConfig(bits=4, group_size=128): Q11/docs/en.md:783
- llama-quantize Q4_K_M: Q11/docs/en.md:829
- mlc_llm convert_weight + .wasm đã biên dịch: E12/docs/en.md:69

## Vision deployment path (flow)
- < 3M MobileNetV3-Small, 3-10M EfficientNet-Lite-B0: CV15/docs/en.md:97-98
- Warmup 5-10, cố định kích thước đầu vào: CV15/docs/en.md:54, 56
- PTQ tĩnh INT8, mức mất độ chính xác < 1%: CV15/docs/en.md:13, 74
- xuất ONNX, dynamic_axes bất kỳ kích thước batch nào: CV15/docs/en.md:91, 214
- TensorRT Jetson, Core ML iOS, TFLite Android: CV15/docs/en.md:238-239
- Bảng quyết định được đo trên thiết bị: CV15/docs/en.md:48

## Troubleshooting (troubleshooting)
- iPhone 16 Pro 3 tok/s, khoảng cách băng thông: E12/docs/en.md:19, 21
- KV 2 GB tại 32K OOM, giữ 4K-8K hoặc Q4 KV: E12/docs/en.md:75
- GGUF không được hỗ trợ trong WebLLM, q4f16_1: E12/docs/en.md:69
- llama.cpp Metal dùng MPS, không phải ANE: E12/docs/en.md:35
- Chrome Android v121+, dự phòng máy chủ: E12/docs/en.md:54, 105
- Các cache lạnh và JIT, warmup 5-10: CV15/docs/en.md:54
- Các lỗi làm tròn INT4 ngây thơ, hiệu chuẩn GPTQ/AWQ: Q11/docs/en.md:144
- Chênh lệch perplexity > 2.0 sai, < 0.5 xuất sắc: Q11/docs/en.md:192

## Format glossary (glossary)
- BF16 8 số mũ, 7 phần định trị, khoảng FP32: Q11/docs/en.md:49, 865
- FP8 E4M3 suy luận: Q11/docs/en.md:51
- FP8 E5M2 huấn luyện: Q11/docs/en.md:51
- INT8 256 giá trị từ -128 đến 127, hệ số tỷ lệ: Q11/docs/en.md:53
- INT4 16 mức, GPTQ/AWQ: Q11/docs/en.md:55, 868
- GGUF llama.cpp độ chính xác hỗn hợp: Q11/docs/en.md:163
- PTQ 128-1024 ví dụ hiệu chuẩn: Q11/docs/en.md:154
- QAT lượng tử hóa giả, tốt hơn INT4/INT2: Q11/docs/en.md:146

## Q&A (qa)
- Giải mã bị giới hạn bởi bộ nhớ: E12/docs/en.md:3, 62 (E12/code/main.py:62)
- WebLLM 70-80% của native: E12/docs/en.md:52
- FLOP cho tìm kiếm, độ trễ cho triển khai: CV15/docs/en.md:62
- PTQ 95% lợi ích 5% công sức: CV15/docs/en.md:74
- FP8 H100 nhanh hơn 30-50%, mất < 0.1%: Q11/docs/en.md:212
