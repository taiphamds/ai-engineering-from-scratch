---
id: mcp-tasks-elicitation-apps
title: MCP Tasks, Elicitation and Apps
code: MT
subtitle: Phạm vi tường minh, elicitation MRTR, các Task bền vững, tài nguyên UI Apps và hủy an toàn trên MCP 2026-07-28.
hue: 280
sources: phases/13-tools-and-protocols/12-mcp-roots-and-elicitation, phases/13-tools-and-protocols/13-mcp-async-tasks, phases/13-tools-and-protocols/14-mcp-apps, phases/13-tools-and-protocols/29-mcp-reliability-cancellation-and-flow-control
source_hash: 79e5ebd870162891
---

## MRTR elicitation round trip
type: flow
from: phases/13-tools-and-protocols/12-mcp-roots-and-elicitation/docs/en.md, phases/13-tools-and-protocols/12-mcp-roots-and-elicitation/code/main.py

1. **Client**: gửi `tools/call` id 1 với `elicitation: {"form": {}}` trong các capability `_meta`.
2. **Server**: trả về `resultType: "input_required"` với `inputRequests.delete_choice`.
3. **Server**: ký `requestState` với principal, method, `argumentsDigest`, `candidateIds`, nonce, hạn hết hiệu lực.
4. **Host**: kết xuất biểu mẫu. Người dùng chọn accept, decline hoặc cancel.
5. **Client**: thử lại `tools/call` với một id 2 mới, `inputResponses` và cùng `requestState`.
6. **Server**: xác minh trạng thái, cấp quyền lại workspace và kiểm tra lại containment.
7. **Server**: nhận quyền dùng nonce một lần, xóa, trả về `resultType: "complete"`.

## Task lifecycle on a stateless core
type: architecture
from: phases/13-tools-and-protocols/13-mcp-async-tasks/docs/en.md, phases/13-tools-and-protocols/13-mcp-async-tasks/code/main.py

```arch
node | client | 1,1 | Client | declares tasks extension | client
node | call | 2,1 | tools/call | resultType task | process
node | store | 3,1 | Durable store | persist before return | store
node | worker | 4,1 | Worker | advance_worker | process
node | working | 1,2 | working | statusMessage |
node | input | 2,2 | input_required | inputRequests |
node | done | 3,2 | completed | nested result |
node | stop | 4,2 | cancelled or failed | error on failed |
edge | client | call | _meta
edge | call | store | taskId
edge | store | worker | lease
edge | working | input | worker
edge | input | working | tasks/update
edge | working | done | worker
edge | working | stop | tasks/cancel
```

## Task methods and signals
type: command-table
from: phases/13-tools-and-protocols/13-mcp-async-tasks/docs/en.md, phases/13-tools-and-protocols/29-mcp-reliability-cancellation-and-flow-control/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `tasks/get` | Snapshot đầy đủ. `resultType` bên ngoài luôn complete |
| `tasks/update` | Gửi `inputResponses`. Trả về một ack rỗng |
| `tasks/cancel` | Ghi lại ý định hủy. Ack không phải trạng thái cuối |
| `subscriptions/listen` | POST với một luồng SSE phản hồi gồm các snapshot tác vụ |
| `notifications/tasks` | Snapshot đầy đủ được gắn thẻ với id yêu cầu listen |
| `notifications/cancelled` | Hủy yêu cầu chỉ trên stdio. Không bao giờ cho một Task |
| Đóng luồng phản hồi | Hủy yêu cầu trên Streamable HTTP |
| `tasks/status`, `tasks/result`, `tasks/list` | Đã loại bỏ. Method not found |

## Drive a durable task
type: annotated-code
lang: python
from: phases/13-tools-and-protocols/13-mcp-async-tasks/code/main.py

```python
service = TaskService(directory)                # file-backed TaskStore
created = service.dispatch(make_request(1, "tools/call",
    {"name": "generate_report", "arguments": {"size": "large"}}))
task_id = created["result"]["taskId"]           # resultType task, working
service = TaskService(directory)                # new instance reloads it
service.advance_worker(task_id)                 # working to input_required
service.dispatch(make_request(3, "tasks/get", {"taskId": task_id}))
service.dispatch(make_request(4, "tasks/update", {"taskId": task_id,
    "inputResponses": {"approve_outline": {"action": "accept",
                                           "content": {"approved": True}}}}))
service.advance_worker(task_id)                 # stage 2 to completed
body, headers = make_http_request(5, "tasks/get", {"taskId": task_id})
headers["Mcp-Name"]                             # equals params.taskId
```

## Idempotency, buffers and reconnect
type: annotated-code
lang: python
from: phases/13-tools-and-protocols/29-mcp-reliability-cancellation-and-flow-control/code/main.py

```python
ledger = MutationLedger(Path(directory) / "mutations.sqlite3")
ledger.charge("acct-7", 1200, rpc_id=41, idempotency_key="checkout-7")
ledger.charge("acct-7", 1200, rpc_id=42, idempotency_key="checkout-7")
ledger.executions                               # one execution, same receipt
classify_retry(side_effect=True, idempotency_key=None)  # unsafe
buffer = BoundedSseBuffer(3)                    # capacity at least two
buffer.push_final(response)                     # final response never dropped
reconnect_plan(previous_subscription_id, affected_resources,
               unsafe_mutation_was_in_flight=True)  # sendLastEventId False
retry_delay_ms("<client>", attempt)             # capped at 8000 ms
```

## Elicitation answers
type: comparison
from: phases/13-tools-and-protocols/12-mcp-roots-and-elicitation/docs/en.md, phases/13-tools-and-protocols/12-mcp-roots-and-elicitation/code/main.py

| Yếu tố | accept | decline | cancel |
|---|---|---|---|
| Ý nghĩa | Người dùng đã gửi | Người dùng đã từ chối | Người dùng đã đóng |
| Hành động server | Xác thực nội dung, tiếp tục | Hoàn tất kết quả từ chối | Dừng an toàn |
| Nonce | Được tiêu thụ cùng lần xóa | Được tiêu thụ, không xóa | Không được tiêu thụ |
| Thử lại sau | Không | Không | Có, đến khi hết hạn |
| Kết quả | `deleted: True` | `deleted: False` | `deleted: False` |

## Numbers and defaults
type: defaults
from: phases/13-tools-and-protocols/13-mcp-async-tasks/code/main.py, phases/13-tools-and-protocols/12-mcp-roots-and-elicitation/code/main.py, phases/13-tools-and-protocols/14-mcp-apps/code/main.py, phases/13-tools-and-protocols/29-mcp-reliability-cancellation-and-flow-control/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Phiên bản giao thức | 2026-07-28 | Trong `_meta` trên mọi yêu cầu |
| Task `ttl_ms` | 900_000 | Được đo từ lúc tạo |
| Task `poll_interval_ms` | 1_000 | Độ trễ poll tối thiểu được đề xuất |
| `server/discover` `ttlMs` | 300_000 | `cacheScope` public |
| `tools/list` `ttlMs` | 60_000 | Được sắp xếp theo tên công cụ |
| Hạn hết hiệu lực `requestState` | 300 | Giây sau biểu mẫu |
| `ReplayStore` `max_entries` | 1_000 | Kho đầy cho -32023 |
| Giới hạn backoff | 8_000 | 250 ms nhân 2 mỗi lần thử |

## Errors and failures
type: troubleshooting
from: phases/13-tools-and-protocols/12-mcp-roots-and-elicitation/docs/en.md, phases/13-tools-and-protocols/13-mcp-async-tasks/docs/en.md, phases/13-tools-and-protocols/14-mcp-apps/docs/en.md, phases/13-tools-and-protocols/29-mcp-reliability-cancellation-and-flow-control/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `-32602` | Phiên bản giao thức thiếu hoặc không phải chuỗi | Gửi phiên bản trong `_meta` |
| `-32022` | Chuỗi phiên bản không được hỗ trợ | Đọc dữ liệu `supported` và `requested` |
| `-32021` | Thiếu capability form hoặc tasks hoặc ui | Khai báo nó trong yêu cầu này |
| `-32020` | Header và nội dung không khớp | Khớp `Mcp-Method` và `Mcp-Name` |
| Id task cho not found | Handle được gửi trước khi kho có thể đọc nó | Lưu bền vững trước khi trả về |
| Thao tác thay đổi chạy hai lần | Id JSON-RPC mới được dùng để khử trùng lặp | Thêm một khóa idempotency bền vững |
| Công việc treo không bao giờ kết thúc | Tiến trình đặt lại mọi thời hạn | Giữ một thời gian chờ tối đa tuyệt đối |
| UI nói đã dừng, worker chạy | Ack hủy bị đọc thành cuối cùng | Poll Task đến một trạng thái kết thúc |

## Apps rules
type: concepts
from: phases/13-tools-and-protocols/14-mcp-apps/docs/en.md, phases/13-tools-and-protocols/14-mcp-apps/code/main.py

- **Phần mở rộng**: `io.modelcontextprotocol/ui`, được cả hai peer khai báo trên mỗi yêu cầu.
- **Ràng buộc**: `_meta.ui.resourceUri` trên công cụ trong `tools/list`, trước bất kỳ lần gọi nào.
- **Tài nguyên**: `ui://notes/timeline.html` với MIME `text/html;profile=mcp-app`.
- **CSP**: `connectDomains`, `resourceDomains`, `frameDomains`, `baseUriDomains` rỗng theo mặc định.
- **Bridge**: View gửi `ui/initialize`, rồi `ui/notifications/initialized` sau khi host trả lời.
- **Dự phòng**: không có capability ui cho công cụ không có `_meta.ui` và một kết quả văn bản.
- **Khóa cache**: URI `ui://`, danh tính và phiên bản server, digest nội dung, principal nếu private.

## Scope rules
type: tips
from: phases/13-tools-and-protocols/12-mcp-roots-and-elicitation/docs/en.md

- Roots đã deprecated. Đặt phạm vi trong một đối số `workspaceUri` hoặc một URI tài nguyên.
- Áp đặt ba lớp: cấp quyền, containment và một sandbox OS.
- Chuẩn hóa URI trước. Sau đó so sánh các thành phần đường dẫn, không phải các tiền tố chuỗi.
- Không bao giờ dùng chế độ biểu mẫu cho mật khẩu, khóa API, token hoặc dữ liệu thanh toán.
- `accept` chế độ URL nghĩa là người dùng đồng ý mở URL. Nó không phải bằng chứng hoàn tất.
- Một `"elicitation": {}` rỗng nghĩa là hỗ trợ biểu mẫu. Chỉ URL thì không.

## Questions
type: qa
from: phases/13-tools-and-protocols/13-mcp-async-tasks/docs/en.md, phases/13-tools-and-protocols/14-mcp-apps/docs/en.md, phases/13-tools-and-protocols/29-mcp-reliability-cancellation-and-flow-control/docs/en.md

- **Ai quyết định một lần gọi trở thành một Task?** Server. Client chỉ khai báo phần mở rộng.
- **Kết quả task cuối cùng ở đâu?** Dưới `result` trong snapshot `tasks/get` tiếp theo.
- **Đầu vào trước hay sau khi tạo task?** Trước: thử lại MRTR. Sau: `tasks/update`.
- **`ui/initialize` có bắt đầu một phiên MCP không?** Không. Nó chỉ là bắt tay bridge iframe.
- **Một kết quả công cụ `isError: true` có phải một Task thất bại không?** Không. Task là `completed`.
- **Tiếp tục một luồng bị ngắt bằng `Last-Event-ID`?** Không. Mở một yêu cầu listen mới và tìm nạp lại.
