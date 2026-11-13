# Evidence: cheatsheets/mcp-client-transports.md

Abbreviations: L14 = phases/11-llm-engineering/14-model-context-protocol, C08 = phases/13-tools-and-protocols/08-building-an-mcp-client, T09 = phases/13-tools-and-protocols/09-mcp-transports, S11 = phases/13-tools-and-protocols/11-mcp-sampling, J22 = phases/19-capstone-projects/22-jsonrpc-stdio-transport, PJ = projects/mcp-at-scale. d = docs/en.md, c = code/main.py.

## Multi-server client (architecture, 6 nodes, 5 edges)
- Host sở hữu mô hình và UI, client giao tiếp với các server: C08/d:21, L14/d:37
- MultiServerClient với một Peer mỗi server: C08/c:270, 290, 326-330, C08/d:36
- registry ánh xạ tên chuẩn đến peer và tên cục bộ: C08/c:283-286, 311, 521-526
- các peer hiện đại notes và files: C08/c:560-561, 565-566
- peer legacy archive với allow_legacy=True: C08/c:562, 567, C08/d:97
- cạnh tên chuẩn: C08/d:142, 148-150
- cạnh _meta trên mỗi yêu cầu: C08/c:472-481, C08/d:45
- cạnh một lần thăm dò initialize: C08/c:358-369, C08/d:102

## Stdio era probe (flow, 7 steps)
1. server/discover trước bất kỳ yêu cầu nào khác: C08/d:76
2. DiscoverResult là hiện đại, phiên bản được cả hai hỗ trợ cao nhất: C08/d:70, 78, C08/c:340-342
3. -32022, chọn từ data.supported, thử lại với id mới: C08/d:79
4. -32020 và -32021 là hiện đại, sửa yêu cầu, không initialize: C08/d:79, 84-88
5. lỗi không được nhận biết, hết thời gian chờ, đóng, phản hồi rỗng là mơ hồ, thất bại theo hướng đóng: C08/d:80
6. peer trong danh sách cho phép nhận một initialize dưới một thời hạn, kiểm tra protocolVersion, capabilities, serverInfo: C08/d:100-108
7. cache thời kỳ trong vòng đời transport: C08/d:112, 124

## Client tasks in code (task-table, 8 rows)
- client.add_server("notes", notes): C08/c:565
- client.add_server("archive", archive, allow_legacy=True): C08/c:567, C08/d:97
- client.connect_all() thăm dò các peer theo thứ tự tên được sắp xếp: C08/c:468-470, 569
- client.discover_tools() liệt kê các công cụ của các peer khả dụng: C08/c:499-504, 570
- client.merge(policy="reject"): C08/c:506-517
- client.call("notes/search", {}): C08/c:529, 580-581
- http_headers_for(message): T09/c:147-166
- serve(handler, StdioTransport(stdin, stdout)): J22/c:112, 186, 250-251

## Run the lessons (command-table, 7 rows)
- python3 code/main.py, demo-server tại 2026-07-28: L14/d:217, 222
- python3 main.py trong code/ cho 13.08, các peer, công cụ được gộp, các lần gọi: C08/d:179-180, C08/c:573-582
- python3 main.py --probe: T09/d:190-191, T09/c:502-504, 569-571
- python3 main.py --serve, http://127.0.0.1:8017/mcp: T09/c:569-573
- python3 main.py trong code/ cho 13.11, các id yêu cầu [1, 2, 3]: S11/d:211-212, 222
- python3 code/main.py minh họa BytesIO in server_responses: J22/c:8, 217-254
- python3 -m unittest discover tests -v: L14/d:219, C08/d:181, T09/d:192, S11/d:213

## Stamp every modern request (annotated-code, 8 lines)
- chữ ký và nội dung modern_request: C08/c:46-55
- body_params["_meta"] = request_meta(version, capabilities): C08/c:54
- trả về envelope: C08/c:55
- VERSION_KEY: C08/c:16, bắt buộc tại C08/c:133-135
- CAPABILITIES_KEY: C08/c:17, bắt buộc tại C08/c:142-143
- CLIENT_INFO_KEY: C08/c:18, 22
- RECOGNIZED_MODERN_ERRORS: C08/c:20, 438-440

## stdio or Streamable HTTP (comparison, 8 rows)
- sử dụng: tiến trình con do client khởi chạy so với dịch vụ mạng: T09/d:12, 30
- đóng khung: một thông điệp UTF-8 mỗi dòng so với một thông điệp mỗi POST: T09/d:32-33, 44
- ngữ cảnh phiên bản trong params._meta, các header phản chiếu nó: T09/d:36, 80-94
- phản hồi: dòng stdout so với JSON hoặc SSE theo phạm vi yêu cầu: T09/d:33, 46-49
- thông báo: không phản hồi so với 202 Accepted không nội dung: J22/d:43 (quy tắc stdio dùng chung), T09/d:51
- chẩn đoán: stderr so với trạng thái HTTP cộng nội dung JSON-RPC: T09/d:34, 104-106
- các sự kiện thay đổi: mở lại sau khởi động lại so với luồng POST subscriptions/listen: T09/d:38, 126, 150
- an toàn: thoát khi stdin EOF so với xác thực Origin và bind 127.0.0.1: T09/d:35, 72-74

## MRTR round for Sampling (flow, 6 steps)
1. tools/call với clientCapabilities chứa sampling: S11/d:44-60, S11/c:221-226
2. input_required với inputRequests và requestState: S11/d:84-108, S11/c:189-195
3. client kiểm tra capability và chính sách phê duyệt, hỏi mô hình của nó: S11/d:113, 178
4. thử lại với cùng phương thức và đối số, id mới, inputResponses, requestState chính xác: S11/d:113, 143, S11/c:351-357
5. server xác minh HMAC, principal, digest đối số, hạn hết hiệu lực: S11/d:156-164, S11/c:148-162
6. resultType cuối complete: S11/d:72, 202

## Defaults in the lesson code (defaults, 8 rows)
- discovery_timeout_ms 1_000, phải dương: C08/c:297, 302-303
- legacy_probe_timeout_ms 1_000, được truyền đến transport: C08/c:298, 369, C08/d:110
- chính sách merge prefix-on-collision hoặc reject: C08/c:506-507
- khám phá ttl_ms 3_600_000 và cache_scope="public": C08/c:183-184
- MAX_REQUEST_BYTES 1_048_576, lỗi phân tích -32700 khi độ dài không hợp lệ: T09/c:37, 415-419, 428
- READ_TIMEOUT_SECONDS 5.0 khi đọc nội dung: T09/c:38, 420-421
- maxTokens 400 mỗi yêu cầu sampling: S11/c:178
- hạn hết hiệu lực requestState 300 giây: S11/c:235, 268

## Status and error codes (troubleshooting, 8 rows)
- HTTP 400 và -32020 cho header thiếu hoặc không khớp: T09/d:104, T09/c:209-219
- HTTP 400 và -32022 với dữ liệu supported: T09/d:104, T09/c:193-198
- -32021 với data.requiredCapabilities: S11/d:64
- -32602 cho _meta thiếu hoặc requestState không hợp lệ: L14/d:61, S11/d:164
- HTTP 403 cho Origin không được phép, khớp chính xác: T09/d:72, 76, T09/c:372
- HTTP 404 với -32601 cho phương thức hiện đại không rõ: T09/d:106, T09/c:459
- HTTP 405 cho GET và DELETE, dùng subscriptions/listen: T09/d:63-64, 126
- -32700 với id null, vòng lặp tiếp tục: J22/d:59, 63, 90

## Questions (qa, 5 bullets)
- -32601 không phải bằng chứng legacy, chỉ một lần thăm dò cho một peer trong danh sách cho phép: C08/d:90
- không tiếp tục luồng, Last-Event-ID bị bỏ qua, yêu cầu mới với id mới: T09/d:66-68
- trạng thái workflow trong một handle do server tạo được truyền làm đối số: T09/d:156
- không có các yêu cầu do server khởi xướng, input_required và thử lại: C08/d:166
- các ưu tiên mô hình là các gợi ý độc lập: S11/d:170

## Project: MCP Tool Discovery Workbench (command-table, 4 rows)
- trình chấm điểm --all --path --strict, --init trước: PJ/README.md:12, 19
- cli.py samples/inventory.json --query "pods count" --max-chars 500, lược đồ tốt nhất trong ngân sách: PJ/README.md:21, 33, 38
- cli.py /absolute/inventory.json --serve với catalog_search: PJ/README.md:44, PJ/API.md:3
- kiểm tra -32002 trước initialize, 32 công cụ mỗi trang, 250 tên trên 8 trang: PJ/project.json:74, 84, PJ/solution/protocol.py:54, 65-69

## Tips (tips, 5 bullets)
- kiểm tra yêu cầu được tuần tự hóa cuối cùng: C08/d:66
- sentinel Base64 cho Mcp-Name: T09/d:96-99
- giới hạn các vòng MRTR, xác thực từng phản hồi sampling: S11/d:179-180
- gửi lại subscriptions/listen khi mất luồng và tìm nạp lại: T09/d:150
- các chẩn đoán stdio vào stderr: T09/d:34
