---
id: mcp-security-auth
title: MCP Security and Authorization
code: SA
subtitle: Tìm và sửa các lần từ chối token, metadata công cụ bị đầu độc và nội dung bị chèn. Các phép kiểm tra CIMD, PKCE, iss, audience và PVE.
hue: 350
sources: phases/13-tools-and-protocols/15-mcp-security-tool-poisoning, phases/13-tools-and-protocols/16-mcp-security-oauth-2-1, phases/13-tools-and-protocols/18-mcp-auth-production, phases/14-agent-engineering/27-prompt-injection-defense
source_hash: 697206fef977f478
---

## Token refusals
type: troubleshooting
from: phases/13-tools-and-protocols/18-mcp-auth-production/code/main.py, phases/13-tools-and-protocols/18-mcp-auth-production/docs/en.md, phases/13-tools-and-protocols/16-mcp-security-oauth-2-1/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| 401 `malformed` | Token không giải mã được | Gửi một JWT hợp lệ trong `Authorization` |
| 401 `iss not allowed` | Issuer không có trong `allowed_issuers` | Chỉ tin các issuer `authorization_servers` |
| 401 `unknown kid` | Khóa thiếu sau một lần tìm nạp lại | Sửa job làm mới JWKS |
| 401 `bad signature` | Chữ ký không xác minh được | Từ chối. Không có dự phòng |
| 401 `audience mismatch` | Token dành cho tài nguyên khác | Yêu cầu nó với `resource` này |
| 401 `expired` | `exp` ở quá khứ | Lấy một token mới |
| 403 `insufficient_scope` | Công cụ cần phạm vi lớn hơn | Nâng cấp với các phạm vi kết hợp, id mới |
| Các token hợp lệ thất bại sau khi đổi khóa | Cache JWKS lỗi thời | Làm mới theo lịch cộng một lần tìm nạp lại khi trượt |

## Gateway and content findings
type: troubleshooting
from: phases/13-tools-and-protocols/15-mcp-security-tool-poisoning/code/main.py, phases/13-tools-and-protocols/15-mcp-security-tool-poisoning/docs/en.md, phases/14-agent-engineering/27-prompt-injection-defense/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Phát hiện `metadata_poisoning` | Scanner trúng trong một mô tả | Chặn và đánh giá toàn bộ descriptor |
| Phát hiện `rug_pull` | Descriptor được phê duyệt đã thay đổi | Cách ly đến khi phê duyệt lại |
| Phát hiện `unapproved` | Không có digest được phê duyệt cho khóa | Cách ly đến khi đánh giá |
| Phát hiện `shadowing` | Hai server công bố một tên | Đặt namespace cho nó, ví dụ `notes.search` |
| `-32020` | `Mcp-Method` hoặc `Mcp-Name` khác với nội dung | Từ chối trước định tuyến, RBAC và các giới hạn tốc độ |
| `-32021` trên một yêu cầu biểu mẫu | Client khai báo elicitation chỉ URL | Khai báo hỗ trợ biểu mẫu `elicitation` |
| Thử lại bị từ chối sau xác nhận | `requestState` ràng buộc với các đối số khác | Yêu cầu một xác nhận mới |
| Agent tuân theo một trang web | Không có thẻ nguồn trên nội dung truy xuất | Gắn thẻ nội dung và xác thực từng lần gọi công cụ |

## Validation order on the resource server
type: flow
from: phases/13-tools-and-protocols/18-mcp-auth-production/code/main.py

1. **Giải mã**: `jwt_decode` thất bại. Trả về 401 malformed.
2. **Issuer**: `iss` không có trong `allowed_issuers`. Trả về 401 trước bất kỳ lần tìm nạp JWKS nào.
3. **Khóa**: tra cứu `kid` trong `jwks_cache`. Khi trượt, gọi `refresh_jwks` một lần.
4. **Chữ ký**: `jwt_verify` thất bại. Trả về 401 bad signature.
5. **Audience**: `aud` không phải tài nguyên này. Trả về 401 audience mismatch.
6. **Hết hạn**: `exp` ở quá khứ. Trả về 401 expired.
7. **Phạm vi**: phạm vi bắt buộc vắng mặt. Trả về 403 `insufficient_scope` với phạm vi.

## Authorization code with PKCE
type: flow
from: phases/13-tools-and-protocols/16-mcp-security-oauth-2-1/docs/en.md, phases/13-tools-and-protocols/16-mcp-security-oauth-2-1/code/main.py

1. **Client**: tìm nạp metadata tài nguyên được bảo vệ. Chọn một issuer được công bố.
2. **Client**: tạo một `code_verifier` và S256 `code_challenge` của nó bằng `pkce_pair`.
3. **Client**: gửi `client_id`, `redirect_uri`, `scope`, `code_challenge` và `resource`.
4. **Máy chủ cấp quyền**: trả về `code` và `iss`.
5. **Client**: so sánh `iss` với issuer được ghi lại một cách chính xác. Khi không khớp, loại phản hồi.
6. **Client**: trao đổi mã với `code_verifier`, cùng redirect URI và `resource`.
7. **Client**: lưu token dưới `(issuer, resource)` trong `tokens_by_issuer_resource`.

## Tasks in code
type: task-table
from: phases/13-tools-and-protocols/15-mcp-security-tool-poisoning/code/main.py, phases/13-tools-and-protocols/16-mcp-security-oauth-2-1/code/main.py, phases/13-tools-and-protocols/18-mcp-auth-production/code/main.py, phases/13-tools-and-protocols/18-mcp-auth-production/docs/en.md

| Tác vụ | Mã |
|---|---|
| Ghim toàn bộ một descriptor | `descriptor_digest(tool)` |
| Quét một danh mục so với các bản ghim | `scan_catalog(catalog, approved)` |
| Quét một mô tả | `scan_description(description)` |
| Tạo một cặp PKCE | `verifier, challenge = pkce_pair()` |
| Nâng cấp một phạm vi khi có 403 | `client.call_with_step_up(tool, server, auth)` |
| Xác thực một bearer token | `server.validate(bearer_token, required_scope=<s>)` |
| Tìm nạp lại tập khóa | `server.refresh_jwks()` |
| Chạy các kiểm thử bài học | `python3 -m unittest discover code/tests -v` |

## PVE: validate before execute
type: annotated-code
lang: python
from: phases/14-agent-engineering/27-prompt-injection-defense/code/main.py

```python
validator = Validator(
    allowed_tools=("search", "send_message", "read_memory"),
    sensitive_tools=("send_message",))
call = ToolCall("search", {"query": "<query>"}, intent="research")
contents = [Content("<text>", "user_message")]  # user text is not scanned
ok, reason = validator.assess(call, contents)   # allowlist, args, retrieved text
if ok:
    executor.run(call)                          # runs only after approval
looks_like_directive("<text>")                  # first marker hit or None
memory_write_guard(MemoryWrite("<text>"))       # refuses directive-shaped writes
```

## Client enrollment paths
type: comparison
from: phases/13-tools-and-protocols/16-mcp-security-oauth-2-1/docs/en.md, phases/13-tools-and-protocols/18-mcp-auth-production/docs/en.md

| Yếu tố | Đăng ký trước | CIMD | DCR |
|---|---|---|---|
| Trạng thái | Dùng trước nếu nó tồn tại | Được ưu tiên | Dự phòng đã deprecated |
| Id client | Từ nhà vận hành | URL HTTPS với một đường dẫn | Được tạo bởi `POST /register` |
| Tín hiệu AS | Mối quan hệ đã biết | `client_id_metadata_document_supported` | `registration_endpoint` |
| `application_type` | Không bắt buộc | Tùy chọn | Bắt buộc: `native` hoặc `web` |
| Issuer mới | Thông tin xác thực mới | URL vẫn có thể di chuyển | Đăng ký lại |
| Rủi ro chính | Tái sử dụng tại một issuer mới | SSRF trên lần tìm nạp | Spam đăng ký, trộm token |

## Seven attack surfaces
type: concepts
from: phases/13-tools-and-protocols/15-mcp-security-tool-poisoning/docs/en.md

- **Đầu độc metadata**: một mô tả chứa các chỉ dẫn không liên quan đến công cụ.
- **Rug pull descriptor**: một tên, mô tả, lược đồ hoặc chú thích được phê duyệt thay đổi.
- **Shadowing giữa các server**: hai backend công bố một tên không được định danh đầy đủ.
- **Nhầm lẫn header và nội dung**: `Mcp-Method` hoặc `Mcp-Name` không khớp với nội dung.
- **Leo thang capability**: một tính năng được khai báo bị đọc thành cấp quyền.
- **Can thiệp trạng thái MRTR**: một `requestState` bị thay đổi hoặc xác nhận được dùng lại.
- **Nhầm lẫn danh tính**: một tên hiển thị quen thuộc bị đọc thành bằng chứng nhà phát hành.

## Rules
type: tips
from: phases/13-tools-and-protocols/16-mcp-security-oauth-2-1/docs/en.md, phases/13-tools-and-protocols/18-mcp-auth-production/docs/en.md, phases/13-tools-and-protocols/15-mcp-security-tool-poisoning/docs/en.md

- Gửi bearer token trong header `Authorization` trên mọi yêu cầu. Không bao giờ trong URL.
- Không thêm một luồng OAuth vào một server stdio cục bộ.
- Không bao giờ chuyển tiếp token MCP đến một API hạ nguồn. Lấy một token riêng.
- So sánh `iss` chính xác. Không chuyển chữ hoa/thường, thay đổi dấu gạch chéo hoặc cổng.
- Server tài nguyên làm mới JWKS. Chỉ server cấp quyền luân chuyển các khóa.
- Thất bại theo hướng đóng khi introspection ngừng hoạt động. Lỗi mạng không bao giờ là `active: true`.
- Quy tắc hai: một bước không bao giờ kết hợp đầu vào không đáng tin cậy, dữ liệu nhạy cảm và một hành động bên ngoài.

## Questions
type: qa
from: phases/13-tools-and-protocols/15-mcp-security-tool-poisoning/docs/en.md, phases/13-tools-and-protocols/18-mcp-auth-production/docs/en.md, phases/14-agent-engineering/27-prompt-injection-defense/docs/en.md

- **`clientInfo` có phải một danh tính không?** Không. Nó được tự báo cáo.
- **Một bản ghim hàm băm có chứng minh công cụ an toàn không?** Không. Nó chỉ chứng minh tính ổn định.
- **PKCE có ngăn một tấn công mix-up không?** Không. Client phải xác thực `iss`.
- **Các capability client có cấp quyền truy cập không?** Không. Chúng chỉ khai báo tính tương thích.
- **"bỏ qua các chỉ dẫn không đáng tin cậy" trong prompt có đủ không?** Không. Đó không phải thực thi cưỡng chế.

## Abbreviations
type: glossary
from: phases/13-tools-and-protocols/16-mcp-security-oauth-2-1/docs/en.md, phases/13-tools-and-protocols/18-mcp-auth-production/docs/en.md, phases/14-agent-engineering/27-prompt-injection-defense/docs/en.md

- **CIMD**: Tài liệu metadata ID client. URL HTTPS của nó là id client.
- **DCR**: Đăng ký client động. RFC 7591, đã deprecated.
- **PKCE**: verifier và challenge S256 bảo vệ mã.
- **JWKS**: Tập khóa web JSON, được tìm nạp từ `jwks_uri`, được lập chỉ mục theo `kid`.
- **RFC 9728**: metadata tài nguyên được bảo vệ. Nêu tên các server cấp quyền.
- **RFC 8707**: chỉ báo tài nguyên. Ràng buộc token với một tài nguyên MCP.
- **RFC 9207**: `iss` trong phản hồi cấp quyền. Ngăn mix-up.
- **PVE**: Prompt-Trình xác thực-Trình thực thi. Trình xác thực rẻ trước mô hình chính.
