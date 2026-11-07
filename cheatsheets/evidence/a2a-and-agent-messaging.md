# Evidence: cheatsheets/a2a-and-agent-messaging.md

Abbreviations: L19 = phases/13-tools-and-protocols/19-a2a-protocol, F02 = phases/16-multi-agent-and-swarms/02-fipa-acl-heritage, C03 = phases/16-multi-agent-and-swarms/03-communication-protocols, A12 = phases/16-multi-agent-and-swarms/12-a2a-protocol. d = docs/en.md, c = code/main.py.

## Four protocols side by side (comparison, 8 rows)
- Công dụng chính: C03/d:561
- Định dạng đặc tả: C03/d:560
- Khám phá: C03/d:562
- Danh tính: C03/d:563
- Dấu vết kiểm toán: C03/d:564
- Streaming: C03/d:566
- Tính năng riêng: C03/d:567
- Trạng thái: C03/d:569

## Use X when (concepts, 7)
- MCP để gọi một công cụ cụ thể: L19/d:177
- A2A để giao toàn bộ tác vụ: L19/d:177
- Các mẫu quỹ đạo A2A + ACP cho dấu vết kiểm toán: C03/d:1481-1482
- ANP + A2A khi ở ngoài tổ chức của bạn và không có hạ tầng dùng chung: C03/d:1483-1487
- A2A + message broker với hạ tầng dùng chung: C03/d:1485-1486
- RPC trực tiếp cho các lời gọi nhỏ nhạy cảm về độ trễ, vòng đời là bất đồng bộ: A12/d:119
- Không giao thức khi các agent không nói chuyện: C03/d:1479-1480

## A2A call over HTTP+JSON (architecture, 5 nodes, 4 edges)
- Client gửi A2A-Version: 1.0: A12/d:92, A12/c:174
- Agent Card tại /.well-known/agent-card.json: A12/d:82-83, A12/c:136-137
- POST /message:send với returnImmediately: A12/d:84, A12/c:186-195
- TaskStore giữ trạng thái và artifact: A12/c:49-71, 87-93
- GET /tasks/{id} cho đến trạng thái kết thúc: A12/d:86-89, A12/c:199-206

## Task lifecycle with a pause (flow, 7 steps)
1. SendMessage không có taskId, máy chủ tạo tác vụ: L19/d:85, L19/c:81-93
2. SUBMITTED rồi WORKING: L19/c:88, 95
3. dữ liệu thiếu cho INPUT_REQUIRED với thông điệp ROLE_AGENT: L19/c:96-100
4. client gửi cùng taskId và phần data: L19/d:82, L19/c:157-162
5. trở lại WORKING, artifact được thêm: L19/c:95, 109-113
6. COMPLETED, trạng thái kết thúc bất biến: L19/c:114, C03/d:209
7. yêu cầu tiếp nối tạo tác vụ mới trong cùng contextId: C03/d:209

## A2A tasks on the wire (task-table, 8)
- GET /.well-known/agent-card.json: A12/d:23, 192
- "method": "SendMessage": L19/d:141
- POST /message:send với configuration.returnImmediately: A12/d:92
- GetTask hoặc GET /tasks/{id}: L19/d:85, 128
- SendStreamingMessage hoặc POST /message:stream: L19/d:85, A12/d:94
- SubscribeToTask hoặc /tasks/{id}:subscribe: L19/d:85, A12/d:94
- CancelTask, ListTasks: L19/d:126
- python3 code/main.py: A12/d:156

## Agent Card and Message shape (annotated-code, 12 lines)
- name, version, supportedInterfaces url/protocolBinding/protocolVersion: L19/d:37-46
- chọn binding supportedInterfaces đầu tiên bạn sử dụng được: L19/d:67
- capabilities streaming, pushNotifications: L19/d:47
- securitySchemes bearer httpAuthSecurityScheme: L19/d:48-50
- securityRequirements: L19/d:51
- defaultInputModes, các mode là kiểu media: L19/d:52, 67
- skills id summarize_paper, tags: L19/d:54-59
- messageId, role ROLE_USER hoặc ROLE_AGENT: L19/d:89, 100-101
- Part có chính xác một trường nội dung, text/raw/url/data: L19/d:89-94, 103-105
- không có trường kind: L19/d:89

## Defaults and numbers (defaults, 6)
- A2A_VERSION "1.0", gửi A2A-Version: 1.0: L19/c:23, A12/c:21, L19/d:130
- không có header được đọc là phiên bản 0.3: L19/d:130
- returnImmediately mặc định False, SendMessage chặn: A12/c:157, A12/d:92
- A2A_MEDIA_TYPE "application/a2a+json": A12/c:22
- PORT 8765: A12/c:23
- thương lượng ANP tối đa 10 vòng, rồi hết thời gian chờ: C03/d:548, 551

## FIPA-ACL heritage (comparison, 5 rows)
- MCP tools/call sang request: F02/d:138
- MCP resources/read sang query-ref: F02/d:139
- Vòng đời Task A2A sang contract-net + request-when: F02/d:140
- Các sự kiện streaming A2A sang subscribe/notify: F02/d:141
- NLIP sang nội dung ngôn ngữ tự nhiên: F02/d:143

## Troubleshooting (troubleshooting, 8)
- -32009 Phiên bản không được hỗ trợ: L19/c:119-120
- -32601 Không tìm thấy phương thức, tên PascalCase: L19/c:121-122, L19/d:126
- HTTP 400 VERSION_NOT_SUPPORTED: A12/c:128-132
- HTTP 404 TASK_NOT_FOUND: A12/c:143-146
- cập nhật sau trạng thái kết thúc bị bỏ, kiểm tra trạng thái kết thúc: C03/d:1453
- lệch schema, đặt phiên bản cho skill và schema đầu ra: C03/d:1451
- lệch ngữ nghĩa, JSON Schema trên content, artifact có kiểu: F02/d:126-131
- 50 agent truy vấn GET /agents, cache Agent Card với TTL: C03/d:1459

## Abbreviations (glossary, 8)
- A2A Agent2Agent: L19/d:3, C03/d:1519
- ACP với TrajectoryMetadata: C03/d:1520
- ANP did:wba, HPKE E2EE: C03/d:1521
- DID danh tính W3C trên miền riêng: C03/d:1523
- NLIP Ecma Natural Language Interaction Protocol: A12/d:129
- FIPA chuẩn hóa ACL năm 2000: F02/d:196
- ACL performative + nội dung + metadata: F02/d:197
- KQML 1993, tiền thân của FIPA: F02/d:199

## Questions (qa, 6)
- bên gọi thấy trạng thái tác vụ và artifact, nội bộ không thể nhìn thấy: L19/d:154
- khử trùng lặp theo messageId: A12/d:170
- JWS trong signatures trên JSON chuẩn tắc RFC 8785 không có signatures: L19/d:71
- metadata ACP tool_name, tool_input, tool_output: C03/d:375-389
- đóng khi lỗi theo nguyên tắc tin cậy tối thiểu: C03/d:1455
- Contract Net, Subscribe/Notify, Request-When đáng chuyển sang: F02/d:116-120
