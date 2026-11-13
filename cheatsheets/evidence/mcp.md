# Evidence: cheatsheets/mcp.md

Abbreviations: L06 = phases/13-tools-and-protocols/06-mcp-fundamentals, L07 = phases/13-tools-and-protocols/07-building-an-mcp-server, L08 = phases/13-tools-and-protocols/08-building-an-mcp-client, L09 = phases/13-tools-and-protocols/09-mcp-transports, L12 = phases/13-tools-and-protocols/12-mcp-roots-and-elicitation, L16 = phases/13-tools-and-protocols/16-mcp-security-oauth-2-1, L29 = phases/13-tools-and-protocols/29-mcp-reliability-cancellation-and-flow-control.

## Front matter
- subtitle 2026-07-28, stdio và Streamable HTTP: L06/docs/en.md:22, L09/docs/en.md:28-42

## Tasks (task-table, 8)
- python3 main.py phục vụ stdio (không cờ): L07/code/main.py:401-406
- python3 main.py --demo: L07/docs/en.md:162, L07/code/main.py:403
- python3 main.py --serve: L09/code/main.py:568-572
- python3 main.py --probe: L09/docs/en.md:191
- make_request(1, "server/discover"): L07/code/main.py:381
- make_request(2, "tools/list"): L07/code/main.py:382
- make_request(5, "tools/call", {"name", "arguments"}): L07/code/main.py:385-389
- client.add_server(..., allow_legacy=True): L08/code/main.py:567, L08/docs/en.md:97

## Define and run a tool (annotated-code, 14 lines)
- mục TOOLS notes_search, description, inputSchema, required, annotations readOnlyHint: L07/code/main.py:39-51 (thuộc tính limit và idempotentHint được bỏ ra)
- các chú thích là các gợi ý, server thực thi cưỡng chế: L07/docs/en.md:104-111
- handle_tools_call, TOOL_EXECUTORS.get, công cụ không rõ isError True, thành công isError False: L07/code/main.py:254-269 (các phép kiểm tra kiểu và nhánh ngoại lệ được bỏ ra)

## One tools/call over HTTP (annotated-code, 10 lines)
- POST /mcp, một thông điệp mỗi POST: L09/docs/en.md:42-44
- Header Accept: L09/docs/en.md:56
- MCP-Protocol-Version, Mcp-Method, Mcp-Name và các quy tắc bằng nhau: L09/docs/en.md:82-93
- nội dung yêu cầu với phiên bản _meta và clientCapabilities: L06/docs/en.md:59-74, L09/docs/en.md:128-147

## Architecture (7 nodes)
- Host agent gộp các danh mục: L08/docs/en.md:21
- MultiServerClient, một Peer mỗi server: L08/code/main.py:270, 290; L08/docs/en.md:36
- stdio mỗi bên một dòng JSON, tiến trình con, stdin: L09/docs/en.md:30-33
- điều phối server MCP, HANDLERS: L07/code/main.py:330-341
- Server cấp quyền cấp các token: L16/docs/en.md:39
- Streamable HTTP POST /mcp: L09/docs/en.md:42
- Các primitive tools, resources, prompts: L06/docs/en.md:37-41

## Discover, list, call (flow, 7)
1. server/discover với _meta: L06/docs/en.md:57-77, 108
2. supportedVersions, capabilities, không phiên: L07/docs/en.md:74-96, L06/docs/en.md:145
3. tools/list được sắp xếp với ttlMs, cacheScope: L07/code/main.py:246-251, L07/docs/en.md:100
4. tools/call name, arguments, id mới: L07/code/main.py:255-256, 385-389
5. validate_request, -32022: L07/code/main.py:154-173
6. dispatch định tuyến theo method: L07/code/main.py:341-352
7. resultType complete, content, isError: L07/code/main.py:137-151, 265

## Methods (command-table, 8)
- server/discover: L06/docs/en.md:108-114
- tools/list: L06/docs/en.md:39
- tools/call: L06/docs/en.md:39
- resources/list: L06/docs/en.md:40
- resources/read: L06/docs/en.md:40
- prompts/list, prompts/get: L06/docs/en.md:41
- các kết quả danh sách có thể cache: L06/docs/en.md:104
- subscriptions/listen: L09/docs/en.md:124-150
- notifications/cancelled, không phản hồi: L29/docs/en.md:45-60

## Key concepts (concepts, 8)
- lõi không trạng thái: L06/docs/en.md:22, 192
- metadata bắt buộc/được khuyến nghị: L06/docs/en.md:77
- kết quả complete: L06/docs/en.md:83
- kết quả có thể cache: L06/docs/en.md:104
- các chú thích là các gợi ý: L07/docs/en.md:104-111
- stdio stdout/stderr: L07/docs/en.md:43, L09/docs/en.md:30-34
- Streamable HTTP một endpoint, mỗi thông điệp một POST: L09/docs/en.md:42-44
- legacy initialize, notifications/initialized đến 2025-11-25: L06/docs/en.md:149

## Defaults (defaults, 8)
- PROTOCOL_VERSION 2026-07-28: L07/code/main.py:17
- server/discover ttl 3_600_000 public: L07/code/main.py:241-242
- tools/list ttl 60_000 public: L07/code/main.py:249-250
- resources/read ttl 5_000 private: L07/code/main.py:291-292
- complete() cache_scope mặc định private: L07/code/main.py:141
- --serve trên 127.0.0.1 cổng 8017: L09/code/main.py:572
- MAX_REQUEST_BYTES 1_048_576: L09/code/main.py:37
- legacy_probe_timeout_ms 1_000: L08/code/main.py:298

## Troubleshooting (troubleshooting, 8)
- -32022 chọn từ data.supported, id mới: L08/docs/en.md:79, L06/docs/en.md:127
- -32602 thiếu metadata: L07/docs/en.md:70
- HTTP 400 -32020 header không khớp: L09/docs/en.md:104
- 403 Origin không được phép, khớp chính xác: L09/docs/en.md:72, 76
- 405 GET và DELETE: L09/docs/en.md:63-64
- stdout chỉ JSON, các nhật ký vào stderr: L07/docs/en.md:43
- 401 không hợp lệ, hết hạn, sai audience: L16/docs/en.md:176
- 403 insufficient_scope nâng cấp: L16/docs/en.md:180-183

## Glossary (glossary, 7)
- JSON-RPC 2.0: L06/docs/en.md:47-51
- SSE text/event-stream: L09/docs/en.md:49, 224
- MRTR: L07/docs/en.md:144, L12/docs/en.md:289
- PKCE: L16/docs/en.md:290
- CIMD: L16/docs/en.md:287
- DCR: L16/docs/en.md:288
- RFC 9728: L16/docs/en.md:49-60, 286

## Questions and answers (qa, 5)
- lỗi công cụ so với lỗi giao thức: L07/docs/en.md:102
- không có các yêu cầu do server khởi xướng, input_required: L07/docs/en.md:140-144
- hủy trên stdio và HTTP: L29/docs/en.md:47-72
- stdio không cần OAuth: L16/docs/en.md:43-45
- initialize chỉ cho peer legacy trong danh sách cho phép: L08/docs/en.md:100-102, L06/docs/en.md:151

## Tips (tips, 6)
- sắp xếp các danh sách: L06/docs/en.md:104, L08/docs/en.md:132
- bind 127.0.0.1, origin không phải xác thực: L09/docs/en.md:74
- khớp origin chính xác: L09/docs/en.md:76
- bearer token trong Authorization, không phải URL: L16/docs/en.md:47
- handle trạng thái tường minh, định tuyến sticky thất bại: L09/docs/en.md:156-168
- xung đột thêm tiền tố hoặc từ chối, không bao giờ ghi đè: L08/docs/en.md:136-140
