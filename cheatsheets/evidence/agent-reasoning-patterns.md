# Evidence: cheatsheets/agent-reasoning-patterns.md

Abbreviations: L01 = phases/14-agent-engineering/01-the-agent-loop, L02 = phases/14-agent-engineering/02-rewoo-plan-and-execute, L03 = phases/14-agent-engineering/03-reflexion-verbal-rl, L04 = phases/14-agent-engineering/04-tree-of-thoughts-lats, L05 = phases/14-agent-engineering/05-self-refine-and-critic, COT = phases/11-llm-engineering/02-few-shot-cot. d = docs/en.md, c = code/main.py, ap = code/advanced_prompting.py.

## Four patterns side by side (comparison)
- Vai trò: ReAct Suy nghĩ/Hành động/Quan sát L01/d:12, 27-34. ReWOO Bộ lập kế hoạch/Worker/Bộ giải L02/d:27-31. Reflexion Actor/Bộ đánh giá/Bộ tự phản tư L03/d:29-33. ToT/LATS chính sách, hàm giá trị, tìm kiếm L04/d:27, 43-45
- Lời gọi LLM: ReAct mỗi bước mang ngữ cảnh trước L02/d:19, L01/d:55. ReWOO một lời gọi kế hoạch, một lời gọi giải L02/d:21. Reflexion một lượt chạy Actor mỗi lần thử L03/d:41. ToT một lời gọi LLM mỗi node COT/d:194
- Quan sát: ReAct mỗi bước L01/d:49. Bộ lập kế hoạch không thấy quan sát L02/d:47. Phản tư được lần thử tiếp theo thấy L03/d:41. Phản hồi môi trường trộn vào hàm giá trị L04/d:47
- Chi phí token: tăng bậc hai theo độ sâu L02/d:19. Ít hơn ~5x trên HotpotQA L02/d:39. Chạy lại chậm hơn khi buffer tăng L03/d:76. 100-1000x CoT L04/d:62
- Kết quả bài báo: ALFWorld +34 L01/d:39. +4 độ chính xác tuyệt đối L02/d:39. Đánh bại ReAct trên ALFWorld L03/d:23. 4% -> 74% L04/d:37
- Thất bại chính: bùng nổ độ dài vòng lặp L01/d:69. Kế hoạch tĩnh L02/d:21. Mục nát bộ nhớ L03/d:76. Bộ đánh giá nhiễu L04/d:68

## Use each pattern when (concepts)
- ReAct: L02/d:61
- ReWOO: L02/d:62
- Plan-and-Execute: L02/d:63
- Plan-and-Act (>30 bước): L02/d:64
- Reflexion: tín hiệu thất bại rõ ràng, lớp tác vụ tái lập được L03/d:66-67
- ToT / LATS: hàm giá trị rẻ đáng tin cậy, thời gian thực ít quan trọng hơn L04/d:65-66
- Self-Refine: một LLM, ba vai trò L05/d:29. Không bộ xác minh bên ngoài L05/d:56
- CRITIC: tìm kiếm, trình thông dịch mã, máy tính, unit test L05/d:49-52

## ReAct loop: AgentLoop.run (flow)
1. lượt user được nối thêm: L01/c:105
2. respond(history), loại finish: L01/c:89, 107-110
3. dispatch(call): L01/c:44, 113-114
4. chuỗi lỗi cho công cụ không xác định và đối số sai: L01/c:47, 51. Không phải crash: L01/d:59
5. lượt hành động với quan sát được nối thêm: L01/c:115-118
6. các điều kiện dừng: L01/d:57
7. max_turns rồi "hết ngân sách": L01/c:101, 106, 119-121

## ReWOO: plan, fetch, solve (architecture)
- Câu hỏi, user_question: L02/d:28
- Bộ lập kế hoạch, DAG kế hoạch, không quan sát: L02/d:28, 33, 47
- Worker E1 tìm kiếm thủ đô: L02/c:169
- Worker E2 dân số của #E1: L02/c:170
- Worker E3 round_million #E2: L02/c:171
- Bộ giải câu hỏi, kế hoạch, bằng chứng: L02/d:30
- cạnh thứ tự tô pô và tham chiếu #E: L02/c:57, 78-82, L02/d:33

## Reflexion trial (flow)
1. actor.act(memory): L03/c:42, 82
2. binary_evaluator(attempt, TARGET): L03/c:53-55, 83
3. "chọn giá trị lớn hơn": L03/c:61
4. memory.add, bỏ mục cũ nhất khi vượt max_len: L03/c:24-29, 88
5. lần thử mới thấy các phản tư: L03/d:41. Dừng khi thành công: L03/c:86-87

## LATS: one MCTS iteration (flow)
1. Chọn bằng công thức UCT: L04/d:53, 58
2. Mở rộng K con: L04/d:54
3. Mô phỏng và chấm điểm: L04/d:55
4. Truyền ngược visits và value_sum: L04/d:56, L04/c:116-119

## Tasks in code (task-table)
- tools.register("calculator", calculator): L01/c:141
- topological(plan): L02/c:57
- resolve_references(value, evidence): L02/c:50
- run_reflexion(max_trials=4, use_memory=True): L03/c:113
- tot_bfs(root_tot): L04/c:158
- mcts(root_lats, iterations=80, rng=rng): L04/c:171
- run_loop("world facts", use_critic=True): L05/c:109

## CoT escalation pipeline (annotated-code)
- dòng few_shot_cot_solve: COT/ap:338. temperature 0.0: COT/ap:187
- self_consistency_solve với n_samples=5: COT/ap:340-342. temperature 0.7: COT/ap:197. Bỏ phiếu đa số: COT/d:562
- kiểm tra confidence >= 0.8: COT/ap:343. 4 trong 5 mẫu: COT/d:454
- tree_of_thought_solve breadth=3, depth=2: COT/ap:352-354. Chuyển lên: COT/d:454

## Prompt reasoning ladder (comparison)
- Hàng Zero-Shot CoT: COT/d:315
- Hàng Few-Shot CoT: COT/d:316
- Hàng Self-Consistency (N=5): COT/d:317
- Hàng Tree-of-Thought: COT/d:319

## Defaults in the lesson code (defaults)
- max_turns 12, demo 10: L01/c:101, 159
- max_len 6: L03/c:24
- max_iters 4: L05/c:78
- c 1.4 trong uct: L04/c:94
- max_expansions_per_level 8: L04/c:76
- max_depth 3: L04/c:77
- n_samples 5: COT/ap:191
- temperature 0.7, giống hệt ở 0.0: COT/ap:197, COT/d:408

## Troubleshooting (troubleshooting)
- ảo giác thành công trên lỗi 400: L01/d:68. Chuỗi quan sát: L01/d:59
- ranh giới tin cậy sụp đổ, chỉ chỉ dẫn trực tiếp: L01/d:67
- "cyclic plan or unresolved reference": L02/c:65-73
- mục nát bộ nhớ, nén, TTL: L03/d:76
- thất bại bên ngoài, lượt chạy chập chờn đơn lẻ: L03/d:73-74
- vòng lặp phê duyệt máy móc, prompt khác cấu trúc: L05/d:82
- câu trả lời sai đạt điểm tốt, bộ đánh giá nhiễu: L04/d:68. Hàm giá trị đáng tin cậy: L04/d:66

## Questions (qa)
- Token ReWOO: L02/d:37-39
- Bộ lập kế hoạch 7B từ giáo viên 175B: L02/d:47
- Vai trò LATS dưới MCTS: L04/d:41-45
- lịch sử refine: L05/d:41
- ảo giác trông thuyết phục: L05/d:47
- mô hình suy luận chạy CoT bên trong: COT/d:100

## Tips (tips)
- bắt đầu bằng đơn giản nhất: L02/d:67
- bộ xác minh đạt, max_iterations: L05/d:62, 65
- K=3-5, K=10 làm chi phí bùng nổ: L04/outputs/skill-search-policy.md:23
