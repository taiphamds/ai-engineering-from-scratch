---
id: security-compliance
title: Secrets, Audit Logs and Compliance
code: AU
subtitle: Các khóa được vault hỗ trợ, làm sạch PII, các log kiểm toán, webhook được ký, các biện pháp kiểm soát framework và các mốc luật AI.
hue: 140
sources: phases/17-infrastructure-and-production/25-security-secrets-audit, phases/17-infrastructure-and-production/26-compliance-frameworks, phases/18-ethics-safety-alignment/24-regulatory-frameworks-eu-us-uk-korea, projects/signed-webhook-inbox
source_hash: 67e98f82b081e529
---

## Run the labs
type: task-table
from: phases/17-infrastructure-and-production/25-security-secrets-audit/docs/en.md, phases/17-infrastructure-and-production/26-compliance-frameworks/docs/en.md, phases/18-ethics-safety-alignment/24-regulatory-frameworks-eu-us-uk-korea/code/main.py, projects/signed-webhook-inbox/README.md

| Tác vụ | Mã |
|---|---|
| Bộ làm sạch PII và log kiểm toán, bài học 25 | `code/main.py` |
| Bản đồ kiểm soát và profile, bài học 26 | `code/main.py` |
| Dòng thời gian quy định AI, phase 18 | `python3 code/main.py` |
| Demo webhook: 202, 200, 401 | `go run . --mode demo` |
| Build hộp thư đến webhook | `go build -o /tmp/webhook-inbox .` |

## Gateway pulls keys from vault
type: architecture
from: phases/17-infrastructure-and-production/25-security-secrets-audit/docs/en.md

```arch
node | app | 1,1 | App | no provider key | client
node | gw | 2,1 | AI gateway | IAM role, guardrails | process
node | vault | 2,2 | Vault | OPENAI_API_KEY | store
node | egress | 3,1 | Egress whitelist | allowlist-only DNS | process
node | prov | 4,1 | Model provider | api.openai.com | model
node | audit | 3,2 | Audit log | immutable, per call | store
edge | app | gw | request
edge | gw | vault | pull at request time
edge | gw | egress | scrubbed prompt
edge | egress | prov | allowed host only
edge | gw | audit | append
```

## Security numbers
type: defaults
from: phases/17-infrastructure-and-production/25-security-secrets-audit/docs/en.md, projects/signed-webhook-inbox/solution/main.go, projects/signed-webhook-inbox/README.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Luân phiên khóa | ≤ 90 ngày | Các khóa, root token vault, thông tin xác thực CI/CD |
| Tuổi thọ token | giờ | Các token tồn tại ngắn, không phải ngày |
| Lưu giữ kiểm toán, SOC 2 | 1 năm | Lưu giữ theo quy định |
| Lưu giữ kiểm toán, HIPAA | 6 năm | Lưu giữ theo quy định |
| Lệch đồng hồ webhook | `5*time.Minute` | Cả hai phía thời điểm hiện tại |
| Kích thước body webhook | 1..65536 byte | Đọc trước bất kỳ giải mã nào |
| Bí mật webhook | WEBHOOK_SECRET | Ít nhất 16 byte |
| `--seconds` | 60 | Tuổi thọ bộ nhận, 1..600 |

## Audit log entry
type: annotated-code
lang: python
from: phases/17-infrastructure-and-production/25-security-secrets-audit/code/main.py

```python
entry = AuditEntry(
    timestamp=datetime.utcnow().isoformat() + "Z",
    user=f"user_{i:03}",
    tenant="tenant_01",
    model="anthropic/claude-3.7-sonnet",  # model plus version
    prompt_hash=hash_short(scrubbed),  # hash, not the raw prompt
    response_hash=hash_short(response),
    input_tokens=len(scrubbed.split()),
    output_tokens=len(response.split()),
    cost_usd=0.0012,
    guardrail_trips=[],  # any guardrail trips
)
print(audit_log_call(entry))  # one JSON line per call
```

## PII scrubbing
type: concepts
from: phases/17-infrastructure-and-production/25-security-secrets-audit/docs/en.md, phases/17-infrastructure-and-production/25-security-secrets-audit/code/main.py, phases/17-infrastructure-and-production/26-compliance-frameworks/docs/en.md

- **Thứ tự**: nhận dạng thực thể, mask, tokenization nhất quán, ánh xạ ngược tùy chọn.
- **Các mẫu lab**: các regex `SSN`, `EMAIL` và `PHONE` trong `scrubber.scrub`.
- **Các token nhất quán**: cùng giá trị ánh xạ đến cùng placeholder mỗi lần.
- **Regex và NER**: regex phát hiện các mẫu cơ bản. NER phát hiện nhiều hơn. Sử dụng cả hai.
- **Khi nào**: trước lần gọi LLM. Dọn dẹp hậu xử lý không thể biện hộ.
- **Lưu trữ**: chỉ các prompt đã che giấu cộng dữ liệu thô có đồng ý chủ động chọn.
- **Guardrail đầu ra**: làm sạch regex cho các mẫu khóa API bị rò rỉ.

## Webhook receiver path
type: flow
from: projects/signed-webhook-inbox/solution/main.go, projects/signed-webhook-inbox/README.md

1. **ReadDelivery**: cần POST, một `X-Delivery-ID` hợp lệ và một `X-Timestamp` số nguyên. Nếu không 400.
2. **Verify**: từ chối một dấu thời gian ngoài cửa sổ 5 phút với 401.
3. **Verify**: so sánh `v1=` HMAC-SHA256 của dấu thời gian, ID và body với `hmac.Equal`. Nếu không 401.
4. **Accept**: ghi với fsync và một hard link nguyên tử. Một lần giao mới trả về 202.
5. **Retry**: cùng ID với cùng body trả về 200.
6. **Conflict**: cùng ID với một body khác trả về 409.
7. **Replay**: một ID `--run` rõ ràng ghi một biên nhận xử lý. Một lần phát lại thứ hai dùng lại nó.

## Webhook inbox commands
type: command-table
span: 2
from: projects/signed-webhook-inbox/README.md

| Lệnh | Chức năng |
|---|---|
| `/tmp/webhook-inbox --mode serve --dir <dir> --listen 127.0.0.1:8141 --seconds 120` | Nhận các lần giao trong 120 giây |
| `/tmp/webhook-inbox --mode sign --id delivery-1 --timestamp <unix> --body fixtures/event.json` | In ba header được ký |
| `/tmp/webhook-inbox --mode inspect --dir <dir> --id delivery-1` | Hiển thị lần giao được lưu |
| `/tmp/webhook-inbox --mode replay --dir <dir> --id delivery-1 --run review-1` | Xử lý một lần dưới ID lần chạy review-1 |

## Frameworks and their LLM duty
type: concepts
from: phases/17-infrastructure-and-production/26-compliance-frameworks/docs/en.md

- **SOC 2 Type II**: các biện pháp kiểm soát vận hành hiệu quả trong 6-12 tháng.
- **HIPAA**: không có PHI đến các dịch vụ AI bên ngoài khi không có một BAA được ký.
- **GDPR**: che giấu PII thời gian thực, các quyền chủ thể dữ liệu, các bản ghi Điều 30.
- **PCI-DSS**: cấu hình cộng các hợp đồng cho AI chạm đến thanh toán.
- **EU AI Act**: phân loại tầng rủi ro. Rủi ro cao cần đánh giá sự phù hợp và ghi log.
- **Colorado AI Act**: các đánh giá tác động và quyền kháng nghị. Có hiệu lực ngày 30 tháng Sáu, 2026.
- **ISO 42001**: quản trị AI. Nó kết hợp với ISO 27001.

## Cross-framework control map
type: command-table
from: phases/17-infrastructure-and-production/26-compliance-frameworks/code/main.py

| Lệnh | Chức năng |
|---|---|
| `access logging` | ISO 27001 A.5.15-5.18, GDPR Art. 32, HIPAA §164.312(a), SOC 2 CC6 |
| `encryption in transit` | ISO 27001 A.8.24, GDPR Art. 32, HIPAA §164.312(e) |
| `secrets management` | ISO 27001 A.8.19, PCI DSS Req. 8, SOC 2 CC6.1 |
| `audit log retention` | SOC 2 CC7, HIPAA §164.312(b), ISO 27001 A.8.15 |
| `PII redaction (inference-time)` | GDPR Art. 25, EU AI Act Art. 10, HIPAA §164.514 |
| `impact assessment` | Colorado AI Act SB24-205, EU AI Act Art. 27 |
| `BAA signed` | HIPAA §164.504(e) |

## EU AI Act dates and fines
type: concepts
from: phases/18-ethics-safety-alignment/24-regulatory-frameworks-eu-us-uk-korea/docs/en.md, phases/17-infrastructure-and-production/26-compliance-frameworks/docs/en.md

- **1 tháng Tám 2024**: có hiệu lực.
- **2 tháng Hai 2025**: các thực hành bị cấm và hiểu biết AI áp dụng.
- **2 tháng Tám 2025**: các nghĩa vụ GPAI và quản trị áp dụng.
- **2 tháng Tám 2026**: áp dụng đầy đủ, minh bạch Điều 50, các hình phạt.
- **2 tháng Tám 2027**: GPAI hiện có và các hệ thống rủi ro cao nhúng.
- **Art. 99(4)**: lên đến €15M hoặc 3% cho các nghĩa vụ rủi ro cao.
- **Art. 99(3)**: lên đến €35M hoặc 7% cho các thực hành bị cấm.

## Four jurisdictions
type: comparison
from: phases/18-ethics-safety-alignment/24-regulatory-frameworks-eu-us-uk-korea/docs/en.md

| Yếu tố | EU | US | UK | Hàn Quốc |
|---|---|---|---|---|
| Định hướng | Nghiêm ngặt, phân tầng rủi ro | Ưu tiên đổi mới | Tập trung bảo mật hẹp | MSIT dẫn dắt |
| Cơ quan | AI Office | CAISI thuộc NIST | AI Security Institute | AISI thuộc MSIT |
| Mốc chính | Có hiệu lực tháng Tám 2024 | Đổi tên tháng Sáu 2025 | Đổi tên tháng Hai 2025 | Có hiệu lực tháng Một 2026 |
| Nghĩa vụ cốt lõi | Các tầng rủi ro, ghi log | Hỗ trợ tiêu chuẩn | Bảo mật tiên phong | Đại diện địa phương |

## Troubleshooting
type: troubleshooting
from: phases/17-infrastructure-and-production/25-security-secrets-audit/docs/en.md, projects/signed-webhook-inbox/solution/main.go, projects/signed-webhook-inbox/README.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Các khóa từ một `.env` đã xóa vẫn rò rỉ | Các khóa ở lại trong lịch sử git | Luân phiên các khóa. Quét mọi commit |
| Dữ liệu rời đi qua một lần tra DNS | Pod LLM có thể đến bất kỳ host nào | Danh sách trắng egress, resolver chỉ danh sách cho phép |
| SSN đến provider | Không mask trước chuyển tiếp | Làm sạch PII trước khi prompt rời đi |
| 401 `signature mismatch` | Các byte body thay đổi | Gửi chính xác các byte file |
| 401 `timestamp outside acceptance window` | Dấu thời gian cũ hoặc tương lai | Ký với dấu thời gian Unix hiện tại |
| 409 trên một ID lần giao đã biết | Cùng ID, body khác | Sử dụng một ID lần giao mới |
| `--dir, 16-byte key env and seconds 1..600 required` | Khóa ngắn hoặc không có thư mục hộp thư đến | Đặt một WEBHOOK_SECRET 16 byte và `--dir` |

## Q&A
type: qa
from: phases/17-infrastructure-and-production/25-security-secrets-audit/docs/en.md, phases/17-infrastructure-and-production/26-compliance-frameworks/docs/en.md, phases/18-ethics-safety-alignment/24-regulatory-frameworks-eu-us-uk-korea/docs/en.md, projects/signed-webhook-inbox/README.md

- **Bạn xử lý thông tin xác thực CI/CD thế nào?** Như tương đương production. Lưu trong vault. Giới hạn phạm vi hẹp. Luân phiên mạnh tay.
- **Type I hay Type II?** Type II. Type I là một khởi đầu. Type II là gate.
- **Một 202 có nghĩa là hành động đã chạy không?** Không. Các byte đã xác thực đã được chấp nhận bền vững.
- **Các quy tắc nào ràng buộc xuyên khu vực pháp lý?** Nghiêm ngặt nhất, thường là EU AI Act trong năm 2026.
- **Điều gì làm GPAI thành rủi ro hệ thống?** Tính toán huấn luyện trên 1e25 FLOP.
