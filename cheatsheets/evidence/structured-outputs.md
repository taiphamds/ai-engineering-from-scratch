# Evidence: cheatsheets/structured-outputs.md

Abbreviations: CD = phases/05-nlp-foundations-to-advanced/20-structured-outputs-constrained-decoding, SO = phases/11-llm-engineering/03-structured-outputs, TP = phases/13-tools-and-protocols/04-structured-output, PJ = projects/json-schema-output-guard. d = docs/en.md, c = code/main.py, M = PJ/solution/main.ts, CLI = PJ/solution/cli.ts, S4 = PJ/stages/04-bounded-repair/docs/en.md.

## Output guard pipeline (architecture, 7 nodes, 8 edges)
- callback generate(feedback, attempt): M:206-207, PJ/README.md:44
- parseJSON với giới hạn 100_000 byte: M:114-117
- preflight checkSchema, độ sâu > 32 bị từ chối: M:45-52, 193, 213
- validate trả về Issue[] với các đường dẫn: M:118-125, 129-130
- accepted với value và trace: M:220
- repair với ngân sách maxAttempts: M:206-219
- exhausted sau lần thử bị từ chối cuối cùng: M:222, S4:7
- Issue[] được cấp lại cho generate: M:217-218, S4:7

## One constrained decoding step (flow, 5 steps)
1. vector logit trên ~100k token: CD/d:28
2. fsm.valid_tokens(state, tokenizer), đường chấp nhận: CD/d:78, 86
3. mask_logits đặt các giá trị khác thành float("-inf"): CD/d:66-70, CD/c:51-52
4. softmax đặt khối xác suất trên các token hợp lệ, lấy mẫu: CD/d:28, 80, CD/c:71-72
5. fsm.transition(state, tok), lặp cho đến fsm.is_accept(state): CD/d:76, 82

## Run the output guard project (command-table, 4 rows)
- --init, bộ khởi đầu mới thất bại: PJ/README.md:9, 12
- --stage 1 --path ... --strict, các giai đoạn 1 đến 4: PJ/README.md:13, 48-53, S4:34
- --all --solution --strict: PJ/README.md:31
- node cli.ts --schema samples/schema.json --attempts samples/attempts.json --output guard.json --html guard.html: PJ/README.md:21, 33; lần thử 1 bị từ chối tại $/confidence: PJ/README.md:38, đầu ra của lệnh chạy trong PJ/solution
- <ws> = learning-artifacts/json-schema-output-guard: PJ/README.md:12, 20

## Tasks in code (task-table, 8 rows)
- outlines.generate.json(model, Review): CD/d:102-103
- instructor.from_anthropic(Anthropic()): CD/d:126
- client.beta.chat.completions.parse(... response_format=Product): SO/d:441-447
- validate_schema(data, schema) trả về các lỗi: SO/d:149-152
- extract_with_retry(text, schema, max_retries=3): SO/d:345
- process_model_output(raw, INVOICE_SCHEMA): TP/c:125, 188
- guard(raw, schema) trả về ok, value, issues: M:189-205
- repair(generate, schema, maxAttempts): M:206-210, PJ/API.md:3

## Questions (qa, 5 bullets)
- từ chối không thử lại, từ chối có kiểu: TP/d:115
- thường nhanh hơn, các token bị buộc được bỏ qua: CD/d:39
- 3B với ngữ pháp đánh bại 70B với prompting: TP/d:102
- chấp nhận không thiết lập tính đúng đắn thực tế: PJ/README.md:46
- checkSchema trước generate, không tiêu ngân sách provider: S4:27

## Tips (tips, 7 bullets)
- Outlines cho cục bộ phẳng, XGrammar hoặc llguidance cho đệ quy: CD/d:172-173
- vLLM guided_json, guided_regex, guided_choice: CD/d:34, 174
- tool use khi mô hình phải chọn giữa các schema: SO/d:120
- phản hồi Issue[] có cấu trúc: PJ/README.md:44, S4:7
- trace giữ mọi lần thử: S4:7
- $ref, format và các combinator bị từ chối: PJ/README.md:46
- đường dẫn <ws>: PJ/README.md:12

## Pydantic schema with Instructor (annotated-code, 12 lines)
- Invoice với vendor, total_usd Field(ge=0), line_items: CD/d:120-123
- instructor.from_anthropic(Anthropic()): CD/d:126
- client.messages.create(model="claude-opus-4-7", max_tokens=1024, response_model=Invoice, messages=...): CD/d:127-132
- thử lại khi xác thực thất bại, mặc định 3: CD/d:135

## Bounded repair in TypeScript (annotated-code, 10 lines)
- schema với answer minLength 1, confidence 0..1, required, additionalProperties false: M:228-236
- vấn đề thuộc tính chưa biết khi additionalProperties là false: M:183-184
- repair(async (_, i) => outputs[i - 1], schema), trả về status và trace: M:243, 220-222

## Control levels (concepts, 8 bullets)
- Dựa trên prompt ~90%: SO/d:42, 53
- Chế độ JSON JSON hợp lệ, không đảm bảo schema: SO/d:55
- Chế độ schema native trong mọi provider lớn: SO/d:57
- Giải mã có ràng buộc hợp lệ 100% theo cách xây dựng: CD/d:20, SO/d:59
- Instructor không sửa các logit, thử lại: CD/d:35, 135
- Outlines FSM, các schema đệ quy cần làm phẳng: CD/d:32
- XGrammar / llguidance CFG, JSON Schema đệ quy: CD/d:33
- các quy tắc chế độ strict: required, additionalProperties false, không $ref: TP/d:51

## Defaults and numbers (defaults, 8 rows)
- max_retries 3: SO/d:345
- Các lần thử lại Instructor mặc định 3: CD/d:135
- thử lại tối đa 3x, vượt ba là một schema không hợp lệ: TP/d:95, 98
- maxAttempts 3, ngân sách 1..10: M:209, 211-212
- giới hạn độ sâu 32: M:47, 125
- giới hạn đầu ra 100_000 byte trước JSON.parse: M:115-116
- mã thoát 2 khi không ok hoặc không accepted: CLI:51-55
- prompt cho JSON 85 đến 95 phần trăm: TP/d:21

## Troubleshooting (troubleshooting, 8 rows)
- answer trước reasoning, reasoning trước: CD/d:43-53, 161
- ngữ pháp quá nghiêm ngặt, ngày bịa, cho phép null hoặc sentinel: CD/d:160
- enum khổng lồ 10,000 lựa chọn, truy xuất top-k: CD/d:159
- các schema đệ quy, XGrammar hoặc llguidance: CD/d:158
- chế độ JSON không có schema: CD/d:162
- chế độ strict 400 tại thời điểm yêu cầu: TP/d:51
- các giá trị ảo giác, schema không thể phát hiện: SO/d:126
- bỏ trường tùy chọn, làm bắt buộc, buộc null: SO/d:134

## Abbreviations (glossary, 8 bullets)
- FSM tra cứu O(1): CD/d:213
- CFG xử lý đệ quy: CD/d:214
- Bộ xử lý logit (logits, state) -> masked_logits: CD/d:212
- Giải mã có hướng dẫn trong máy chủ suy luận: CD/d:216
- Từ chối kết quả có kiểu: TP/d:141
- Lỗi phân tích không thể dưới strict: TP/d:142
- Vi phạm schema: TP/d:143
- Issue { path: string; message: string }: M:31
