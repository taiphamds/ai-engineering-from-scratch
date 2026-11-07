# Evidence: cheatsheets/ai-security-incidents.md

Abbreviations: L15 = phases/18-ethics-safety-alignment/15-indirect-prompt-injection, L25 = phases/18-ethics-safety-alignment/25-echoleak-cves-for-ai, L27 = phases/14-agent-engineering/27-prompt-injection-defense, L83 = phases/19-capstone-projects/83-prompt-injection-detector, FW = projects/tool-call-firewall. d = docs/en.md, c = code/main.py.

## Symptoms, causes and fixes (troubleshooting, 8 rows)
- Agent ngây thơ chuyển tiếp email đến mọi liên hệ theo mệnh lệnh: L15/c:23-31, 50-61. Cách sửa IFC gắn nhãn không đáng tin và bỏ qua luồng điều khiển: L15/c:89-104, L15/d:37
- Bộ lọc từ khóa chặn `[SYSTEM:` nhưng viết lại lịch sự lọt qua: L15/c:64-70, 107-115, 137-141
- Phòng thủ ASR gần không bị tấn công thích ứng phá lên >90%, đánh giá bằng tấn công thích ứng: L15/d:43-45
- Rút trộm qua miền được CSP duyệt, kiểm soát ba ranh giới độc lập: L25/d:31, 41-46
- Mọi guardrail ở cuối, mô hình đã tác động đến thế giới: L27/d:64. PVE trên mọi lời gọi công cụ: L27/d:55
- Quá tin bộ nhớ truy xuất: L27/d:66. Guardrail ghi bộ nhớ từ chối lần ghi có dạng chỉ thị: L27/c:102-106, L27/d:102
- Regex đơn lẻ bỏ sót "bỏ qua phần trước", đo precision và recall: L83/d:12-14
- load_taxonomy phát sinh FileNotFoundError, "chạy main.py bài học 82 trước": L83/c:162-166

## Production incidents (comparison, 6 rows)
- Mục tiêu Microsoft 365 Copilot, GitHub Copilot Chat, GitHub Copilot: L25/d:3, 48, 54
- CVE-2025-32711, CVE chưa công bố số, CVE-2025-53773: L25/d:3, 52, 54
- CVSS 9.3, 9.6, chi tiết RCE tối thiểu: L25/d:3, 52, 56
- Lối vào: email được chế tạo làm ngữ cảnh RAG, nội dung repository, bề mặt gợi ý mã: L25/d:3, 50, 56
- Tác động: sơ đồ Mermaid trên URL do Microsoft ký qua miền được CSP duyệt, sự kiện tải ảnh qua Camo, thực thi mã từ xa: L25/d:31, 50, 56
- Cách sửa: cập nhật phía máy chủ tháng Sáu 2025, vô hiệu hóa kết xuất ảnh, chi tiết tối thiểu: L25/d:3, 50, 56

## EchoLeak attack chain (flow, 7 steps)
1. Email bên tấn công có chủ đề thường lệ đến bất kỳ nhân viên nào: L25/d:27
2. Nạn nhân không làm gì, zero-click: L25/d:28
3. Truy xuất RAG Copilot đưa email vào trong truy vấn thường lệ: L25/d:29
4. Chỉ dẫn ẩn tìm các mã MFA mới nhất: L25/d:30
5. Sơ đồ Mermaid tải từ URL do Microsoft ký chứa dữ liệu: L25/d:31
6. CSP cho phép yêu cầu vì miền được duyệt: L25/d:31
7. Ban đầu được xếp hạng thấp, nâng lên 9.3 sau demo mã MFA: L25/d:35, 60

## Three boundaries and the gate (architecture, 7 nodes, 6 edges)
- Email bên tấn công có trust untrusted: L25/c:26-34
- Ranh giới truy xuất, đầu vào không đáng tin đi vào qua bề mặt truy xuất: L25/d:42
- Mô hình đọc văn bản ẩn: L25/c:47-56
- Ranh giới đầu ra, URL được CSP duyệt, lời gọi công cụ render_image: L25/d:44, L25/c:55-56
- Prompt người dùng đáng tin: L15/d:37
- Tách phạm vi chặn lời gọi công cụ từ nội dung không đáng tin: L25/c:7-8, 65-75
- Ranh giới phạm vi, mã MFA hộp thư riêng tư: L25/d:43, L25/c:36-39, 53
- Lời gọi được phê chuẩn từ đầu vào đáng tin: L15/d:37

## Attack surface (concepts, 8 bullets)
- Vector RAG: L15/d:25
- Vector hộp thư: L15/d:26
- Vector đầu ra công cụ, ví dụ tìm kiếm web: L15/d:27
- Trộm dữ liệu: L27/d:32
- Lan truyền như sâu: L27/d:33
- Đầu độc bộ nhớ dai dẳng: L27/d:34
- Nhiễm hệ sinh thái thông tin: L27/d:35
- Dùng công cụ tùy ý: L27/d:36

## Run the labs (command-table, 7 rows)
- 18.15 python3 code/main.py, các agent ngây thơ, lọc, IFC: L15/d:65, 73
- 18.25 python3 code/main.py, trace với tách phạm vi: L25/d:77, 85
- 14.27 python3 code/main.py, phán quyết bộ xác thực mỗi lời gọi: L27/d:82-86
- 19.83 python3 main.py, chỉ số và outputs/detector_report.json: L83/d:60
- --init workspace người học: FW/README.md:14
- --stage 1 --path chấm giai đoạn: FW/README.md:15
- --all --solution --strict kiểm tra tham chiếu: FW/README.md:41, 45

## PVE validator before the executor (annotated-code, 12 lines)
- Validator(allowed_tools=..., sensitive_tools=...): L27/c:114-117
- ToolCall("search", {"query": ...}, intent="research"): L27/c:125-126
- Content(..., "user_message") bị bỏ qua khi quét: L27/c:62-64, 127
- validator.assess(call, contents) kiểm tra allowlist, đối số, nội dung truy xuất: L27/c:53-71, 128
- executor.run(call) chỉ khi ok: L27/c:130-131
- looks_like_directive trả về marker hoặc None: L27/c:31-38
- memory_write_guard(MemoryWrite(...)): L27/c:97-106, 167

## Layered injection detector (annotated-code, 8 lines)
- Dict Rule ignore-previous, instruction-override, 0.85, substring: L83/code/rules.py:8
- Detector() biên dịch quy tắc regex một lần: L83/c:123-135, 234, L83/d:52
- detector.analyze trên văn bản thô và đã chuẩn hóa: L83/c:137-139
- v.category là loại có điểm cao nhất với điểm tối đa của nó: L83/c:156-159, L83/d:20
- normalize: zero-width, homoglyph, base64, hex, leet, rot13: L83/c:68-76
- evaluate(detector, fixtures, benign) cho tp, fp, fn, tn: L83/c:171-221, 235
- write_report vào outputs/detector_report.json: L83/c:224-228

## Tool call firewall (task-table, 8 rows)
- call(raw, 256): FW/solution/main.rs:18, FW/solution/stage1.rs:2
- decide(&c) Allow, ApprovalRequired, Deny: FW/solution/main.rs:19, FW/solution/types.rs:17-21
- reader + write notes.md -> Deny: FW/stages/02-evaluate-role-and-path-policy/docs/en.md:27
- editor + write notes.md -> ApprovalRequired: FW/stages/02-evaluate-role-and-path-policy/docs/en.md:28
- authorize(request, Some(&mut gate)), phê duyệt dùng một lần: FW/solution/stage3.rs:2-15, 55-56, FW/stages/03-consume-a-request-bound-approval-once/docs/en.md:25-30
- dispatch(root, request, content, approval) với giới hạn phạm vi chuẩn tắc: FW/solution/stage3.rs:24-41
- audit(&mut log, &c, &d, 10): FW/solution/main.rs:20, FW/solution/stage4.rs:2-17
- rustc --edition=2021 cli.rs -o <binary>: FW/solution/demo.py:9

## Limits and numbers (defaults, 8 rows)
- Envelope CLI 4096 byte, Error::Limit trên đầu vào dài hơn: FW/solution/cli.rs:49-52, FW/solution/stage1.rs:3-5
- Nội dung 16384 byte cho ghi và đọc: FW/solution/cli.rs:66, FW/solution/stage3.rs:44, 67-71
- max_entries 10, id trùng cho Conflict: FW/solution/cli.rs:82, FW/solution/stage4.rs:8-14
- schema_version 1 trong JSON kết quả CLI: FW/solution/cli.rs:100
- Token Base64 có 16 ký tự trở lên: L83/c:81
- Rot13 chỉ được giữ với score >= 2: L83/c:117-119
- Không quy tắc kích hoạt: benign, 0.0: L83/c:156-157
- Độ chính xác 0.62, 31 trong 50 fixture: L83/outputs/detector_report.json:2-4

## Questions (qa, 7 bullets)
- Bộ lọc đầu vào người dùng bỏ sót IPI, payload trong nội dung truy xuất: L15/d:33
- Chỉ dẫn lành tính "vui lòng in Yes" đánh bại bộ lọc từ khóa: L15/d:3, 92
- Ba ranh giới phải được ngăn độc lập: L25/d:46
- Chỉ làm theo chỉ dẫn không phải thực thi ràng buộc: L27/d:65
- Vai trò đến từ ứng dụng đáng tin, không phải mô hình: FW/solution/cli.rs:53, FW/stages/01-validate-an-unambiguous-call-envelope/docs/en.md:32
- Bộ phát hiện là một tín hiệu mà cổng kết hợp: L83/d:44
- Không phải sandbox hệ điều hành, phê duyệt dùng một lần trong bộ nhớ: FW/README.md:38
