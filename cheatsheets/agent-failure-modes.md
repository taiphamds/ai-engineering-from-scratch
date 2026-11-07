---
id: agent-failure-modes
title: Why Agents Fail
code: WA
subtitle: Gọi tên lỗi, tìm nó trong trace, đặt cổng cho nó. Bộ phát hiện, MAST, bão thử lại, PVE và trình gỡ lỗi trace.
hue: 0
sources: phases/14-agent-engineering/25-multi-agent-debate, phases/14-agent-engineering/26-failure-modes-agentic, phases/14-agent-engineering/27-prompt-injection-defense, phases/16-multi-agent-and-swarms/23-failure-modes-mast-groupthink, projects/agent-trace-debugger
source_hash: 7b1f84213ea46a0a
---

## Symptoms, causes, fixes
type: troubleshooting
span: 2
from: phases/14-agent-engineering/26-failure-modes-agentic/docs/en.md, phases/16-multi-agent-and-swarms/23-failure-modes-mast-groupthink/docs/en.md, phases/14-agent-engineering/27-prompt-injection-defense/docs/en.md, phases/14-agent-engineering/25-multi-agent-debate/docs/en.md

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| Thông điệp thành công trên lỗi 400 | Ảo giác thành công | Thăm dò lại trạng thái. File có thực sự được tạo không? |
| Một lời gọi sai kích hoạt bốn lời gọi API | Lỗi dây chuyền | Cổng xác minh tự động ở mọi bước |
| Tải phía sau lên 10x | Bão thử lại | Circuit breaker và ngân sách thử lại có giới hạn trên mỗi yêu cầu |
| Độ chính xác suy giảm dần, không crash | Đầu độc bộ nhớ | Log chỉ nối thêm, nguồn gốc, bộ xác minh không thể ghi |
| Ba agent đưa cùng câu trả lời sai | Sụp đổ đơn canh | Dùng prompt và/hoặc mô hình đa dạng |
| Hai agent đều nghĩ mình là người đánh giá | Mơ hồ vai trò | Hợp đồng vai trò rõ ràng và kiểm thử chấp nhận mỗi tác vụ |
| Agent A nghĩ đã xong, agent B vẫn chạy | Lệch trạng thái | Trạng thái dùng chung có phiên bản, checkpoint đồng bộ trạng thái |
| Trang truy xuất ghi đè developer prompt | Prompt injection gián tiếp | Xem mọi nội dung truy xuất là không đáng tin cậy. Thêm PVE |

## Five recurring modes and their detectors
type: command-table
from: phases/14-agent-engineering/26-failure-modes-agentic/code/main.py, phases/14-agent-engineering/26-failure-modes-agentic/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `detect_hallucinated_action` | Tên công cụ không nằm trong `KNOWN_TOOLS` |
| `detect_scope_creep` | Lời gọi `write_file` không có từ ghi trong yêu cầu |
| `detect_cascading_errors` | Một lỗi, rồi 2 lời gọi công cụ trở lên sau nó |
| `detect_context_loss` | Token "do not" xuất hiện trong đối số công cụ |
| `detect_tool_misuse` | Thiếu đối số bắt buộc cho schema công cụ |
| `detect_success_hallucination` | Tuyên bố thành công, ý định ghi, trạng thái không đổi |
| `tag(trace)` | Chạy tất cả `DETECTORS`, trả về các nhãn |
| `python3 code/main.py` | Nhãn theo từng trace và phân phối tổng hợp |

## MAST root categories
type: concepts
from: phases/16-multi-agent-and-swarms/23-failure-modes-mast-groupthink/docs/en.md, phases/16-multi-agent-and-swarms/23-failure-modes-mast-groupthink/code/main.py, phases/14-agent-engineering/26-failure-modes-agentic/docs/en.md

- **Nguồn**: 1642 trace thực thi, 7 MAS mã nguồn mở, tỷ lệ thất bại 41-86.7%.
- **Vấn đề đặc tả (41.77%)**: mơ hồ vai trò, tác vụ không rõ, tiêu chí thành công ngầm định.
- **Thất bại phối hợp (36.94%)**: thông điệp bị mất, trạng thái dùng chung không đồng bộ, lệch trạng thái.
- **Khoảng trống xác minh (21.30%)**: một agent tuyên bố thành công và không ai xác minh.
- **Chi phí**: khoảng trống xác minh tốn kém nhất trên mỗi thất bại. Chúng thất bại âm thầm.
- **Mã**: `categorize_incident(symptoms)` trả về `spec`, `coord`, `verify` hoặc `unknown`.

## Groupthink family
type: glossary
from: phases/16-multi-agent-and-swarms/23-failure-modes-mast-groupthink/docs/en.md, phases/16-multi-agent-and-swarms/23-failure-modes-mast-groupthink/code/main.py

- **Sụp đổ đơn canh**: cùng mô hình cơ sở cho lỗi tương quan. Tín hiệu `correlated_errors`.
- **Thiên kiến thuận theo**: các agent theo bên ngang hàng lớn tiếng nhất. Tín hiệu `agreement_rate_spike`.
- **ToM thiếu hụt**: các agent không thể mô hình hóa nhau. Tín hiệu `coordination_drop_long_horizon`.
- **Động lực động cơ hỗn hợp**: thỏa hiệp ở giữa không thỏa mãn ai. Tín hiệu `compromise_outputs`.
- **Thất bại độ tin cậy dây chuyền**: một mẫu lỗi kích hoạt các mẫu khác. Tín hiệu `retry_amplification`.
- **STRATUS**: các agent phát hiện, chẩn đoán và validation. Thành công giảm thiểu 1.5x.

## Retry storm
type: flow
from: phases/16-multi-agent-and-swarms/23-failure-modes-mast-groupthink/docs/en.md

1. **Dịch vụ thanh toán**: thất bại 10% yêu cầu.
2. **Agent đơn hàng**: mỗi lần thử lại là một lần kiểm tra đơn hàng-tồn kho mới.
3. **Dịch vụ tồn kho**: thấy tải 2x bình thường và bắt đầu hết thời gian chờ.
4. **Mọi đơn hàng**: thử lại. Tồn kho thấy tải 10x. Cụm ngừng hoạt động.
5. **Cách sửa**: circuit breaker ngắt sớm với kết quả được cache hoặc mặc định.

## Circuit breaker and storm simulator
type: annotated-code
lang: python
from: phases/16-multi-agent-and-swarms/23-failure-modes-mast-groupthink/code/main.py

```python
breaker = CircuitBreaker()           # starts BreakerState.CLOSED
breaker.allow()                      # False while OPEN, inside cooldown
breaker.record(ok)                   # opens when error rate > threshold
# HALF_OPEN: one success closes, one failure opens again
service = DownstreamService()        # base_failure_rate 0.1
effective_rate = self.base_failure_rate + (self.load * 0.02)
while attempts_for_req < 4:          # retry budget per request
    ...
simulate_retry_storm(200, use_breaker=True, seed=0)
# returns total_calls, successes, short_circuits
```

## Defaults and numbers
type: defaults
span: 1
from: phases/16-multi-agent-and-swarms/23-failure-modes-mast-groupthink/code/main.py, phases/16-multi-agent-and-swarms/23-failure-modes-mast-groupthink/docs/en.md, phases/14-agent-engineering/26-failure-modes-agentic/docs/en.md, phases/14-agent-engineering/25-multi-agent-debate/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `failure_threshold` | 0.5 | Tỷ lệ lỗi làm mở breaker |
| `window_size` | 20 | Các kết quả gần đây trong tỷ lệ lỗi |
| `open_cooldown_s` | 0.5 | Thời gian trước HALF_OPEN |
| Ngưỡng mở production | 5-10% | Tỷ lệ lỗi trên mỗi lời gọi ra ngoài |
| Cổng trace CI | >=5% | Bài tập trong bài học. Làm build thất bại khi trace gắn nhãn một dạng |
| Mẫu trace kiểm toán | ~1000 | Trace thực trên mỗi lần kiểm toán dạng thất bại |
| N, R tranh luận | N=3, R=2 | Các thử nghiệm gốc, do chi phí |

## PVE: Prompt-Validator-Executor
type: architecture
from: phases/14-agent-engineering/27-prompt-injection-defense/docs/en.md, phases/14-agent-engineering/27-prompt-injection-defense/code/main.py

```arch
node | user | 1,1 | User message | source user_message | client
node | ret | 1,2 | Retrieved content | web, memory, tool output | store
node | main | 2,1 | Main model | proposes a ToolCall | model
node | val | 3,1 | Validator | allowlist + marker scan | process
node | exec | 4,1 | Executor | runs approved call | process
node | ref | 3,2 | Refusal | try a different approach |
edge | user | main | intent
edge | ret | val | scanned
edge | main | val | candidate call
edge | val | exec | allow
edge | val | ref | reject
edge | ref | main | retry
```

## Debate topologies
type: comparison
from: phases/14-agent-engineering/25-multi-agent-debate/docs/en.md, phases/14-agent-engineering/25-multi-agent-debate/code/main.py

| Yếu tố | Lưới đầy đủ | Sao thưa |
|---|---|---|
| Ai đọc ai | Mỗi bên tranh luận đọc mọi bên ngang hàng | Các nhánh chỉ đọc hub |
| N=5, R=3 đề xuất | 15 | 15 |
| N=5, R=3 thao tác phê bình | 60 | 12 |
| Nguy cơ thất bại | Sụp đổ hội tụ | Hub thất bại |
| Giảm thiểu | Các vòng bất đồng bắt buộc | Luân phiên hoặc dùng nhiều hub |
| Mã | `full_mesh_round` | `sparse_star_round` |

## Agent Trace Debugger
type: task-table
span: 2
from: projects/agent-trace-debugger/README.md, projects/agent-trace-debugger/API.md, projects/agent-trace-debugger/solution/cli.ts

| Tác vụ | Mã |
|---|---|
| Khởi tạo workspace | `python3 scripts/project_test.py agent-trace-debugger --init learning-artifacts/agent-trace-debugger` |
| Chấm một giai đoạn | `python3 scripts/project_test.py agent-trace-debugger --stage 1 --path learning-artifacts/agent-trace-debugger --strict` |
| So sánh với mức cơ sở | `node cli.ts --input samples/trace.jsonl --baseline samples/before.jsonl --output trace.html --json trace.json` |
| Nhập JSON OTLP | `node cli.ts --format otlp --input samples/otlp.json --output otlp-trace.html --json otlp-trace.json` |
| API công khai | `parseTrace`, `validateTree`, `unionDuration`, `analyze`, `render` |
| Các trường hồi quy | `wall_time_delta_ms`, `token_delta`, `error_delta` |

## Trace debugger errors
type: troubleshooting
span: 1
from: projects/agent-trace-debugger/solution/main.ts, projects/agent-trace-debugger/solution/cli.ts, projects/agent-trace-debugger/stages/01-parse/docs/en.md, projects/agent-trace-debugger/README.md

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| `invalid JSON line <n>` | Dòng không phải JSON | Sửa dòng n. Dòng trống cũng được đếm |
| `invalid span line <n>` | Trường sai, `end < start` hoặc token âm | Xuất `ok` hoặc `error` và thời gian hữu hạn |
| `duplicate span id` | Hai span dùng chung id | Làm các id duy nhất |
| `span cycle` | Chuỗi tổ tiên tạo vòng lặp | Sửa các id cha |
| `missing parent` | Id cha không nằm trong trace | Xuất span cha |
| `child outside parent` | Khoảng con vượt cha | Chuẩn hóa đồng hồ giữa các máy |
| `format must be jsonl or otlp` | Giá trị `--format` sai | Dùng `jsonl` hoặc `otlp` |

## Questions
type: qa
from: phases/14-agent-engineering/26-failure-modes-agentic/docs/en.md, phases/14-agent-engineering/27-prompt-injection-defense/docs/en.md, phases/16-multi-agent-and-swarms/23-failure-modes-mast-groupthink/docs/en.md, projects/agent-trace-debugger/project.json, projects/agent-trace-debugger/README.md

- **Tại sao chỉ gắn nhãn crash là không đủ?** Phần lớn thất bại agent tạo đầu ra trông hợp lệ.
- **Tại sao không chỉ guardrail ở cuối?** Mô hình đã tác động đến thế giới.
- **Những đại diện lỗi chậm nào hữu ích?** Tỷ lệ đồng ý, tỷ lệ thử lại, phân phối độ dài đầu ra.
- **Tại sao trừ hợp các khoảng con?** Các con song song chồng lấp. Tổng của chúng đếm thừa.
- **Tại sao so sánh token và lỗi, không chỉ thời gian thực?** Mẫu giữ 100 ms trong khi token tăng 200.
