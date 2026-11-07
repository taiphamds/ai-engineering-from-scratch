# Evidence: cheatsheets/emergent-agent-societies.md

Abbreviations: N = phases/16-multi-agent-and-swarms/16-negotiation-bargaining, G = phases/16-multi-agent-and-swarms/17-generative-agents-simulation, T = phases/16-multi-agent-and-swarms/18-theory-of-mind-coordination, E = phases/16-multi-agent-and-swarms/21-agent-economies. d = docs/en.md, c = code/main.py.

## Contract Net task market (flow, 6 steps)
1. Người quản lý phân rã tác vụ: N/d:85
2. Phát cfp với mô tả tác vụ: N/d:22, 86, N/c:120-122
3. Propose với (price, eta, confidence), hoặc refuse: N/d:22, 87, N/c:124-126
4. Khả thi: price <= budget và eta <= deadline: N/c:130
5. Người thắng = max conf/price, accept-proposal: N/c:134-135, N/d:22
6. reject-proposal đến những người thua, những người thua chào giá cho các tác vụ khác: N/c:136-138, N/d:89

## Negotiation mechanisms (concepts, 6)
- Đề nghị tất định OG-Narrator, LLM tường thuật: N/d:14, 157
- Rubinstein, Zeuthen, ăn miếng trả miếng: N/d:43
- Quy tắc để LLM tường thuật: N/d:101
- Đề xuất có cấu trúc, xác thực so với một lược đồ: N/d:103
- Che giấu CoT: N/d:62-65, 160
- Persona ~20% lợi ích: N/d:54, 161

## Bargaining in code (annotated-code, 8 lines)
- BargainState(buyer_max=..., seller_min=...): N/c:69
- og_narrator_bargain concession 0.35: N/c:39-40
- seller_response concession 0.3: N/c:53-54
- move = max(1, int(concession * (state.seller_offer - prior))): N/c:47
- candidate = min(candidate, state.buyer_max): N/c:49
- naive_llm_bargain phương sai cao, ngoài ZOPA: N/c:23-26
- bench_deal_rate trials=1000, phần trăm: N/c:88, 96
- winner = max(feasible, key=...): N/c:134

## Generative agent loop (architecture, 6 nodes, 6 edges)
- Quan sát một lời mời: G/c:93, G/d:49
- Luồng bộ nhớ là nhật ký chỉ nối thêm: G/d:20, 136
- Truy xuất top-k theo điểm kết hợp: G/d:28, 71
- Phản tư trở lại luồng: G/d:30, G/c:51
- Lập kế hoạch ngày, giờ, hành động: G/d:32, 141
- Hành động, di chuyển đến HobbsCafe: G/c:58-62

## Memory retrieval (annotated-code, 8 lines)
- retrieve_top_k(stream, query="party cafe", tick=4, k=3): G/c:130
- recency = math.exp(-0.3 * (tick - m.ts)): G/c:68
- importance = m.importance / 10.0: G/c:69
- relevance 0.6 nếu không 0.1: G/c:70
- tổng của ba điểm số, được sắp xếp, [:k]: G/c:71-72
- reflect: importance >= 6 và tick - m.ts <= 5: G/c:45
- update_plan thêm Plan(tick=5, where="HobbsCafe"): G/c:53-56
- act di chuyển khi p.tick == tick: G/c:58-62, 105

## Theory of Mind and coordination (concepts, 7)
- Bậc không: T/d:26
- Bậc một: T/d:27
- Bậc hai: T/d:28
- thuộc tính other_models, {agent_id: belief_list}: T/d:78, 86
- Các thước đo Riedl: T/d:42-44
- Tính bổ trợ, dự đoán trước, chỉnh sửa trước T+2: T/d:100-102
- run_trial(n_agents, n_boxes, tom, seed, max_turns=10), các trùng lặp: T/c:51, 98

## Economy mechanisms in code (task-table, 7)
- shapley_exact(value_fn, agents): E/c:18
- shapley_sampled(value_fn, agents, samples, rng): E/c:33-34
- second_price(bids): E/c:57
- payment = sorted_bids[1].value: E/c:62
- Reputation(alpha=0.95, floor=0.1): E/c:69
- rep.update(agent, quality): E/c:78, 179
- weighted_choice(agents, rep.weights(agents), rng): E/c:177

## Run the demos (command-table, 4)
- 16-16 ngây thơ ~65-75%, OG-Narrator ~85-95%: N/d:122, 125
- 16-17 3 trong 5 hội tụ: G/d:105, 108
- 16-18 ~5% so với ~35% trùng lặp: T/d:122, 125
- 16-21 tăng chất lượng 10-20%: E/d:112, 115

## Defaults in the lesson code (defaults, 8)
- max_rounds 5: N/c:20
- concession 0.35 người mua, 0.3 người bán: N/c:40, 54
- trials 1000, ToM 200: N/c:88, T/c:120
- k = 3: G/c:66
- Ngưỡng phản tư 150: G/d:72
- max_turns 10: T/c:51
- alpha 0.95: E/c:69
- floor 0.1: E/c:69

## Numbers to remember (concepts, 6)
- 26.67% đến 88.88%: N/d:3
- ~180k cuộc đàm phán, che giấu thắng: N/d:62
- ~40% bất bình đẳng: N/d:56
- 25 agent, 24 không biết: G/d:3, 46
- N=3 6 hoán vị, N=10 3.6M: E/d:52
- Lấy mẫu 100-1000 thứ tự: E/d:127

## Failure modes (troubleshooting, 8)
- Các đề nghị ngoài ZOPA, tạo tất định: N/d:28, 136
- Giá bảo lưu bị rò rỉ, scratchpad riêng biệt: N/d:64, 69, 135
- Các lỗi chuẩn mực không gian, phát hiện tường minh: G/d:61, 122
- Tràn bộ nhớ, tóm tắt và cắt tỉa: G/d:62
- Ảo giác phản tư, các id ký ức nguồn: G/d:63
- Ảo tưởng phối hợp, đối chứng và p < 0.05: T/d:50-54, 135-136
- Nhầm lẫn niềm tin ở chân trời dài, kho ToM tường minh hoặc bên ngoài: T/d:82, 86, 88
- Tấn công Sybil, các DID và chi phí làm giả: E/d:81

## Questions (qa, 5)
- Các mô hình lớn hơn, lỗi chiến lược tương tự: N/d:30
- Contract Net mở rộng vượt 100 người thực hiện: N/d:91
- Mỗi phép loại bỏ làm giảm tính đáng tin: G/d:36-42
- Giá thứ hai trung thực dưới phép tổng hợp đơn điệu: E/d:56
- Các mạng mở, các đầu ra có thể xác minh, chân trời dài: E/d:87-89

## Ship checklist (tips, 6)
- 3-5 vòng, người hòa giải khi deadlock: N/d:138
- Từ chối các đề nghị ngoài ZOPA: N/d:137
- Bộ nhớ chỉ nối thêm, các chỉnh sửa là các mục mới: G/d:69
- Ghi nhật ký các ký ức top-k: G/d:119
- Danh tiếng, không phải token: E/d:125
- Xác minh trước khi bạn thưởng: E/d:126
