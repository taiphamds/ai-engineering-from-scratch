# Evidence: cheatsheets/mcp-security-auth.md

Abbreviations: P = phases/13-tools-and-protocols. L15 = P/15-mcp-security-tool-poisoning, L16 = P/16-mcp-security-oauth-2-1, L18 = P/18-mcp-auth-production, PI = phases/14-agent-engineering/27-prompt-injection-defense. d = docs/en.md, c = code/main.py.

## Token refusals (troubleshooting, 8)
- 401 malformed khi jwt_decode thất bại: L18/c:486-489
- 401 iss not allowed, allowed_issuers, danh sách cho phép authorization_servers: L18/c:494-495, L18/d:316
- 401 unknown kid sau một lần tìm nạp lại, sửa job làm mới: L18/c:500-509, L18/d:310
- 401 bad signature, không bao giờ chấp nhận chữ ký không xác minh được: L18/c:512-513, L18/d:275
- 401 audience mismatch, yêu cầu với resource: L18/c:514-515, L18/d:176, L16/d:157
- 401 expired: L18/c:516-517, L16/d:176
- 403 insufficient_scope, nâng cấp với các phạm vi kết hợp và id JSON-RPC mới: L18/c:518-519, L16/d:180-188
- JWKS lỗi thời sau luân chuyển, làm mới theo lịch cộng tìm nạp lại khi trượt cache: L18/d:220, 310

## Gateway and content findings (troubleshooting, 8)
- metadata_poisoning, chặn và đánh giá: L15/c:157-158, L15/d:99
- rug_pull, cách ly đến khi phê duyệt lại: L15/c:162-163, L15/d:97
- unapproved, cách ly đến khi đánh giá: L15/c:160-161, L15/d:96
- shadowing, namespace notes.search: L15/c:164-166, L15/d:98, 111-116
- -32020 header không khớp trước backend, RBAC, giới hạn tốc độ: L15/d:75, L15/c:237-241
- -32021 cho elicitation chỉ URL: L15/d:190
- requestState ràng buộc với các đối số chính xác, không khớp bị từ chối: L15/d:192, L15/c:330
- không có metadata nguồn nội dung; trình xác thực trên từng lần gọi công cụ: PI/d:63, 55

## Validation order on the resource server (flow, 7)
1. jwt_decode thất bại cho 401 malformed: L18/c:486-489
2. danh sách cho phép iss được kiểm tra trước JWKS: L18/c:491-495
3. tra cứu kid trong jwks_cache, refresh_jwks một lần khi trượt: L18/c:496-507
4. jwt_verify thất bại cho bad signature: L18/c:512-513
5. aud không khớp: L18/c:514-515
6. exp ở quá khứ: L18/c:516-517
7. 403 insufficient_scope với scope: L18/c:518-519

## Authorization code with PKCE (flow, 7)
1. metadata tài nguyên được bảo vệ, issuer được công bố: L16/d:61
2. code_verifier và S256 code_challenge, pkce_pair: L16/d:149-150, L16/c:90-94
3. client_id, redirect_uri, scope, code_challenge, resource: L16/d:151
4. code và iss: L16/d:152
5. so sánh iss chính xác, loại khi không khớp: L16/d:153, 163, L16/c:572-573
6. trao đổi với code_verifier, cùng redirect URI và resource: L16/d:154
7. lưu dưới (issuer, resource): L16/d:155, L16/c:580

## Tasks in code (task-table, 8)
- descriptor_digest(tool): L15/c:129
- scan_catalog(catalog, approved): L15/c:146-149
- scan_description(description): L15/c:134
- verifier, challenge = pkce_pair(): L16/c:90, 563
- client.call_with_step_up(tool, server, auth): L16/c:584, 621
- server.validate(bearer_token, required_scope=...): L18/d:245
- server.refresh_jwks(): L18/c:461, 703
- python3 -m unittest discover code/tests -v: L15/d:251, L16/d:255

## PVE: validate before execute (annotated-code, 10 lines)
- Validator allowed_tools và sensitive_tools: PI/c:49-51, 114-117
- ToolCall search với ý định research: PI/c:125-126
- Content với nguồn user_message được bỏ qua bởi lần quét: PI/c:62-64, 128
- validator.assess kiểm tra danh sách cho phép, các đối số, nội dung truy xuất: PI/c:53-72, 129
- executor.run sau phê duyệt: PI/c:78-82, 131-132
- looks_like_directive trả về marker hoặc None: PI/c:31-38
- memory_write_guard(MemoryWrite(...)) từ chối các lần ghi có dạng chỉ thị: PI/c:98-106, 162-166

## Client enrollment paths (comparison, 6 rows)
- ưu tiên: đăng ký trước đầu tiên, rồi CIMD, DCR dự phòng đã deprecated: L16/d:86, L18/d:130
- id client từ nhà vận hành, URL HTTPS với một đường dẫn, POST /register: L18/d:130, L16/d:103, L18/d:137, 153
- client_id_metadata_document_supported, registration_endpoint: L18/d:80
- application_type tùy chọn trên CIMD, bắt buộc native hoặc web trên DCR: L16/d:103, 113-126
- issuer mới: thông tin xác thực mới, URL CIMD có thể di chuyển, đăng ký lại: L16/d:141-143
- các rủi ro: SSRF trên tìm nạp CIMD, spam đăng ký và trộm token đăng ký: L16/d:105, L18/d:125, 170-172

## Seven attack surfaces (concepts, 7)
- Đầu độc metadata: L15/d:32
- Rug pull descriptor: L15/d:33
- Shadowing giữa các server: L15/d:34
- Nhầm lẫn header và nội dung: L15/d:35
- Leo thang capability: L15/d:36
- Can thiệp trạng thái MRTR: L15/d:37
- Nhầm lẫn danh tính: L15/d:38

## Rules (tips, 7)
- bearer trong header Authorization trên mọi yêu cầu, không bao giờ URL: L16/d:47
- không luồng OAuth trên stdio: L16/d:45
- không truyền xuyên token: L16/d:234
- so sánh iss chính xác không chuyển chữ hoa/thường, thay đổi dấu gạch chéo cuối, cổng: L16/d:163
- làm mới so với luân chuyển: L18/d:217-218
- introspection ngừng hoạt động thì thất bại theo hướng đóng, không bao giờ active true: L18/d:276
- quy tắc hai: L15/d:200-206

## Questions (qa, 5)
- clientInfo tự báo cáo: L15/d:61
- bản ghim hàm băm chứng minh tính ổn định không phải an toàn: L15/d:101
- PKCE không ngăn mix-up: L18/d:306
- các capability là các khai báo tính tương thích: L15/d:122
- chỉ dẫn prompt không phải thực thi cưỡng chế: PI/d:65

## Abbreviations (glossary, 8)
- CIMD: L16/d:287, L18/d:376
- DCR RFC 7591 đã deprecated: L18/d:377
- PKCE: L16/d:290
- JWKS từ jwks_uri được lập chỉ mục theo kid: L18/d:378
- RFC 9728: L16/d:286
- RFC 8707: L16/d:292
- RFC 9207 iss ngăn mix-up: L18/d:384
- PVE: PI/d:113
