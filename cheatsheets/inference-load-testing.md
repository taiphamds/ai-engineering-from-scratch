---
id: inference-load-testing
title: Inference Metrics and Load Testing
code: IM
subtitle: Tìm lý do một kiểm thử tải nói dối. TTFT, TPOT, goodput, P99, các prompt thực tế, bão thử lại và đọc có hedge.
hue: 352
sources: phases/17-infrastructure-and-production/08-inference-metrics-goodput, phases/17-infrastructure-and-production/22-load-testing-llm-apis, projects/retry-storm-lab, projects/hedged-request-lab
source_hash: 26e858df4a14ef8f
---

## Symptoms, causes, fixes
type: troubleshooting
from: phases/17-infrastructure-and-production/08-inference-metrics-goodput, phases/17-infrastructure-and-production/22-load-testing-llm-apis, projects/retry-storm-lab, projects/hedged-request-lab

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Kiểm thử chịu được 500 người dùng, production sụp ở 200 | Các prompt giống hệt trúng prefix cache | `--mean-input-tokens` cộng `--stddev-input-tokens` |
| ITL Locust cao, máy chủ vẫn ổn | Bẫy GIL: backlog token hóa client | LLM-Locust hoặc một harness được biên dịch |
| TPOT GenAI-Perf 6 ms, LLMPerf 11 ms | GenAI-Perf loại TTFT khỏi ITL | Nêu công cụ và định nghĩa |
| Thông lượng cao, người dùng rời đi | Goodput thấp, đuôi vượt SLO | Kiểm soát triển khai bằng goodput |
| TPOT trung bình 9 ms, người dùng phàn nàn | Đuôi lệch phải, TPOT P99 65 ms | Báo cáo P50, P90, P99 |
| TPOT tăng vọt lên 50 ms | Prefill dài trên một chuỗi lân cận | Prefill chia chunk |
| Mọi client thử lại cùng lúc | Các khoảng chờ mũ đồng bộ | `--jitter=true` và một `--budget` chung |
| Hedge có vẻ miễn phí | Hủy không dừng công việc máy chủ | Đếm công việc fixture cạnh độ trễ |

## Metric formulas
type: annotated-code
lang: text
span: 2
from: phases/17-infrastructure-and-production/08-inference-metrics-goodput/docs/en.md

```text
TTFT = queue_time + network_request + prefill_time  # before anything streams
TPOT = (decode_forward_time + scheduler_overhead) / tokens_produced  # same as ITL
E2E = TTFT + TPOT * output_tokens + network_response  # TPOT-dominated above 500 tokens
throughput = total_output_tokens / elapsed_time  # fleet efficiency only
goodput = fraction of requests meeting (TTFT <= a) AND (TPOT <= b) AND (E2E <= c)
```

## SLO profiles in main.py
type: comparison
from: phases/17-infrastructure-and-production/08-inference-metrics-goodput

| Yếu tố | lỏng | mục tiêu | chặt |
|---|---|---|---|
| TTFT ms | 800 | 500 | 300 |
| TPOT ms | 25 | 15 | 10 |
| E2E ms | 3000 | 2000 | 1500 |
| Phán quyết | SHIPPABLE ở 99% | DEGRADED ở 95% | FAILING dưới |

## Four load patterns
type: comparison
span: 2
from: phases/17-infrastructure-and-production/22-load-testing-llm-apis/docs/en.md

| Yếu tố | Trạng thái ổn định | Tăng dần | Đột biến | Ngâm tải |
|---|---|---|---|---|
| Hình dạng | RPS không đổi | 0 đến RPS mục tiêu | RPS đột ngột 3-10x, rồi trở lại | Trạng thái ổn định |
| Thời lượng | 30-60 phút | 15 phút | 2 phút | 4-8 giờ |
| Bắt được | Các hồi quy đường cơ sở | Điểm gãy dung lượng, các bất thường warmup | Độ trễ autoscaling, bão hòa hàng đợi, khởi động lạnh | Rò rỉ bộ nhớ, drift connection-pool |

## Use each tool when
type: concepts
from: phases/17-infrastructure-and-production/22-load-testing-llm-apis/docs/en.md

- **LLMPerf**: một lượt benchmark. Token hóa có nền Rust, các prompt trung bình/độ lệch chuẩn.
- **GenAI-Perf**: bạn cần bản tham chiếu NVIDIA. ITL loại TTFT.
- **LLM-Locust**: nhóm của bạn dùng Locust. Nó sửa bẫy GIL.
- **guidellm**: benchmark tổng hợp quy mô lớn.
- **k6 v2026.1.0**: các cổng CI/CD và kiểm thử SLA. Nhận biết streaming, không GIL.
- **k6 Operator**: các kiểm thử phân tán thông qua các CRD TestRun / PrivateLoadZone.
- **Vegeta**: bão hòa tốc độ không đổi của một gateway hoặc giới hạn tốc độ.
- **Locust 2.43.3 nguyên bản**: không bao giờ dùng riêng cho các LLM. Nó có bẫy GIL.

## Run the labs
type: annotated-code
lang: bash
span: 2
from: projects/retry-storm-lab/README.md, projects/hedged-request-lab/README.md

```bash
python3 scripts/project_test.py retry-storm-lab --init /tmp/retry-storm-lab-work
python3 scripts/project_test.py retry-storm-lab --all --solution --strict
cd projects/retry-storm-lab/solution
go run . --clients 20 --budget 60 --jitter=false --out /tmp/synchronized.json  # synchronized waits
go run . --clients 20 --budget 60 --jitter=true --seed 7 --out /tmp/jittered.json  # seeded spread
go run . --local-http --clients 20 --budget 12 --out /tmp/retry-wire.json  # real loopback HTTP
node --experimental-strip-types cli.ts /tmp/retry-wire.json  # verify counters
cd projects/hedged-request-lab/solution
go run . --samples 3 --delay-ms 10 --out /tmp/hedge-report.json  # 80ms primary, 5ms secondary
```

## Lab flag defaults
type: defaults
from: projects/retry-storm-lab/solution/main.go, projects/retry-storm-lab/README.md, projects/hedged-request-lab/solution/main.go, projects/hedged-request-lab/README.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `--clients` | 20 | Các client đồng thời |
| `--budget` | 12 | Các lần thử lại dùng chung |
| `--base-ms` | 10 | Backoff ban đầu |
| `--max-ms` | 80 | Chờ thử lại tối đa |
| `--attempts` | 4 | Số lần thử tối đa mỗi client |
| `--capacity` | 5 | Dung lượng mô phỏng mỗi mili giây chính xác |
| `--delay-ms` | 10 | Độ trễ hedge |
| `--samples` | 3 | Các mẫu mỗi chính sách |

## Lab error strings
type: command-table
from: projects/retry-storm-lab/solution/main.go, projects/hedged-request-lab/solution/main.go

| Lệnh | Chức năng |
|---|---|
| `invalid bounded policy` | Base dưới 1, cap dưới base, hoặc attempts trên 10 |
| `non-retryable HTTP status` | Trạng thái không phải 429, 502, 503 hoặc 504 |
| `server delay exceeds policy cap` | Retry-After trên giới hạn chính sách |
| `retry attempts or shared budget exhausted` | Không còn lần thử hoặc ngân sách |
| `winner requires HTTP 200` | Một lỗi nhanh không thể thắng hedge |
| `body exceeds 64 KiB` | Nội dung phản hồi trên giới hạn đọc |
| `no valid response` | Cả hai lần thử hedge thất bại |
| `samples must be 1..100` | Số mẫu ngoài khoảng |

## One hedged read
type: flow
from: projects/hedged-request-lab/stages, projects/hedged-request-lab/README.md

1. **Client**: bắt đầu GET chính và một bộ hẹn giờ trì hoãn.
2. **Client**: một lần chính hợp lệ trước bộ hẹn giờ ngăn hedge.
3. **Client**: nếu không khởi chạy tối đa một lần phụ. Trì hoãn từ 0 đến 1 giây.
4. **Trình xác thực**: chỉ HTTP 200 với một giá trị JSON không rỗng có thể thắng.
5. **Client**: hủy bên thua và quan sát nó tối đa 100ms.
6. **Biên nhận**: ghi lại các lần thử muộn và không được quan sát cùng độ trễ bên thắng.
7. **Fixture**: đếm công việc máy chủ tiếp tục sau khi hủy.

## Worked numbers
type: qa
from: phases/17-infrastructure-and-production/08-inference-metrics-goodput, projects/retry-storm-lab/stages, projects/hedged-request-lab/stages

- **TTFT 500 ms, 100 token trong 700 ms decode?** GenAI-Perf `ITL = 700/99 = 7.07 ms`. LLMPerf `ITL = 1200/100 = 12.00 ms`.
- **Hai mươi client, bốn lần thử, ngân sách 12?** Tối đa 32 lần gọi tổng cộng.
- **Base 10, cap 25, không jitter?** Các khoảng chờ 10,20,25,25.
- **Ba mẫu đường cơ sở và ba mẫu hedge?** Ba lần gọi so với sáu. Fixture ghi lại chín.
- **Các mẫu [2,4,10,20,80]?** P50=10, P95=80, tối đa=80.
- **HTTP 500 chính ở 1ms, phụ hợp lệ ở 15ms?** Bên phụ thắng. Một lỗi nhanh không thể thắng.

## Reference numbers and gates
type: tips
from: phases/17-infrastructure-and-production/08-inference-metrics-goodput/docs/en.md, phases/17-infrastructure-and-production/22-load-testing-llm-apis/docs/en.md

- Llama-3.1-8B-Instruct trên TRT-LLM: TTFT trung bình 162 ms, TPOT trung bình 7.33 ms.
- SLO 70B cho người tiêu dùng: TTFT P99 <= 800 ms, TPOT P99 <= 25 ms, goodput >= 99%.
- Chạy ở mức đồng thời đỉnh 2x. Lấy 30-50 lần lặp.
- Dùng `--mean-input-tokens 800 --stddev-input-tokens 300 --mean-output-tokens 150`.
- Cổng CI: TTFT P50/P95, 5xx < 5%, TPOT dưới ngưỡng. Làm build thất bại khi vi phạm.
- Công bố tên công cụ, phiên bản công cụ, mô hình, phần cứng, mức đồng thời và phân phối prompt.
