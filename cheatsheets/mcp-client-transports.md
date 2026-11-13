---
id: mcp-client-transports
title: MCP Clients and Transports
code: MP
subtitle: Thăm dò, gộp và định tuyến các peer MCP 2026-07-28 qua stdio và Streamable HTTP. Thử lại các vòng MRTR. Đóng khung JSON-RPC.
hue: 190
sources: phases/11-llm-engineering/14-model-context-protocol, phases/13-tools-and-protocols/08-building-an-mcp-client, phases/13-tools-and-protocols/09-mcp-transports, phases/13-tools-and-protocols/11-mcp-sampling, phases/19-capstone-projects/22-jsonrpc-stdio-transport, projects/mcp-at-scale
source_hash: d897fd9af9387495
---

## Multi-server client
type: architecture
from: phases/13-tools-and-protocols/08-building-an-mcp-client/docs/en.md, phases/13-tools-and-protocols/08-building-an-mcp-client/code/main.py

```arch
node | host | 1,1 | Host | model and UI | client
node | client | 2,1 | MultiServerClient | one Peer per server | process
node | reg | 2,2 | registry | canonical name to peer | store
node | notes | 3,1 | notes | modern peer | process
node | files | 3,2 | files | modern peer | process
node | archive | 3,3 | archive | legacy, allow_legacy=True | process
edge | host | client | canonical name
edge | client | reg | lookup
edge | client | notes | _meta on each request
edge | client | files | _meta on each request
edge | client | archive | one initialize probe
```

## Stdio era probe
type: flow
from: phases/13-tools-and-protocols/08-building-an-mcp-client/docs/en.md

1. **Client**: gửi `server/discover` trước bất kỳ yêu cầu nào khác.
2. **Kết quả**: hiện đại. Chọn phiên bản dùng chung cao nhất.
3. **-32022**: hiện đại. Chọn từ `data.supported`. Thử lại, id mới.
4. **-32020, -32021**: hiện đại. Sửa yêu cầu. Không `initialize`.
5. **Hết thời gian chờ, đóng, lỗi không rõ**: mơ hồ. Thất bại theo hướng đóng.
6. **Peer trong danh sách cho phép**: một `initialize` có giới hạn. Kiểm tra `protocolVersion`, `capabilities`, `serverInfo`.
7. **Cache thời kỳ**: giữ nó trong vòng đời transport.

## Client tasks in code
type: task-table
span: 2
from: phases/13-tools-and-protocols/08-building-an-mcp-client/code/main.py, phases/13-tools-and-protocols/08-building-an-mcp-client/docs/en.md, phases/13-tools-and-protocols/09-mcp-transports/code/main.py, phases/19-capstone-projects/22-jsonrpc-stdio-transport/code/main.py

| Tác vụ | Mã |
|---|---|
| Đăng ký một peer hiện đại | `client.add_server("notes", notes)` |
| Cho phép một lần thăm dò legacy | `client.add_server("archive", archive, allow_legacy=True)` |
| Thăm dò mọi peer theo thứ tự tên | `client.connect_all()` |
| Liệt kê các công cụ của từng peer đang hoạt động | `client.discover_tools()` |
| Từ chối các tên trùng lặp | `client.merge(policy="reject")` |
| Gọi theo tên chuẩn | `client.call("notes/search", {})` |
| Phản chiếu các trường nội dung vào các header | `http_headers_for(message)` |
| Phục vụ các dòng JSON-RPC đến EOF | `serve(handler, StdioTransport(stdin, stdout))` |

## Run the lessons
type: command-table
from: phases/11-llm-engineering/14-model-context-protocol/docs/en.md, phases/13-tools-and-protocols/08-building-an-mcp-client/docs/en.md, phases/13-tools-and-protocols/09-mcp-transports/docs/en.md, phases/13-tools-and-protocols/09-mcp-transports/code/main.py, phases/13-tools-and-protocols/11-mcp-sampling/docs/en.md, phases/19-capstone-projects/22-jsonrpc-stdio-transport/code/main.py

| Lệnh | Chức năng |
|---|---|
| `python3 code/main.py` | 11.14: khám phá `demo-server` tại `2026-07-28` |
| `python3 main.py` | 13.08 trong `code/`: các peer, công cụ được gộp, các lần gọi |
| `python3 main.py --probe` | 13.09: chạy thăm dò HTTP trên một cổng trống |
| `python3 main.py --serve` | 13.09: phục vụ `http://127.0.0.1:8017/mcp` |
| `python3 main.py` | 13.11 trong `code/`: các id yêu cầu `[1, 2, 3]` |
| `python3 code/main.py` | 19.22: minh họa BytesIO, in `server_responses` |
| `python3 -m unittest discover tests -v` | Chạy các kiểm thử từ `code/` |

## Stamp every modern request
type: annotated-code
lang: python
from: phases/13-tools-and-protocols/08-building-an-mcp-client/code/main.py

```python
def modern_request(request_id, method, params, version, capabilities=None):
    body_params = dict(params or {})
    body_params["_meta"] = request_meta(version, capabilities)  # new on each call
    return {"jsonrpc": "2.0", "id": request_id, "method": method, "params": body_params}
VERSION_KEY = "io.modelcontextprotocol/protocolVersion"          # required
CAPABILITIES_KEY = "io.modelcontextprotocol/clientCapabilities"  # required
CLIENT_INFO_KEY = "io.modelcontextprotocol/clientInfo"           # client identity
RECOGNIZED_MODERN_ERRORS = {-32020, -32021, -32022}              # never downgrade
```

## stdio or Streamable HTTP
type: comparison
from: phases/13-tools-and-protocols/09-mcp-transports/docs/en.md, phases/11-llm-engineering/14-model-context-protocol/docs/en.md

| Yếu tố | stdio | Streamable HTTP |
|---|---|---|
| Dùng cho | Tiến trình con do client khởi chạy | Dịch vụ mạng |
| Đóng khung | Một thông điệp JSON-RPC UTF-8 mỗi dòng | Một thông điệp JSON-RPC mỗi POST |
| Ngữ cảnh phiên bản | `params._meta` | `params._meta` cộng các header được phản chiếu |
| Phản hồi | Một dòng trên stdout | JSON hoặc SSE theo phạm vi yêu cầu |
| Thông báo | Không có dòng phản hồi | `202 Accepted`, không có nội dung |
| Chẩn đoán | Chỉ stderr | Trạng thái HTTP cộng lỗi JSON-RPC |
| Các sự kiện thay đổi | Mở lại sau khi khởi động lại | Luồng POST `subscriptions/listen` |
| An toàn | Thoát khi stdin EOF | Xác thực `Origin`, bind `127.0.0.1` |

## MRTR round for Sampling
type: flow
from: phases/13-tools-and-protocols/11-mcp-sampling/docs/en.md, phases/13-tools-and-protocols/11-mcp-sampling/code/main.py

1. **Client**: gọi `tools/call`. Các capability chứa `sampling`.
2. **Server**: trả về `input_required`, `inputRequests`, `requestState`.
3. **Client**: kiểm tra chính sách và hỏi mô hình của nó.
4. **Client**: cùng phương thức và đối số, id mới, `inputResponses`, `requestState` chính xác.
5. **Server**: xác minh HMAC, principal, digest đối số, hạn hết hiệu lực.
6. **Server**: vòng cuối trả về `resultType: "complete"`.

## Defaults in the lesson code
type: defaults
from: phases/13-tools-and-protocols/08-building-an-mcp-client/code/main.py, phases/13-tools-and-protocols/09-mcp-transports/code/main.py, phases/13-tools-and-protocols/11-mcp-sampling/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `discovery_timeout_ms` | 1_000 | Phải dương |
| `legacy_probe_timeout_ms` | 1_000 | Được truyền đến adapter transport |
| Chính sách `merge` | prefix-on-collision | Hoặc `reject` |
| Khám phá `ttl_ms` | 3_600_000 | `cache_scope="public"` |
| `MAX_REQUEST_BYTES` | 1_048_576 | Nội dung lớn hơn cho `-32700` |
| `READ_TIMEOUT_SECONDS` | 5.0 | Thời gian chờ socket khi đọc nội dung |
| `maxTokens` | 400 | Mỗi yêu cầu sampling nhúng |
| Hạn hết hiệu lực `requestState` | 300 | Giây sau lần gọi đầu |

## Status and error codes
type: troubleshooting
from: phases/13-tools-and-protocols/09-mcp-transports/docs/en.md, phases/13-tools-and-protocols/09-mcp-transports/code/main.py, phases/11-llm-engineering/14-model-context-protocol/docs/en.md, phases/13-tools-and-protocols/11-mcp-sampling/docs/en.md, phases/19-capstone-projects/22-jsonrpc-stdio-transport/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| HTTP 400, `-32020` | Header thiếu hoặc khác với nội dung | Tạo các header từ nội dung cuối cùng |
| HTTP 400, `-32022` | Phiên bản không được hỗ trợ | Thử lại với một giá trị từ `supported` |
| `-32021` | Client thiếu một capability bắt buộc | Đọc `data.requiredCapabilities` |
| `-32602` | Thiếu `_meta` hoặc `requestState` không hợp lệ | Gửi `_meta` và phản hồi nguyên trạng trạng thái |
| HTTP 403 | `Origin` không có trong danh sách cho phép | Dùng khớp origin chính xác |
| HTTP 404, `-32601` | Phương thức hiện đại không rõ | Không coi nó là bằng chứng legacy |
| HTTP 405 | GET hoặc DELETE trên `/mcp` | Dùng POST và `subscriptions/listen` |
| `-32700`, id null | Một dòng stdio là JSON hỏng | Vòng lặp tiếp tục với dòng tiếp theo |

## Questions
type: qa
from: phases/13-tools-and-protocols/08-building-an-mcp-client/docs/en.md, phases/13-tools-and-protocols/09-mcp-transports/docs/en.md, phases/13-tools-and-protocols/11-mcp-sampling/docs/en.md

- **-32601 có phải bằng chứng về một máy chủ legacy không?** Không. Nó chỉ cho một peer trong danh sách cho phép được một lần thăm dò.
- **Một luồng có thể tiếp tục không?** Không. `Last-Event-ID` bị bỏ qua. Gửi một yêu cầu mới với một id mới.
- **Trạng thái workflow đi đâu?** Trong một handle do server tạo mà client truyền làm đối số.
- **Server có thể gọi client không?** Không. Nó trả về `input_required` và client thử lại.
- **Các ưu tiên mô hình có tổng bằng một không?** Không. Chúng là các gợi ý độc lập.

## Project: MCP Tool Discovery Workbench
type: command-table
span: 2
from: projects/mcp-at-scale/README.md, projects/mcp-at-scale/API.md, projects/mcp-at-scale/project.json, projects/mcp-at-scale/solution

| Lệnh | Chức năng |
|---|---|
| `python3 scripts/project_test.py mcp-at-scale --all --path <dir> --strict` | Chạy trình chấm điểm. Khởi tạo trước bằng `--init <dir>` |
| `python3 cli.py samples/inventory.json --query "pods count" --max-chars 500` | Các lược đồ tốt nhất trong ngân sách |
| `python3 cli.py /absolute/inventory.json --serve` | Máy chủ stdio với `catalog_search` |
| Các phép kiểm tra | Trước initialize: -32002. Các trang 32 công cụ. 250 tên trên 8 trang |

## Tips
type: tips
from: phases/13-tools-and-protocols/08-building-an-mcp-client/docs/en.md, phases/13-tools-and-protocols/09-mcp-transports/docs/en.md, phases/13-tools-and-protocols/11-mcp-sampling/docs/en.md

- Kiểm tra yêu cầu được tuần tự hóa cuối cùng.
- Gửi một `Mcp-Name` không phải ASCII dưới dạng `=?base64?{Base64EncodedValue}?=`.
- Giới hạn các vòng MRTR. Xác thực từng phản hồi sampling.
- Khi mất luồng, gửi lại `subscriptions/listen` và tìm nạp lại.
- Dưới stdio, ghi các chẩn đoán vào stderr.
