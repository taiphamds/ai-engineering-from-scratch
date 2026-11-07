# Evidence: cheatsheets/genai-observability.md

Abbreviations: A = phases/13-tools-and-protocols/20-opentelemetry-genai, B = phases/14-agent-engineering/23-otel-genai-conventions, C = phases/14-agent-engineering/24-agent-observability-platforms, D = phases/17-infrastructure-and-production/13-llm-observability, E = phases/19-capstone-projects/11-llm-observability-dashboard, F = phases/19-capstone-projects/28-observability-otel-traces, P = projects/agent-trace-debugger. d = docs/en.md, c = code/main.py.

## Agent span hierarchy (architecture, 6 nodes, 5 edges)
- agent.invoke_agent gốc INTERNAL: A/d:30, A/c:117
- llm.chat CLIENT: A/d:31, A/d:63, A/c:123
- tool.execute INTERNAL: A/d:32, A/d:64, A/c:132
- mcp.call CLIENT với traceparent: A/d:33, A/c:102, 109-110
- subagent.invoke INTERNAL: A/d:35
- Exporter, định dạng truyền OTLP đến bất kỳ backend nào: A/d:82-90
- parentSpanId liên kết cha và con: A/d:38, A/d:123, A/c:56
- _meta.traceparent trên các yêu cầu MCP: A/d:94-96

## Attributes to set (concepts, 8)
- các giá trị gen_ai.operation.name chat, embeddings, execute_tool, invoke_agent: A/d:44
- các giá trị gen_ai.provider.name openai, anthropic, aws.bedrock, google.vertex: B/d:38
- gen_ai.request.model: A/d:46, B/d:39
- gen_ai.response.model, có thể khác do định tuyến: A/d:47, B/d:40
- gen_ai.usage.input_tokens / output_tokens: A/d:48
- gen_ai.response.id để tương quan: A/d:49
- gen_ai.tool.name, gen_ai.tool.call.id: A/d:53-54
- gen_ai.data_source.id cho corpus hoặc kho RAG: B/d:43

## Instrument in code (task-table, 8)
- start_span(name, kind, parent=...): A/c:67, 123
- f-string traceparent: A/c:109
- tracer.add_content(chat, key, prompt): B/c:66, 124
- with builder.span(name, attributes, parent): F/c:336-342, 422-424
- JSONLExporter(path=trace_path): F/c:395
- metrics.counter("tools_called_total"): F/c:377-378
- prometheus_exposition(registry): F/c:274
- makeSamplingExporter(consoleExporter, 0.05, ...): D/code/main.ts:320

## Span builder with metrics (annotated-code, 10 lines)
- metrics = MetricsRegistry(): F/c:396
- builder = SpanBuilder(exporters=[jsonl, in_mem], metrics=metrics): F/c:398
- span gen_ai.chat, GEN_AI_SYSTEM anthropic, GEN_AI_OPERATION_NAME chat, kiểu CLIENT: F/c:405-414
- GEN_AI_USAGE_INPUT_TOKENS = 412: F/c:417
- con gen_ai.tool.execution, parent=chat_span, read_file: F/c:422-427
- GEN_AI_TOOL_RESULT_BYTES = 1024: F/c:431
- print(prometheus_exposition(metrics)): F/c:492
- các thước đo tools_called_total và tool_latency_ms: F/c:377-381, F/d:48

## Run the lessons (command-table, 6)
- python code/main.py: A/c:11
- OTEL_CAPTURE_CONTENT=1 python code/main.py thêm các sự kiện nội dung: A/c:8-9, 86-88, 173
- python3 code/main.py in cây span và kho bên ngoài: B/d:89-93
- python3 -m pytest code/tests/ -v, khứ hồi và các số đếm bucket: F/d:99, 102
- npm start khởi tạo 1200 span tổng hợp: E/code/ts/README.md:26
- npm run serve trên PORT: E/code/ts/README.md:27

## Debug a trace: agent-trace-debugger (flow, 7 steps)
1. parseTrace, một đối tượng mỗi dòng, lỗi với số dòng: P/solution/main.ts:20-42, P/project.json:49
2. validateTree báo lỗi id span trùng lặp, chu trình span, thiếu cha, con nằm ngoài cha: P/solution/main.ts:44-63
3. unionDuration gộp các phần chồng lấp, hợp không phải tổng: P/solution/main.ts:65-85, P/project.json:87
4. exclusive = inclusive trừ hợp của các con: P/solution/main.ts:92-95
5. slowest theo exclusive lớn nhất: P/solution/main.ts:104-107, P/project.json:87
6. render HTML độc lập, escape, tô màu lỗi: P/solution/main.ts:110-131, P/project.json:106
7. --baseline thêm wall_time_delta_ms, token_delta, error_delta: P/solution/cli.ts:28-35

## Trace debugger commands (annotated-code, 5 lines)
- --init: P/README.md:12
- --stage 1 --strict: P/README.md:13
- --all --solution --strict: P/README.md:31
- node cli.ts --input ... --baseline ... --output trace.html --json trace.json: P/README.md:21, 33
- node cli.ts --format otlp ...: P/README.md:66

## Defaults and numbers (defaults, 7)
- OTEL_CAPTURE_CONTENT mặc định "0": A/c:25
- TailSampler sample_rate 0.10, giữ các lỗi và đánh giá PII: E/c:48-61
- Dung lượng ObservabilityStore 10_000: E/code/ts/src/spans.ts:106
- PORT 8011, SERVE=1: E/code/ts/src/index.ts:109-117
- totalTokens > 8000 chi phí cao, luôn được giữ: D/code/main.ts:134-138
- --format mặc định jsonl, cũng có otlp, đường cơ sở vẫn là JSONL: P/solution/cli.ts:8, 18-19, P/README.md:66, P/API.md:5
- --output mặc định trace.html, --json: P/solution/cli.ts:10-11, 37-38

## Troubleshooting (troubleshooting, 7)
- các prompt đầy đủ trong các span, lưu bên ngoài: B/d:55, 69
- không có gen_ai.provider.name: B/d:70
- các span công cụ mồ côi, truyền ngữ cảnh: B/d:71
- không có tùy chọn ổn định, các thuộc tính đổi tên: B/d:72, 59-63
- stdio không có các header HTTP, traceparent trong _meta: A/d:94-96
- các phiên bản prompt không gắn với các trace, không thể bisect: C/d:64
- lỗi child outside parent, chuẩn hóa các đồng hồ: P/solution/main.ts:59-60, P/README.md:46

## Pick a platform (comparison, 5 rows)
- Các giấy phép MIT, Elastic License 2.0, Apache 2.0: C/d:23, 30, 38
- Mạnh nhất cho: C/d:28, 36, 44
- Đánh phiên bản prompt có, không, các thí nghiệm A/B: C/d:26, 35, 40
- Langfuse 50K sự kiện/tháng đám mây miễn phí: D/d:36, 97. Phoenix tự host: D/d:42. Opik tự host hoặc đám mây: C/d:91
- Dùng khi, từ bảng lựa chọn: C/d:52-56

## Questions (qa, 6)
- CLIENT so với INTERNAL: A/d:63-64
- invoke_agent CLIENT từ xa, INTERNAL trong tiến trình: B/d:32-34
- 100% lỗi, 100% chi phí cao, 5% thành công: D/d:93
- PSI > 0.2 báo hiệu drift có ý nghĩa: E/d:132
- tracing không có đánh giá là ghi nhật ký tốn kém: C/d:62
- các thước đo histogram: A/d:102-104
