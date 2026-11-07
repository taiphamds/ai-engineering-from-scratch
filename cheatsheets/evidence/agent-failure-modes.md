# Evidence: cheatsheets/agent-failure-modes.md

Abbreviations: A = phases/14-agent-engineering/25-multi-agent-debate, B = phases/14-agent-engineering/26-failure-modes-agentic, C = phases/14-agent-engineering/27-prompt-injection-defense, D = phases/16-multi-agent-and-swarms/23-failure-modes-mast-groupthink, P = projects/agent-trace-debugger. d = docs/en.md, c = code/main.py.

## Symptoms, causes, fixes (troubleshooting, 8)
- Thông điệp thành công trên 400, ảo giác thành công, thăm dò lại trạng thái (file có thực sự được tạo không?): B/d:59, 68, 122
- Lời gọi ảo kích hoạt bốn lời gọi API, lỗi dây chuyền, cổng xác minh tự động ở mọi bước: B/d:55, 63
- Tải 10x, bão thử lại, circuit breaker cộng ngân sách thử lại có giới hạn trên mỗi yêu cầu: D/d:86, 91
- Độ chính xác suy giảm dần, đầu độc bộ nhớ, log chỉ nối thêm, nguồn gốc, bộ xác minh không thể ghi: D/d:99, 101
- Cùng câu trả lời sai, sụp đổ đơn canh: D/d:59. Prompt và/hoặc mô hình đa dạng: A/d:66
- Hai agent đều là người đánh giá, mơ hồ vai trò, hợp đồng vai trò và kiểm thử chấp nhận mỗi tác vụ: D/d:22, 27-28
- Agent A nghĩ đã xong trong khi B thực thi, lệch trạng thái, trạng thái dùng chung có phiên bản và checkpoint đồng bộ trạng thái: D/d:36, 39, 41
- Nội dung truy xuất ghi đè developer prompt, xem mọi nội dung truy xuất là không đáng tin cậy, PVE: C/d:30, 44, 55

## Five recurring modes and their detectors (command-table, 8)
- detect_hallucinated_action, KNOWN_TOOLS: B/c:34, 37-41
- detect_scope_creep, write_file không có từ ghi: B/c:44-52
- detect_cascading_errors, lỗi rồi downstream_ops >= 2: B/c:55-66
- detect_context_loss, token "do not" trong đối số: B/c:69-77
- detect_tool_misuse, đối số bắt buộc là tập con của schema: B/c:80-95
- detect_success_hallucination, ý định ghi, tuyên bố thành công, trạng thái không đổi: B/c:98-105
- tag(trace) trên DETECTORS: B/c:108-119
- python3 code/main.py, nhãn theo từng trace và phân phối tổng hợp: B/d:90-94

## MAST root categories (concepts, 6)
- 1642 trace, 7 MAS mã nguồn mở, tỷ lệ thất bại 41-86.7%: D/d:3
- Vấn đề đặc tả 41.77%, mơ hồ vai trò, tác vụ thiếu đặc tả, tiêu chí thành công ngầm định: D/d:20-24
- Thất bại phối hợp 36.94%, trạng thái dùng chung không đồng bộ, thông điệp bị mất, lệch trạng thái: D/d:31-36
- Khoảng trống xác minh 21.30%, một agent tuyên bố thành công, không ai xác minh: D/d:43-46
- Khoảng trống xác minh tốn kém nhất trên mỗi thất bại, âm thầm: D/d:127
- categorize_incident trả về spec, coord, verify, unknown: D/c:31-38

## Groupthink family (glossary, 6)
- Sụp đổ đơn canh, correlated_errors: D/d:59, D/c:43-44
- Thiên kiến thuận theo, bên ngang hàng lớn tiếng nhất, agreement_rate_spike: D/d:61, D/c:24, 45-46
- ToM thiếu hụt, coordination_drop_long_horizon: D/d:63, D/c:47-48
- Động lực động cơ hỗn hợp, thỏa hiệp ở giữa, compromise_outputs: D/d:65, D/c:49-50
- Thất bại độ tin cậy dây chuyền, retry_amplification: D/d:67, D/c:51-52
- STRATUS phát hiện, chẩn đoán, validation, 1.5x: D/d:105-109

## Retry storm (flow, 5)
1. Dịch vụ thanh toán thất bại 10%: D/d:74
2. Mỗi lần thử lại là một lần kiểm tra đơn hàng-tồn kho mới: D/d:76-78
3. Tồn kho tải 2x, hết thời gian chờ: D/d:80-82
4. Mọi đơn hàng thử lại, tải 10x, cụm ngừng hoạt động: D/d:84-88
5. Circuit breaker ngắt sớm với kết quả được cache hoặc mặc định: D/d:91

## Circuit breaker and storm simulator (annotated-code, 11 lines)
- CircuitBreaker bắt đầu BreakerState.CLOSED: D/c:64-69
- allow() trả về False khi OPEN trong thời gian chờ nguội: D/c:79-85
- record(ok) mở khi tỷ lệ lỗi > failure_threshold: D/c:87-98
- HALF_OPEN thành công đóng, thất bại mở: D/c:89-94
- DownstreamService base_failure_rate 0.1: D/c:104-105
- công thức effective_rate: D/c:110
- attempts_for_req < 4: D/c:125
- simulate_retry_storm(200, use_breaker=True, seed=0): D/c:168
- trả về total_calls, successes, short_circuits: D/c:115, 138

## Defaults and numbers (defaults, 7)
- failure_threshold 0.5: D/c:66
- window_size 20: D/c:67
- open_cooldown_s 0.5, rồi HALF_OPEN: D/c:68, 81-82
- Ngưỡng mở production 5-10%: D/d:173
- Cổng CI >=5% trace: B/d:112
- ~1000 trace mỗi lần kiểm toán: D/d:117
- Tranh luận N=3, R=2 do chi phí: A/d:30

## PVE: Prompt-Validator-Executor (architecture, 6 nodes, 6 edges)
- Thông điệp người dùng, nguồn user_message: C/c:63, 127
- Nội dung truy xuất web, memory: C/d:29, C/c:144, 154
- Mô hình chính đề xuất ToolCall: C/d:55, C/c:41-45
- Bộ xác thực allowlist + quét marker: C/c:53-71
- Bộ thực thi chạy lời gọi đã được duyệt: C/d:77, C/c:74-82
- Từ chối, "thử cách tiếp cận khác": C/d:57

## Debate topologies (comparison, 6)
- Lưới đầy đủ mọi bên ngang hàng, nhánh sao chỉ đọc hub: A/d:112-114
- N=5, R=3 đề xuất, 15 cho cả hai: A/d:40-41
- N=5, R=3 thao tác phê bình, 60 lưới đầy đủ so với 12 sao: A/d:40-41
- Sụp đổ hội tụ so với hub thất bại: A/d:64-65
- Các vòng bất đồng bắt buộc, luân phiên hoặc dùng nhiều hub: A/d:64-65
- full_mesh_round, sparse_star_round: A/c:32, 43

## Agent Trace Debugger (task-table, 6)
- --init: P/README.md:12
- --stage 1 --strict: P/README.md:13
- node cli.ts --input ... --baseline ... --json trace.json: P/README.md:21, 33
- --format otlp: P/README.md:66
- parseTrace, validateTree, unionDuration, analyze, render: P/API.md:12-16
- wall_time_delta_ms, token_delta, error_delta: P/solution/cli.ts:30-34

## Trace debugger errors (troubleshooting, 7)
- invalid JSON line: P/solution/main.ts:27. Dòng trống cũng được tính khi đánh số: P/stages/01-parse/docs/en.md:13
- invalid span line, end < start, tokens < 0, trạng thái ok/error, thời gian hữu hạn: P/solution/main.ts:29-40
- duplicate span id: P/solution/main.ts:46
- span cycle: P/solution/main.ts:51
- missing parent: P/solution/main.ts:54
- child outside parent: P/solution/main.ts:59-60. Chuẩn hóa đồng hồ giữa các máy: P/README.md:46
- format must be jsonl or otlp: P/solution/cli.ts:18-19

## Questions (qa, 5)
- Chỉ gắn nhãn crash, đầu ra trông hợp lệ: B/d:72
- Chỉ guardrail ở cuối, mô hình đã tác động đến thế giới: C/d:64
- Đại diện lỗi chậm, tỷ lệ đồng ý, tỷ lệ thử lại, phân phối độ dài đầu ra: D/d:138
- Hợp các khoảng con, các con song song chồng lấp: P/project.json:87
- Thời gian thực 100 ms trong khi token tăng 200: P/README.md:38
