---
id: edge-inference
title: Edge Inference Targets
code: EI
subtitle: Chọn một đích edge và một định dạng lượng tử hóa. Các trần băng thông, định dạng, bước xuất và phép đo trên thiết bị.
hue: 262
sources: phases/17-infrastructure-and-production/12-edge-inference, phases/04-computer-vision/15-real-time-edge, phases/10-llms-from-scratch/11-quantization
source_hash: a5869cfd5f78f468
---

## Four edge targets side by side
type: comparison
span: 2
from: phases/17-infrastructure-and-production/12-edge-inference/docs/en.md, phases/17-infrastructure-and-production/12-edge-inference/code/main.py

| Yếu tố | Apple ANE | Qualcomm Hexagon | WebGPU / WebLLM | NVIDIA Jetson |
|---|---|---|---|---|
| Đỉnh | 38 TOPS, M4 / A18 | 45 TOPS, X Elite / 8 Gen 4 | GPU trình duyệt, không cài đặt | Orin Nano Super, AGX Orin, Thor |
| Bộ nhớ | Hợp nhất, không sao chép | Miền bộ nhớ riêng biệt | Mức phạt trình duyệt ~25% | Bị giới hạn bởi bộ nhớ trên Nano |
| Truy cập | Core ML hoặc MPS | QNN SDK, AI Hub | Các compute shader WebGPU | vLLM, TensorRT Edge-LLM |
| Định dạng | Trọng số INT4 + activation FP16 | QNN INT8 / INT4 | Q4 MLC (`q4f16_1`) | Q4 GGUF, TRT-LLM INT4, NVFP4 |
| Quan sát được | Ước tính 8 tok/s, A18, 8B Q4 | 7 tok/s, 8 Gen 3, 8B Q4 | ~41 tok/s, M3 Max, 8B Q4 | ~40 tok/s, AGX Orin, gpt-oss-20b |
| Giới hạn | ANE native cần Core ML | Chuyển đổi từ PyTorch hoặc ONNX | Độ bao phủ di động ~70-75% | Nano chứa vừa các mô hình 3B |

## Use each target when
type: concepts
from: phases/17-infrastructure-and-production/12-edge-inference/docs/en.md, phases/10-llms-from-scratch/11-quantization/docs/en.md

- **Apple ANE**: một ứng dụng iOS. Chuyển đổi bằng Core ML. Các trọng số INT4 cộng các activation FP16.
- **Qualcomm Hexagon**: các điện thoại Snapdragon và laptop Windows ARM. Chuyển đổi bằng QNN hoặc AI Hub.
- **WebGPU / WebLLM**: một ứng dụng trình duyệt không cần cài đặt. Giữ một phương án dự phòng máy chủ trên cùng API tương thích OpenAI.
- **Jetson Orin Nano Super**: Llama 3.2 3B hoặc Phi-3 trên 8GB.
- **Jetson AGX / Thor**: các mô hình lớn hơn, NVFP4 cộng FP8 KV, EAGLE-3.
- **GGUF Q4_K_M**: CPU và các laptop Apple Silicon.
- **GPTQ hoặc AWQ INT4**: suy luận GPU với CUDA hoặc ROCm.

## Decode ceiling
type: annotated-code
lang: python
from: phases/17-infrastructure-and-production/12-edge-inference/code/main.py

```python
def ceiling(target: Target, model_gb: float) -> float:
    seconds_per_token = model_gb / target.bandwidth_gb_s  # all weights per token
    return 1 / seconds_per_token  # tok/s upper bound
model_gb = 4.7  # Llama 3.1 8B Q4
Target("Apple A18 (iPhone 16)",   60,   8,  "phone with ANE")  # GB/s, observed tok/s
Target("Snapdragon 8 Gen 3",      77,   7,  "mid/high Android")
Target("WebGPU on M3 Max",       400,  41,  "browser penalty ~25%")
Target("Jetson AGX Orin",        205,  45,  "edge-datacenter bridge")
```

## Bandwidth math
type: concepts
from: phases/17-infrastructure-and-production/12-edge-inference/docs/en.md

- **Quy tắc**: giải mã đọc toàn bộ tập trọng số cho mỗi token.
- **7B Q4**: 3.5 GB. Tại 50 GB/s một token mất 70 ms, ~14 tok/s.
- **Di động cao cấp**: 90 GB/s cho ~25 tok/s.
- **HBM3 tại 3 TB/s**: 1.2 ms mỗi token, trần 830 tok/s.
- **Khoảng cách**: 30-50x giữa DRAM trung tâm dữ liệu và di động.
- **Ngữ cảnh dài**: mô hình 4 GB cộng KV 2 GB tại 32K trên một điện thoại 8 GB là OOM.
- **Ngữ cảnh trên edge**: giữ 4K-8K trừ khi bạn chấp nhận Q4 KV.

## Quantization formats, Llama 3 70B
type: comparison
from: phases/10-llms-from-scratch/11-quantization/docs/en.md

| Yếu tố | FP16 | FP8 | AWQ INT4 | GGUF Q4_K_M |
|---|---|---|---|---|
| Kích thước | 140GB | 70GB | 35GB | 40GB |
| Perplexity | 3.12 | 3.14 | 4.18 | 4.25 |
| MMLU | 79.5% | 79.3% | 78.1% | 77.9% |
| Token/giây | 38, A100 | 55, A100 | 75, A100 | 28, CPU |
| Tốt nhất cho | Đường cơ sở | Các triển khai H100 | Suy luận GPU | CPU, Metal |

## Quantize and dequantize
type: annotated-code
lang: python
from: phases/10-llms-from-scratch/11-quantization/docs/en.md

```python
scale = max(abs(tensor)) / 127  # symmetric INT8
quantized = clamp(round(tensor / scale), -128, 127)
reconstructed = quantized * scale  # error at most scale / 2
quantized = round(tensor / scale) + zero_point  # asymmetric, for ReLU outputs
```

## Tasks
type: task-table
span: 2
from: phases/17-infrastructure-and-production/12-edge-inference/docs/en.md, phases/04-computer-vision/15-real-time-edge/docs/en.md, phases/04-computer-vision/15-real-time-edge/code/main.py, phases/10-llms-from-scratch/11-quantization/docs/en.md

| Tác vụ | Mã |
|---|---|
| Các trần giải mã edge, bài 12 | `code/main.py` |
| Đo p50, p95, p99 trên thiết bị | `measure_latency(model, input_shape, device="cpu", warmup=10, iters=50)` |
| Đo thời gian công việc GPU đúng cách | `torch.cuda.synchronize()` trước và sau khối được đo thời gian |
| Cấu hình PTQ INT8 tĩnh | `model.qconfig = tq.get_default_qconfig(backend)` |
| Xuất sang ONNX | `torch.onnx.export(model, sample_input, path, opset_version=17)` |
| GPTQ INT4 | `GPTQConfig(bits=4, group_size=128)` |
| GGUF Q4_K_M | `llama.cpp/build/bin/llama-quantize llama-8b-f16.gguf llama-8b-q4km.gguf Q4_K_M` |
| Các trọng số WebLLM | `mlc_llm convert_weight` cộng một `.wasm` đã biên dịch |

## Vision deployment path
type: flow
from: phases/04-computer-vision/15-real-time-edge/docs/en.md

1. **Chọn một backbone**: dưới 3M tham số, MobileNetV3-Small. 3-10M, EfficientNet-Lite-B0.
2. **Đo lường**: warmup 5-10 lượt. Cố định kích thước đầu vào ở độ phân giải production.
3. **Lượng tử hóa**: INT8 tĩnh sau huấn luyện. Xác minh mức mất độ chính xác dưới 1%.
4. **Xuất**: PyTorch sang ONNX. `dynamic_axes` cho phép bất kỳ kích thước batch nào.
5. **Runtime**: TensorRT trên Jetson. Core ML trên iOS. TFLite trên Android.
6. **Quyết định**: từ một bảng mô hình, độ trễ, bộ nhớ và độ chính xác được đo trên thiết bị.

## Troubleshooting
type: troubleshooting
from: phases/17-infrastructure-and-production/12-edge-inference/docs/en.md, phases/04-computer-vision/15-real-time-edge/docs/en.md, phases/10-llms-from-scratch/11-quantization/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| 8B Q4 ở 3 tok/s trên iPhone 16 Pro | Khoảng cách băng thông di động | Mô hình nhỏ hơn hoặc ít bit hơn |
| OOM ở ngữ cảnh dài trên một điện thoại | KV cache cho 32K là 2 GB | Giữ ngữ cảnh ở 4K-8K hoặc dùng Q4 KV |
| WebLLM từ chối một tệp GGUF | GGUF không được hỗ trợ | Chuyển sang Q4 MLC (`q4f16_1`) |
| llama.cpp trên iOS bỏ qua ANE | Backend Metal dùng MPS | Chuyển đổi bằng Core ML |
| Không có WebGPU trên một trình duyệt Android cũ | Cần Chrome v121+ | Chuyển sang API máy chủ dự phòng |
| Các số liệu độ trễ đầu tiên quá cao | Các cache lạnh và JIT | Warmup bằng 5-10 lượt giả |
| Đầu ra INT4 ngây thơ là rác | Các lỗi làm tròn tích lũy | GPTQ hoặc AWQ với dữ liệu hiệu chuẩn |
| Chênh lệch perplexity trên 2.0 | Đã có điều gì đó sai | Kiểm tra lại. Dưới 0.5 là xuất sắc |

## Format glossary
type: glossary
from: phases/10-llms-from-scratch/11-quantization/docs/en.md

- **BF16**: 8 bit số mũ, 7 bit phần định trị. Cùng khoảng với FP32.
- **FP8 E4M3**: các trọng số và activation cho suy luận.
- **FP8 E5M2**: các gradient trong huấn luyện. Khoảng rộng hơn.
- **INT8**: 256 giá trị từ -128 đến 127. Cần một hệ số tỷ lệ.
- **INT4**: 16 mức. Cần GPTQ hoặc AWQ cho chất lượng.
- **GGUF**: tệp llama.cpp với các lớp độ chính xác hỗn hợp.
- **PTQ**: lượng tử hóa sau huấn luyện. 128-1024 ví dụ hiệu chuẩn.
- **QAT**: lượng tử hóa giả trong huấn luyện. Tốt hơn ở INT4 và INT2.

## Q&A
type: qa
from: phases/17-infrastructure-and-production/12-edge-inference/docs/en.md, phases/04-computer-vision/15-real-time-edge/docs/en.md, phases/10-llms-from-scratch/11-quantization/docs/en.md

- **Tại sao tính toán là thứ yếu trên edge?** Giải mã bị giới hạn bởi bộ nhớ. Băng thông đặt ra trần.
- **WebLLM nhanh bao nhiêu so với native?** Khoảng 70-80% của native trên cùng backend.
- **FLOP hay độ trễ?** FLOP cho tìm kiếm kiến trúc. Độ trễ trên thiết bị cho triển khai.
- **PTQ hay QAT cho thị giác?** PTQ tĩnh cho 95% lợi ích với 5% công sức.
- **FP8 có an toàn không?** Có trên H100. Nhanh hơn 30-50% với mức mất chất lượng dưới 0.1%.
