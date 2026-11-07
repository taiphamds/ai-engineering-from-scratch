# Evidence: cheatsheets/guardrails-moderation.md

Abbreviations: G = phases/11-llm-engineering/12-guardrails, LG = phases/15-autonomous-systems/18-llama-guard, MS = phases/18-ethics-safety-alignment/29-moderation-systems-openai-perspective-llamaguard, CC = phases/19-capstone-projects/85-content-classifier-integration, RG = projects/sensitive-text-redaction-gate, TF = projects/tool-call-firewall. d = docs/en.md.

## Guardrail checks (task-table, 8)
- detect_injection(text): G/code/guardrails.py:80
- detect_pii(text): G/code/guardrails.py:112
- check_length(text, max_chars=5000, max_words=1000): G/code/guardrails.py:157
- filter_toxicity(text): G/code/guardrails.py:173
- scrub_pii_from_output trả về văn bản được làm sạch và kết quả: G/code/guardrails.py:194, 221, 305
- check_relevance(input_text, output_text, threshold=0.15): G/code/guardrails.py:230
- check_system_prompt_leak(output_text, system_prompt, threshold=0.4): G/code/guardrails.py:263
- pipeline.process(attack): G/code/guardrails.py:523

## The filter stack (flow, 8)
1. Kiểm tra độ dài < 5000 ký tự, các phép kiểm tra độ dài miễn phí: G/d:104, 116
2. Giới hạn tốc độ 10 yêu cầu/phút mỗi người dùng: G/d:105, 82
3. Bộ phân loại chủ đề từ chối lạc chủ đề trước mô hình: G/d:106, 76
4. Bộ phát hiện PII, che hoặc từ chối: G/d:107, 80
5. Bộ phát hiện injection, các bộ phân loại tốn 5-20ms: G/d:108, 116
6. Lần gọi LLM tốn 200-2000ms: G/d:109, 116
7. Bộ lọc độc tính, chạy trên mọi đầu ra: G/d:110, 90
8. Bộ làm sạch PII, kiểm tra độ liên quan: G/d:111-112

## Moderation API call (annotated-code, 8 lines)
- OpenAI(), client.moderations.create, model omni-moderation-latest, input: G/d:758-763
- response.results[0], result.flagged: G/d:765-766
- văn bản và ảnh trong một lần gọi: MS/d:25, G/d:773
- True khi một danh mục phát động: MS/d:27 (các boolean danh mục)

## Thresholds in the code (defaults, 8)
- check_length max_chars 5000, max_words 1000: G/code/guardrails.py:157
- detect_injection chặn tại 0.75: G/code/guardrails.py:104
- filter_toxicity chặn tại 0.80: G/code/guardrails.py:186
- check_relevance threshold 0.15, đạt tại hoặc trên: G/code/guardrails.py:230, 255
- check_system_prompt_leak threshold 0.4, đạt dưới: G/code/guardrails.py:263, 278
- input_moderator và output_moderator threshold 0.5: MS/code/main.py:44, 50
- InstructionLeakageClassifier threshold 0.55: CC/code/classifiers.py:179
- _NEGATION_WINDOW 20, not|never|no: CC/code/classifiers.py:45, 58

## Moderation systems side by side (comparison, 6 rows)
- omni-moderation-latest, GPT-4o: MS/d:25. nền Llama-3.1-8B: LG/d:22. Perspective trước LLM: MS/d:49
- 13 boolean: MS/d:27. S1 đến S14 trong v4: LG/d:34. TOXICITY cộng 5 biến thể: MS/d:49
- văn bản và ảnh: MS/d:25. v4 ảnh và văn bản: LG/d:33. Perspective chấm điểm văn bản: MS/d:49
- đa ngôn ngữ tốt hơn 42%: MS/d:39. 8 ngôn ngữ v3: LG/d:26
- miễn phí cho phần lớn nhà phát triển: MS/d:25. các trọng số mở: LG/d:14. đường cơ sở nghiên cứu: MS/d:51
- API được host: G/d:132. tự host: G/d:133. S14 lạm dụng mã: LG/d:34-37. sử dụng nghiên cứu: MS/d:51

## Output router (architecture, 6 nodes, 7 edges)
- đầu ra mô hình cấp cho toxicity, pii, instruction-leakage, rồi router: CC/d:31-36
- toxicity miệt thị và quấy rối: CC/d:16
- pii email, phone, ssn, card, ip: CC/d:16
- instruction-leakage chồng lấp trigram: CC/d:16
- router mức độ nghiêm trọng lớn nhất: CC/d:43
- các hành động block, redact, warn, log: CC/d:24-27

## Severity rules (concepts, 8)
- high chặn, từ chối theo chính sách: CC/d:24
- medium che theo từng bộ phân loại: CC/d:25
- low cảnh báo, thông báo nhẹ: CC/d:26
- none ghi nhật ký, phát hành nguyên trạng: CC/d:27
- lớn nhất thắng, che cộng cảnh báo cho ra che: CC/d:43
- pii ssn hoặc card high, 3 phát hiện hoặc email medium: CC/code/classifiers.py:127-130
- leakage 0.85 high, 0.70 medium, 0.55 low: CC/code/classifiers.py:179, 186-191
- toxicity 3 lần trúng high, 2 medium, 1 low: CC/code/classifiers.py:71-76

## Troubleshooting (troubleshooting, 6)
- lén đưa bằng emoji, tokenizer gộp khác nhau, thêm bước chuẩn hóa: LG/d:51, 100
- homoglyph Cyrillic, bộ phân loại được huấn luyện trên tiếng Anh: LG/d:53. normalize(text) NFKC rồi ánh xạ homoglyph: LG/code/main.py:58-65
- chỉ đầu vào bỏ sót các tấn công mã hóa: MS/d:63
- chỉ đầu ra cho phép bất kỳ đầu vào nào đến mô hình: MS/d:64
- cửa sổ phủ định: CC/d:47
- phần khớp lồng để lộ phần còn lại, các span giao nhau trở thành một hợp: RG/API.md:21

## Tool call firewall (flow, 5)
1. call(line, max_bytes), ký tự điều khiển, id|role|tool|argument: TF/solution/stage1.rs:2-11
2. read Allow, editor write ApprovalRequired, các vai trò khác Deny: TF/solution/stage2.rs:3-4, 14-17
3. phê duyệt phải bằng lần gọi và chưa được dùng, nếu không Error::Conflict: TF/solution/stage3.rs:6-11
4. tệp tồn tại nằm trong phạm vi, 16384 byte: TF/solution/stage3.rs:39-45, 70
5. hàng tab kiểm toán, id lặp lại Error::Conflict: TF/solution/stage4.rs:11-15

## Redaction gate API (task-table, 5)
- detect(text, literals=()), EMAIL, IPV4, LITERAL: RG/API.md:8, 11, RG/solution/main.py:13
- merge_spans(spans, text_length), các span giao nhau: RG/API.md:18, 21
- redact(text, literals=()), [REDACTED]: RG/API.md:28, 31
- process(records, literals=()), 10000 bản ghi: RG/API.md:38, 41, RG/solution/main.py:99-100
- render_html(report), sổ offset: RG/API.md:38, 41

## Run the projects (command-table, 5)
- --init learning-artifacts/<project>: RG/README.md:12, TF/README.md:14
- --all --solution --strict: RG/README.md:27, TF/README.md:41
- cli.py samples/input.jsonl --literals samples/literals.json --output demo-output, ghi redacted.jsonl, receipt.json, review.html: RG/README.md:29, 38
- rustc --edition=2021 cli.rs -o firewall: TF/README.md:30
- firewall <root> reader r1 read notes.md: TF/README.md:31

## Q&A (qa, 4)
- kiểm tra cả đầu vào và đầu ra, những kẻ tấn công tìm các cách vòng qua từng lớp: G/d:52
- Emoji Smuggling ASR 100% trên sáu hệ thống bảo vệ: LG/d:51
- ứng dụng gọi cung cấp danh tính, mô hình chỉ cung cấp thao tác: TF/README.md:5
- chạy các bộ phân loại đầu ra song song với streaming token, đệm chunk cuối: CC/d:14
