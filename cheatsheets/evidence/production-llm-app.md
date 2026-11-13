# Evidence: cheatsheets/production-llm-app.md

Abbreviations: L13 = phases/11-llm-engineering/13-production-app, L29 = phases/17-infrastructure-and-production/29-model-demo-interfaces, SAR = projects/streaming-answer-recovery, GW = projects/llm-gateway-with-fallbacks. d = docs/en.md, pa = code/production_app.py, m = code/main.py.

## Lesson tasks (task-table, 8)
- pip install fastapi uvicorn: L13/d:1075
- uvicorn production_app:app --host 0.0.0.0 --port 8000 --workers 4: L13/d:1119, bốn worker L13/d:1122
- Ghi đè LLM_MODEL, gpt-4o trong registry: L13/pa:19, L13/pa:24
- python3 code/main.py --serve: L29/d:478
- export DEMO_ACCESS_TOKEN: L29/d:476
- curl POST /api/predict với {"text": "ok"}: L29/d:446-447, L29/d:458-459
- curl -N POST /api/stream: L29/d:469-470
- python3 -m unittest discover -s code/tests -v: L29/d:484

## Request pipeline (architecture, 8 nodes, 7 edges)
- Client web, di động, API: L13/d:43. Xác thực + giới hạn tốc độ API Gateway: L13/d:44
- Các guardrail đầu vào, injection và che giấu PII: L13/pa:299-321, REDACTED L13/pa:315
- Prompt Router, template và phiên bản A/B: L13/d:45, L13/pa:167-175
- Semantic Cache ngưỡng 0.92: L13/d:46, L13/pa:440
- Lần gọi LLM với thử lại và chuỗi dự phòng: L13/pa:374, L13/pa:407
- Các guardrail đầu ra, văn bản bị gắn cờ được thay thế: L13/pa:491-493
- Phản hồi với log đánh giá, chi phí, SSE: L13/d:49-51
- các cạnh: L13/d:53-60 (cache miss đến LLM: L13/d:57)

## Retry with backoff (annotated-code, 11 lines)
- chữ ký và vòng lặp call_llm_with_retry: L13/pa:374-376
- except (ConnectionError, TimeoutError), backoff min(2 ** attempt + random.uniform(0, 1), 10), asyncio.sleep: L13/pa:397-402
- raise ConnectionError cuối cùng: L13/pa:404
- call_with_fallback đi qua FALLBACK_CHAIN, ưu tiên trước: L13/pa:43, L13/pa:407-419

## Failure handling (troubleshooting, 8)
- API 429, thử lại với backoff, đưa yêu cầu vào hàng đợi: L13/d:135
- API 500, thử lại 3 lần, chuyển sang mô hình dự phòng: L13/d:136
- Timeout API trên 30s, thử lại một lần, prompt ngắn hơn, mô hình nhỏ hơn: L13/d:137
- Đầu ra sai định dạng, thử lại với lỗi trong prompt: L13/d:138, lớp 2 L13/d:129
- Chặn guardrail, không thử lại, giải thích việc chặn: L13/d:139
- Vector store ngừng hoạt động, bỏ qua ngữ cảnh RAG: L13/d:140
- Cache ngừng hoạt động, gọi LLM trực tiếp: L13/d:141
- Tất cả mô hình thất bại, phản hồi được cache rồi xin lỗi: L13/d:146, văn bản xin lỗi L13/pa:421-422

## Defaults in the code (defaults, 8)
- similarity_threshold 0.92: L13/pa:208
- ttl_seconds 3600: L13/pa:208
- max_entries 10000: L13/pa:208
- max_retries 3: L13/pa:374
- MAX_CHARS 500: L29/m:32
- MAX_BODY_BYTES 4096: L29/m:33
- BUCKET_CAPACITY 5, REFILL_PER_SECOND 0.5: L29/m:35-36
- DAILY_CALL_CAP 2000, vượt giới hạn cho 503: L29/m:37, 371

## Demo error codes (command-table, 8)
- 413 body_too_large: L29/d:79
- 408 request_timeout: L29/d:80
- 415 unsupported_media_type: L29/d:81
- 400 bad_json: L29/d:82
- 422 text_too_long: L29/d:83, L29/m:160
- 422 control_characters: L29/d:83, L29/m:163
- 429 rate_limited với Retry-After: L29/m:360-361
- 503 usage_cap_reached với Retry-After: L29/m:371-372

## SSE wire format (annotated-code, 8 lines)
- text/event-stream, dòng trống kết thúc sự kiện: L29/d:106
- các sự kiện token và done: L29/d:109-116

## Resume a streamed answer (flow, 7)
1. SSEDecoder, các byte UTF-8 bị chia: SAR/solution/main.ts:2, SAR/README.md:3
2. các id dương liên tiếp, lỗi noncontiguous: SAR/README.md:34, SAR/solution/main.ts:75-80
3. id trùng cùng dữ liệu trả về trạng thái, xung đột ném lỗi: SAR/solution/main.ts:68-72
4. các kiểu payload text, citation, complete, các trích dẫn http/https: SAR/README.md:34, SAR/solution/main.ts:85-101
5. ngắt trước complete đặt interrupted: SAR/solution/main.ts:162-164
6. Header Last-Event-ID khi kết nối lại: SAR/solution/main.ts:134, SAR/README.md:30
7. trace schemaVersion 1, phát lại: SAR/solution/main.ts:180-187, SAR/README.md:36

## Gateway fallback policy (comparison, 4 rows)
- ClassifyStatus success, retry, terminal: GW/solution/stage2.go:8, 11, 13
- 2xx hoàn thành, 429 và 5xx chuyển dự phòng, khác dừng, hủy bỏ dừng: GW/README.md:52
- các trạng thái route exhausted, cancelled, completed, terminal-error: GW/solution/stage4.go:23, 26, 63, 67
- 502 khi thất bại, 504 khi hủy bỏ, body upstream khi thành công: GW/solution/config.go:202-204, GW/README.md:54

## Gateway providers file (annotated-code, 7 lines)
- các url chính và dự phòng: GW/solution/fixtures/providers.example.json:5, 10
- key_env ORCHARD_BACKUP_KEY: GW/solution/fixtures/providers.example.json:12, ý nghĩa tên biến môi trường GW/README.md:33
- max_attempts 2, max_response_bytes 65536, timeout_ms 4000: GW/solution/fixtures/providers.example.json:15-17
- các phạm vi 1 đến 16, 16 MiB, 1 đến 5000 toàn bộ route, một lần ghé mỗi provider: GW/README.md:50

## Project tasks (task-table, 7)
- --init /tmp/<project>-work: SAR/README.md:15, GW/README.md:15
- --stage 1 --path --strict: SAR/README.md:16, GW/README.md:16
- demo luồng python3 demo.py, ngắt rồi tiếp tục: SAR/README.md:24-30
- node --experimental-strip-types cli.ts URL /tmp/trace.json: SAR/README.md:32
- gateway go run ., 503 chính rồi dự phòng: GW/README.md:25-29
- go run . --config /tmp/providers.json --listen 127.0.0.1:8088: GW/README.md:37
- curl --fail-with-body ... --data-binary @fixtures/request.json: GW/README.md:43

## Targets and checklist (tips, 5)
- P50 dưới 2s, P99 dưới 10s: L13/d:163-164
- cache hit trên 30%, tỷ lệ chặn dưới 5%: L13/d:165-166
- chi phí mỗi yêu cầu dưới $0.01: L13/d:167
- 10 đến 50 yêu cầu mỗi phút: L13/d:247
- kiểm thử tải 100 người dùng đồng thời: L13/d:260

## Q&A (qa, 3)
- EventSource chỉ GET, các URL được ghi log: L29/d:119
- sự kiện error sau trạng thái 200: L29/d:121
- code, message, hint, request_id: L29/d:142-145
