---
id: mcp-gateways-operations
title: MCP Gateways, Registries and Conformance
code: GR
subtitle: Định tuyến qua một gateway không trạng thái, tiếp nhận các phiên bản registry, bắt drift, kiểm thử đường truyền và kiểm soát các lần phát hành.
hue: 30
sources: phases/13-tools-and-protocols/17-mcp-gateways-and-registries, phases/13-tools-and-protocols/23-capstone-tool-ecosystem, phases/13-tools-and-protocols/30-mcp-registry-supply-chain-and-drift, phases/13-tools-and-protocols/31-mcp-conformance-versioning-and-operations
source_hash: 30a66413dc9dbd36
---

## Gateway request path
type: architecture
from: phases/13-tools-and-protocols/17-mcp-gateways-and-registries/docs/en.md, phases/13-tools-and-protocols/17-mcp-gateways-and-registries/code/main.py

```arch
node | client | 1,1 | Client | bearer and _meta | client
node | wire | 2,1 | validate_wire | headers equal body | process
node | policy | 3,1 | RBAC and TokenBucket | per principal | process
node | pin | 4,1 | Descriptor pin | descriptor_digest | process
node | reg | 1,2 | Registry record | publication only | store
node | adm | 2,2 | Admission state | verified publisher | store
node | notes | 3,2 | notes backend | fresh request id | process
node | issues | 4,2 | issues backend | fresh request id | process
edge | client | wire | POST
edge | wire | policy | -32020 first
edge | policy | pin | allow
edge | pin | notes | notes.search
edge | pin | issues | issues.list
edge | reg | adm | join
edge | adm | pin | admit
```

## Run and verify
type: command-table
from: phases/13-tools-and-protocols/17-mcp-gateways-and-registries/docs/en.md, phases/13-tools-and-protocols/23-capstone-tool-ecosystem/docs/en.md, phases/13-tools-and-protocols/30-mcp-registry-supply-chain-and-drift/docs/en.md, phases/13-tools-and-protocols/31-mcp-conformance-versioning-and-operations/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `python3 code/main.py` | Chạy bản minh họa từ thư mục bài học |
| `python3 -m unittest discover code/tests -v` | Chạy các kiểm thử gateway (bài 17) |
| `python3 -m unittest discover -s code/tests -v` | Chạy các bộ registry và conformance |
| `python3 -q` | Mở một shell trong `code/` cho các bài thực hành |
| `from main import *` | Nạp các hàm thực hành trong shell đó |

## Gateway tasks in code
type: task-table
from: phases/13-tools-and-protocols/17-mcp-gateways-and-registries/code/main.py, phases/13-tools-and-protocols/23-capstone-tool-ecosystem/code/main.py

| Tác vụ | Mã |
|---|---|
| Tạo một yêu cầu và các header | `make_request(method, request_id, params)` |
| Gửi nó dưới một principal | `gateway.handle("bearer-alice", body, headers)` |
| Kiểm tra đường truyền trước | `validate_wire(body, headers)` |
| Ghim một descriptor | `descriptor_digest(tool)` |
| Giới hạn tốc độ một principal | `TokenBucket().consume()` |
| Tiếp nhận một bản ghi registry | `registry_record_is_admissible` |
| Kiểm tra phạm vi trong capstone | `gateway_call(token, tool_name, args, ...)` |

## Registry admission, drift, rollback
type: annotated-code
lang: python
from: phases/13-tools-and-protocols/30-mcp-registry-supply-chain-and-drift/code/main.py, phases/13-tools-and-protocols/30-mcp-registry-supply-chain-and-drift/docs/en.md

```python
controller = RegistryAdmissionController(clock=lambda: next(ticks))
active_meta = {OFFICIAL_META_KEY: {"status": "active"}}
controller.admit(sample_record("1.1.0"), active_meta,
    namespace_for_domain("example.com"),         # gives com.example
    evidence_for("1.1.0"), sample_live("1.1.0"))  # admit 1.0.0 the same way
drift = controller.check_live("com.example/inventory", "1.1.0",
    sample_live("1.1.0", True))                  # extra tool: quarantined
controller.observe_registry_status("com.example/inventory", "1.1.0", "deprecated")
controller.rollback("com.example/inventory", "1.0.0", "unexpected delete tool")
controller.ledger.verify()                       # False after any edit
namespace_matches("com.exampleevil/inventory", "com.example")  # False
```

## Conformance harness
type: annotated-code
lang: python
from: phases/13-tools-and-protocols/31-mcp-conformance-versioning-and-operations/code/main.py, phases/13-tools-and-protocols/31-mcp-conformance-versioning-and-operations/docs/en.md

```python
validate_result({"tools": []}, "legacy")      # infers complete
validate_result({"tools": []}, "modern")      # raises ProtocolViolation
select_era({"kind": "timeout"}, "fallback")   # fails closed
select_era({"kind": "jsonrpc_error", "code": -32021}, "fallback")  # modern
cases = [run_transcript(case) for case in transcript_suite()]  # 15 cases
compare_sdk_view(raw_result, {"tools": []})   # droppedFields futureHint
inspect_proxy(exchange)                       # finds a 400 turned into 500
redact(value)                                 # before hashing or upload
evaluate_health(healthy_window())             # samples, error rate, p95
ReleaseGate(signers).evaluate(cases, [sdk_report], [proxy_report],
                              healthy_window(), rollback)  # promote or rollback
```

## Seven admission controls
type: flow
from: phases/13-tools-and-protocols/30-mcp-registry-supply-chain-and-drift/docs/en.md

1. **Namespace**: so sánh đoạn trước `/` chính xác với namespace đã xác minh.
2. **Nguồn gốc**: kết hợp loại registry, định danh, phiên bản, quyền sở hữu và digest artifact.
3. **Ghim**: lưu các digest bản ghi, nguồn, bộ công cụ và nguồn gốc. Không bao giờ `^1.4` hoặc latest.
4. **Drift trực tiếp**: gọi `server/discover`. Bất kỳ thay đổi digest descriptor nào đều cách ly bản ghim.
5. **Trạng thái**: đọc trạng thái `_meta` chính thức. Deprecated hoặc deleted dẫn đến cách ly.
6. **Hoàn tác**: định tuyến đến một bản ghim đã được tiếp nhận, đang hoạt động và không bị cách ly.
7. **Sổ**: nối thêm từng quyết định với hàm băm trước và hàm băm riêng của nó.

## Gateway errors
type: troubleshooting
from: phases/13-tools-and-protocols/17-mcp-gateways-and-registries/code/main.py, phases/13-tools-and-protocols/17-mcp-gateways-and-registries/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| 401 `-32001` | Bearer không được biết | Xác thực principal |
| 403 `-32003` | Công cụ không có trong `RBAC` cho người dùng | Cấp vai trò hoặc giữ từ chối |
| 429 `-32029` | `TokenBucket` trống | Chờ nạp lại |
| 409 `-32010` | Descriptor trực tiếp khác với bản ghim | Đánh giá, rồi phê duyệt lại bản ghim |
| 400 `-32020` | Header và nội dung không khớp | Khớp `Mcp-Method` và `Mcp-Name` |
| 400 `-32022` | Phiên bản khớp không được hỗ trợ | Gửi một phiên bản trong `supported` |
| 406 trên `subscriptions/listen` | Accept không có `text/event-stream` | Chấp nhận SSE |
| 405 | GET hoặc DELETE trên endpoint | Gửi từng thông điệp dưới dạng POST |

## Defaults and numbers
type: defaults
from: phases/13-tools-and-protocols/17-mcp-gateways-and-registries/code/main.py, phases/13-tools-and-protocols/31-mcp-conformance-versioning-and-operations/code/main.py, phases/13-tools-and-protocols/30-mcp-registry-supply-chain-and-drift/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Gateway discover `ttlMs` | 30_000 | `cacheScope` private |
| Gateway tools/list `ttlMs` | 10_000 | Riêng tư vì RBAC lọc nó |
| `TokenBucket` `capacity` | 5 | `refill_per_second` 1.0 |
| `maxErrorRate` | 0.01 | Mặc định cổng sức khỏe |
| `maxP95Ms` | 500 | Mặc định cổng sức khỏe |
| `MODERN_VERSION` | 2026-07-28 | Cần `resultType` |
| `LEGACY_VERSION` | 2025-11-25 | Chỉ theo danh sách cho phép và `initialize` hợp lệ |
| Lược đồ registry | 2025-12-11 | Độc lập với phiên bản giao thức |

## Release failures
type: troubleshooting
from: phases/13-tools-and-protocols/31-mcp-conformance-versioning-and-operations/docs/en.md, phases/13-tools-and-protocols/30-mcp-registry-supply-chain-and-drift/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Client chuyển legacy sau `-32021` | Lỗi hiện đại được nhận biết bị đọc thành legacy | Không bao giờ dự phòng sau một lỗi hiện đại |
| SDK hiển thị `resultType` mà đường truyền thiếu | SDK tổng hợp discriminator | Xác thực nội dung thô |
| Origin 400 đến dưới dạng 500 | Proxy gộp lỗi | So sánh ingress, origin và egress |
| Canary có không lỗi và không lưu lượng | Không có số mẫu tối thiểu | Áp đặt `sampleCount` trên 0 |
| Công cụ mới xuất hiện sau phê duyệt | Drift runtime | Cách ly tuyến |
| Đích hoàn tác chưa bao giờ được tiếp nhận | Tuyến và trạng thái phê duyệt tách rời | Từ chối, chạy một lần tiếp nhận mới |

## Rules
type: tips
from: phases/13-tools-and-protocols/17-mcp-gateways-and-registries/docs/en.md, phases/13-tools-and-protocols/30-mcp-registry-supply-chain-and-drift/docs/en.md, phases/13-tools-and-protocols/31-mcp-conformance-versioning-and-operations/docs/en.md

- Không bao giờ truyền token gateway bên ngoài đến một backend.
- Không sao chép các capability client bên ngoài đến một backend. Gateway là client của nó.
- Đặt khóa các giới hạn tốc độ theo principal, issuer, tài nguyên, công cụ, lớp chi phí và cửa sổ.
- Giữ nguyên `requestState` từng byte. Cấp quyền lại mọi lần thử lại MRTR.
- Định tuyến `tasks/get`, `tasks/update`, `tasks/cancel` theo `params.taskId` trong `Mcp-Name`.
- Chạy tiếp nhận trước khi một server xuất hiện trong `tools/list`.
- Che thông tin trước tuần tự hóa, băm, ghi nhật ký hoặc tải lên.

## Questions
type: qa
from: phases/13-tools-and-protocols/17-mcp-gateways-and-registries/docs/en.md, phases/13-tools-and-protocols/30-mcp-registry-supply-chain-and-drift/docs/en.md, phases/13-tools-and-protocols/31-mcp-conformance-versioning-and-operations/docs/en.md, phases/13-tools-and-protocols/23-capstone-tool-ecosystem/docs/en.md

- **Hiện diện trong registry có phê duyệt một server không?** Không. Chính sách tiếp nhận quyết định.
- **`serverInfo` có thể chứng minh nhà phát hành không?** Không. Nó chỉ là dữ liệu chẩn đoán.
- **Một trường không rõ có phải một kết quả không rõ không?** Không. Giữ trường. Từ chối một `resultType` không rõ.
- **Hoàn tác có chỉnh sửa bản ghi cũ không?** Không. Nó thay đổi tuyến đang hoạt động.
- **Một lượt chạy capstone xanh có chứng minh đường truyền không?** Không. Nó chỉ xác thực mô phỏng.
