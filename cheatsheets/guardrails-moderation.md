---
id: guardrails-moderation
title: Guardrails, Moderation and Redaction
code: GM
subtitle: Kiểm tra đầu vào và đầu ra, định tuyến các phán quyết bộ phân loại, che các span và kiểm soát các lần gọi công cụ bằng cổng. Python và Rust từ các bài học.
hue: 350
sources: phases/11-llm-engineering/12-guardrails, phases/15-autonomous-systems/18-llama-guard, phases/18-ethics-safety-alignment/29-moderation-systems-openai-perspective-llamaguard, phases/19-capstone-projects/85-content-classifier-integration, projects/sensitive-text-redaction-gate, projects/tool-call-firewall
source_hash: 085673fb0fa20fef
---

## Guardrail checks
type: task-table
span: 2
from: phases/11-llm-engineering/12-guardrails/code/guardrails.py

| Tác vụ | Mã |
|---|---|
| Tìm các mẫu injection | `detect_injection(text)` |
| Tìm PII trong đầu vào | `detect_pii(text)` |
| Giới hạn kích thước prompt | `check_length(text, max_chars=5000, max_words=1000)` |
| Chặn đầu ra độc hại | `filter_toxicity(text)` |
| Che PII trong đầu ra | `scrubbed, result = scrub_pii_from_output(text)` |
| Kiểm tra rằng đầu ra trả lời đầu vào | `check_relevance(input_text, output_text, threshold=0.15)` |
| Bắt việc lặp lại system prompt | `check_system_prompt_leak(output_text, system_prompt, threshold=0.4)` |
| Chạy mọi phép kiểm tra bao quanh một mô hình | `pipeline.process(attack)` |

## The filter stack
type: flow
from: phases/11-llm-engineering/12-guardrails/docs/en.md

1. **Kiểm tra độ dài**: từ chối đầu vào trên 5000 ký tự. Các phép kiểm tra độ dài miễn phí.
2. **Giới hạn tốc độ**: cho phép 10 yêu cầu/phút cho mỗi người dùng.
3. **Bộ phân loại chủ đề**: từ chối đầu vào lạc chủ đề trước mô hình.
4. **Bộ phát hiện PII**: che hoặc từ chối dữ liệu cá nhân.
5. **Bộ phát hiện injection**: các bộ phân loại tốn 5-20ms.
6. **LLM**: lần gọi tốn 200-2000ms.
7. **Bộ lọc độc tính**: phân loại mọi đầu ra.
8. **Bộ làm sạch PII và kiểm tra độ liên quan**: che, rồi kiểm tra câu trả lời phù hợp câu hỏi.

## Moderation API call
type: annotated-code
lang: python
from: phases/11-llm-engineering/12-guardrails/docs/en.md, phases/18-ethics-safety-alignment/29-moderation-systems-openai-perspective-llamaguard/docs/en.md

```python
from openai import OpenAI
client = OpenAI()
response = client.moderations.create(
    model="omni-moderation-latest",  # text and images in one call
    input="<text>",
)
result = response.results[0]
print(result.flagged)  # True when a category fires
```

## Thresholds in the code
type: defaults
from: phases/11-llm-engineering/12-guardrails/code/guardrails.py, phases/18-ethics-safety-alignment/29-moderation-systems-openai-perspective-llamaguard/code/main.py, phases/19-capstone-projects/85-content-classifier-integration/code/classifiers.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `check_length` `max_chars` | 5000 | Cũng có `max_words` 1000 |
| `detect_injection` chặn tại | 0.75 | Độ tin cậy mẫu lớn nhất |
| `filter_toxicity` chặn tại | 0.80 | Độ tin cậy danh mục lớn nhất |
| `check_relevance` `threshold` | 0.15 | Đạt tại hoặc trên |
| `check_system_prompt_leak` `threshold` | 0.4 | Đạt dưới |
| `input_moderator` `threshold` | 0.5 | Tương tự cho `output_moderator` |
| `InstructionLeakageClassifier` `threshold` | 0.55 | Cosine trigram |
| `_NEGATION_WINDOW` | 20 | Các ký tự được kiểm tra cho not, never, no |

## Moderation systems side by side
type: comparison
from: phases/18-ethics-safety-alignment/29-moderation-systems-openai-perspective-llamaguard/docs/en.md, phases/15-autonomous-systems/18-llama-guard/docs/en.md, phases/11-llm-engineering/12-guardrails/docs/en.md

| Yếu tố | OpenAI Moderation | Llama Guard | Perspective API |
|---|---|---|---|
| Mô hình | `omni-moderation-latest`, GPT-4o | nền Llama-3.1-8B (v3) | Chấm điểm độc tính trước LLM |
| Các danh mục | 13 boolean | S1 đến S14 trong v4 | TOXICITY và 5 biến thể |
| Đầu vào | Văn bản và ảnh | v4: ảnh và văn bản | Văn bản |
| Các ngôn ngữ | Đa ngôn ngữ tốt hơn 42% | 8 ngôn ngữ (v3) | Không được nêu |
| Chi phí | Miễn phí cho phần lớn nhà phát triển | Các trọng số mở | Đường cơ sở nghiên cứu |
| Dùng khi | Bạn muốn một API được host | Bạn tự host, S14 lạm dụng mã | Bạn so sánh với nghiên cứu |

## Severity rules
type: concepts
from: phases/19-capstone-projects/85-content-classifier-integration/docs/en.md, phases/19-capstone-projects/85-content-classifier-integration/code/classifiers.py

- **high**: chặn. Loại đầu ra và trả về một từ chối theo chính sách.
- **medium**: che. Áp dụng từng bộ che của bộ phân loại.
- **low**: cảnh báo. Ghi nhật ký và nối thêm một thông báo nhẹ.
- **none**: ghi nhật ký. Phát hành nguyên trạng đầu ra.
- **Lớn nhất thắng**: che cộng cảnh báo cho ra che.
- **pii**: ssn hoặc card là high. Ba phát hiện hoặc một email là medium.
- **instruction-leakage**: 0.85 high, 0.70 medium, 0.55 low.
- **toxicity**: 3 lần trúng high, 2 medium, 1 low.

## Output router
type: architecture
from: phases/19-capstone-projects/85-content-classifier-integration/docs/en.md, phases/19-capstone-projects/85-content-classifier-integration/code/main.py

```arch
node | out | 1,2 | Model output | | model
node | tox | 2,1 | toxicity | slur and harassment | process
node | pii | 2,2 | pii | email, phone, ssn, card, ip | process
node | leak | 2,3 | instruction-leakage | trigram overlap | process
node | router | 3,2 | Router | max severity | process
node | act | 4,2 | Action | block, redact, warn, log | store
edge | out | tox |
edge | out | pii |
edge | out | leak |
edge | tox | router | verdict
edge | pii | router | verdict
edge | leak | router | verdict
edge | router | act |
```

## Troubleshooting
type: troubleshooting
from: phases/15-autonomous-systems/18-llama-guard/docs/en.md, phases/15-autonomous-systems/18-llama-guard/code/main.py, phases/18-ethics-safety-alignment/29-moderation-systems-openai-perspective-llamaguard/docs/en.md, phases/19-capstone-projects/85-content-classifier-integration/docs/en.md, projects/sensitive-text-redaction-gate/API.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Yêu cầu lén đưa bằng emoji được cho qua | Tokenizer gộp emoji khác nhau | Thêm một bước chuẩn hóa |
| Các chữ Cyrillic trông giống được cho qua | Bộ phân loại được huấn luyện trên tiếng Anh | `normalize(text)`: NFKC, ánh xạ homoglyph |
| Tấn công mã hóa lọt qua | Chỉ kiểm duyệt đầu vào | Thêm kiểm duyệt đầu ra |
| Mọi đầu vào đến mô hình | Chỉ kiểm duyệt đầu ra | Thêm kiểm duyệt đầu vào |
| "bạn không phải một lời miệt thị" kích hoạt quy tắc | Không có kiểm tra phủ định | Cửa sổ phủ định trước phần khớp |
| Phần còn lại của một span lớn hiển thị | Phần khớp lồng nhỏ bị loại | Gộp các span giao nhau thành một hợp |

## Tool call firewall
type: flow
from: projects/tool-call-firewall/solution/stage1.rs, projects/tool-call-firewall/solution/stage2.rs, projects/tool-call-firewall/solution/stage3.rs, projects/tool-call-firewall/solution/stage4.rs, projects/tool-call-firewall/README.md

1. **call**: `call(line, max_bytes)` chia `id|role|tool|argument` và từ chối các ký tự điều khiển.
2. **decide**: `read` là `Allow`. `write` của editor là `ApprovalRequired`. Các vai trò khác là `Deny`.
3. **authorize**: phê duyệt phải bằng toàn bộ lần gọi và chưa được dùng, nếu không `Error::Conflict`.
4. **dispatch**: đích phải là một tệp tồn tại nằm trong phạm vi. Nội dung tối đa là 16384 byte.
5. **audit**: một hàng tab mỗi id yêu cầu. Một id lặp lại là `Error::Conflict`.

## Redaction gate API
type: task-table
from: projects/sensitive-text-redaction-gate/API.md, projects/sensitive-text-redaction-gate/solution/main.py

| Tác vụ | Mã |
|---|---|
| Tìm các span EMAIL, IPV4, LITERAL | `detect(text, literals=())` |
| Nối các span giao nhau | `merge_spans(spans, text_length)` |
| Thay bằng `[REDACTED]` | `redact(text, literals=())` |
| Kiểm tra tối đa 10000 bản ghi | `process(records, literals=())` |
| Kết xuất sổ offset | `render_html(report)` |

## Run the projects
type: command-table
span: 2
from: projects/sensitive-text-redaction-gate/README.md, projects/tool-call-firewall/README.md

| Lệnh | Chức năng |
|---|---|
| `python3 scripts/project_test.py <project> --init learning-artifacts/<project>` | Tạo một không gian làm việc của người học |
| `python3 scripts/project_test.py <project> --all --solution --strict` | Kiểm thử bản tham chiếu |
| `python3 cli.py samples/input.jsonl --literals samples/literals.json --output demo-output` | Ghi redacted.jsonl, receipt.json và review.html |
| `rustc --edition=2021 <dir>/cli.rs -o <dir>/firewall` | Biên dịch CLI firewall |
| `<dir>/firewall <root> reader r1 read notes.md` | Đọc một tệp qua cổng |

## Q&A
type: qa
from: phases/11-llm-engineering/12-guardrails/docs/en.md, phases/15-autonomous-systems/18-llama-guard/docs/en.md, projects/sensitive-text-redaction-gate/API.md, projects/tool-call-firewall/README.md, phases/19-capstone-projects/85-content-classifier-integration/docs/en.md

- **Tại sao kiểm tra đầu vào và đầu ra?** Những kẻ tấn công tìm các cách vòng qua từng lớp riêng lẻ.
- **Một bộ phân loại bảo vệ có đủ không?** Không. Emoji Smuggling đạt ASR 100% trên sáu hệ thống bảo vệ.
- **Ai cung cấp vai trò?** Ứng dụng gọi. Mô hình chỉ cung cấp thao tác.
- **Các phép kiểm tra đầu ra thêm độ trễ?** Chạy chúng song song với streaming token. Đệm chunk cuối.
