# Evidence: cheatsheets/mcp-tasks-elicitation-apps.md

Abbreviations: P = phases/13-tools-and-protocols. L12 = P/12-mcp-roots-and-elicitation, L13 = P/13-mcp-async-tasks, L14 = P/14-mcp-apps, L29 = P/29-mcp-reliability-cancellation-and-flow-control. d = docs/en.md, c = code/main.py.

## MRTR elicitation round trip (flow, 7 steps)
1. tools/call id 1 với capability elicitation form trong _meta: L12/d:136-144, L12/c:117-126, 473-486
2. resultType input_required với inputRequests.delete_choice: L12/d:69-99, L12/c:294-298
3. requestState ký principal, method, argumentsDigest, candidateIds, nonce, expiresAt: L12/d:208-215, L12/c:285-293
4. host kết xuất biểu mẫu, người dùng chấp nhận, từ chối hoặc đóng: L12/d:102
5. thử lại với id 2 mới, inputResponses và requestState: L12/d:102-130, L12/c:494-503
6. xác minh trạng thái, cấp quyền lại workspace, kiểm tra lại containment: L12/d:132
7. nhận quyền dùng nonce một lần, xóa, resultType complete: L12/d:219, L12/c:92-115, 428-437, L12/d:239

## Task lifecycle on a stateless core (architecture, 8 nodes)
- Client khai báo phần mở rộng io.modelcontextprotocol/tasks: L13/d:63-80
- tools/call trả về resultType task: L13/d:116-133, L13/c:236
- Kho bền vững, lưu bền vững trước khi trả về: L13/d:135, 457, L13/c:167-180
- Worker advance_worker: L13/c:281-322. Lease worker: L13/d:384
- các trạng thái working, input_required, completed, cancelled, failed: L13/d:144
- statusMessage: L13/d:148. inputRequests khi input_required, result lồng khi completed, error khi failed: L13/d:152-154
- tasks/update đưa task về working: L13/c:261-267
- tasks/cancel đặt cancelled: L13/c:270-279

## Task methods and signals (command-table, 8)
- tasks/get snapshot đầy đủ, resultType bên ngoài complete: L13/d:189, 451
- tasks/update gửi inputResponses, ack rỗng: L13/d:309, 452
- tasks/cancel chỉ ý định, ack không phải cuối cùng: L13/d:315, L29/d:146
- subscriptions/listen POST với SSE phản hồi: L13/d:356
- notifications/tasks snapshot đầy đủ với id yêu cầu listen: L13/d:358
- notifications/cancelled chỉ stdio, không cho Task: L29/d:52, 70, L13/d:348
- đóng luồng phản hồi trên Streamable HTTP: L29/d:68-70
- tasks/status, tasks/result, tasks/list đã loại bỏ, method-not-found: L13/d:430, 462

## Drive a durable task (annotated-code, 12 lines)
- TaskService(directory) và TaskStore: L13/c:193-195, 444
- dispatch make_request tools/call generate_report size large: L13/c:451-457
- taskId từ result: L13/c:459. resultType task status working: L13/d:423
- TaskService(directory) mới nạp lại task: L13/c:461, L13/d:397
- advance_worker working thành input_required: L13/c:465, 281-306
- tasks/get id 3: L13/c:466-468
- tasks/update approve_outline accept approved True: L13/c:471-485
- advance_worker giai đoạn 2 thành completed: L13/c:307-310, 487
- make_http_request đặt Mcp-Name thành params.taskId: L13/c:417-440, L13/d:344

## Idempotency, buffers and reconnect (annotated-code, 10 lines)
- MutationLedger mutations.sqlite3: L29/c:543
- charge acct-7 1200 rpc_id 41 và 42 với idempotency_key checkout-7: L29/c:544-555
- ledger.executions một lần thực thi, cùng biên nhận: L29/c:556, 571-572, L29/d:402-403
- classify_retry side_effect True không có khóa cho unsafe: L29/c:244-259
- BoundedSseBuffer(3), dung lượng ít nhất hai: L29/c:437, 558
- push_final không bao giờ loại phản hồi cuối: L29/c:466-470
- các đối số reconnect_plan và sendLastEventId False: L29/c:490-501
- retry_delay_ms giới hạn 8000: L29/c:504-511

## Elicitation answers (comparison, 5 rows)
- ý nghĩa và hành động server theo từng hành động: L12/d:196-200
- accept tiêu thụ nonce cùng lần xóa: L12/c:428-433, 317-337
- decline tiêu thụ nonce, không xóa: L12/c:411-421, L12/d:221
- cancel không thay đổi, có thể thử lại đến khi hết hạn: L12/c:405-410, L12/d:221
- deleted True / False structuredContent: L12/c:409, 419, 436

## Numbers and defaults (defaults, 8)
- phiên bản giao thức 2026-07-28 trong _meta: L13/c:20, L12/c:26
- ttl_ms 900_000 từ lúc tạo: L13/c:177, L13/d:382
- poll_interval_ms 1_000: L13/c:116, L13/d:147
- server/discover ttlMs 300_000, cacheScope public: L13/c:205-206, L14/c:200-201
- tools/list ttlMs 60_000 được sắp xếp theo tên: L13/c:212-213, L14/c:211
- hạn hết hiệu lực requestState 300 giây: L12/c:292
- ReplayStore max_entries 1_000, -32023 khi đầy: L12/c:82, 110-111
- backoff 250 nhân 2 mỗi lần thử, giới hạn 8_000: L29/c:507, L29/d:281-286

## Errors and failures (troubleshooting, 8)
- -32602 phiên bản thiếu hoặc không phải chuỗi: L12/d:148, L13/d:84
- -32022 dữ liệu supported và requested: L12/d:148, L14/d:200
- -32021 thiếu capability (form, tasks, ui): L12/d:148, L13/d:84, L14/d:201
- -32020 header và nội dung không khớp: L14/d:157, 199
- not found sau handle: L13/d:135
- thay đổi hai lần với id RPC mới: L29/d:417
- tiến trình đặt lại mọi thời hạn: L29/d:416
- ack task được coi là cuối cùng: L29/d:427

## Apps rules (concepts, 7)
- phần mở rộng io.modelcontextprotocol/ui, cả hai peer: L14/d:45, 302
- _meta.ui.resourceUri trên công cụ trước lần gọi: L14/d:101-119
- ui://notes/timeline.html với text/html;profile=mcp-app: L14/c:23-24, L14/d:304
- các danh sách CSP rỗng theo mặc định: L14/c:33-38, L14/d:212
- ui/initialize rồi ui/notifications/initialized: L14/d:227-229
- dự phòng không có _meta.ui, kết quả văn bản: L14/d:246-251
- các phần khóa cache: L14/d:189

## Scope rules (tips, 6)
- Roots đã deprecated, dùng workspaceUri hoặc URI tài nguyên: L12/d:34-38
- ba lớp cấp quyền, containment, sandbox: L12/d:47-51
- chuẩn hóa rồi so sánh các thành phần đường dẫn: L12/d:63
- không có các bí mật trong chế độ biểu mẫu: L12/d:167
- accept chế độ URL không phải hoàn tất: L12/d:188
- elicitation rỗng nghĩa là biểu mẫu, chỉ URL thì không: L12/d:146

## Questions (qa, 6)
- server quyết định tạo task: L13/d:92
- kết quả cuối dưới result trong tasks/get: L13/d:198
- đầu vào trước so với sau khi tạo task: L13/d:239-245
- ui/initialize không phải một phiên lõi: L14/d:33, 229
- isError true là completed: L13/d:372
- không Last-Event-ID, listen mới và tìm nạp lại: L29/d:263-269
