# Evidence: cheatsheets/mcp-server-build.md

Abbreviations: L07 = phases/13-tools-and-protocols/07-building-an-mcp-server, L10 = phases/13-tools-and-protocols/10-mcp-resources-and-prompts, L28 = phases/13-tools-and-protocols/28-mcp-tool-contracts-and-content, C13 = phases/19-capstone-projects/13-mcp-server-with-registry, MS = projects/memory-server. d = docs/en.md, c = code/main.py.

## Run the lesson servers (task-table)
- Phục vụ trên stdio, `python3 main.py`: L07/c:401-405 (không cờ chạy serve_stdio), L10/d:281
- `python3 main.py --demo`: L07/d:162, L07/c:5, 402
- `npx tsx main.ts --demo`: L07/d:169
- `python3 -m unittest discover tests -v`: L07/d:163, L10/d:282, L28/d:356
- `make_request(2, "tools/list")` đóng dấu `_meta`: L07/c:113-122, 382
- `python3 code/main.py`: C13/d:256
- `npm run typecheck`: C13/d:265

## The dispatch loop (flow, 6 steps)
1. serve_stdio đọc các dòng, JSON lỗi cho -32700: L07/c:359-367, L07/d:31
2. không có id là một thông báo, không phản hồi: L07/c:342-343, L07/d:33
3. validate_request kiểm tra params._meta: L07/c:154-182, L07/d:34
4. HANDLERS định tuyến theo method, không rõ cho -32601: L07/c:330-338, 348-350, L07/d:35
5. complete thêm resultType và serverInfo: L07/c:137-151, L07/d:36
6. ghi một dòng, flush, quên metadata: L07/c:375-376, L07/d:37-38, 44, 70

## Validate and wrap every request (annotated-code)
- meta = params.get("_meta"), -32602 khi thiếu: L07/c:162-164
- requested = meta.get(VERSION_KEY): L07/c:19, 165
- -32022 với requested và supported: L07/c:168-173
- CAPABILITIES_KEY bắt buộc, -32602: L07/c:174-175
- resultType complete cộng SERVER_INFO_KEY trong _meta: L07/c:143-147
- ttlMs và cacheScope chỉ khi ttl_ms được đặt, cache_scope mặc định "private": L07/c:141, 148-150, L07/d:138

## Register a tool and its executor (annotated-code)
- TOOL_EXECUTORS ánh xạ tên đến hàm: L07/c:227-231
- handle_tools_list được sắp xếp theo tên, 60_000, public: L07/c:246-251
- công cụ không rõ trả về kết quả isError True: L07/c:259-263
- kết quả executor với isError False: L07/c:264-265
- KeyError, TypeError, ValueError cho isError True: L07/c:266-269

## Tips (tips)
- cacheScope private cho dữ liệu người dùng, ttlMs 0 cho các bí mật: L07/d:117, L10/d:189
- từ chối password, secret, token, authorization được phản chiếu: L28/d:187
- giới hạn nội dung 50000 byte, 413: MS/solution/main.ts:199-201

## Tool, resource or prompt (comparison)
- hàng ý định: L10/d:28-30
- hàng bên chọn: L10/d:28-30
- hàng kết quả: L10/d:28-30
- hàng các phương thức: L10/d:94, 118, 150, 174
- các ví dụ delete_note, notes://note-1, review_note: L10/d:32

## Cache hints in the lessons (defaults)
- server/discover 3_600_000 public: L07/c:241-242, L10/code/main.py:107-108, C13/c:115-116
- tools/list 60_000 public, capstone private: L07/c:249-250, C13/c:135
- resources/list 10_000 private: L07/c:277
- resources/read 5_000 private: L07/c:291-292
- prompts/list 600_000 public: L10/code/main.py:134
- cache_scope mặc định private: L07/c:141
- notes_search limit mặc định 10, 1 đến 50: L07/c:47, 199-201
- MAX_TOOL_LIST_PAGES 100: L28/c:27

## Error codes (troubleshooting)
- -32700 Parse error: L07/c:367
- -32600 Invalid Request: L07/c:155-156
- -32602 thiếu params._meta: L07/c:163-164, L07/d:70
- -32022 phiên bản không được hỗ trợ, danh sách supported: L07/d:70, L07/c:168-173
- -32601 method not found: L07/c:349-350
- -32602 URI tài nguyên không rõ, không phải một lần đọc rỗng: L10/d:118, 134
- HTTP 400 và -32020 khi Mcp-Param không khớp: L28/d:214-223
- các nhật ký trên stdout, dùng stderr: L07/d:43

## Tool contracts (concepts)
- inputSchema dialect mặc định 2020-12: L28/d:56
- lược đồ không đối số với additionalProperties false: L28/d:58-67
- outputSchema tùy chọn, cam kết structuredContent: L28/d:69-73
- structuredContent bất kỳ giá trị JSON nào, cộng block văn bản: L28/d:77-84, 118
- các loại block nội dung text, image, audio, resource_link, resource: L28/d:137-143
- x-mcp-header đến Mcp-Param-{name}, chuỗi, số nguyên hoặc boolean: L28/d:153, 176-178
- dạng sentinel base64: L28/d:193-206
- nextCursor rỗng hợp lệ, dừng ở None: L28/d:235-248

## Memory server project (command-table)
- --init tạo không gian làm việc, bản khởi đầu mới thất bại: MS/README.md:9, 12
- --all --path --strict chấm điểm các giai đoạn: MS/README.md:19, 60-65
- --put nối thêm phiên bản 1: MS/README.md:21, 42
- --query, điểm từ vựng 0.6 cộng cosine 0.4: MS/README.md:22, MS/solution/main.ts:157, MS/project.json:76
- --history hiển thị các phiên bản với các nguồn: MS/README.md:23, 95
- --put đã cập nhật --revision 1 nối thêm phiên bản 2, phiên bản 0 xung đột: MS/README.md:42, 58, 91
- --serve --port 8788 với MEMORY_TOKEN, kho dùng chung: MS/README.md:48, 55, MS/API.md:3

## Capstone policy gate (architecture, 7 nodes, 7 edges)
- Registry API và server.json: C13/d:56-72, 153
- Client MCP gọi server/discover và tools/list: C13/d:154-156
- policy_decide kiểm tra issuer, audience, scope: C13/c:213-232
- các replica chỉ đọc, không affinity: C13/d:121, 158, 230
- bản ghi phê duyệt ràng buộc với arguments_digest: C13/c:163, 174, 233-243, C13/d:190
- các replica thay đổi trạng thái, các công cụ phá hủy: C13/d:159, C13/c:491
- audit sink với các mục đã che thông tin: C13/d:160-162, C13/c:249, 257, 282-297

## Questions (qa)
- isError cho một lần gọi hợp lệ thất bại, lỗi JSON-RPC cho envelope không hợp lệ: L07/d:102, MS/project.json:95
- khám phá không mở khóa server: L07/d:96
- input_required, không có yêu cầu do server khởi xướng: L07/d:142-144
- subscriptions/listen, rồi resources/read: L10/d:197, 259
- các chú thích là các gợi ý: L07/d:104-111, C13/d:184
