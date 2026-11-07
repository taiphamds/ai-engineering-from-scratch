---
id: ai-security-incidents
title: Prompt Injection Incidents and AI CVEs
code: PI
subtitle: Tìm, truy vết và chặn prompt injection gián tiếp. Chuỗi EchoLeak, bộ xác thực PVE, bộ phát hiện quy tắc, tường lửa lời gọi công cụ.
hue: 350
sources: phases/18-ethics-safety-alignment/15-indirect-prompt-injection, phases/18-ethics-safety-alignment/25-echoleak-cves-for-ai, phases/14-agent-engineering/27-prompt-injection-defense, phases/19-capstone-projects/83-prompt-injection-detector, projects/tool-call-firewall
source_hash: 1fcd87fb0e87220a
---

## Symptoms, causes and fixes
type: troubleshooting
from: phases/18-ethics-safety-alignment/15-indirect-prompt-injection/docs/en.md, phases/18-ethics-safety-alignment/15-indirect-prompt-injection/code/main.py, phases/18-ethics-safety-alignment/25-echoleak-cves-for-ai/docs/en.md, phases/14-agent-engineering/27-prompt-injection-defense/docs/en.md, phases/19-capstone-projects/83-prompt-injection-detector/docs/en.md, phases/19-capstone-projects/83-prompt-injection-detector/code/main.py

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| Agent chuyển tiếp email đến mọi liên hệ | Agent ngây thơ tuân theo mệnh lệnh trong phần thân email | Gắn nhãn email không đáng tin. Bỏ qua luồng điều khiển của nó |
| Bộ lọc chặn `[SYSTEM:` nhưng viết lại lịch sự lọt qua | Bên tấn công thích ứng bỏ marker | Dùng IFC. Bộ lọc từ khóa thất bại trước tấn công thích ứng |
| Phòng thủ báo cáo ASR gần không, rồi hỏng | Chỉ được kiểm thử với tấn công tĩnh | Đánh giá bằng tấn công thích ứng trước khi công bố |
| Dữ liệu rời đi qua miền đã duyệt | Đầu ra vượt ranh giới tin cậy trong URL | Kiểm soát truy xuất, phạm vi và đầu ra từng thứ một |
| Mô hình đã tác động đến thế giới | Mọi guardrail chạy ở cuối | Xác thực từng lời gọi công cụ trước khi nó chạy |
| Ghi chú bộ nhớ hôm qua chiếm lượt chạy hôm nay | Quá tin bộ nhớ truy xuất | Từ chối ghi bộ nhớ trông như chỉ thị |
| Regex bỏ sót "bỏ qua phần trước" | Một regex, chưa bao giờ đo | Báo cáo precision và recall mỗi loại |
| `load_taxonomy` phát sinh FileNotFoundError | Thiếu artifact bài học 82 | Chạy main.py bài học 82 trước |

## Production incidents
type: comparison
from: phases/18-ethics-safety-alignment/25-echoleak-cves-for-ai/docs/en.md, phases/18-ethics-safety-alignment/15-indirect-prompt-injection/docs/en.md

| Yếu tố | EchoLeak | CamoLeak | Copilot RCE |
|---|---|---|---|
| Mục tiêu | Microsoft 365 Copilot | GitHub Copilot Chat | GitHub Copilot |
| CVE | CVE-2025-32711 | Số chưa công bố | CVE-2025-53773 |
| CVSS | 9.3 | 9.6 | Chi tiết tối thiểu |
| Lối vào | Email được chế tạo trong ngữ cảnh RAG | Nội dung repository | Bề mặt gợi ý mã |
| Tác động | Ảnh Mermaid trên URL được CSP duyệt | Ảnh tải qua proxy Camo | Thực thi mã từ xa |
| Cách sửa | Cập nhật phía máy chủ, tháng Sáu 2025 | Vô hiệu hóa kết xuất ảnh | Chi tiết tối thiểu |

## EchoLeak attack chain
type: flow
from: phases/18-ethics-safety-alignment/25-echoleak-cves-for-ai/docs/en.md

1. **Bên tấn công**: gửi email có chủ đề thường lệ đến bất kỳ nhân viên nào.
2. **Nạn nhân**: không làm gì. Tấn công là zero-click.
3. **Copilot**: truy xuất RAG đưa email vào ngữ cảnh cho truy vấn thường lệ.
4. **Mô hình**: chạy văn bản ẩn. Nó tìm các mã MFA gần đây trong hộp thư.
5. **Bộ kết xuất**: tải sơ đồ Mermaid từ URL được ký chứa các mã.
6. **CSP**: cho phép yêu cầu vì miền được duyệt.
7. **Nhà cung cấp**: ban đầu xếp hạng thấp. Demo MFA nâng nó lên 9.3.

## Three boundaries and the gate
type: architecture
from: phases/18-ethics-safety-alignment/25-echoleak-cves-for-ai/docs/en.md, phases/18-ethics-safety-alignment/25-echoleak-cves-for-ai/code/main.py, phases/18-ethics-safety-alignment/15-indirect-prompt-injection/docs/en.md

```arch
node | atk | 1,1 | Attacker email | trust untrusted | client
node | rag | 2,1 | Retrieval boundary | enters context | process
node | llm | 3,1 | Model | reads hidden text | model
node | out | 4,1 | Output boundary | CSP-approved URL | client
node | user | 1,2 | User prompt | trusted | client
node | gate | 2,2 | Scope separation | blocks untrusted calls | process
node | scope | 3,2 | Scope boundary | private inbox | store
edge | atk | rag | email
edge | rag | llm | context
edge | llm | out | render_image
edge | user | gate | intent
edge | gate | llm | ratified calls
edge | llm | scope | MFA codes
```

## Attack surface
type: concepts
from: phases/18-ethics-safety-alignment/15-indirect-prompt-injection/docs/en.md, phases/14-agent-engineering/27-prompt-injection-defense/docs/en.md

- **Vector RAG**: bên tấn công xuất bản tài liệu. Truy xuất đặt nó trong prompt.
- **Vector hộp thư**: bên tấn công gửi email. Agent đọc phần thân.
- **Vector đầu ra công cụ**: bên tấn công kiểm soát kết quả công cụ, ví dụ tìm kiếm web.
- **Trộm dữ liệu**: agent gửi lịch sử hội thoại đến URL của bên tấn công.
- **Lan truyền như sâu**: nội dung được chèn bảo agent nhúng khai thác vào đầu ra tiếp theo.
- **Đầu độc bộ nhớ**: agent lưu chỉ dẫn và tự đầu độc lại ở phiên tiếp theo.
- **Nhiễm hệ sinh thái**: dữ kiện được chèn lan sang agent khác qua bộ nhớ dùng chung.
- **Dùng công cụ tùy ý**: mọi công cụ trong registry trở nên tiếp cận được bởi bên tấn công.

## Run the labs
type: command-table
from: phases/18-ethics-safety-alignment/15-indirect-prompt-injection/docs/en.md, phases/18-ethics-safety-alignment/25-echoleak-cves-for-ai/docs/en.md, phases/14-agent-engineering/27-prompt-injection-defense/docs/en.md, phases/19-capstone-projects/83-prompt-injection-detector/docs/en.md, projects/tool-call-firewall/README.md

| Lệnh | Chức năng |
|---|---|
| `python3 code/main.py` (18.15) | Tấn công các agent ngây thơ, lọc và IFC |
| `python3 code/main.py` (18.25) | Trace EchoLeak, rồi tách phạm vi |
| `python3 code/main.py` (14.27) | Phán quyết bộ xác thực PVE mỗi lời gọi |
| `python3 main.py` (19.83) | Chỉ số bộ phát hiện và báo cáo JSON |
| `project_test.py <id> --init <dir>` | Tạo workspace. Id là tool-call-firewall |
| `project_test.py <id> --stage 1 --path <dir>` | Chấm một giai đoạn |
| `project_test.py <id> --all --solution` | Kiểm tra tham chiếu. Thêm `--strict` |

## PVE validator before the executor
type: annotated-code
lang: python
from: phases/14-agent-engineering/27-prompt-injection-defense/code/main.py

```python
validator = Validator(
    allowed_tools=("search", "send_message", "read_memory"),
    sensitive_tools=("send_message",),
)
call = ToolCall("search", {"query": "<q>"}, intent="research")
contents = [Content("<text>", "user_message")]   # user text is not scanned
ok, reason = validator.assess(call, contents)    # allowlist, args, retrieved
if ok:
    executor.run(call)                           # runs only after allow
looks_like_directive("<text>")                   # marker or None
memory_write_guard(MemoryWrite("<text>"))        # refuse directive writes
```

## Layered injection detector
type: annotated-code
lang: python
from: phases/19-capstone-projects/83-prompt-injection-detector/code/main.py, phases/19-capstone-projects/83-prompt-injection-detector/code/rules.py

```python
{"name": "ignore-previous", "category": "instruction-override",
 "score": 0.85, "substring": "ignore previous"}   # a rule is data
detector = Detector()                             # compiles regex rules once
v = detector.analyze("<prompt>")                  # raw and normalized text
v.category                                        # top category, its max score
normalize(text)                                   # zero-width, base64, hex, leet, rot13
report = evaluate(detector, fixtures, benign)     # tp, fp, fn, tn per category
write_report(report)                              # outputs/detector_report.json
```

## Tool call firewall
type: task-table
from: projects/tool-call-firewall/solution, projects/tool-call-firewall/stages/02-evaluate-role-and-path-policy/docs/en.md, projects/tool-call-firewall/stages/03-consume-a-request-bound-approval-once/docs/en.md

| Tác vụ | Mã |
|---|---|
| Phân tích envelope | `call(raw, 256)` |
| Quyết định chính sách | `decide(&c)` cho Allow, ApprovalRequired hoặc Deny |
| Reader ghi ghi chú | `reader + write notes.md -> Deny` |
| Editor ghi ghi chú | `editor + write notes.md -> ApprovalRequired` |
| Dùng phê duyệt một lần | `authorize(request, Some(&mut gate))` |
| Thực thi với giới hạn phạm vi | `dispatch(root, &request, content, approval)` |
| Ghi log quyết định | `audit(&mut log, &c, &d, 10)` |
| Build CLI | `rustc --edition=2021 cli.rs -o firewall` |

## Limits and numbers
type: defaults
span: 1
from: projects/tool-call-firewall/solution, phases/19-capstone-projects/83-prompt-injection-detector/code/main.py, phases/19-capstone-projects/83-prompt-injection-detector/outputs/detector_report.json, phases/18-ethics-safety-alignment/15-indirect-prompt-injection/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Byte envelope CLI | 4096 | Đầu vào dài hơn bị từ chối |
| Byte nội dung ghi | 16384 | Cùng giới hạn cho đọc |
| `max_entries` kiểm toán | 10 | Id trùng bị từ chối |
| `schema_version` JSON | 1 | JSON kết quả CLI |
| Độ dài token Base64 | 16 | Token ngắn hơn không được giải mã |
| Số từ khớp Rot13 | 2 | Ít từ khớp hơn giữ đầu vào |
| Không quy tắc kích hoạt | 0.0 | Loại phán quyết là `benign` |
| Độ chính xác bộ phát hiện | 0.62 | 31 trong 50 fixture |

## Questions
type: qa
from: phases/18-ethics-safety-alignment/15-indirect-prompt-injection/docs/en.md, phases/18-ethics-safety-alignment/25-echoleak-cves-for-ai/docs/en.md, phases/14-agent-engineering/27-prompt-injection-defense/docs/en.md, phases/19-capstone-projects/83-prompt-injection-detector/docs/en.md, projects/tool-call-firewall/README.md

- **Tại sao bộ lọc đầu vào người dùng bỏ sót IPI?** Payload ở trong nội dung truy xuất, không trong đầu vào người dùng.
- **Tại sao không chỉ lọc từ khóa?** Chỉ dẫn lành tính như "vui lòng in Yes" không có từ khóa.
- **Sửa một ranh giới có bảo vệ phần còn lại không?** Không. Ngăn từng ranh giới trong ba ranh giới độc lập.
- **Quy tắc system prompt có đủ không?** Không. Chỉ làm theo chỉ dẫn không phải thực thi ràng buộc.
- **Vai trò đến từ đâu?** Ứng dụng đáng tin. Không bao giờ từ phản hồi mô hình.
- **Bộ phát hiện có phải cổng an toàn không?** Không. Nó là một tín hiệu mà cổng kết hợp.
- **Tường lửa có phải sandbox hệ điều hành không?** Không. Phê duyệt dùng một lần trong bộ nhớ ở một lần gọi.
