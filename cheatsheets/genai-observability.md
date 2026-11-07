---
id: genai-observability
title: OpenTelemetry GenAI and Agent Observability
code: OG
subtitle: Phát các span gen_ai.*, lấy mẫu các trace, xuất các thước đo, chọn một nền tảng và gỡ lỗi một trace. Mã thư viện chuẩn từ các bài học.
hue: 25
sources: phases/13-tools-and-protocols/20-opentelemetry-genai, phases/14-agent-engineering/23-otel-genai-conventions, phases/14-agent-engineering/24-agent-observability-platforms, phases/17-infrastructure-and-production/13-llm-observability, phases/19-capstone-projects/11-llm-observability-dashboard, phases/19-capstone-projects/28-observability-otel-traces, projects/agent-trace-debugger
source_hash: 413430fbc0d5ea57
---

## Agent span hierarchy
type: architecture
from: phases/13-tools-and-protocols/20-opentelemetry-genai/docs/en.md, phases/13-tools-and-protocols/20-opentelemetry-genai/code/main.py

```arch
node | agent | 1,1 | agent.invoke_agent | INTERNAL, root span | process
node | llm | 2,1 | llm.chat | CLIENT, LLM provider | model
node | tool | 2,2 | tool.execute | INTERNAL | process
node | mcp | 3,2 | mcp.call | CLIENT, traceparent | process
node | sub | 2,3 | subagent.invoke | INTERNAL | process
node | exp | 3,1 | Exporter | OTLP to any backend | store
edge | agent | llm | parentSpanId
edge | agent | tool | parentSpanId
edge | tool | mcp | _meta.traceparent
edge | agent | sub | parentSpanId
edge | llm | exp | spans
```

## Attributes to set
type: concepts
from: phases/13-tools-and-protocols/20-opentelemetry-genai/docs/en.md, phases/14-agent-engineering/23-otel-genai-conventions/docs/en.md

- **`gen_ai.operation.name`**: `chat`, `embeddings`, `execute_tool`, `invoke_agent`.
- **`gen_ai.provider.name`**: `openai`, `anthropic`, `aws.bedrock`, `google.vertex`.
- **`gen_ai.request.model`**: mô hình mà bạn yêu cầu.
- **`gen_ai.response.model`**: mô hình đã phục vụ lần gọi. Định tuyến có thể thay đổi nó.
- **`gen_ai.usage.input_tokens`**: các token vào. `gen_ai.usage.output_tokens` cho các token ra.
- **`gen_ai.response.id`**: id phản hồi của nhà cung cấp để tương quan.
- **`gen_ai.tool.name`**: công cụ. `gen_ai.tool.call.id` đặt tên một lần gọi.
- **`gen_ai.data_source.id`**: corpus hoặc kho mà một bước RAG đã đọc.

## Instrument in code
type: task-table
from: phases/13-tools-and-protocols/20-opentelemetry-genai/code/main.py, phases/14-agent-engineering/23-otel-genai-conventions/code/main.py, phases/19-capstone-projects/28-observability-otel-traces/code/main.py, phases/17-infrastructure-and-production/13-llm-observability/code/main.ts

| Tác vụ | Mã |
|---|---|
| Bắt đầu một span con | `start_span(name, kind, parent=root)` |
| Xây dựng một traceparent | `f"00-{mcp_span.trace_id}-{mcp_span.span_id}-01"` |
| Lưu nội dung dưới dạng một tham chiếu | `tracer.add_content(chat, key, prompt)` |
| Bọc công việc trong một span | `with builder.span(name, attributes=..., parent=...)` |
| Ghi một span mỗi dòng | `JSONLExporter(path=trace_path)` |
| Đếm các lần gọi công cụ | `metrics.counter("tools_called_total")` |
| Kết xuất văn bản Prometheus | `prometheus_exposition(registry)` |
| Lấy mẫu trong một exporter | `makeSamplingExporter(consoleExporter, 0.05)` |

## Span builder with metrics
type: annotated-code
lang: python
from: phases/19-capstone-projects/28-observability-otel-traces/code/main.py, phases/19-capstone-projects/28-observability-otel-traces/docs/en.md

```python
metrics = MetricsRegistry()
builder = SpanBuilder(exporters=[jsonl, in_mem], metrics=metrics)
with builder.span("gen_ai.chat", attributes={GEN_AI_SYSTEM: "anthropic",
        GEN_AI_OPERATION_NAME: "chat"}, kind="CLIENT") as chat_span:
    chat_span.attributes[GEN_AI_USAGE_INPUT_TOKENS] = 412
    with builder.span("gen_ai.tool.execution", parent=chat_span,
            attributes={GEN_AI_TOOL_NAME: "read_file"}) as tool1:
        tool1.attributes[GEN_AI_TOOL_RESULT_BYTES] = 1024
print(prometheus_exposition(metrics))  # tools_called_total, tool_latency_ms
```

## Run the lessons
type: command-table
from: phases/13-tools-and-protocols/20-opentelemetry-genai/code/main.py, phases/14-agent-engineering/23-otel-genai-conventions/docs/en.md, phases/19-capstone-projects/28-observability-otel-traces/docs/en.md, phases/19-capstone-projects/11-llm-observability-dashboard/code/ts/README.md, phases/19-capstone-projects/11-llm-observability-dashboard/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `python code/main.py` | Bài 13.20 in các span của một trace |
| `OTEL_CAPTURE_CONTENT=1 python code/main.py` | Thêm các sự kiện prompt và completion |
| `python3 code/main.py` | Bài 14.23 in một cây span và kho nội dung |
| `python3 -m pytest code/tests/ -v` | Bài 19.28 kiểm tra khứ hồi và các bucket |
| `npm start` | Khởi tạo 1200 span tổng hợp, in bản tổng hợp |
| `npm run serve` | Phục vụ ingest và dashboard trên `PORT` |

## Debug a trace: agent-trace-debugger
type: flow
from: projects/agent-trace-debugger/solution/main.ts, projects/agent-trace-debugger/solution/cli.ts, projects/agent-trace-debugger/project.json

1. **`parseTrace`**: một đối tượng JSON mỗi dòng. Một dòng lỗi làm dừng với số dòng của nó.
2. **`validateTree`**: từ chối một id trùng lặp, một chu trình, một cha bị thiếu, một con nằm ngoài cha của nó.
3. **`unionDuration`**: gộp các khoảng con chồng lấp. Nó không cộng tổng chúng.
4. **`analyze`**: thời gian độc quyền là thời gian bao gồm trừ hợp của các con.
5. **`analyze`**: `slowest` đặt tên span có thời gian độc quyền lớn nhất.
6. **`render`**: ghi HTML độc lập với các tên được escape và tô màu lỗi.
7. **cli.ts**: `--baseline` thêm `wall_time_delta_ms`, `token_delta`, `error_delta`.

## Trace debugger commands
type: annotated-code
lang: bash
from: projects/agent-trace-debugger/README.md, projects/agent-trace-debugger/solution/cli.ts

```bash
python3 scripts/project_test.py agent-trace-debugger --init learning-artifacts/agent-trace-debugger
python3 scripts/project_test.py agent-trace-debugger --stage 1 --path learning-artifacts/agent-trace-debugger --strict
python3 scripts/project_test.py agent-trace-debugger --all --solution --strict
node cli.ts --input samples/trace.jsonl --baseline samples/before.jsonl --output trace.html --json trace.json
node cli.ts --format otlp --input samples/otlp.json --output otlp-trace.html --json otlp-trace.json
```

## Defaults and numbers
type: defaults
from: phases/13-tools-and-protocols/20-opentelemetry-genai/code/main.py, phases/19-capstone-projects/11-llm-observability-dashboard/code/main.py, phases/19-capstone-projects/11-llm-observability-dashboard/code/ts/src/spans.ts, phases/19-capstone-projects/11-llm-observability-dashboard/code/ts/src/index.ts, phases/19-capstone-projects/28-observability-otel-traces/docs/en.md, phases/17-infrastructure-and-production/13-llm-observability/code/main.ts, projects/agent-trace-debugger/solution/cli.ts, projects/agent-trace-debugger/README.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `OTEL_CAPTURE_CONTENT` | `"0"` | Đặt 1 để thu thập prompt và completion |
| `TailSampler` `sample_rate` | `0.10` | Các lỗi và đánh giá PII luôn được giữ |
| Dung lượng `ObservabilityStore` | `10_000` | Bộ đệm vòng của các span |
| `PORT` | `8011` | Đặt `SERVE=1` để khởi động máy chủ HTTP |
| Span chi phí cao | `totalTokens > 8000` | Luôn được giữ bởi exporter lấy mẫu |
| `--format` | `jsonl` | Cũng có `otlp`. Các tệp đường cơ sở vẫn là JSONL |
| `--output` | `trace.html` | `--json` ghi tệp báo cáo |

## Troubleshooting
type: troubleshooting
from: phases/14-agent-engineering/23-otel-genai-conventions/docs/en.md, phases/14-agent-engineering/24-agent-observability-platforms/docs/en.md, phases/17-infrastructure-and-production/13-llm-observability/docs/en.md, phases/13-tools-and-protocols/20-opentelemetry-genai/docs/en.md, projects/agent-trace-debugger/solution/main.ts, projects/agent-trace-debugger/README.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| PII và các bí mật trong các trace | Các prompt đầy đủ được thu thập trong các span | Lưu nội dung bên ngoài, đặt các ID tham chiếu trên các span |
| Dashboard nhiều nhà cung cấp hỏng | Không có `gen_ai.provider.name` | Đặt nó trên mọi span LLM |
| Các span công cụ mồ côi | Các span không có liên kết cha | Luôn truyền ngữ cảnh |
| Các thuộc tính đổi tên khi nâng cấp | Không có tùy chọn ổn định | Đặt `OTEL_SEMCONV_STABILITY_OPT_IN` |
| Máy chủ MCP không có trong trace | Stdio không mang các header HTTP | Đặt traceparent trong `_meta` của mỗi yêu cầu |
| Không thể bisect một hồi quy | Các phiên bản prompt không gắn với các trace | Ghi phiên bản prompt trên trace |
| `child outside parent` | Khoảng con vượt quá cha | Chuẩn hóa các đồng hồ trước khi nhập |

## Pick a platform
type: comparison
from: phases/14-agent-engineering/24-agent-observability-platforms/docs/en.md, phases/17-infrastructure-and-production/13-llm-observability/docs/en.md

| Yếu tố | Langfuse | Phoenix | Opik |
|---|---|---|---|
| Giấy phép | MIT | Elastic License 2.0 | Apache 2.0 |
| Mạnh nhất cho | Quản lý prompt, các phiên | Mức liên quan RAG, drift | Tối ưu hóa, các guardrail |
| Đánh phiên bản prompt | Có | Không | Các thí nghiệm A/B |
| Gói miễn phí | 50K sự kiện/tháng | Tự host | Tự host hoặc đám mây |
| Dùng khi | Tất cả trong một với các prompt | Đánh giá RAG sâu và drift | Tối ưu hóa tự động |

## Questions
type: qa
from: phases/13-tools-and-protocols/20-opentelemetry-genai/docs/en.md, phases/14-agent-engineering/23-otel-genai-conventions/docs/en.md, phases/17-infrastructure-and-production/13-llm-observability/docs/en.md, phases/19-capstone-projects/11-llm-observability-dashboard/docs/en.md, phases/14-agent-engineering/24-agent-observability-platforms/docs/en.md

- **CLIENT hay INTERNAL?** CLIENT vượt một ranh giới tiến trình. INTERNAL là vòng lặp agent và thực thi công cụ.
- **Kiểu nào cho `invoke_agent`?** CLIENT cho các dịch vụ agent từ xa. INTERNAL cho các framework trong tiến trình.
- **Tôi giữ gì ở quy mô lớn?** 100% lỗi, 100% chi phí cao, 5% thành công.
- **Khi nào drift là thật?** PSI trên 0.2 thường báo hiệu drift có ý nghĩa.
- **Tracing có đủ không?** Không. Tracing không có đánh giá chỉ là ghi nhật ký tốn kém.
- **Các thước đo nào là histogram?** `gen_ai.client.token.usage`, `gen_ai.client.operation.duration`, `gen_ai.tool.execution.duration`.
