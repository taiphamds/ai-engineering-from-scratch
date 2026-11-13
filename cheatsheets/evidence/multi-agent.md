# Evidence: cheatsheets/multi-agent.md

Abbreviations: 04 = phases/16-multi-agent-and-swarms/04-primitive-model, D = docs/en.md, C = code/main.py, 22 = phases/16-multi-agent-and-swarms/22-production-scaling-queues-checkpoints, 13 = phases/16-multi-agent-and-swarms/13-shared-memory-blackboard, 11 = phases/16-multi-agent-and-swarms/11-handoffs-and-routines, 10 = phases/16-multi-agent-and-swarms/10-group-chat-speaker-selection, 05 = phases/16-multi-agent-and-swarms/05-supervisor-orchestrator-pattern, 14 = phases/16-multi-agent-and-swarms/14-consensus-and-bft, 23 = phases/16-multi-agent-and-swarms/23-failure-modes-mast-groupthink, 01 = phases/16-multi-agent-and-swarms/01-why-multi-agent, 06 = phases/16-multi-agent-and-swarms/06-hierarchical-architecture, 15 = phases/16-multi-agent-and-swarms/15-voting-debate-topology, 24 = phases/16-multi-agent-and-swarms/24-evaluation-coordination-benchmarks.

Các thư mục bài học được rút gọn thành số của chúng:, và cứ tiếp tục như vậy.

## Four primitives (architecture, 8 nodes, 7 edges)
- Bộ điều phối tĩnh, bàn giao, bộ chọn: 04/D:23; 04/C:82-128
- CheckpointStore thread_id, super_step, mỗi bước: 22/C:22-48; 22/D:52
- Agent nhà nghiên cứu, prompt + công cụ: 04/C:76; 04/D:21
- Agent người viết, không trạng thái: 04/C:77; 04/D:54
- Agent người đánh giá, không trạng thái: 04/C:78; 04/D:54
- các cạnh bàn giao: 04/C:59, 65; 04/D:22
- SharedState pool thông điệp, nối thêm: 04/C:23-30; 04/D:24
- Blackboard pub/sub chủ đề, xuất bản: 13/D:47; 13/C:68-104
- Bộ xác minh chỉ đọc, đọc pool: 13/D:71, 93-102

## Coordinate agents (task-table, 8)
- SharedState(), append: 04/C:24-30
- StaticOrchestrator(order).run(team, state): 04/C:82-91, 155
- HandoffOrchestrator(start).run: 04/C:94-110, 160
- LLMSelectorOrchestrator(start, round_robin_selector): 04/C:113-128, 165
- transfer_to_refunds trả về một Agent: 11/C:29-31
- run_groupchat(AGENTS, selector, max_rounds=8, label): 10/C:85-90, 121
- threading.Thread(target=w.run, args=(sq, results, i)): 05/C:96-100
- bb.publish(writer, topic, content, prompt): 13/C:77, 206

## Vote, persist and protect (task-table, 7)
- plurality(votes): 14/C:25, 80
- cp_wbft(votes, threshold=0.5): 14/C:36, 81
- decentllms(votes): 14/C:50, 82
- store.write(thread_id, super_step, dict(state)): 22/C:67
- store.latest(thread_id): 22/C:54
- AgentQueue(id).enqueue(msg): 22/C:81-88, 105
- breaker.allow(), breaker.record(ok): 23/C:126, 133

## One supervisor run (flow, 7)
1. plan(query) các câu hỏi phụ: 05/C:74-80, 89
2. một luồng Worker mỗi câu hỏi phụ: 05/C:92-97
3. ngữ cảnh mới, câu hỏi hẹp: 05/D:44
4. WorkerResult với tóm tắt và tokens_spent: 05/C:58-64
5. join, thời gian thực là tối đa của các worker: 05/C:99-100; 05/D:46
6. synthesize(query, results): 05/C:82-85, 103
7. wall_clock_seconds, total_tokens, worker_count: 05/C:104-110

## Handoff loop (annotated-code, 14 lines)
- tất cả các dòng: 11/C:113-126. scripted_router thay thế cho một LLM: 11/C:86-88. Không trạng thái: 11/D:47

## Confidence-weighted vote (annotated-code, 12 lines)
- tất cả các dòng: 14/C:36-47 (chú thích kiểu trả về được lược bỏ khỏi dòng def). canonical gom cụm các câu trả lời: 14/C:20-22. thử lại hoặc chuyển cấp dưới ngưỡng: 14/D:69, 78

## Pick a pattern (concepts, 8)
- Pipeline: 01/D:154
- Fan-out / fan-in: 01/D:166
- Supervisor, không phù hợp cho các tác vụ tuần tự: 05/D:69
- Phân cấp, chỉ các lá làm việc: 06/D:117
- Bộ chọn trò chuyện nhóm: 10/D:84-90
- Công cụ bàn giao trả về agent: 11/D:126
- Blackboard thắng với nhiều agent, các lần chạy dài: 13/D:47
- Đơn agent dưới 20 lần gọi công cụ và 100k token: 01/D:220

## Defaults in the code (defaults, 8)
- max_steps 10: 04/C:88; 04/C:100; 04/C:121
- max_rounds 8: 10/C:121
- TERMINATE: 10/C:32; 10/C:49; 10/C:103
- threshold 0.5: 14/C:36
- rounds 2: 15/C:79
- failure_threshold 0.5: 23/C:66
- window_size 20: 23/C:67
- open_cooldown_s 0.5: 23/C:68

## Troubleshooting (8)
- người nói chiếm ưu thế, cân bằng người nói: 10/D:82
- phình ngữ cảnh, các phép chiếu: 10/D:81
- vòng lặp bàn giao: 11/D:130. giới hạn max_steps: 04/C:100-102
- đầu độc bộ nhớ, nguồn gốc, chỉ nối thêm, bộ xác minh: 13/D:69-71
- đồng nhất, kết hợp các mô hình: 14/D:38; 15/D:80
- lệch phân rã, câu hỏi canary: 06/D:119, 122
- xung đột tổng hợp: 05/D:65
- cơn bão thử lại 10x, circuit breaker: 23/D:86, 91

## Glossary (6)
- BFT f < n/3: 14/D:22, 140
- CP-WBFT: 14/D:42
- MAST: 23/D:190
- MARBLE: 24/D:137
- Super-step: 22/D:168
- Mẫu outbox: 22/D:99, 171

## Q&A (5)
- khoảng 15 lần số token: 05/D:55
- bộ xác minh không thể ghi: 13/D:71, 102
- ngưỡng 0.5 đến 0.67 cho 5 đến 7 agent: 14/D:78
- ba mô hình đánh bại năm bản sao: 15/D:80
- các vấn đề đặc tả 41.77%: 23/D:20

## Tips (6)
- trạng thái dùng chung là phần có trạng thái duy nhất: 04/D:54
- trần độ sâu 2: 06/D:121
- giới hạn các vòng 2 hoặc 3: 14/D:84; 15/D:90
- chi phí phối hợp qua khoảng 4 agent: 15/D:59
- I/O bất đồng bộ, các luồng khoảng 1MB: 22/D:75
- khóa khử trùng lặp trong mọi lần gọi có tác dụng phụ: 22/D:98
