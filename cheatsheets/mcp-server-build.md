---
id: mcp-server-build
title: Building an MCP Server
code: BM
subtitle: Xác thực, điều phối, bao bọc và cache một server MCP 2026-07-28 không trạng thái. Các công cụ, tài nguyên, prompt, chính sách.
hue: 172
sources: phases/13-tools-and-protocols/07-building-an-mcp-server, phases/13-tools-and-protocols/10-mcp-resources-and-prompts, phases/13-tools-and-protocols/28-mcp-tool-contracts-and-content, phases/19-capstone-projects/13-mcp-server-with-registry, projects/memory-server
source_hash: 04ba5f070c3f22cc
---

## Run the lesson servers
type: task-table
from: phases/13-tools-and-protocols/07-building-an-mcp-server/docs/en.md, phases/13-tools-and-protocols/07-building-an-mcp-server/code/main.py, phases/13-tools-and-protocols/10-mcp-resources-and-prompts/docs/en.md, phases/13-tools-and-protocols/28-mcp-tool-contracts-and-content/docs/en.md, phases/19-capstone-projects/13-mcp-server-with-registry/docs/en.md

| Tác vụ | Mã |
|---|---|
| Phục vụ trên stdio | `python3 main.py` |
| Chạy bản minh họa hữu hạn | `python3 main.py --demo` |
| Chạy bản chuyển TypeScript | `npx tsx main.ts --demo` |
| Chạy các kiểm thử bài học | `python3 -m unittest discover tests -v` |
| Tạo một yêu cầu với `_meta` | `make_request(2, "tools/list")` |
| Chạy mô hình capstone | `python3 code/main.py` |
| Kiểm tra TypeScript capstone | `npm run typecheck` |

## The dispatch loop
type: flow
from: phases/13-tools-and-protocols/07-building-an-mcp-server/docs/en.md, phases/13-tools-and-protocols/07-building-an-mcp-server/code/main.py

1. **serve_stdio**: Đọc một dòng từ stdin. JSON lỗi cho `-32700`.
2. **dispatch**: Không có `id` nghĩa là một thông báo. Server không gửi phản hồi.
3. **validate_request**: Kiểm tra `params._meta` về phiên bản và các capability.
4. **HANDLERS**: Định tuyến theo `method`. Một phương thức không rõ cho `-32601`.
5. **complete**: Thêm `resultType` và serverInfo vào kết quả handler.
6. **serve_stdio**: Ghi một dòng JSON vào stdout, flush, quên metadata.

## Validate and wrap every request
type: annotated-code
lang: python
from: phases/13-tools-and-protocols/07-building-an-mcp-server/code/main.py

```python
meta = params.get("_meta")                     # -32602 when missing
requested = meta.get(VERSION_KEY)              # protocolVersion key
if requested not in SUPPORTED_VERSIONS:
    raise RpcProblem(-32022, "Unsupported protocol version",
        {"requested": requested, "supported": SUPPORTED_VERSIONS.copy()})
if not isinstance(meta.get(CAPABILITIES_KEY), dict):
    raise RpcProblem(-32602, f"{CAPABILITIES_KEY} is required")
result = {"resultType": "complete", **payload,
    "_meta": {SERVER_INFO_KEY: SERVER_INFO.copy()}}
if ttl_ms is not None:                         # lists, reads, discovery
    result["ttlMs"] = ttl_ms
    result["cacheScope"] = cache_scope         # default "private"
```

## Register a tool and its executor
type: annotated-code
lang: python
from: phases/13-tools-and-protocols/07-building-an-mcp-server/code/main.py

```python
TOOL_EXECUTORS = {"notes_search": exec_notes_search}  # name to function
def handle_tools_list(params):
    return complete({"tools": sorted(TOOLS, key=lambda tool: tool["name"])},
                    ttl_ms=60_000, cache_scope="public")
def handle_tools_call(params):
    executor = TOOL_EXECUTORS.get(name)
    if executor is None:                      # result, not RPC error
        return complete({"content": [...], "isError": True})
    try:
        return complete({"content": executor(arguments), "isError": False})
    except (KeyError, TypeError, ValueError) as exc:
        return complete({"content": [...], "isError": True})
```

## Tool, resource or prompt
type: comparison
from: phases/13-tools-and-protocols/10-mcp-resources-and-prompts/docs/en.md

| Yếu tố | Công cụ | Tài nguyên | Prompt |
|---|---|---|---|
| Ý định | Thực hiện một thao tác | Đọc nội dung tại một URI | Bắt đầu một workflow tin nhắn |
| Bên chọn | Mô hình hoặc ứng dụng | Host, ứng dụng hoặc người dùng | Người dùng qua UI host |
| Kết quả | Kết quả hành động có cấu trúc | Nội dung văn bản hoặc nhị phân | Các tin nhắn prompt |
| Các phương thức | `tools/list`, `tools/call` | `resources/list`, `resources/read` | `prompts/list`, `prompts/get` |
| Ví dụ | `delete_note` | `notes://note-1` | `review_note` |

## Tips
type: tips
from: phases/13-tools-and-protocols/07-building-an-mcp-server/docs/en.md, phases/13-tools-and-protocols/10-mcp-resources-and-prompts/docs/en.md, phases/13-tools-and-protocols/28-mcp-tool-contracts-and-content/docs/en.md, phases/19-capstone-projects/13-mcp-server-with-registry/docs/en.md, projects/memory-server/solution

- Dùng `cacheScope: "private"` cho dữ liệu người dùng. Dùng `ttlMs: 0` cho các bí mật.
- Từ chối các descriptor phản chiếu `password`, `secret`, `token` hoặc `authorization`.
- Giới hạn nội dung các yêu cầu. Server bộ nhớ gửi 413 trên 50000 byte.

## Cache hints in the lessons
type: defaults
span: 1
from: phases/13-tools-and-protocols/07-building-an-mcp-server/code/main.py, phases/13-tools-and-protocols/10-mcp-resources-and-prompts/code/main.py, phases/13-tools-and-protocols/28-mcp-tool-contracts-and-content/code/main.py, phases/19-capstone-projects/13-mcp-server-with-registry/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `server/discover` ttl | 3_600_000 | ms, `cacheScope` public |
| `tools/list` ttl | 60_000 | public. Capstone dùng private |
| `resources/list` ttl | 10_000 | Bài 07, private |
| `resources/read` ttl | 5_000 | Bài 07, private |
| `prompts/list` ttl | 600_000 | Bài 10, public |
| `cache_scope` | private | Mặc định `complete()` trong bài 07 |
| `limit` của `notes_search` | 10 | Số nguyên từ 1 đến 50 |
| `MAX_TOOL_LIST_PAGES` | 100 | Giới hạn trang client Bài 28 |

## Error codes
type: troubleshooting
from: phases/13-tools-and-protocols/07-building-an-mcp-server/docs/en.md, phases/13-tools-and-protocols/07-building-an-mcp-server/code/main.py, phases/13-tools-and-protocols/10-mcp-resources-and-prompts/docs/en.md, phases/13-tools-and-protocols/28-mcp-tool-contracts-and-content/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `-32700` Parse error | Dòng không phải JSON | Gửi một đối tượng JSON mỗi dòng |
| `-32600` Invalid Request | Không có `jsonrpc` 2.0 hoặc không có phương thức | Sửa envelope |
| `-32602` invalid params | Thiếu `params._meta` | Gửi phiên bản và các capability mỗi lần |
| `-32022` | Chuỗi phiên bản không được hỗ trợ | Thử lại với một phiên bản từ `supported` |
| `-32601` | Phương thức không có trong `HANDLERS` | Thêm handler hoặc sửa tên |
| `-32602` trên `resources/read` | URI không rõ hoặc không hợp lệ | Không bao giờ trả về một lần đọc rỗng |
| HTTP `400` và `-32020` | Header `Mcp-Param-*` khác với nội dung | Từ chối trước điều phối |
| Phân tích client thất bại | Các nhật ký trên stdout | Ghi các chẩn đoán vào stderr |

## Tool contracts
type: concepts
from: phases/13-tools-and-protocols/28-mcp-tool-contracts-and-content/docs/en.md, phases/13-tools-and-protocols/28-mcp-tool-contracts-and-content/code/main.py

- **inputSchema**: JSON Schema. Không có `$schema`, dialect là 2020-12.
- **Không đối số**: `{"type": "object", "additionalProperties": false}`.
- **outputSchema**: Tùy chọn. Khi đã xuất bản, mọi kết quả mang `structuredContent` tuân thủ.
- **structuredContent**: Bất kỳ giá trị JSON nào. Cũng gửi JSON dưới dạng một block văn bản.
- **Các block nội dung**: `text`, `image`, `audio`, `resource_link`, `resource`.
- **x-mcp-header**: Phản chiếu một đối số cấp cao nhất vào `Mcp-Param-{name}`. Chỉ chuỗi, số nguyên hoặc boolean.
- **Mã hóa header**: Các giá trị không phải ASCII hoặc có đệm dùng `=?base64?{Base64UTF8}?=`.
- **Các cursor**: Opaque. Một `nextCursor` rỗng hợp lệ. Chỉ dừng ở `None`.

## Memory server project
type: command-table
from: projects/memory-server/README.md, projects/memory-server/API.md, projects/memory-server/project.json, projects/memory-server/solution

| Lệnh | Chức năng |
|---|---|
| `project_test.py --init <workspace>` | Tạo không gian làm việc của bạn. Một bản khởi đầu mới thất bại |
| `project_test.py --all --path <workspace> --strict` | Chấm điểm cả bốn giai đoạn |
| `cli.ts --data-dir <dir> --put <file>` | Nối thêm phiên bản 1 vào nhật ký JSONL |
| `cli.ts --data-dir <dir> --query "<text>"` | Điểm từ vựng 0.6 cộng cosine 0.4 |
| `cli.ts --data-dir <dir> --history <id>` | Mọi phiên bản với nguồn của nó |
| `--put <file> --revision 1` | Nối thêm phiên bản 2. Phiên bản 0 xung đột |
| `cli.ts --data-dir <dir> --serve --port 8788` | REST và MCP trên một kho. Cần MEMORY_TOKEN |

## Capstone policy gate
type: architecture
from: phases/19-capstone-projects/13-mcp-server-with-registry/docs/en.md, phases/19-capstone-projects/13-mcp-server-with-registry/code/main.py

```arch
node | reg | 1,1 | Registry API | server.json | store
node | client | 2,1 | MCP client | server/discover, tools/list | client
node | gw | 3,1 | policy_decide | issuer, audience, scope | process
node | ro | 4,1 | Read-only replicas | no affinity | process
node | appr | 2,2 | Approval record | arguments_digest | store
node | rw | 3,2 | State-changing replicas | destructive tools | process
node | audit | 4,2 | Audit sink | redacted entries | store
edge | reg | client | remote URL
edge | client | gw | tools/call
edge | gw | ro | allow
edge | gw | rw | allow
edge | appr | rw | approval
edge | ro | audit |
edge | rw | audit |
```

## Questions
type: qa
from: phases/13-tools-and-protocols/07-building-an-mcp-server/docs/en.md, phases/13-tools-and-protocols/10-mcp-resources-and-prompts/docs/en.md, phases/13-tools-and-protocols/28-mcp-tool-contracts-and-content/docs/en.md, phases/19-capstone-projects/13-mcp-server-with-registry/docs/en.md, projects/memory-server/project.json

- **Lỗi công cụ hay lỗi giao thức?** Một lần gọi hợp lệ thất bại trả về `isError: true`. Một envelope không hợp lệ trả về một lỗi JSON-RPC.
- **Khám phá có mở khóa server không?** Không. `tools/list` mang cùng metadata yêu cầu.
- **Server có thể hỏi client về đầu vào không?** Nó trả về `input_required`. Nó không bao giờ gửi yêu cầu riêng.
- **Client biết một tài nguyên thay đổi như thế nào?** Nó mở `subscriptions/listen`. Sau đó nó gọi lại `resources/read`.
- **Các chú thích có cấp quyền không?** Không. `readOnlyHint` và `destructiveHint` chỉ là các gợi ý.
