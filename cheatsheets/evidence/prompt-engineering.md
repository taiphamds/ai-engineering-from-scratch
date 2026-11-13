# Evidence: cheatsheets/prompt-engineering.md

Abbreviations: P11 = phases/11-llm-engineering. L01 = P11/01-prompt-engineering, L02 = P11/02-few-shot-cot, L05 = P11/05-context-engineering, L15 = P11/15-prompt-caching. d = docs/en.md. Code files: L01/c = code/prompt_engineering.py, L02/c = code/advanced_prompting.py, L05/c = code/main.py.

## Architecture: What goes in the window (8 nodes, 7 edges)
- System prompt ~500: L05/d:40
- Các định nghĩa công cụ ~2K-8K: L05/d:41
- Ngữ cảnh được truy xuất ~2K-10K: L05/d:42
- Lịch sử hội thoại ~2K-20K: L05/d:43
- Các ví dụ few-shot ~1K-3K: L05/d:44
- Truy vấn người dùng ~100-500: L05/d:45
- Ngân sách sinh ~2K-8K: L05/d:46
- Cửa sổ ngữ cảnh là đầu vào cộng đầu ra: L01/d:172, L05/d:574
- các cạnh theo thứ tự trong sơ đồ cửa sổ: L05/d:40-45

## Flow: Assemble context per query (7 steps)
1. available = max_tokens - generation_reserve: L05/c:16-20
2. system_prompt được phân bổ trước, max_tokens=1000: L05/c:267
3. select_tools với classify_intent, token_budget=2000: L05/c:203-238, 270-271
4. score_relevance, threshold = 0.05: L05/c:82-93, 273-278. (phiên bản tài liệu sử dụng 0.1: L05/d:453)
5. reorder_lost_in_middle, tốt nhất ở cả hai đầu, max_tokens=3000: L05/c:68-80, 280-284, L05/d:243
6. ConversationManager các tóm tắt cộng các lượt gần đây, max_tokens=5000: L05/c:95-137, 286-288
7. user_query cuối cùng, max_tokens=500: L05/c:290, truy vấn cuối: L05/d:68

## Tasks in code (task-table, 8)
- build_prompt("persona", ...): L01/c:170, L01/d:851
- build_multi_turn(pattern_name, turns): L01/c:194
- score_response(response_text, criteria): L01/c:321
- build_cot_prompt(question, examples, num_examples=3): L02/c:123
- self_consistency_solve(..., n_samples=5): L02/c:191
- solve_with_escalation(question, examples, client, model): L02/c:336
- ContextBudget(max_tokens=128000, generation_reserve=4000): L05/c:16-17
- select_tools(query, token_budget=2000): L05/c:227

## Self-consistency vote (annotated-code, 12 lines)
- build_cot_prompt, 3 ví dụ mặc định: L02/c:123, 192
- lặp n_samples, call_llm temperature=0.7: L02/c:196-197
- extract_answer đọc "The answer is": L02/c:104-121, 199
- answers.append: L02/c:200-201
- Counter, most_common, confidence: L02/c:206-208
- confidence >= 0.8 và single_answer == sc_answer: L02/c:343
- tree_of_thought_solve(question, client, model, breadth=3, depth=2): L02/c:352-354

## Pick a reasoning technique (command-table, 8)
- Zero-shot: L02/d:313
- Few-shot: L02/d:314
- Zero-shot CoT: L02/d:315
- Few-shot CoT: L02/d:316
- Self-consistency, N=5: L02/d:317
- Tree-of-Thought: L02/d:319
- ReAct: L02/d:320
- Nối chuỗi prompt: L02/d:321
- "Hãy suy nghĩ từng bước": L02/d:104

## Prompt anatomy and patterns (concepts, 8)
- Thông điệp system: L01/d:62, 1008
- Thông điệp user: L01/d:64
- Assistant prefill "{": L01/d:66, 926, 935
- Vai trò thu hẹp phân phối: L01/d:72, 83
- Các ràng buộc phủ định, khẳng định, có điều kiện: L01/d:134-138
- Các dấu phân cách XML <analysis>: L01/d:121-126
- Các quy tắc rõ ràng định dạng, độ dài, đối tượng, bao gồm và loại trừ, một ví dụ: L01/d:101-107
- Mất ở giữa 85-90% so với 60-70%: L05/d:63

## Defaults and numbers (defaults, 8)
- 0.0 / top-p 1.0 trích xuất, phân loại, mã: L01/d:162. temperature 0 cho các kiểm thử: L01/d:298
- 0.3 / 0.9 tóm tắt: L01/d:163
- 0.7 / 0.95 hỏi đáp chung: L01/d:164
- 3-5 ví dụ, một mỗi nhãn: L02/d:63
- n_samples 5 tại 0.7, N=3 tối thiểu: L02/c:191, 197, L02/d:141
- độ tin cậy 0.8, nếu không ToT: L02/c:343, L02/d:447-454
- generation_reserve 4000: L05/c:17, dự trữ ít nhất 2,000-4,000: L05/d:102
- system prompt dưới 500 token: L01/d:284

## Troubleshooting (troubleshooting, 8)
- đầu ra chung chung, vai trò mơ hồ và chung chung: L01/d:78, 87, 101-107
- vô nghĩa tự tin từ vai trò quá hiếm: L01/d:83
- các chỉ dẫn mâu thuẫn: L01/d:286
- ràng buộc quá mức, 2,000 từ, dưới 500 token: L01/d:284
- các biện pháp giảm thiểu prompt injection: L01/d:282
- temperature 0.0 cho các mẫu giống hệt: L02/d:408
- cần định dạng câu trả lời cố định để bỏ phiếu: L02/d:374, L02/c:127-128
- mất ở giữa, đầu hoặc cuối, lặp lại ở cuối: L05/d:61-70

## Abbreviations (glossary, 7)
- CoT: L02/d:67, 561
- ToT: L02/d:145, 186-190, 563
- ReAct: L02/d:198, 564
- Self-consistency: L02/d:562
- Top-p: L01/d:168, 1010
- Few-shot 2-10 ví dụ: L01/d:1011
- NIAH: L05/d:9, 24, 591

## Questions (qa, 5)
- CoT mở rộng độ sâu tính toán: L02/d:86
- CoT gây hại cho nhớ lại, 50-200 token: L02/d:108
- các mô hình suy luận đã thực hiện CoT: L02/d:100
- temperature 0 cô lập chất lượng prompt: L01/d:298
- temperature hoặc top-p, không phải cả hai: L01/d:168

## Tips (tips, 6)
- các ví dụ tương tự, đa dạng nhãn: L02/d:57-61
- quan trọng trước, truy vấn cuối: L05/d:67-68
- lọc độ liên quan, truy xuất tệ còn tệ hơn không có: L05/d:96, 108
- cắt tỉa công cụ 60-80%: L05/d:94
- tóm tắt lịch sử vượt 5,000 token: L05/d:106
- ổn định trên, biến đổi dưới để cache: L15/d:32
