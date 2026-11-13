# Evidence: cheatsheets/security-compliance.md

Abbreviations: L25 = phases/17-infrastructure-and-production/25-security-secrets-audit. L26 = phases/17-infrastructure-and-production/26-compliance-frameworks. R24 = phases/18-ethics-safety-alignment/24-regulatory-frameworks-eu-us-uk-korea. SWI = projects/signed-webhook-inbox.

## Run the labs (task-table)
- L25 code/main.py bộ làm sạch + log kiểm toán: L25/docs/en.md:112
- L26 code/main.py bản đồ kiểm soát: L26/docs/en.md:107
- python3 code/main.py dòng thời gian: R24/code/main.py:8
- go run . --mode demo, các trạng thái 202,200,401: SWI/README.md:26, 29
- go build -o /tmp/webhook-inbox .: SWI/README.md:34

## Gateway pulls keys from vault (architecture)
- Ứng dụng đến gateway đến provider, gateway lấy từ vault: L25/docs/en.md:3
- Vai trò IAM, không phải khóa tĩnh: L25/docs/en.md:33
- OPENAI_API_KEY được lấy tại thời điểm yêu cầu: L25/docs/en.md:35
- Các guardrail đầu vào và đầu ra: L25/docs/en.md:70-72
- Danh sách trắng egress, resolver DNS chỉ danh sách cho phép, api.openai.com: L25/docs/en.md:77-79
- Log kiểm toán bất biến của mọi lần gọi: L25/docs/en.md:83

## Security numbers (defaults)
- Luân phiên ≤ 90 ngày, các khóa, root token, CI/CD: L25/docs/en.md:37-39
- Các token tồn tại ngắn vài giờ không phải vài ngày: L25/docs/en.md:54
- Lưu giữ kiểm toán SOC 2 1 năm: L25/docs/en.md:93
- Lưu giữ kiểm toán HIPAA 6 năm: L25/docs/en.md:93
- độ lệch 5*time.Minute, cả hai phía: SWI/solution/main.go:250, 68
- 1..65536 byte: SWI/solution/main.go:51-52
- WEBHOOK_SECRET ít nhất 16 byte: SWI/README.md:31, SWI/solution/main.go:63
- --seconds mặc định 60, 1..600: SWI/solution/main.go:323, 358-359, SWI/README.md:35

## Audit log entry (annotated-code)
- Các trường và giá trị AuditEntry: L25/code/main.py:104-115
- print(audit_log_call(entry)): L25/code/main.py:116, json.dumps tại 60-72
- Hash prompt không phải prompt thô, mô hình + phiên bản: L25/docs/en.md:86-87

## PII scrubbing (concepts)
- Thứ tự NER, mask, tokenization nhất quán, ánh xạ ngược: L25/docs/en.md:61-64
- SSN, EMAIL, PHONE, scrubber.scrub: L25/code/main.py:17-19, 35-38, 88
- Cùng giá trị cùng placeholder: L25/code/main.py:27-33, L25/docs/en.md:63
- Regex và NER, sử dụng cả hai: L25/docs/en.md:66
- Trước lần gọi LLM, hậu xử lý không thể biện hộ: L26/docs/en.md:50-52
- Lưu dữ liệu đã che giấu + dữ liệu thô có đồng ý chủ động chọn: L26/docs/en.md:54
- Làm sạch regex đầu ra cho các mẫu khóa API: L25/docs/en.md:72

## Webhook receiver path (flow)
- POST, X-Delivery-ID hợp lệ, X-Timestamp số nguyên chuẩn tắc, 400: SWI/solution/main.go:33-45, 245-248
- Cửa sổ dấu thời gian, 401: SWI/solution/main.go:68-69, 250-251
- v1= HMAC-SHA256 của dấu thời gian, id, body, hmac.Equal: SWI/solution/main.go:56-60, 74-76
- fsync + hard link nguyên tử, 202 mới: SWI/solution/main.go:112, 128, 137, 264-267, SWI/README.md:45
- Cùng body thử lại 200: SWI/solution/main.go:188-196, 264
- Body khác 409: SWI/solution/main.go:24, 193-194, 257-258
- --run phát lại, lần phát lại thứ hai dùng lại biên nhận: SWI/README.md:29, 38

## Webhook inbox commands (command-table)
- serve --dir --listen 127.0.0.1:8141 --seconds 120: SWI/README.md:35
- sign --id delivery-1 --timestamp --body fixtures/event.json, các header: SWI/README.md:36, 41
- inspect: SWI/README.md:37
- replay --run review-1: SWI/README.md:38

## Frameworks and their LLM duty (concepts)
- SOC 2 Type II 6-12 tháng: L26/docs/en.md:29, 65
- HIPAA BAA: L26/docs/en.md:30, 60
- GDPR che giấu thời gian thực, các quyền, Điều 30: L26/docs/en.md:31
- PCI-DSS cấu hình + các hợp đồng: L26/docs/en.md:32
- EU AI Act các tầng, sự phù hợp, ghi log: L26/docs/en.md:33
- Colorado các đánh giá tác động, kháng nghị, ngày 30 tháng Sáu, 2026: L26/docs/en.md:34, 99
- ISO 42001 kết hợp với ISO 27001: L26/docs/en.md:35

## Cross-framework control map (command-table)
- access logging: L26/code/main.py:11
- encryption in transit: L26/code/main.py:13
- secrets management: L26/code/main.py:14
- audit log retention: L26/code/main.py:16
- PII redaction (inference-time): L26/code/main.py:15
- impact assessment: L26/code/main.py:18
- BAA signed: L26/code/main.py:20

## EU AI Act dates and fines (concepts)
- 1 tháng Tám 2024 có hiệu lực: R24/docs/en.md:25
- 2 tháng Hai 2025 bị cấm + hiểu biết: R24/docs/en.md:33
- 2 tháng Tám 2025 GPAI + quản trị: R24/docs/en.md:34
- 2 tháng Tám 2026 áp dụng đầy đủ, Điều 50, các hình phạt: R24/docs/en.md:35
- 2 tháng Tám 2027 GPAI hiện có + rủi ro cao nhúng: R24/docs/en.md:36
- Art. 99(4) €15M / 3%: L26/docs/en.md:46
- Art. 99(3) €35M / 7%: L26/docs/en.md:46

## Four jurisdictions (comparison)
- Định hướng EU nghiêm ngặt, US ưu tiên đổi mới, UK bảo mật hẹp, Hàn Quốc MSIT dẫn dắt: R24/docs/en.md:75-78
- Các cơ quan AI Office, CAISI thuộc NIST, AI Security Institute, AISI thuộc MSIT: R24/docs/en.md:48, 60, 54-56, 66
- Các mốc có hiệu lực tháng Tám 2024, tháng Sáu 2025, tháng Hai 2025, tháng Một 2026: R24/docs/en.md:114, 118, 117, 119
- Các nghĩa vụ cốt lõi các tầng rủi ro + ghi log, hỗ trợ tiêu chuẩn, bảo mật tiên phong, đại diện địa phương: R24/docs/en.md:28, 60, 56, 67

## Troubleshooting (troubleshooting)
- .env được commit, các khóa trong lịch sử git, quét mọi commit: L25/docs/en.md:19, 47
- Rút dữ liệu DNS, pod có thể đến bất kỳ host nào, egress + resolver: L25/docs/en.md:23, 77-79
- SSN được chuyển tiếp không mask: L25/docs/en.md:21, 59
- signature mismatch 401: SWI/solution/main.go:76, 251, SWI/README.md:41
- timestamp outside acceptance window, dấu thời gian Unix hiện tại: SWI/solution/main.go:69, SWI/README.md:41
- 409 cùng ID body khác: SWI/solution/main.go:24, 258
- chuỗi lỗi serve, 16 byte WEBHOOK_SECRET: SWI/solution/main.go:358-359, SWI/README.md:31

## Q&A (qa)
- thông tin xác thực CI/CD tương đương production: L25/docs/en.md:97
- Type I khởi đầu, Type II gate: L26/docs/en.md:67
- 202 nghĩa là được chấp nhận bền vững: SWI/README.md:41
- Nghiêm ngặt nhất là EU AI Act: R24/docs/en.md:80
- GPAI rủi ro hệ thống >1e25 FLOP: R24/docs/en.md:29
