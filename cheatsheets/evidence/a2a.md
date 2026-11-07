# Evidence: cheatsheets/a2a.md

Abbreviations: A = manuals/a2a-101/sections, C = manuals/a2a-101/capture/out.

## Protocol architecture (architecture, 6 nodes)
- planner, client đọc các card: A/1-1-what-a2a-standardizes.md:9
- AgentCard tại /.well-known/agent-card.json: A/2-2-discovery-and-supported-interfaces.md:20
- JSON-RPC tại /a2a/jsonrpc: A/2-1-agentcard-fields.md:40-44
- handler, kiểm tra rồi executor: A/7-2-a-server.md:14
- HTTP+JSON tại /a2a/rest: A/5-2-http-json.md:12
- kho tác vụ, bản ghi của mỗi tác vụ: A/3-4-task-and-task-state.md:10

## Send and read a task (task-table, 5 rows)
- đọc card bằng GET: A/2-2-discovery-and-supported-interfaces.md:22-26
- phương thức SendMessage: A/5-1-json-rpc.md:38
- header A2A-Version: A/5-4-version-and-extension-headers.md:24
- returnImmediately trong configuration: A/4-1-send-message.md:24
- phương thức SendStreamingMessage: A/4-5-streaming-and-subscribe-to-task.md:12

## Commands over HTTP+JSON (command-table, 4 rows)
- POST /a2a/rest/message:send: A/5-2-http-json.md:14, C/16-rest-binding.http:1
- POST /a2a/rest/tasks/<task id>:cancel: A/4-4-cancel-task-and-terminal-states.md:30, C/16-rest-binding.http:20
- GET /.well-known/agent-card.json: A/2-2-discovery-and-supported-interfaces.md:22
- hủy tác vụ đã kết thúc trả về lỗi tác vụ: A/5-5-errors.md:70-74

## Settings and defaults (defaults, 5 rows)
- returnImmediately mặc định false: A/4-1-send-message.md:24
- historyLength chưa đặt để máy chủ quyết định, 0 nghĩa là không có: A/4-3-get-task-and-list-tasks.md:17-21
- pageSize 50, tối đa 100: A/4-3-get-task-and-list-tasks.md:60-62
- includeArtifacts false: A/4-3-get-task-and-list-tasks.md:64
- A2A-Version 1.0 trên mọi yêu cầu: A/5-4-version-and-extension-headers.md:20

## Compare the bindings (comparison, 5 rows)
- thao tác được đặt tên bằng method, route hoặc rpc: A/5-1-json-rpc.md:20, A/5-2-http-json.md:10, A/5-3-grpc.md:14
- nơi được gửi đến: A/5-1-json-rpc.md:30, A/5-3-grpc.md:12
- hình dạng khung stream trong mỗi binding: A/5-1-json-rpc.md:60, A/5-2-http-json.md:50, A/5-3-grpc.md:40
- các mã TaskNotFoundError: A/5-5-errors.md:20-26
- khóa metadata phiên bản cho gRPC: A/5-4-version-and-extension-headers.md:14

## Task states (concepts, 4 bullets)
- các trạng thái hoạt động: A/3-4-task-and-task-state.md:40-46
- các trạng thái bị gián đoạn: A/4-2-input-required-and-auth-required.md:12
- các trạng thái kết thúc: A/4-4-cancel-task-and-terminal-states.md:10
- TASK_STATE_UNSPECIFIED không bao giờ được gửi: A/3-4-task-and-task-state.md:52

## One task, step by step (flow, 6 steps)
- một lần gửi chặn, và client chỉ sinh messageId: A/4-1-send-message.md:18, A/1-1-what-a2a-standardizes.md:37
- máy chủ sinh taskId và contextId: A/3-1-message.md:31
- lời gọi chặn trả về tác vụ tại TASK_STATE_INPUT_REQUIRED với câu hỏi của nó: A/4-2-input-required-and-auth-required.md:13, 17
- client trả lời bằng SendMessage mới với cùng các id: A/4-2-input-required-and-auth-required.md:44
- phản hồi thứ hai trả về cùng tác vụ đã hoàn thành với artifact của nó: A/4-2-input-required-and-auth-required.md:44
- GetTask nhận id tác vụ và trả về tác vụ được lưu: A/4-3-get-task-and-list-tasks.md:11

## JSON-RPC request (annotated-code, 10 lines)
- POST đến URL duy nhất: C/02-message-reply.http:2, A/5-1-json-rpc.md:5
- phần thân JSON: C/02-message-reply.http:4
- A2A-Version trên mọi yêu cầu: C/02-message-reply.http:5, A/5-4-version-and-extension-headers.md:17
- jsonrpc luôn là 2.0 và phản hồi lặp lại id: C/02-message-reply.http:8-9, A/5-1-json-rpc.md:13-15
- method chứa tên thao tác: C/02-message-reply.http:10, A/5-1-json-rpc.md:13
- messageId, role và parts là bắt buộc: C/02-message-reply.http:13-19, A/3-1-message.md:11

## Troubleshooting (troubleshooting, 6 rows)
- -32009 khi không có header phiên bản: A/5-4-version-and-extension-headers.md:50-62
- -32601 với message/send: C/11-errors.http:60-70, A/7-4-from-0-3-to-1-0.md:22
- -32004 trên tác vụ đã xong, dùng referenceTaskIds: A/4-4-cancel-task-and-terminal-states.md:70, A/3-5-context-id.md:40
- -32003 cấu hình push không được hỗ trợ: A/2-2-discovery-and-supported-interfaces.md:60-66
- -32602 BadRequest cho messageId: A/5-5-errors.md:40-56
- -32001 hoặc 404 cho tác vụ không xác định: A/5-5-errors.md:14, A/5-5-errors.md:72

## Questions and answers (qa, 3 bullets)
- returnImmediately mặc định là false: A/4-1-send-message.md:24
- kết quả đi vào artifacts: A/3-3-artifact-and-chunks.md:10
- tác vụ của bên gọi khác nhận TaskNotFoundError: A/6-1-security-schemes-and-in-task-authorization.md:40

## Tips (tips, 4 bullets)
- sinh messageId mới cho mỗi thông điệp: A/3-1-message.md:12, A/3-1-message.md:40
- ROLE_USER từ client và ROLE_AGENT từ máy chủ: A/3-1-message.md:20
- historyLength 0 để kiểm tra trạng thái: A/4-3-get-task-and-list-tasks.md:14-18
- đọc card và kiểm tra các cờ khả năng trước lời gọi tùy chọn: A/2-2-discovery-and-supported-interfaces.md:60
