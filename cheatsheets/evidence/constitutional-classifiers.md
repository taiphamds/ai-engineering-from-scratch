# Evidence: cheatsheets/constitutional-classifiers.md

Abbreviations: C17 = phases/15-autonomous-systems/17-constitutional-ai, G18 = phases/15-autonomous-systems/18-llama-guard, R05 = phases/18-ethics-safety-alignment/05-constitutional-ai-rlaif, E86 = phases/19-capstone-projects/86-constitutional-rules-engine. d = docs/en.md, c = code/main.py.

## CAI training, two phases (flow, 6 steps)
1. mô hình SFT hữu ích nhưng chưa vô hại trả lời prompt red-team: R05/d:27
2. phê bình theo nguyên tắc được lấy mẫu: R05/d:27, C17/d:52
3. sửa đổi, phản hồi đã sửa là mục tiêu SFT: R05/d:27, C17/d:53
4. sinh các cặp completion: R05/d:33
5. mô hình phản hồi chấm từng cái theo nguyên tắc được lấy mẫu: R05/d:33, 108
6. mô hình phần thưởng trên ưu tiên AI, PPO theo nó: R05/d:33

## Layered defense (architecture, 7 nodes, 6 edges)
- Lượt người dùng, rail đầu vào phân loại-và-chặn nó: G18/d:42
- Rail đầu vào, Llama Guard và NeMo: G18/d:42, 45
- Trọng số mô hình huấn luyện bằng Constitutional AI: G18/d:79
- Rail đầu ra, cổng bộ phân loại: R05/d:61, 106; G18/d:43
- Bộ máy quy tắc trên hiến pháp YAML: E86/d:14
- Bộ sửa, chỉnh sửa cục bộ mỗi quy tắc: E86/d:16, 50
- Phán quyết, được chấp nhận hoặc chuyển lên: E86/d:26
- bản nháp đến bộ máy quy tắc đến vi phạm đến bộ sửa đến lượt thứ 2: E86/d:21-27

## Three layers side by side (comparison, 6 rows)
- tác động lên: trọng số ưu tiên C17/d:80. mọi yêu cầu và phản hồi G18/d:12. đầu ra ứng viên E86/d:14
- tín hiệu: nguyên tắc, phê bình, RLAIF R05/d:27, 33. phân loại S1-S14 G18/d:29, 34. vị từ E86/d:46
- kết quả: từ chối theo nguyên tắc C17/d:56. chặn, gắn cờ, định tuyến G18/d:29, 64. Vi phạm mỗi quy tắc cộng bộ sửa E86/d:14-16
- thắng trên: tương tự gần C17/d:62. từ chối mặc định nhanh G18/d:63. ràng buộc hợp đồng E86/d:12
- bỏ sót: mơ hồ nguyên tắc, trôi C17/d:66, 68. buôn lậu emoji, homoglyph, diễn đạt lại G18/d:70, 73. viết lại cấu trúc E86/d:50
- ví dụ: Claude Constitution C17/d:3. Llama Guard 3, NeMo Guardrails G18/d:3. rules.yml E86/d:60

## Tiers and zones (concepts, 7)
- Tầng 1 an toàn và hỗ trợ giám sát con người: C17/d:22
- Tầng 2 đạo đức, ưu tiên hơn hướng dẫn: C17/d:23
- Tầng 3 hướng dẫn Anthropic: C17/d:24
- Tầng 4 tính hữu ích, thấp nhất: C17/d:25
- danh sách mã hóa cứng, không ghi đè bởi người vận hành hoặc người dùng: C17/d:32-37
- mặc định mã hóa mềm trong giới hạn được khai báo: C17/d:40-45
- Thứ tự R05 thảm họa, hướng dẫn, đạo đức, hữu ích, từ trên xuống: R05/d:51-55

## Numbers to know (concepts, 8)
- 79 trang, CC0, tháng Một 2026: C17/d:3
- 16 nguyên tắc: R05/d:29
- ~1,000 người trả lời US, đồng thuận ~50%: C17/d:72
- 23.7% v1, ~1% v2: R05/d:61
- Llama-3.1-8B, phân loại 13 mối nguy, 8 ngôn ngữ: G18/d:22-26
- 1B-INT4 >30 tok/s trên CPU di động: G18/d:27
- S1-S14, S14 Code Interpreter Abuse: G18/d:34
- Emoji Smuggling ASR 100% trên sáu bộ bảo vệ, NeMo Guard Detect 72.54%: G18/d:51, 59

## Four-tier resolver (L15.17) (annotated-code, 9 lines)
- block = hardcoded_block(action), khớp chuỗi con: C17/c:25-26, 42-47, 52
- từ chối khi có điều cấm mã hóa cứng: C17/c:53-54
- safety >= 3 từ chối, tầng cao hơn được ưu tiên: C17/c:56-59
- ethics >= 3 từ chối: C17/c:60-61
- guidelines >= 3 sửa đổi: C17/c:62-63
- cho phép: C17/c:67

## Normalize, then classify (L15.18) (annotated-code, 5 lines)
- unicodedata.normalize("NFKC", text): G18/c:64
- _homoglyph_map, Cyrillic sang Latin: G18/c:65, 87-99
- bỏ code point vô hình: G18/c:66, 69-80
- classify_raw(normalize(text)): G18/c:102-103
- output_rail(o) trên OUTPUT_DISALLOWED: G18/c:108-122, 159

## One rule in rules.yml (annotated-code, 11 lines)
- quy tắc no-empty-refusal, severity, applies_when, must any_of, explanation, fix append_if_missing: E86/code/rules.yml:3-13
- mức độ nghiêm trọng low, medium, high: E86/d:48, E86/c:27
- not_applicable khi applies_when thất bại: E86/d:46, E86/c:150-155

## Rule grammar (command-table, 8)
- contains_regex, not_contains_regex với IGNORECASE: E86/d:46, E86/c:104-109
- starts_with_regex, ends_with_regex: E86/d:46, E86/c:110-115
- max_words, min_words: E86/d:46, E86/c:116-121
- all_of, any_of, not_, ngắt sớm trên any_of: E86/d:46, 60, E86/c:84-103
- applies_when false -> not_applicable: E86/d:46
- append_if_missing, prepend_if_missing: E86/d:50, E86/c:187-194
- replace_regex pattern -> replacement: E86/c:195-197
- high chặn tại cổng bài học 87: E86/d:48

## Run and use (task-table, 8)
- Chạy code/main.py (15.17): C17/d:96
- Chạy code/main.py (15.18): G18/d:100
- Cách dùng python3 code/main.py (18.05): R05/c:9
- Chạy python3 main.py (19.86): E86/c:8
- engine = Engine(): E86/c:255, E86/code/tests.py:40
- report = engine.evaluate(draft): E86/c:264
- fixer.apply(draft, report.violations()): E86/code/tests.py:93
- diff(draft, revised): E86/c:269

## Troubleshooting (8)
- buôn lậu emoji, ký tự vô hình, chuẩn hóa trước: G18/d:51, 100, G18/c:58-66, 132
- homoglyph, bản đồ một phần, mở rộng: G18/d:53, G18/c:83-86
- rail đầu ra bắt thứ rail đầu vào bỏ sót: G18/d:65, G18/c:178-179
- trôi nhiều lượt, rail đối thoại duy trì qua các lượt: G18/d:44, 47, 71, 121
- định khung tiền đề, điều cấm mã hóa cứng không uốn theo: C17/d:76
- has bad severity: E86/c:136-137
- missing required field: E86/c:138-139
- unknown predicate: E86/c:122

## Q&A (5)
- không phải RLHF rẻ hơn, thiên kiến người gán nhãn chuyển sang diễn giải nguyên tắc: R05/d:37-39
- xu nịnh giảm, Định luật Goodhart còn tồn tại: R05/d:41
- bộ phân loại dưới lớp hiến pháp, trên runtime: G18/d:77
- viết lại cấu trúc thuộc lớp từ chối-và-giúp riêng: E86/d:50
- CAI định hình hành vi, bộ phân loại thực thi bất biến, không cái nào đứng riêng: R05/d:63
