---
id: mcp
title: Model Context Protocol (MCP)
code: MC
subtitle: Xây dựng, gọi và phục vụ các server MCP 2026-07-28 không trạng thái qua stdio và Streamable HTTP.
hue: 160
sources: phases/13-tools-and-protocols/06-mcp-fundamentals, phases/13-tools-and-protocols/07-building-an-mcp-server, phases/13-tools-and-protocols/08-building-an-mcp-client, phases/13-tools-and-protocols/09-mcp-transports, phases/13-tools-and-protocols/12-mcp-roots-and-elicitation, phases/13-tools-and-protocols/16-mcp-security-oauth-2-1, phases/13-tools-and-protocols/29-mcp-reliability-cancellation-and-flow-control
source_hash: 971c475a75b5a0e9
---

## Tasks
type: task-table
from: phases/13-tools-and-protocols/07-building-an-mcp-server/docs/en.md, phases/13-tools-and-protocols/07-building-an-mcp-server/code/main.py, phases/13-tools-and-protocols/08-building-an-mcp-client/code/main.py, phases/13-tools-and-protocols/09-mcp-transports/docs/en.md, phases/13-tools-and-protocols/09-mcp-transports/code/main.py

| Tác vụ | Mã |
|---|---|
| Phục vụ qua stdio | `python3 main.py` |
| Chạy bản minh họa stdio | `python3 main.py --demo` |
| Phục vụ Streamable HTTP | `python3 main.py --serve` |
| Thăm dò server HTTP | `python3 main.py --probe` |
| Khám phá một server | `make_request(1, "server/discover")` |
| Liệt kê các công cụ | `make_request(2, "tools/list")` |
| Gọi một công cụ | `make_request(5, "tools/call", {"name": "<tool>", "arguments": <args>})` |
| Thêm một peer legacy | `client.add_server("<name>", <transport>, allow_legacy=True)` |

## Define and run a tool
type: annotated-code
lang: python
from: phases/13-tools-and-protocols/07-building-an-mcp-server/code/main.py

```python
TOOLS = [{
    "name": "notes_search",                    # name the model sees
    "description": "Search note titles and bodies by keyword.",
    "inputSchema": {"type": "object",          # JSON Schema of arguments
        "properties": {"query": {"type": "string"}},
        "required": ["query"]},
    "annotations": {"readOnlyHint": True},     # hint only
}]
def handle_tools_call(params):
    executor = TOOL_EXECUTORS.get(params.get("name"))
    if executor is None:                       # unknown tool
        return complete({"content": [...], "isError": True})
    content = executor(params.get("arguments", {}))
    return complete({"content": content, "isError": False})
```

## One tools/call over HTTP
type: annotated-code
lang: text
from: phases/13-tools-and-protocols/09-mcp-transports/docs/en.md, phases/13-tools-and-protocols/06-mcp-fundamentals/docs/en.md

```text
POST /mcp                                  # one message per POST
Accept: application/json, text/event-stream
MCP-Protocol-Version: 2026-07-28           # equals the _meta version
Mcp-Method: tools/call                     # equals the JSON-RPC method
Mcp-Name: notes_search                     # equals params.name
{"jsonrpc": "2.0", "id": 7, "method": "tools/call",
 "params": {"name": "notes_search", "arguments": {"query": "MCP"},
  "_meta": {
   "io.modelcontextprotocol/protocolVersion": "2026-07-28",
   "io.modelcontextprotocol/clientCapabilities": {}}}}
```

## Architecture
type: architecture
from: phases/13-tools-and-protocols/08-building-an-mcp-client/docs/en.md, phases/13-tools-and-protocols/08-building-an-mcp-client/code/main.py, phases/13-tools-and-protocols/07-building-an-mcp-server/code/main.py, phases/13-tools-and-protocols/09-mcp-transports/docs/en.md, phases/13-tools-and-protocols/16-mcp-security-oauth-2-1/docs/en.md

```arch
node | host | 1,1 | Agent host | merges tool catalogs
node | client | 2,1 | MultiServerClient | one Peer per server
node | stdio | 3,1 | stdio | one JSON line each
node | server | 4,1 | MCP server | dispatch, HANDLERS
node | authz | 2,2 | Authorization server | issues tokens
node | http | 3,2 | Streamable HTTP | POST /mcp
node | prims | 4,2 | Primitives | tools, resources, prompts
edge | host | client | route
edge | client | stdio | subprocess
edge | client | authz | token
edge | client | http | POST
edge | stdio | server | stdin
edge | http | server | /mcp
edge | server | prims | handler
```

## Discover, list, call
type: flow
from: phases/13-tools-and-protocols/06-mcp-fundamentals/docs/en.md, phases/13-tools-and-protocols/07-building-an-mcp-server/code/main.py, phases/13-tools-and-protocols/07-building-an-mcp-server/docs/en.md

1. **Client**: Gửi `server/discover` với phiên bản và các capability trong `params._meta`.
2. **Server**: Trả về `supportedVersions` và `capabilities`. Không có phiên nào bắt đầu.
3. **Client**: Gửi `tools/list`. Nhận một danh sách được sắp xếp với `ttlMs` và `cacheScope`.
4. **Client**: Gửi `tools/call` với `name`, `arguments` và một `id` mới.
5. **Server**: `validate_request()` kiểm tra `params._meta`. Một phiên bản không hợp lệ cho `-32022`.
6. **Server**: `dispatch()` định tuyến theo `method` đến `handle_tools_call()`.
7. **Server**: Trả về `resultType` complete với `content` và `isError`.

## Methods
type: command-table
from: phases/13-tools-and-protocols/06-mcp-fundamentals/docs/en.md, phases/13-tools-and-protocols/09-mcp-transports/docs/en.md, phases/13-tools-and-protocols/29-mcp-reliability-cancellation-and-flow-control/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `server/discover` | Các phiên bản, capability, chỉ dẫn, danh tính server |
| `tools/list` | Liệt kê các công cụ. Có thể cache |
| `tools/call` | Chạy một công cụ. Trả về các block nội dung |
| `resources/list` | Liệt kê dữ liệu định địa chỉ bằng URI. Có thể cache |
| `resources/read` | Đọc một tài nguyên theo URI |
| `prompts/list`, `prompts/get` | Liệt kê và kết xuất các template prompt |
| `subscriptions/listen` | Luồng POST sống lâu cho các sự kiện thay đổi |
| `notifications/cancelled` | Hủy một yêu cầu trên stdio. Không phản hồi |

## Key concepts
type: concepts
from: phases/13-tools-and-protocols/06-mcp-fundamentals/docs/en.md, phases/13-tools-and-protocols/07-building-an-mcp-server/docs/en.md, phases/13-tools-and-protocols/09-mcp-transports/docs/en.md

- **Lõi không trạng thái**: Mọi yêu cầu mang metadata để diễn giải nó.
- **Metadata yêu cầu**: Phiên bản và các capability bắt buộc. `clientInfo` được khuyến nghị.
- **Kết quả complete**: Mọi thành công có `resultType` được đặt thành complete.
- **Kết quả có thể cache**: Các danh sách, lần đọc và khám phá mang `ttlMs` và `cacheScope`.
- **Các chú thích công cụ**: `readOnlyHint`, `destructiveHint` là các gợi ý. Server thực thi cưỡng chế.
- **stdio**: Tiến trình con do client khởi chạy. JSON trên stdout, các nhật ký trên stderr.
- **Streamable HTTP**: Một endpoint `/mcp`. Mỗi thông điệp là một POST mới.
- **Thời kỳ legacy**: Đến `2025-11-25`, `initialize` rồi `notifications/initialized`.

## Defaults
type: defaults
from: phases/13-tools-and-protocols/07-building-an-mcp-server/code/main.py, phases/13-tools-and-protocols/08-building-an-mcp-client/code/main.py, phases/13-tools-and-protocols/09-mcp-transports/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `PROTOCOL_VERSION` | 2026-07-28 | Bản sửa đổi hiện đại trong các bài học |
| `server/discover` ttl | 3_600_000 | ms, `cacheScope` public |
| `tools/list` ttl | 60_000 | ms, `cacheScope` public |
| `resources/read` ttl | 5_000 | ms, `cacheScope` private |
| `cache_scope` | private | Mặc định `complete()` |
| Cổng HTTP | 8017 | `--serve` bind 127.0.0.1 |
| `MAX_REQUEST_BYTES` | 1_048_576 | Giới hạn nội dung HTTP |
| `legacy_probe_timeout_ms` | 1_000 | Thời hạn cho một lần thăm dò `initialize` |

## Troubleshooting
type: troubleshooting
from: phases/13-tools-and-protocols/06-mcp-fundamentals/docs/en.md, phases/13-tools-and-protocols/07-building-an-mcp-server/docs/en.md, phases/13-tools-and-protocols/08-building-an-mcp-client/docs/en.md, phases/13-tools-and-protocols/09-mcp-transports/docs/en.md, phases/13-tools-and-protocols/16-mcp-security-oauth-2-1/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `-32022` | Phiên bản không được hỗ trợ | Chọn từ `data.supported`. Thử lại, id mới |
| `-32602` | Thiếu metadata yêu cầu | Đóng dấu `_meta` trên mọi yêu cầu |
| HTTP 400 `-32020` | Header không khớp với nội dung | Phản chiếu phiên bản, phương thức và tên chính xác |
| HTTP 403 trên POST | `Origin` không được phép | Thêm origin chính xác vào danh sách cho phép |
| HTTP 405 | GET hoặc DELETE trên `/mcp` | POST, và `subscriptions/listen` cho các sự kiện |
| Client stdio không phân tích được | Các nhật ký trên stdout | Ghi các chẩn đoán vào stderr |
| HTTP 401 | Token không hợp lệ, hết hạn hoặc sai audience | Lấy một token cho tài nguyên này |
| 403 `insufficient_scope` | Công cụ cần thêm phạm vi | Nâng cấp với phạm vi challenge |

## Glossary
type: glossary
from: phases/13-tools-and-protocols/06-mcp-fundamentals/docs/en.md, phases/13-tools-and-protocols/09-mcp-transports/docs/en.md, phases/13-tools-and-protocols/12-mcp-roots-and-elicitation/docs/en.md, phases/13-tools-and-protocols/16-mcp-security-oauth-2-1/docs/en.md

- **JSON-RPC 2.0**: Envelope của mọi yêu cầu, phản hồi và thông báo MCP.
- **SSE**: Phản hồi `text/event-stream`. Các thông báo, rồi phản hồi cuối.
- **MRTR**: Yêu cầu nhiều vòng khứ hồi. `input_required`, rồi một lần thử lại mới.
- **PKCE**: Verifier và challenge S256. Bảo vệ một mã bị chặn bắt.
- **CIMD**: Tài liệu metadata HTTPS có URL là id client.
- **DCR**: Đăng ký client động đã deprecated để tương thích.
- **RFC 9728**: Metadata tài nguyên được bảo vệ. Nêu tên các server cấp quyền.

## Questions and answers
type: qa
from: phases/13-tools-and-protocols/07-building-an-mcp-server/docs/en.md, phases/13-tools-and-protocols/08-building-an-mcp-client/docs/en.md, phases/13-tools-and-protocols/16-mcp-security-oauth-2-1/docs/en.md, phases/13-tools-and-protocols/29-mcp-reliability-cancellation-and-flow-control/docs/en.md, phases/13-tools-and-protocols/06-mcp-fundamentals/docs/en.md

- **Lỗi công cụ hay lỗi giao thức?** `isError: true` cho một lần gọi hợp lệ thất bại. Lỗi JSON-RPC cho một yêu cầu không hợp lệ.
- **Một server có thể gọi client không?** Không. Nó trả về `input_required`. Client thử lại với một id mới.
- **Tôi hủy như thế nào?** stdio: gửi `notifications/cancelled`. HTTP: đóng luồng phản hồi.
- **Stdio có cần OAuth không?** Không. Cấp quyền áp dụng cho các transport HTTP.
- **Khi nào tôi gửi `initialize`?** Chỉ đến một peer legacy trong danh sách cho phép. Không bao giờ theo mặc định.

## Tips
type: tips
from: phases/13-tools-and-protocols/06-mcp-fundamentals/docs/en.md, phases/13-tools-and-protocols/08-building-an-mcp-client/docs/en.md, phases/13-tools-and-protocols/09-mcp-transports/docs/en.md, phases/13-tools-and-protocols/16-mcp-security-oauth-2-1/docs/en.md

- Sắp xếp các mục danh sách. Thứ tự ổn định cho các khóa cache và ngữ cảnh mô hình ổn định.
- Bind các server cục bộ vào `127.0.0.1`. Các phép kiểm tra origin không phải xác thực.
- Khớp các origin chính xác. Các phép kiểm tra tiền tố chấp nhận các hậu tố của kẻ tấn công.
- Gửi bearer token trong `Authorization`. Không bao giờ trong URL.
- Trả về một handle trạng thái tường minh. Định tuyến sticky hỏng khi chuyển đổi dự phòng.
- Khi tên công cụ xung đột, thêm tiền tố hoặc từ chối. Không bao giờ ghi đè.
