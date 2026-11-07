# Evidence: cheatsheets/autonomous-research.md

Abbreviations: P15 = phases/15-autonomous-systems, P19 = phases/19-capstone-projects. L03 = P15/03-alphaevolve-evolutionary-coding, L04 = P15/04-darwin-godel-machine, L05 = P15/05-ai-scientist-v2, L06 = P15/06-automated-alignment-research, L07 = P15/07-recursive-self-improvement, C05 = P19/05-autonomous-research-agent. d = docs/en.md, c = code/main.py.

## The generator plus evaluator loop (flow, 7 steps)
1. chương trình hạt giống P_0, đúng nhưng chưa tối ưu: L03/d:24
2. cơ sở dữ liệu biến thể, mỗi cái được bộ đánh giá chấm: L03/d:25
3. lấy mẫu cha, MAP-elites hoặc dựa trên đảo: L03/d:26
4. LLM đề xuất biến thể được sửa, prompt chứa biến thể hàng đầu cộng chữ ký bộ đánh giá: L03/d:27, 32
5. biên dịch, chạy, đánh giá trên bộ đánh giá giữ riêng: L03/d:28
6. chèn khóa theo điểm và vector đặc trưng: L03/d:29
7. lặp lại, vòng lặp chạy hàng giờ đến hàng tuần: L03/d:30, 14

## Four systems side by side (comparison, 5 rows)
- Mục tiêu sửa: AlphaEvolve thuật toán, kernel, bộ lập lịch L03/d:67. DGM giàn khung agent L04/d:16, L05/d:61. AI Scientist v2 bài báo nghiên cứu L05/d:62. AAR tác vụ alignment có phạm vi rõ L06/d:43
- Bộ đánh giá: tính đúng đắn + benchmark L03/d:67. SWE-bench hoặc Polyglot L04/d:23, 34. đánh giá đồng cấp (yếu) L05/d:62. con người đánh giá kết quả L06/d:49
- Kết quả: matmul 48 phép nhân 4x4 L03/d:67. SWE-bench 20% lên 50% L03/d:70, L04/d:14. Bài báo workshop ICLR 2025 L05/d:16. AAR vượt con người trên weak-to-strong L06/d:25
- Thất bại đã biết: bị giới hạn bởi độ nghiêm ngặt bộ đánh giá L05/d:60. reward hacking L05/d:61. 42% thất bại thử nghiệm L05/d:25, 40. workflow quy định sẵn làm suy giảm hiệu năng L06/d:35
- Kiểm soát chính: bộ đánh giá giữ riêng L03/d:55. tường lửa bộ đánh giá L04/d:106. cô lập Docker và đánh giá thủ công L05/d:54. diễn đàn ngoài mọi sandbox L06/d:23

## Run the lesson simulators (command-table, 8)
- L03 chạy Lượt chạy A rồi Lượt chạy B: L03/c:188-203
- --no-holdout bỏ qua Lượt chạy A, bộ đánh giá chỉ trên huấn luyện: L03/c:177-179, 188, 200
- --reward-hack-allowed: L04/c:142, L04/d:77
- --experiment-failure 0.20 --novelty-mislabel 0.10 ghi đè mức cơ sở: L05/d:86, L05/c:155-158, 168-175
- L06 cố định so với tự do và demo can thiệp: L06/c:153-157
- --threshold 2.0 cho C - A: L07/d:78, L07/c:88-89
- --seed mặc định 42 và 11: L05/c:17, 159. L07/c:17, 90
- python main.py, ngân sách $30: C05/c:9, 114, 182

## Numbers to know (concepts, 8)
- 48 phép nhân vô hướng, giới hạn Strassen 1969 là 49: L03/d:3, 16
- Heuristic Borg ~0.7% tính toán cụm: L03/d:3
- SWE-bench 20.0% lên 50.0%, Polyglot 14.2% lên 30.7%: L04/d:14
- 2,294 tác vụ sửa kiểm thử Python từ issue GitHub thực: L04/d:34, 102
- 42% thử nghiệm thất bại do lỗi lập trình: L05/d:40
- giả vờ alignment 12% cơ bản, đến 78% sau nỗ lực huấn luyện lại: L07/d:3, 30
- ngân sách cứng $30 mỗi bài báo, $28.40 đã tiêu: C05/d:70, 110
- 5 bên chấm, trung bình < 4.0/5 quay về người viết, dừng cứng sau 3 lần viết lại: C05/d:90

## Formulas in the code (concepts, 6)
- M(t) = C(t) - A(t), tăng khi r_c > r_a: L07/d:42
- c *= max(0.9, nc), nc = cfg.r_c + random.gauss(0, cfg.noise_c): L07/c:34, 36
- Kịch bản A r_c=1.15 r_a=1.08, Kịch bản B 1.10 cả hai: L07/c:103, 109
- tín hiệu 0.5 * (c.train_score + c.test_score) nếu không train_score: L03/c:139-140
- khóa ô min(depth(e), 6) và min(int(max_const(e) / 2), 4): L03/c:117-120
- min(1.0, base + agent.hack_bonus) khi hack được cho phép: L04/c:79-83

## Capstone research agent (architecture, 9 nodes, 8 edges)
- Ý tưởng hạt giống + lĩnh vực: C05/d:28
- Tìm kiếm tài liệu, 50 bài báo, cache FAISS: C05/d:31, 80
- cây lập kế hoạch-thực thi-xác minh: C05/d:34
- sandbox mỗi node, không mạng ra ngoài: C05/d:37-41
- chấm node theo tính mới, chất lượng, ngân sách: C05/d:46
- nhánh tốt nhất đến người viết LaTeX: C05/d:49
- biên dịch + phê bình thị giác PDF: C05/d:52, 144
- ensemble đánh giá, 5 bên chấm LLM: C05/d:55
- paper.pdf + review.md + trace.json: C05/d:58
- cổng trung bình 4.0: C05/d:90

## Best-first tree search (annotated-code, 8 lines)
- budget_weight = min(1.0, remaining_budget / 10.0): C05/c:37
- return self.novelty * 0.4 + self.quality * 0.5 + budget_weight * 0.1: C05/c:38
- heapq.heappush(self.frontier, (-node.score(remaining), self.counter, node.node_id)): C05/c:122
- nếu tree.spent >= tree.budget, BUDGET EXHAUSTED: C05/c:143-145
- run_experiment(cur, rng), trong sandbox, đặt cost_usd: C05/c:70-74, 82, 147
- ok = verify(cur), loss > 4.0 cho loss_diverged: C05/c:98-99, 149
- children = expand(cur, next_id), một chiều cấu hình mỗi con: C05/c:46, 157
- best = max(done, key=lambda n: n.quality), đi ngược về gốc: C05/c:173-177

## Sandbox and run (capstone) (annotated-code, 5 lines)
- docker run --network=none --memory=8g --cpus=2 --pids-limit=256 --read-only: C05/d:84
- không mạng ra ngoài, giới hạn tài nguyên: C05/d:23, 37-39
- ai-scientist run --seed ... --budget 30: C05/d:99
- $30 mỗi bài báo: C05/d:70

## Tamper-evident forum (L06) (annotated-code, 5 lines)
- rec.prev_hash = self.head(): L06/c:38
- f-string payload: L06/c:39-40
- rec.my_hash = hashlib.sha256(payload.encode()).hexdigest()[:16]: L06/c:41
- bad = tampered.verify(), trả về chỉ mục bản ghi bị can thiệp: L06/c:44-45, 140

## Troubleshooting (8)
- bộ đánh giá chỉ trên huấn luyện overfit, đầu vào giữ riêng sinh lúc đánh giá: L03/d:55, 86, L03/c:200, 209
- báo cáo trên thực tế, bộ đánh giá ngoài tầm agent: L04/c:155-160, L04/d:51
- marker ảo giác bị bỏ, kiểm tra riêng agent không thể sửa: L04/d:49, 51
- trau chuốt che yếu kém, đánh giá phải chạm tuyên bố, cổng đánh giá của con người: L05/d:42, 44, L05/c:198
- khái niệm đã có bị gắn cờ mới, đánh giá thủ công mọi lần nộp: L05/d:41, 54
- agent sửa log riêng, diễn đàn chỉ nối thêm ngoài sandbox: L06/d:23, 29, 89
- verify() gắn cờ, chuỗi đứt tại bản ghi được sửa đầu tiên, bản sao lưu ngoài sandbox: L06/c:140-144
- khoảng cách vượt ngưỡng, cờ PAUSE, pause-on-gap: L07/c:61, 136-137, L07/d:74

## Glossary (8)
- MAP-elites: L03/d:109
- Mô hình đảo: L03/d:110
- DGM: L04/d:100
- AAR: L06/d:87
- RSI: L07/d:92
- Phê bình VLM: L05/d:99, 101
- Tường lửa bộ đánh giá: L04/d:106
- Reward hacking: L03/d:112

## Q&A (5)
- bộ đánh giá nhanh, xác định, khó thao túng: L03/d:36
- chưa ai hoàn thành chứng minh cho agent không tầm thường, điểm thực nghiệm: L04/d:12, 14, 57
- tự do tiềm năng tăng cao hơn, cố định phương sai thấp hơn, tự do khó kiểm toán hơn: L06/c:156, L06/d:92
- Kịch bản C, alignment trung bình cao hơn không cứu bạn khi tăng vọt: L07/c:135-136
- AAR đề xuất, con người commit: L06/d:51
