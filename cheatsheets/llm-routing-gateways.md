---
id: llm-routing-gateways
title: LLM Routing and AI Gateways Compared
code: LR
subtitle: Chọn một gateway, đặt các bí danh và chuỗi dự phòng, định tuyến giá rẻ hoặc frontier, và hedge các lần đọc an toàn chậm.
hue: 28
sources: phases/13-tools-and-protocols/21-llm-routing-layer, phases/17-infrastructure-and-production/16-model-routing, phases/17-infrastructure-and-production/19-ai-gateways, projects/hedged-request-lab
source_hash: a1945e8a5b44ac60
---

## AI gateways side by side
type: comparison
span: 2
from: phases/17-infrastructure-and-production/19-ai-gateways/docs/en.md, phases/13-tools-and-protocols/21-llm-routing-layer/docs/en.md, phases/17-infrastructure-and-production/19-ai-gateways/outputs/skill-gateway-picker.md

| Yếu tố | LiteLLM | Portkey | Kong AI Gateway | Cloudflare / Vercel |
|---|---|---|---|---|
| Mã | OSS MIT, Python | OSS Apache 2.0 từ tháng Ba năm 2026 | Được xây trên Kong Gateway | Được quản lý, không vận hành |
| Chi phí phụ | 5-15 ms | 20-40 ms | 3-8 ms | 1-3 ms tại edge |
| Quy mô | Hỏng ở ~2000 RPS, 8 GB | Control plane | Nhanh hơn Portkey 228% | Lợi thế edge |
| Giới hạn tốc độ | Token-bucket | Phân tầng | Sliding-window | Hạn chế |
| Guardrail | Tùy chọn | Các guardrail có quan điểm định sẵn, che PII | Các guardrail có quan điểm định sẵn | Hạn chế |
| Giá | $0 cho OSS | $49/tháng gói production | $100/mô hình/tháng, tối đa 5 trên Plus | Chỉ được quản lý |
| Phù hợp nhất | Python, <500 RPS, phát triển | Các ngành được quản lý | Đã dùng Kong, >1000 RPS | Các ứng dụng JavaScript edge |

## Use X when
type: concepts
from: phases/13-tools-and-protocols/21-llm-routing-layer/docs/en.md, phases/17-infrastructure-and-production/19-ai-gateways/docs/en.md, phases/17-infrastructure-and-production/19-ai-gateways/outputs/skill-gateway-picker.md, phases/13-tools-and-protocols/21-llm-routing-layer/outputs/skill-routing-config-designer.md

- **LiteLLM**: bạn có một nhóm SRE, muốn chủ quyền dữ liệu và giữ dưới 500 RPS.
- **OpenRouter**: SaaS được quản lý, 300+ nhà cung cấp, tín dụng. Bạn không muốn hạ tầng.
- **Portkey**: bạn cần guardrail và tuân thủ sẵn có.
- **Kong AI Gateway**: bạn đã chạy Kong và cần hơn 1000 RPS.
- **Cloudflare / Vercel**: bạn phục vụ JavaScript tại edge và cần không vận hành.
- **Tự host**: lưu trú dữ liệu bắt buộc điều đó. Y tế và tài chính mặc định tự host.
- **Không gateway**: một nguyên mẫu một mô hình. Các lần gọi API trực tiếp đơn giản hơn.

## Routing patterns
type: comparison
from: phases/17-infrastructure-and-production/16-model-routing/docs/en.md, phases/17-infrastructure-and-production/16-model-routing/code/main.py

| Yếu tố | Định tuyến trước | Cascade | Ensemble |
|---|---|---|---|
| Cách | Bộ phân loại phía trước | Giá rẻ trước, chuyển cấp | Giá rẻ và frontier song song |
| Độ trễ | Thêm ~5-10ms, nhanh nhất | Trung vị ~1.2x, chuyển cấp ~2x | Các lượt chạy song song |
| Chất lượng | Phụ thuộc vào bộ phân loại | Ngưỡng sàn chất lượng tốt nhất | Cao nhất |
| Chi phí | Chỉ rẻ cho đơn giản | Giá rẻ cộng frontier khi chuyển cấp | Chi phí cao nhất |
| Dùng khi | Bộ phân loại chính xác | Ngưỡng sàn chất lượng quan trọng | Chỉ A/B trọng yếu |

## Gateway request path
type: architecture
from: phases/17-infrastructure-and-production/19-ai-gateways/code/main.ts

```arch
node | client | 1,1 | Client | presented API key | client
node | auth | 2,1 | AuthService | 401 invalid api key | process
node | limit | 3,1 | TokenBucketLimiter | 429 rate limit exceeded | process
node | fb | 3,2 | callWithFallback | chain in order | process
node | retry | 2,2 | callWithRetry | backoff on retryable | process
node | prov | 1,2 | Providers | openai, anthropic, self-hosted | model
edge | client | auth | handle
edge | auth | limit | tenant
edge | limit | fb | allowed
edge | fb | retry | each provider
edge | retry | prov | call
```

## One request: route()
type: flow
from: phases/13-tools-and-protocols/21-llm-routing-layer/code/main.py

1. **redact_pii**: SSN và các mẫu thẻ 16 chữ số trở thành `[REDACTED]`.
2. **route**: `ROUTES.get(alias, [alias])` cho chuỗi dự phòng.
3. **provider_call**: một mô hình trong `OUTAGE` gây một 5xx mô phỏng.
4. **route**: khi có `RuntimeError` nó thử mô hình tiếp theo trong chuỗi.
5. **Chi phí**: `prompt_tokens` nhân `in_rate` cộng `completion_tokens` nhân `out_rate`, trên `1_000_000`.
6. **route**: khi mọi mô hình thất bại, `error` là "all providers failed".

## Alias routing gateway in code
type: annotated-code
lang: python
from: phases/13-tools-and-protocols/21-llm-routing-layer/code/main.py

```python
ROUTES = {"smart": [...], "fast": [...]}  # alias to fallback chain
PRICES = {"openai/gpt-4o": (5.0, 15.0)}   # per 1M tokens, in and out
inv = route("smart", [{"role": "user", "content": "<prompt>"}])
inv.chosen_model                          # first model that answered
inv.attempts                              # every model tried, in order
inv.input_tokens, inv.output_tokens       # from usage
inv.cost_usd                              # tokens times PRICES
inv.redacted                              # True when PII matched
inv.error                                 # "all providers failed"
OUTAGE.add("openai/gpt-4o")               # simulate a primary outage
```

## Tasks in code
type: task-table
from: phases/13-tools-and-protocols/21-llm-routing-layer/code/main.py, phases/17-infrastructure-and-production/16-model-routing/code/main.py, phases/17-infrastructure-and-production/16-model-routing/code/main.ts, phases/17-infrastructure-and-production/19-ai-gateways/code/main.py, phases/17-infrastructure-and-production/19-ai-gateways/code/main.ts, projects/hedged-request-lab/solution/main.go

| Tác vụ | Mã |
|---|---|
| Định tuyến một bí danh | `route(alias, messages)` |
| Làm sạch PII trước khi điều phối | `redact_pii(text)` |
| So sánh các mẫu định tuyến | `simulate("CASCADE", reqs)` |
| Chọn một mô hình theo chính sách | `router.pick(c.signals, c.policy)` |
| Bộ mô phỏng dự phòng gateway | `simulate_fallback(gateway, n=1000, seed=7)` |
| Thử lại một nhà cung cấp | `callWithRetry(provider, prompt, cfg)` |
| Thử các nhà cung cấp theo thứ tự | `callWithFallback(chain, prompt, cfg)` |
| Hedge một lần đọc an toàn | `Hedged(ctx, client, endpoints, delay)` |

## Run the labs
type: command-table
span: 2
from: phases/13-tools-and-protocols/21-llm-routing-layer/code/main.py, projects/hedged-request-lab/README.md, projects/hedged-request-lab/solution/main.go

| Lệnh | Chức năng |
|---|---|
| `python code/main.py` | Gateway định tuyến: các kịch bản bình thường, gián đoạn, PII và tất cả ngừng hoạt động |
| `python3 scripts/project_test.py hedged-request-lab --init <dir>` | Tạo một thư mục làm việc. Bản khởi đầu thất bại cho đến khi bạn triển khai nó |
| `python3 scripts/project_test.py hedged-request-lab --stage 1 --path <dir> --strict` | Chấm điểm một giai đoạn |
| `python3 scripts/project_test.py hedged-request-lab --all --solution --strict` | Chấm điểm lời giải tham chiếu |
| `go run . --samples 3 --delay-ms 10 --out /tmp/hedge-report.json` | Trong `solution`: đường cơ sở so với hedge trên loopback |
| `go run . --primary <url> --secondary <url>` | Hedge hai endpoint đọc an toàn của riêng bạn |
| `python3 scripts/project_test.py hedged-request-lab --all --path <dir> --strict --report <file>` | Ghi bằng chứng hoàn tất |

## Defaults and limits
type: defaults
from: phases/17-infrastructure-and-production/16-model-routing/code/main.ts, phases/17-infrastructure-and-production/19-ai-gateways/code/main.ts, projects/hedged-request-lab/README.md, projects/hedged-request-lab/solution/main.go

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `hardSetThreshold` | 0.88 | Tại hoặc trên mức đó, router ghim frontier |
| `maxAttempts` | 2 | Ngân sách thử lại minh họa mỗi nhà cung cấp |
| Bucket gói miễn phí | `capacity: 2` | `refillPerSec: 0.5`, lần gọi thứ ba nhận 429 |
| `--delay-ms` | 10 | Độ trễ hedge, được phép từ 0 đến 1s |
| `--samples` | 3 | Các mẫu mỗi chính sách, 1 đến 100 |
| `--out` | `/tmp/aiefs-hedge-report.json` | Tệp biên nhận |
| Các lần thử GET | 2 | Nội dung 64KiB, trần hai giây, thời gian gia hạn 100ms |

## Troubleshooting
type: troubleshooting
from: phases/17-infrastructure-and-production/19-ai-gateways/docs/en.md, phases/17-infrastructure-and-production/19-ai-gateways/outputs/skill-gateway-picker.md, phases/17-infrastructure-and-production/16-model-routing/docs/en.md, phases/13-tools-and-protocols/21-llm-routing-layer/outputs/skill-routing-config-designer.md, projects/hedged-request-lab/README.md, projects/hedged-request-lab/project.json, projects/hedged-request-lab/solution/main.go

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Các thất bại dây chuyền gần 2000 RPS | LiteLLM ở trần của nó | Chuyển sang Kong trước |
| TTFT P99 trên SLA 100 ms | Portkey thêm 20-40 ms | Dùng Kong hoặc Cloudflare |
| Tỷ lệ chuyển cấp trên 30% | Mô hình giá rẻ được định tuyến quá nhiều | Định tuyến ít lưu lượng hơn đến mô hình giá rẻ |
| Chất lượng giảm không có báo động | Drift mô hình giá rẻ | Kiểm soát các tuyến bằng các thước đo chất lượng trực tuyến |
| Gián đoạn làm bí danh ngừng hoạt động | Chuỗi có một nhà cung cấp | Thêm một miền lỗi thứ hai |
| Các chuỗi dự phòng tăng chi phí | Thử lại không có ngân sách | Tính các lần thử lại vào một ngân sách |
| Một lỗi nhanh thắng hedge | Bên thắng không được xác thực | Yêu cầu HTTP 200 và `value` không rỗng |
| Hủy không cho thấy công việc được tiết kiệm | Máy chủ tiếp tục làm việc | Đọc các số đếm `fixtureWork` |

## Numbers and questions
type: qa
from: phases/17-infrastructure-and-production/19-ai-gateways/code/main.py, phases/17-infrastructure-and-production/16-model-routing/docs/en.md, phases/13-tools-and-protocols/21-llm-routing-layer/docs/en.md, phases/17-infrastructure-and-production/19-ai-gateways/outputs/skill-gateway-picker.md, phases/13-tools-and-protocols/21-llm-routing-layer/outputs/skill-routing-config-designer.md

- **Dự phòng mang lại gì?** Một nhà cung cấp ở lỗi 3% cho 97%. Hai cho 99.94%. Ba cho 99.997%.
- **Định tuyến tiết kiệm gì?** 20-60% ở cùng chất lượng trong các nghiên cứu trường hợp.
- **Phân chia 70/30 làm gì?** Hóa đơn giảm ~65% ở cùng chất lượng sản phẩm.
- **Caching ngữ nghĩa tiết kiệm gì?** 30 đến 60 phần trăm trên các vòng lặp agent lặp lại.
- **Các cổng trực tuyến nào bắt drift?** Lượt thích/không thích theo tuyến, giám khảo LLM trên một mẫu 5%, tỷ lệ chuyển cấp và từ chối.
- **Thước đo nào để cảnh báo đầu tiên?** Tỷ lệ dùng dự phòng, rồi độ trễ gateway P99.
