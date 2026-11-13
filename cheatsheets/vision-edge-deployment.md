---
id: vision-edge-deployment
title: Vision Pipelines and Edge Deployment
code: VP
subtitle: Đo, lượng tử hóa, xuất và phục vụ pipeline thị giác. Định cỡ giải mã LLM trên các thiết bị edge mục tiêu theo băng thông bộ nhớ.
hue: 25
sources: phases/04-computer-vision/15-real-time-edge, phases/04-computer-vision/16-vision-pipeline-capstone, phases/17-infrastructure-and-production/12-edge-inference
source_hash: bbe79d292f291682
---

## Vision pipeline stages
type: architecture
from: phases/04-computer-vision/16-vision-pipeline-capstone/docs/en.md

```arch
node | req | 1,1 | HTTP request | image bytes | client
node | load | 2,1 | Decode | preprocess | process
node | det | 3,1 | Detector | YOLO or Mask R-CNN | gpu
node | crop | 4,1 | Crop and resize | each detection | process
node | cls | 4,2 | Classifier | ConvNeXt-Tiny | gpu
node | agg | 3,2 | Aggregate | detections and classes | process
node | schema | 2,2 | Pydantic | validation | process
node | resp | 1,2 | JSON response | | client
edge | req | load |
edge | load | det |
edge | det | crop |
edge | crop | cls |
edge | cls | agg |
edge | agg | schema |
edge | schema | resp |
```

## Tasks in code
type: task-table
from: phases/04-computer-vision/15-real-time-edge/docs/en.md, phases/04-computer-vision/15-real-time-edge/code/main.py, phases/04-computer-vision/16-vision-pipeline-capstone/code/main.py

| Tác vụ | Mã |
|---|---|
| Các phân vị độ trễ | `measure_latency(model, input_shape)` |
| Đếm tham số | `parameter_count(model)` |
| Ước lượng FLOPs | `flops_estimate(model, input_shape)` |
| Lượng tử hóa tĩnh INT8 | `quantise_ptq(model, calibration_loader)` |
| Xuất sang ONNX | `export_onnx(model, sample_input)` |
| So sánh 4 backbone | `compare_backbones(resolution=160)` |
| Chạy pipeline | `pipe.run(img, image_id="demo")` |
| Đo thời gian từng giai đoạn | `benchmark(pipe, num_runs=10)` |

## Measure latency correctly
type: annotated-code
lang: python
from: phases/04-computer-vision/15-real-time-edge/code/main.py, phases/04-computer-vision/15-real-time-edge/docs/en.md

```python
model = model.to(device).eval()
with torch.no_grad():
    for _ in range(warmup):                 # 5 in code, 10 in the docs
        model(x)
    torch.cuda.synchronize()                # before and after, on cuda only
    t0 = time.perf_counter()
    model(x)
    times.append((time.perf_counter() - t0) * 1000)  # milliseconds
times.sort()
p50 = times[len(times) // 2]
p95 = times[int(len(times) * 0.95)]         # report percentiles, not the mean
```

## Quantise and export
type: annotated-code
lang: python
from: phases/04-computer-vision/15-real-time-edge/docs/en.md

```python
import torch.ao.quantization as tq
model.qconfig = tq.get_default_qconfig(backend)  # backend="x86"
tq.prepare(model, inplace=True)                  # inserts observers
for x, _ in calibration_loader:
    model(x)                                     # calibrate with real data
tq.convert(model, inplace=True)                  # fuse and quantise
torch.onnx.export(model, sample_input, path,
    input_names=["input"], output_names=["output"],
    dynamic_axes={"input": {0: "batch"}, "output": {0: "batch"}},  # any batch size
    opset_version=17)                            # safe default in 2026
```

## Serve and run
type: command-table
from: phases/04-computer-vision/16-vision-pipeline-capstone/docs/en.md, phases/04-computer-vision/15-real-time-edge/docs/en.md, phases/04-computer-vision/15-real-time-edge/code/main.rs, phases/17-infrastructure-and-production/12-edge-inference/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `uvicorn main:app --host 0.0.0.0 --port 8000` | Khởi động dịch vụ FastAPI |
| `curl -F 'file=@dog.jpg' http://localhost:8000/detect` | Gửi một ảnh tải lên |
| `rustc --edition 2021 -O code/main.rs` | Build benchmark edge Rust |
| `code/main.py` (bài học 17.12) | In các mức trần giải mã cho mỗi thiết bị edge mục tiêu |
| `trtexec` | Số liệu CLI độc lập TensorRT |
| `benchmark_app` | Số liệu CLI độc lập OpenVINO |

## Measurement discipline
type: flow
from: phases/04-computer-vision/15-real-time-edge/docs/en.md

1. **Khởi động**: chạy 5-10 lượt forward giả. Bỏ qua chúng.
2. **Đồng bộ**: gọi `torch.cuda.synchronize()` trước và sau block được đo thời gian.
3. **Cố định kích thước đầu vào**: dùng độ phân giải production. 224x224 không phải 512x512.
4. **Đo thời gian**: dùng `time.perf_counter()` quanh mỗi lượt.
5. **Báo cáo**: đưa ra p50, p95 và p99. Trung bình che giấu phần đuôi.
6. **Quyết định**: dùng FLOPs cho tìm kiếm kiến trúc. Dùng độ trễ trên thiết bị để phát hành.

## Defaults and numbers
type: defaults
from: phases/04-computer-vision/15-real-time-edge/docs/en.md, phases/04-computer-vision/15-real-time-edge/code/main.py, phases/04-computer-vision/16-vision-pipeline-capstone/docs/en.md, phases/04-computer-vision/16-vision-pipeline-capstone/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `opset_version` | 17 | Xuất ONNX |
| Vòng lặp độ trễ | `warmup=10, iters=50` | Tài liệu. Mã dùng 5 và 20 |
| `min_crop` | 32 | Tài liệu. Mã dùng 16. Box nhỏ hơn bỏ qua bộ phân loại |
| Đổi kích thước crop | 224 | Tài liệu. Mã dùng 64 |
| `backend` | x86 | qconfig PTQ |
| Cửa sổ micro-batch | 20ms | Thu thập yêu cầu, rồi gom batch |
| Mất độ chính xác INT8 | 0.1-1 | Điểm phần trăm với PTQ tĩnh |
| Thời gian các giai đoạn CPU | 300-500 ms | Phát hiện. Tiền xử lý khoảng 3 ms |

## Edge targets and formats
type: concepts
from: phases/17-infrastructure-and-production/12-edge-inference/docs/en.md

- **Apple ANE**: 38 TOPS, bộ nhớ hợp nhất. Trọng số INT4 + activation FP16 thông qua Core ML.
- **Qualcomm Hexagon**: 45 TOPS. QNN INT8 / INT4 thông qua các bộ chuyển đổi AI Hub.
- **WebGPU / WebLLM**: Q4 MLC (`q4f16_1`) với `mlc_llm convert_weight`. GGUF không được hỗ trợ.
- **Jetson Orin Nano**: Q4 GGUF hoặc TRT-LLM INT4. Bị giới hạn bởi bộ nhớ.
- **Jetson AGX / Thor**: NVFP4 + KV FP8 trên hướng Edge-LLM.
- **Runtime thị giác**: xuất PyTorch sang ONNX, rồi chọn ONNX Runtime, TensorRT, Core ML hoặc TFLite.

## Bandwidth sets the decode ceiling
type: concepts
from: phases/17-infrastructure-and-production/12-edge-inference/docs/en.md, phases/17-infrastructure-and-production/12-edge-inference/code/main.py, phases/04-computer-vision/15-real-time-edge/docs/en.md

- **Mức trần**: $\text{tok/s} = \frac{\text{bandwidth (GB/s)}}{\text{model size (GB)}}$. Giải mã đọc tất cả trọng số mỗi token.
- **Di động**: 3.5 GB ở 50 GB/s mất 70 ms. Mức trần là ~14 tok/s.
- **Trung tâm dữ liệu**: HBM3 ở 3 TB/s xử lý hết 3.5 GB trong 1.2 ms. Mức trần là 830 tok/s.
- **Khoảng cách**: băng thông trung tâm dữ liệu so với edge là 30-50x.
- **Context điện thoại**: mô hình 4 GB + KV cache 2 GB cho 32K token trên RAM 8 GB = OOM. Giữ 4K-8K.
- **FLOPs conv**: $2 \, c_{in} \, c_{out} \, k_h \, k_w \, h \, w$ cho một lớp conv.
- **INT8**: kích thước mô hình và băng thông bộ nhớ giảm 4x. Tính toán giảm 2-4x.

## Troubleshooting
type: troubleshooting
from: phases/04-computer-vision/15-real-time-edge/docs/en.md, phases/04-computer-vision/16-vision-pipeline-capstone/docs/en.md, phases/17-infrastructure-and-production/12-edge-inference/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Các lần đo đầu chậm | Cache lạnh và biên dịch JIT | Khởi động 5-10 lượt |
| Độ trễ GPU trông rất nhỏ | Bạn đo điều phối kernel | Đồng bộ quanh block được đo thời gian |
| Crop trả về rỗng | Box ở dạng (cx, cy, w, h) | Kiểm tra (x1, y1, x2, y2) với Pydantic |
| Crop thất bại ở rìa | Box vượt giới hạn | Chặn trong kích thước ảnh |
| Tải lên hỏng trả 500 | Không kiểm tra giải mã | Trả 400 với lỗi có tên |
| Yêu cầu đầu tiên thất bại | Mô hình tải muộn | Tải khi dịch vụ khởi động |
| Điện thoại OOM trên context dài | KV cache cho 32K token | Giữ context ở 4K-8K |
| Mất độ chính xác PTQ quá cao | PTQ tĩnh không đủ | Dùng QAT với dữ liệu có nhãn |

## Abbreviations
type: glossary
from: phases/04-computer-vision/15-real-time-edge/docs/en.md, phases/17-infrastructure-and-production/12-edge-inference/docs/en.md

- **PTQ**: lượng tử hóa sau huấn luyện. Lượng tử hóa mô hình đã huấn luyện mà không huấn luyện lại.
- **QAT**: huấn luyện nhận biết lượng tử hóa. Độ chính xác tốt nhất. Cần dữ liệu có nhãn.
- **ONNX**: định dạng mô hình trung lập. Mọi runtime chủ đạo đều đọc nó.
- **FLOPs**: các phép toán dấu phẩy động mỗi lượt forward. Đại lượng đại diện thô cho tính toán.
- **ANE**: Apple Neural Engine. NPU trên thiết bị với bộ nhớ hợp nhất.
- **QNN**: Qualcomm Neural Network SDK. Cung cấp quyền truy cập Hexagon.
- **Bộ nhớ hợp nhất**: CPU và NPU thấy cùng RAM. Không có chi phí sao chép.

## Questions
type: qa
from: phases/04-computer-vision/15-real-time-edge/docs/en.md, phases/04-computer-vision/16-vision-pipeline-capstone/docs/en.md, phases/17-infrastructure-and-production/12-edge-inference/docs/en.md

- **Mô hình nào cho dưới 3M tham số?** MobileNetV3-Small. Nó biên dịch ở mọi nơi.
- **Mô hình nào cho 10-20M tham số?** ConvNeXt-Tiny. Nó thân thiện với CPU.
- **Tại sao nhiều FLOPs hơn có thể chạy nhanh hơn?** Conv depthwise biên dịch tốt. Conv 7x7 lớn thì không.
- **Độ trễ pipeline đi đâu?** Tiền xử lý trên CPU. Bộ phát hiện chiếm 70-90% thời gian GPU.
- **Tại sao giải mã edge chậm?** Giải mã bị giới hạn bởi bộ nhớ. Tính toán là thứ yếu.

## Tips
type: tips
from: phases/04-computer-vision/15-real-time-edge/docs/en.md, phases/04-computer-vision/16-vision-pipeline-capstone/docs/en.md

- Lượng tử hóa mọi mô hình edge sang INT8 trừ khi bạn có lý do cụ thể để không làm vậy.
- Đo mọi ô trong bảng trên thiết bị mục tiêu, không phải máy trạm.
- Ghi log tên mô hình và hash trọng số trong mỗi phản hồi.
- Ghi log thời gian mọi giai đoạn với trace ID cho từng yêu cầu.
- Nếu bộ phân loại hết thời gian chờ, trả về các phát hiện không có phân loại.
