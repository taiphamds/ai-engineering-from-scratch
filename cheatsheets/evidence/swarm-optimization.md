# Evidence: cheatsheets/swarm-optimization.md

Abbreviations: P = phases/16-multi-agent-and-swarms/19-swarm-optimization-pso-aco, M = phases/16-multi-agent-and-swarms/20-marl-maddpg-qmix-mappo, S = phases/16-multi-agent-and-swarms/09-parallel-swarm-networks, R = phases/09-reinforcement-learning/10-multi-agent-rl. d = docs/en.md, c = code/main.py.

## PSO vs ACO (comparison, 7 rows)
- Bài toán: liên tục so với định tuyến: P/d:68, 73
- Bộ nhớ p_best / g_best so với pheromone kiểu tác vụ × agent: P/d:32, 144-145
- Sử dụng agent LMPSO, Model Swarms, AMRO-S: P/d:36, 47, 57
- 13.3% so với 12 baseline, tăng tốc 4.7x: P/d:47, 61
- Quần thể 10-30, 3 agent 4 kiểu tác vụ: P/d:41, 70, 103
- Quán tính + nhận thức + xã hội, suy giảm rồi lắng đọng có gate: P/d:32, P/c:97-101
- run_lmpso(), run_amro_s(): P/c:34, 116

## MARL algorithms (comparison, 7 rows)
- NeurIPS 2017, ICML 2018, NeurIPS 2022: M/d:3
- Hợp tác, cạnh tranh, hỗn hợp; chỉ hợp tác; baseline hợp tác: M/d:3, 45, 65
- Critic thấy tất cả các hành động, bộ trộn đơn điệu, giá trị tập trung: M/d:32, 51, 59
- Off-policy so với on-policy PPO: M/d:61, 157
- Particle World, SMAC, Football / Hanabi / MPE: M/d:24-26
- Qua ~10 agent, giới hạn đơn điệu, baseline mặc định: M/d:41, 55, 65
- run_maddpg_style, run_qmix_style, run_mappo_style: M/c:94, 107, 124

## MARL regimes (comparison, 4 rows)
- IQL / IPPO những bên khác làm môi trường: R/d:36
- CTDE critic trung tâm, chính sách cục bộ: R/d:38
- Self-play bản sao của bản thân trước đây: R/d:44
- League quần thể các chính sách trước đây: R/d:46
- Phù hợp: liên kết lỏng R/d:36, điều hướng hợp tác R/d:126, tổng bằng không R/d:44, các chu kỳ R/d:46
- Các ví dụ: MADDPG, COMA, MAPPO, QMIX R/d:39-42, AlphaZero R/d:44, AlphaStar R/d:46
- Các ghi chú: không hội tụ R/d:36, phổ biến nhất R/d:38, chu kỳ thống trị R/d:117, các exploiter R/d:46

## Queue swarm vs fixed assignment (comparison, 5 rows)
- Ai chọn: S/c:30-35, 39-43, 60-64
- run_sequential, run_fixed_assignment, run_swarm: S/c:30, 39, 60
- Cân bằng tải, các worker nhanh nhàn rỗi: S/d:83, S/c:120, 124
- Phù hợp: baseline tuần tự S/d:79, các thời lượng dự đoán trước S/d:39, các tác vụ độc lập S/d:38
- Các điểm yếu: worker 0 các tác vụ chậm S/c:89-90, 120; thứ tự và gỡ lỗi S/d:44-46

## Use each method when (concepts, 8)
- PSO: P/d:67-70
- ACO: P/d:72-75
- Không cái nào: P/d:77-80
- Thuật toán di truyền: P/d:79
- Swarm: S/d:38-39
- Supervisor cho kế hoạch toàn cục: S/d:3, 45
- Bắt đầu với MAPPO: M/d:132
- Self-play tổng bằng không, league cho các chu kỳ: R/d:44, 46

## Run the patterns (task-table, 8)
- python3 code/main.py: P/d:109
- history = run_lmpso(): P/c:153
- run_amro_s(n_tasks=200, seed=0): P/c:116
- print_pheromone_table(router): P/c:142, 169
- bench(label, runner), 500 lần thử: M/c:131-133
- run_swarm(tasks, n_workers): S/c:60
- independent_q(episodes=1500): R/c:41, 131
- joint_q_learning(episodes=1500), 16 hành động chung: R/c:67, 69, 132

## PSO update (annotated-code, 9 lines)
- w, c1, c2 = 0.6, 1.2, 1.2: P/c:36
- r1, r2: P/c:54
- nhận thức, xã hội: P/c:56-57
- cập nhật vận tốc và vị trí: P/c:58-59
- chặn về các giới hạn: P/c:60
- f = fitness(p.x): P/c:61
- nếu f > p.p_best_fit, rồi g_best_fit: P/c:62-67

## ACO router (annotated-code, 7 lines)
- PheromoneRouter(task_types, agents), các vệt bắt đầu tại 1.0: P/c:84, 121
- router.choose lấy mẫu theo trọng số: P/c:86-95, 134
- simulate_task: P/c:135
- router.deposit: P/c:137
- suy giảm tất cả các agent: P/c:98-99
- gate chất lượng và reinforce: P/c:100-101

## CTDE pattern (architecture, 6 nodes, 5 edges)
- Trạng thái toàn cục, tất cả obs + hành động chung: R/d:38, M/d:32
- Critic tập trung tại thời điểm huấn luyện: M/d:39, R/d:38
- Agent 1 obs o_i: M/d:32, 82
- Actor 1 mu_i(o_i): M/d:32, 35
- Agent 2 obs o_i: M/d:32, 82
- Actor 2 mu_i(o_i): M/d:32, 35

## Defaults in the lesson code (defaults, 8)
- n_particles 20: P/c:34
- iterations 30: P/c:34
- decay 0.05: P/c:77
- reinforce 0.2: P/c:77
- quality_threshold 0.6: P/c:78
- n_tasks 200: P/c:116
- epsilon 0.15: R/c:41
- gamma 0.95, alpha 0.1: R/c:41

## Failure modes (troubleshooting, 8)
- Agent nhanh nhưng sai, gate chất lượng: P/d:63, 124
- Drift thảm họa, đặt lại hoặc tăng gấp đôi suy giảm: P/d:92, 125
- Suy giảm quá nhanh quên các giải pháp: P/d:91-92
- Đói, hàng đợi ưu tiên với aging: S/d:60-63, 101
- Sự cố giữa lần chạy, idempotent và bền vững: S/d:102-103
- Drift chính sách, critic tập trung, các learning rate chậm: R/d:114
- Replay không dừng, gán nhãn lại hoặc gán trọng số theo độ gần đây: R/d:112
- Các agent đấu giá đặt giá bằng không, thiết kế phần thưởng: R/d:115

## Questions (qa, 5)
- Prompt rời rạc, chỉ bộ đánh giá: P/d:12, 86
- 20 hạt, 50 vòng lặp, ~$20 tại ~$0.02: P/d:90
- Trộn đơn điệu, argmax phi tập trung: M/d:51
- Prompt các chính sách, chỉ huấn luyện với dữ liệu, phần thưởng, hạ tầng: M/d:75
- |A|² = 16: R/d:78

## Ship checklist (tips, 6)
- 10-20 hạt, 20-50 vòng lặp: P/d:122
- Ghi log các pheromone hoặc g_best: P/d:123
- Chỉ số chi phí mỗi vòng lặp: P/d:126
- Trace ID và back-pressure: S/d:104-105
- Đường thực thi chỉ thấy o_i: M/d:134
- Ghi log các luồng của mọi agent: M/d:133
