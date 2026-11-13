---
id: managed-llm-platforms
title: Managed Platforms and Self-Hosting Compared
code: MN
subtitle: Chọn một hyperscaler, một nền tảng suy luận hoặc một engine tự host. Tính giá, tính quy mô, giảm các lần khởi động lạnh.
hue: 28
sources: phases/17-infrastructure-and-production/01-managed-llm-platforms, phases/17-infrastructure-and-production/02-inference-platform-economics, phases/17-infrastructure-and-production/10-cold-start-mitigation, phases/17-infrastructure-and-production/28-self-hosted-serving-selection
source_hash: 989d353d0e149310
---

## Three hyperscalers side by side
type: comparison
span: 2
from: phases/17-infrastructure-and-production/01-managed-llm-platforms

| Yếu tố | Bedrock | Azure OpenAI | Vertex AI |
|---|---|---|---|
| Chiến lược | Chợ mô hình | Các mô hình OpenAI độc quyền | Gemini trước |
| Danh mục | Claude, Llama, Titan, Mistral, Cohere | GPT, o-series, DALL·E, Whisper | Gemini cộng Model Garden |
| TTFT trung vị | ~75 ms theo nhu cầu | ~50 ms với các PTU | 60 ms trong `main.py` |
| Dung lượng chuyên dụng | Provisioned Throughput, $21-$50/giờ | PTU, tiết kiệm tới 70% | Theo SKU Gemini |
| Hòa vốn | Khoảng một nửa mức sử dụng đỉnh | Mức sử dụng duy trì ~40-60% | Ít được quảng cáo công khai hơn |
| Phân bổ chi phí | Application Inference Profiles | Các phạm vi, thẻ, đặt trước PTU | Dự án theo nhóm, xuất BigQuery |
| Tuân thủ | Các BAA, endpoint VPC, guardrail | HIPAA, SOC 2, ISO 27001 | HIPAA, GDPR, lưu trú theo vùng |

## Inference platforms side by side
type: comparison
span: 2
from: phases/17-infrastructure-and-production/02-inference-platform-economics

| Yếu tố | Fireworks | Together | Baseten | Modal |
|---|---|---|---|---|
| Tối ưu hóa | Độ trễ | Độ rộng danh mục | Mức hoàn thiện cho doanh nghiệp | DX native Python |
| Tính phí | Mỗi token | Mỗi token | Mỗi phút | Mỗi giây |
| Mức giá trong `main.py` | $0.90/M đầu ra | $0.88/M đầu ra | $0.55/phút | $0.48/phút |
| Ngưỡng sàn đặt trước | Không có | Không có | 1440 phút/ngày | 60 phút/ngày |
| Khởi động lạnh trong `main.py` | 1.5 giây | 2.0 giây | 5.0 giây | 2.5 giây |
| Sự thật chính | Tầng batch ~50% của serverless | 200+ mô hình | Truss, SOC 2 Type II | `@modal.function(gpu="A100")` |

## Use a hyperscaler when
type: concepts
from: phases/17-infrastructure-and-production/01-managed-llm-platforms

- **Bedrock**: bạn cần Claude, Llama và các mô hình khác sau một API và một bề mặt IAM.
- **Bedrock**: bạn cần chi phí theo nhóm, sản phẩm hoặc tính năng mà không hậu xử lý.
- **Azure OpenAI**: bạn cần các mô hình GPT và TTFT P99 dưới 100 ms trên các PTU.
- **Vertex AI**: bạn cần ngữ cảnh Gemini 1M token hoặc đầu vào đa phương thức.
- **Hai nhà cung cấp**: mọi lần gọi trọng yếu cho sản phẩm chạy trên hai hyperscaler.
- **Cặp phổ biến**: Claude từ Bedrock, GPT từ Azure OpenAI, một gateway.

## Use a platform or self-host when
type: concepts
from: phases/17-infrastructure-and-production/02-inference-platform-economics, phases/17-infrastructure-and-production/28-self-hosted-serving-selection

- **Silicon tùy chỉnh**: độ trễ là trọng yếu. Groq là lựa chọn cho các agent giọng nói.
- **Fireworks**: bạn cần độ trễ thấp và LoRA ở mức giá mô hình nền.
- **Together**: bạn cần các mô hình mở mới trong vài ngày sau phát hành.
- **Baseten**: bạn cần một mô hình được fine-tuning, các GPU chuyên dụng, SOC 2 và HIPAA.
- **Modal**: nhóm của bạn viết Python và muốn tính phí theo giây.
- **Replicate**: bạn phục vụ các mô hình ảnh, video và âm thanh theo dự đoán.
- **Anyscale**: suy luận là một node trong một đồ thị Ray lớn hơn.
- **Tự host**: lưu trú dữ liệu, fine-tuning tùy chỉnh, chi phí ở quy mô lớn hoặc không có mô hình được host.

## Pick a self-hosted engine
type: flow
from: phases/17-infrastructure-and-production/28-self-hosted-serving-selection

1. **Phần cứng CPU**: dùng llama.cpp. Không engine nào khác cạnh tranh được trên CPU.
2. **Phần cứng AMD**: dùng vLLM với ROCm. TRT-LLM bị khóa vào NVIDIA.
3. **Phần cứng Blackwell**: TRT-LLM dẫn đầu trên B200/GB200. vLLM và SGLang theo sau.
4. **Quy mô 1 người dùng**: dùng Ollama. Một lệnh, token đầu tiên trong vài giây.
5. **Quy mô 10-100 người dùng**: dùng vLLM trên một GPU.
6. **Quy mô 100-10k người dùng**: dùng vLLM production-stack hoặc SGLang.
7. **Workload agent hoặc nặng tiền tố**: dùng SGLang RadixAttention.
8. **Pipeline**: phát triển Ollama, staging llama.cpp, production vLLM. Chuyển GGUF sang safetensors.

## Cold start of a 70B model (seconds)
type: comparison
span: 2
from: phases/17-infrastructure-and-production/10-cold-start-mitigation

| Giai đoạn | Thô | Image nạp sẵn | Model streamer | Snapshot GPU |
|---|---|---|---|---|
| cấp phát node | 50.0 | 50.0 | 50.0 | 0.5 |
| kéo image | 180.0 | 0.0 | 180.0 | 0.0 |
| các trọng số vào HBM | 75.0 | 75.0 | 35.0 | 0.0 |
| khởi tạo engine | 20.0 | 20.0 | 20.0 | 2.0 |
| lan truyền xuôi đầu tiên | 3.0 | 3.0 | 3.0 | 0.5 |
| Công cụ | không có | Bottlerocket, `EC2NodeClass` | Run:ai Model Streamer | Các checkpoint Modal |
| Mức tăng | Tổng 328s | Tiết kiệm 2-4 phút | Tăng tốc nạp trọng số ~2x | Khởi động lại nhanh hơn 10x |

## Run the models in code
type: task-table
span: 2
from: phases/17-infrastructure-and-production/01-managed-llm-platforms/code/main.py, phases/17-infrastructure-and-production/02-inference-platform-economics/code/main.py, phases/17-infrastructure-and-production/10-cold-start-mitigation/code/main.py, phases/17-infrastructure-and-production/28-self-hosted-serving-selection/code/main.py

| Tác vụ | Mã |
|---|---|
| Chi phí và TTFT mỗi hyperscaler | `simulate(tokens_in_per_day, tokens_out_per_day, sla_ttft_ms, use_ptu)` |
| Quét hòa vốn PTU Azure | `break_even_demo()` |
| Chi phí của mức tối thiểu hai nhà cung cấp | `lock_in_cost()` |
| Chi phí mỗi ngày cho một nhà cung cấp | `cost_per_day(v, tokens_per_day, predictions_per_day)` |
| Quét mỗi token so với mỗi phút | `utilization_breakeven()` |
| Khởi động lạnh cho một stack giảm thiểu | `total_for_stack({"pre_seeded", "streamer"})` |
| Hòa vốn pool ấm | `warm_pool_break_even(gpu_hourly=4.50, cold_seconds=328, sla_tolerated_drops_per_day=5)` |
| Engine cho phần cứng, quy mô, workload | `pick_engine(hardware, scale, workload)` |

## Troubleshooting
type: troubleshooting
from: phases/17-infrastructure-and-production/01-managed-llm-platforms, phases/17-infrastructure-and-production/10-cold-start-mitigation, phases/17-infrastructure-and-production/28-self-hosted-serving-selection

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| TTFT P99 không đạt 100 ms theo nhu cầu | Dung lượng dùng chung cạnh tranh với lưu lượng khác | Mua các PTU hoặc Provisioned Throughput |
| Hóa đơn PTU cao ở lưu lượng thấp | Bạn trả cho phần đặt trước khi nhàn rỗi | Chỉ đặt trước ở mức sử dụng duy trì ~40-60% |
| Hóa đơn Bedrock tăng 4x, cùng lưu lượng | Không có phân bổ theo tính năng | Định tuyến các lần gọi qua Application Inference Profiles |
| Không có chi phí theo yêu cầu trên Azure | Các thẻ đến từ các nhóm tài nguyên | Các thước đo tùy chỉnh Application Insights hoặc header gateway |
| Sản phẩm ngừng hoạt động khi nhà cung cấp gián đoạn | Khóa chặt vào một nhà cung cấp | Tối thiểu hai nhà cung cấp sau một gateway |
| Token đầu tiên mất 3-8 phút | Khởi động lạnh 70B thô sau khi scale về không | Xếp chồng image nạp sẵn, streamer, snapshot |
| Khôi phục snapshot thất bại trên node mới | Các snapshot theo topology GPU | Checkpoint lại trên SKU mới |
| Dự án mới chọn TGI | Chế độ bảo trì từ tháng Mười Hai ngày 11, 2025 | Mặc định vLLM hoặc SGLang |

## Q&A
type: qa
from: phases/17-infrastructure-and-production/01-managed-llm-platforms, phases/17-infrastructure-and-production/02-inference-platform-economics, phases/17-infrastructure-and-production/10-cold-start-mitigation, phases/17-infrastructure-and-production/28-self-hosted-serving-selection

- **Tại sao Bedrock chậm hơn ~25 ms?** Dung lượng theo nhu cầu dùng chung. Các PTU Azure đặt trước GPU cho tenant của bạn.
- **Khi nào mỗi phút thắng mỗi token?** Tài liệu nói trên mức sử dụng duy trì ~30%. `main.py` nói ~60-70% dưới cách tính phí phút đặt trước.
- **Khi nào một pool ấm bắt buộc?** Thông thường ở TTFT P99 < 60s trên một mô hình 70B+.
- **Một pool ấm tốn gì?** Năm sản phẩm với một replica ấm dùng 3,600 GPU-giờ/tháng.
- **Tại sao di chuyển trực tiếp chuyển các token?** Đầu vào là KB. KV cache là GB. Tính lại rẻ hơn.
- **Tại sao không Ollama trong production?** Chậm hơn llama.cpp 15-30%, khoảng cách 3x dưới tải production.

## Glossary
type: glossary
from: phases/17-infrastructure-and-production/01-managed-llm-platforms, phases/17-infrastructure-and-production/02-inference-platform-economics, phases/17-infrastructure-and-production/10-cold-start-mitigation, phases/17-infrastructure-and-production/28-self-hosted-serving-selection

- **PTU**: Đơn vị thông lượng được cấp phát. Các GPU suy luận được đặt trước, định giá theo giờ.
- **BAA**: Thỏa thuận đối tác kinh doanh. Bắt buộc cho PHI. Cả ba cung cấp nó.
- **Application Inference Profile**: profile Bedrock được gắn thẻ với chi phí theo profile trong CloudWatch.
- **Truss**: manifest Baseten cho các phụ thuộc, bí mật và cấu hình phục vụ.
- **FireAttention**: kernel attention tùy chỉnh của Fireworks.
- **RayTurbo**: engine suy luận độc quyền của Anyscale trên Ray.
- **min_workers**: số lượng giữ sống serverless. `min_workers=1` là một pool ấm.
- **GGUF**: định dạng trọng số llama.cpp với các biến thể K-quant đi kèm.
