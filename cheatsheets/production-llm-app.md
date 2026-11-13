---
id: production-llm-app
title: Shipping a Production LLM App
code: SP
subtitle: Pipeline yêu cầu, các lần thử lại, các chuỗi dự phòng, các luồng SSE, tiếp tục, các giới hạn demo và một gateway dự phòng.
hue: 15
sources: phases/11-llm-engineering/13-production-app, phases/17-infrastructure-and-production/29-model-demo-interfaces, projects/streaming-answer-recovery, projects/llm-gateway-with-fallbacks
source_hash: 55ab30194be15d70
---

## Lesson tasks
type: task-table
span: 2
from: phases/11-llm-engineering/13-production-app/docs/en.md, phases/11-llm-engineering/13-production-app/code/production_app.py, phases/17-infrastructure-and-production/29-model-demo-interfaces/docs/en.md, phases/17-infrastructure-and-production/29-model-demo-interfaces/code/main.py

| Tác vụ | Mã |
|---|---|
| Cài đặt stack máy chủ | `pip install fastapi uvicorn` |
| Chạy ứng dụng với 4 worker | `uvicorn production_app:app --host 0.0.0.0 --port 8000 --workers 4` |
| Chọn mô hình chính | `LLM_MODEL=gpt-4o` |
| Khởi động máy chủ demo | `python3 code/main.py --serve` |
| Yêu cầu một access token | `export DEMO_ACCESS_TOKEN=<token>` |
| Gửi một dự đoán | `curl -s -X POST http://127.0.0.1:8000/api/predict -H 'Content-Type: application/json' -d '{"text": "ok"}'` |
| Theo dõi luồng sự kiện | `curl -N -X POST http://127.0.0.1:8000/api/stream -H 'Content-Type: application/json' -d '{"text": "<text>"}'` |
| Chạy các kiểm thử demo | `python3 -m unittest discover -s code/tests -v` |

## Request pipeline
type: architecture
from: phases/11-llm-engineering/13-production-app/docs/en.md, phases/11-llm-engineering/13-production-app/code/production_app.py

```arch
node | client | 1,1 | Client | web, mobile, API | client
node | gw | 2,1 | API Gateway | auth, rate limit | process
node | gin | 3,1 | Input guardrails | injection, PII redact | process
node | router | 4,1 | Prompt Router | template, A/B version | process
node | cache | 4,2 | Semantic Cache | threshold 0.92 | store
node | llm | 3,2 | LLM call | retry, fallback chain | model
node | gout | 2,2 | Output guardrails | flagged text replaced | process
node | resp | 1,2 | Response | eval log, cost, SSE | client
edge | client | gw |
edge | gw | gin |
edge | gin | router | pass
edge | router | cache |
edge | cache | llm | miss
edge | llm | gout |
edge | gout | resp |
```

## Retry with backoff
type: annotated-code
lang: python
from: phases/11-llm-engineering/13-production-app/code/production_app.py

```python
async def call_llm_with_retry(prompt, model, max_retries=3):
    for attempt in range(max_retries + 1):
        try:
            ...  # one provider call
        except (ConnectionError, TimeoutError):
            if attempt < max_retries:
                backoff = min(2 ** attempt + random.uniform(0, 1), 10)  # cap 10 s
                await asyncio.sleep(backoff)
            else:
                raise
    raise ConnectionError(f"All {max_retries} retries exhausted for {model.value}")
# call_with_fallback walks FALLBACK_CHAIN, preferred model first.
```

## Failure handling
type: troubleshooting
from: phases/11-llm-engineering/13-production-app/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| API 429 | Giới hạn tốc độ | Thử lại với backoff. Đưa yêu cầu vào hàng đợi |
| API 500 | Lỗi máy chủ | Thử lại 3 lần. Chuyển sang mô hình dự phòng |
| Timeout API trên 30s | Provider chậm | Thử lại một lần. Prompt ngắn hơn, mô hình nhỏ hơn |
| Đầu ra sai định dạng | Thất bại mô hình | Thử lại với lỗi trong prompt |
| Chặn guardrail | Đầu vào không an toàn | Không thử lại. Giải thích việc chặn |
| Vector store ngừng hoạt động | Thất bại ứng dụng | Bỏ qua ngữ cảnh RAG |
| Cache ngừng hoạt động | Thất bại ứng dụng | Gọi LLM trực tiếp |
| Tất cả mô hình thất bại | Chuỗi đã cạn | Phản hồi được cache, rồi một lời xin lỗi cố định |

## Defaults in the code
type: defaults
from: phases/11-llm-engineering/13-production-app/code/production_app.py, phases/17-infrastructure-and-production/29-model-demo-interfaces/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `similarity_threshold` | 0.92 | Điểm cache hit ngữ nghĩa |
| `ttl_seconds` | 3600 | Tuổi thọ mục cache |
| `max_entries` | 10000 | Kích thước cache |
| `max_retries` | 3 | Mỗi mô hình trong chuỗi |
| `MAX_CHARS` | 500 | Giới hạn văn bản demo |
| `MAX_BODY_BYTES` | 4096 | Body lớn hơn cho 413 |
| `BUCKET_CAPACITY` | 5 | Nạp lại 0.5 token mỗi giây |
| `DAILY_CALL_CAP` | 2000 | Vượt giới hạn cho 503 |

## Demo error codes
type: command-table
from: phases/17-infrastructure-and-production/29-model-demo-interfaces/docs/en.md, phases/17-infrastructure-and-production/29-model-demo-interfaces/code/main.py

| Lệnh | Chức năng |
|---|---|
| `413 body_too_large` | Body trên 4,096 byte |
| `408 request_timeout` | Body dừng trước `Content-Length` |
| `415 unsupported_media_type` | Kiểu nội dung không phải JSON |
| `400 bad_json` | Body không phải một đối tượng JSON |
| `422 text_too_long` | Văn bản trên 500 ký tự |
| `422 control_characters` | Văn bản có các ký tự điều khiển |
| `429 rate_limited` | Token bucket trống. Đọc `Retry-After` |
| `503 usage_cap_reached` | Đã đạt giới hạn hằng ngày. Đọc `Retry-After` |

## SSE wire format
type: annotated-code
lang: bash
from: phases/17-infrastructure-and-production/29-model-demo-interfaces/docs/en.md

```bash
event: token  # Content-Type text/event-stream
data: {"index":0,"text":"Label:"}
  # a blank line ends each event
event: token
data: {"index":1,"text":" positive."}

event: done
data: {"label":"positive","score":1.0,"tokens":11}
```

## Resume a streamed answer
type: flow
from: projects/streaming-answer-recovery/README.md, projects/streaming-answer-recovery/solution/main.ts, projects/streaming-answer-recovery/solution/cli.ts

1. **SSEDecoder**: nối các byte UTF-8 bị chia thành các sự kiện hoàn chỉnh.
2. **apply**: cần các id dương liên tiếp. Một khoảng trống ném `noncontiguous answer event ID`.
3. **apply**: một id lặp lại với cùng dữ liệu là một no-op. Dữ liệu khác ném lỗi.
4. **apply**: kiểu payload là `text`, `citation` hoặc `complete`. Các trích dẫn cần http hoặc https.
5. **connect**: một lần ngắt trước `complete` đặt trạng thái `interrupted`.
6. **connect**: lần gọi tiếp theo gửi `Last-Event-ID` và chỉ nhận các sự kiện sau đó.
7. **trace**: ghi `schemaVersion: 1` với các sự kiện được chấp nhận. `replay` xây dựng lại trạng thái.

## Gateway fallback policy
type: comparison
from: projects/llm-gateway-with-fallbacks/README.md, projects/llm-gateway-with-fallbacks/solution/stage2.go, projects/llm-gateway-with-fallbacks/solution/stage4.go, projects/llm-gateway-with-fallbacks/solution/config.go

| Yếu tố | 2xx | 429 hoặc 5xx | Trạng thái khác | Hủy bỏ |
|---|---|---|---|---|
| `ClassifyStatus` | `success` | `retry` | `terminal` | không có |
| Provider tiếp theo | Không | Có | Không | Không |
| Trạng thái route | `completed` | `exhausted` ở cuối | `terminal-error` | `cancelled` |
| Phản hồi proxy | Body upstream | 502 ở cuối | 502 | 504 |

## Gateway providers file
type: annotated-code
lang: bash
from: projects/llm-gateway-with-fallbacks/solution/fixtures/providers.example.json, projects/llm-gateway-with-fallbacks/README.md

```bash
{"providers": [
  {"name": "primary", "url": "http://127.0.0.1:11434/v1/chat/completions"},
  {"name": "backup", "url": "http://127.0.0.1:11435/v1/chat/completions",
   "key_env": "ORCHARD_BACKUP_KEY"}],  # env var name, not the key
 "max_attempts": 2,  # 1 to 16, one visit per provider
 "max_response_bytes": 65536,  # 1 byte to 16 MiB
 "timeout_ms": 4000}  # 1 to 5000, whole route
```

## Project tasks
type: task-table
span: 2
from: projects/streaming-answer-recovery/README.md, projects/llm-gateway-with-fallbacks/README.md

| Tác vụ | Mã |
|---|---|
| Tạo một thư mục làm việc | `python3 scripts/project_test.py <project> --init /tmp/<project>-work` |
| Chấm một giai đoạn | `python3 scripts/project_test.py <project> --stage 1 --path /tmp/<project>-work --strict` |
| Demo luồng, ngắt rồi tiếp tục | `cd projects/streaming-answer-recovery/solution && python3 demo.py` |
| Đọc endpoint SSE của riêng bạn | `node --experimental-strip-types cli.ts <url> /tmp/trace.json` |
| Demo gateway, 503 rồi dự phòng | `cd projects/llm-gateway-with-fallbacks/solution && go run .` |
| Chạy proxy gateway | `go run . --config /tmp/providers.json --listen 127.0.0.1:8088` |
| Gọi proxy | `curl --fail-with-body http://127.0.0.1:8088/v1/chat/completions --data-binary @fixtures/request.json` |

## Targets and checklist
type: tips
from: phases/11-llm-engineering/13-production-app/docs/en.md

- Độ trễ P50 dưới 2s. Độ trễ P99 dưới 10s.
- Tỷ lệ cache hit trên 30%. Tỷ lệ chặn guardrail dưới 5%.
- Chi phí mỗi yêu cầu dưới $0.01.
- Giới hạn tốc độ mỗi người dùng ở 10 đến 50 yêu cầu mỗi phút.
- Kiểm thử tải với 100 người dùng đồng thời trước khi ra mắt.

## Q&A
type: qa
from: phases/17-infrastructure-and-production/29-model-demo-interfaces/docs/en.md

- **Tại sao POST và không phải `EventSource`?** `EventSource` chỉ gửi GET. GET đặt đầu vào trong các URL được ghi log.
- **Mô hình thất bại sau trạng thái 200?** Trạng thái đã được gửi. Gửi một sự kiện `error` trong luồng.
- **Có gì trong một body lỗi?** `code`, `message`, `hint` và `request_id`.
