---
id: swarm-optimization
title: Swarm Optimization and MARL for Agents
code: SM
subtitle: PSO và ACO cho các prompt và định tuyến, các swarm hàng đợi, và MADDPG, QMIX, MAPPO và self-play đặt cạnh nhau.
hue: 160
sources: phases/16-multi-agent-and-swarms/19-swarm-optimization-pso-aco, phases/16-multi-agent-and-swarms/20-marl-maddpg-qmix-mappo, phases/16-multi-agent-and-swarms/09-parallel-swarm-networks, phases/09-reinforcement-learning/10-multi-agent-rl
source_hash: 9890d657357bead1
---

## PSO vs ACO
type: comparison
from: phases/16-multi-agent-and-swarms/19-swarm-optimization-pso-aco/docs/en.md, phases/16-multi-agent-and-swarms/19-swarm-optimization-pso-aco/code/main.py

| Yếu tố | PSO | ACO |
|---|---|---|
| Bài toán | Không gian tìm kiếm liên tục | Định tuyến hoặc chọn đường |
| Bộ nhớ | `p_best` và `g_best` | Pheromone mỗi kiểu tác vụ × agent |
| Sử dụng agent | LMPSO, Model Swarms | Định tuyến AMRO-S |
| Mức tăng được báo cáo | 13.3% so với 12 baseline | Tăng tốc 4.7x |
| Quần thể | 10-30 hạt | 3 agent, 4 kiểu tác vụ trong demo |
| Quy tắc cập nhật | Quán tính + nhận thức + xã hội | Suy giảm, rồi lắng đọng có gate |
| Hàm demo | `run_lmpso()` | `run_amro_s()` |

## MARL algorithms
type: comparison
from: phases/16-multi-agent-and-swarms/20-marl-maddpg-qmix-mappo/docs/en.md, phases/16-multi-agent-and-swarms/20-marl-maddpg-qmix-mappo/code/main.py

| Yếu tố | MADDPG | QMIX | MAPPO |
|---|---|---|---|
| Năm, hội nghị | NeurIPS 2017 | ICML 2018 | NeurIPS 2022 |
| Thiết lập | Hợp tác, cạnh tranh, hỗn hợp | Chỉ hợp tác | Hợp tác |
| Tín hiệu huấn luyện | Critic mỗi agent thấy tất cả các hành động | Bộ trộn đơn điệu các Q mỗi agent | Hàm giá trị tập trung |
| Kiểu chính sách | Off-policy | Off-policy | On-policy PPO |
| Môi trường kiểm thử | Particle World | SMAC | Football, Hanabi, MPE |
| Giới hạn | Qua ~10 agent các critic tăng | Phần thưởng phải đơn điệu | Baseline mặc định cần đánh bại |
| Demo | `run_maddpg_style` | `run_qmix_style` | `run_mappo_style` |

## MARL regimes
type: comparison
from: phases/09-reinforcement-learning/10-multi-agent-rl/docs/en.md

| Yếu tố | IQL / IPPO | CTDE | Self-play | League play |
|---|---|---|---|---|
| Ý tưởng | Những bên khác là môi trường | Critic trung tâm, chính sách cục bộ | Bản sao của bản thân trước đây | Quần thể các chính sách trước đây |
| Phù hợp | Các tác vụ liên kết lỏng | Điều hướng hợp tác | Các trò chơi tổng bằng không | Các chu kỳ chiến lược |
| Các ví dụ | Q độc lập | MADDPG, COMA, MAPPO, QMIX | AlphaZero | AlphaStar |
| Ghi chú | Hội tụ lý thuyết: không có | Mô thức hiện đại phổ biến nhất | Có thể kẹt trong một chu kỳ thống trị | Thêm các exploiter và main exploiter |

## Queue swarm vs fixed assignment
type: comparison
from: phases/16-multi-agent-and-swarms/09-parallel-swarm-networks/docs/en.md, phases/16-multi-agent-and-swarms/09-parallel-swarm-networks/code/main.py

| Yếu tố | Tuần tự | Phân công cố định | Swarm |
|---|---|---|---|
| Ai chọn công việc | Một worker | Id worker được phân công trước | Các worker lấy từ một hàng đợi dùng chung |
| Hàm | `run_sequential` | `run_fixed_assignment` | `run_swarm` |
| Cân bằng tải | Không có | Các worker nhanh nhàn rỗi | Tự động |
| Phù hợp | Chỉ baseline | Các thời lượng biết trước | Nhiều tác vụ độc lập |
| Điểm yếu | Thời gian thực | Worker 0 nhận tất cả các tác vụ chậm | Thứ tự và gỡ lỗi |

## Use each method when
type: concepts
from: phases/16-multi-agent-and-swarms/19-swarm-optimization-pso-aco/docs/en.md, phases/16-multi-agent-and-swarms/20-marl-maddpg-qmix-mappo/docs/en.md, phases/16-multi-agent-and-swarms/09-parallel-swarm-networks/docs/en.md, phases/09-reinforcement-learning/10-multi-agent-rl/docs/en.md

- **PSO**: các tham số liên tục, fitness tự động rẻ, quần thể 10-30.
- **ACO**: định tuyến lặp lại theo thời gian và cần bằng chứng có thể diễn giải.
- **Không cái nào**: fitness cần con người đánh giá, hoặc độ trễ phải nghiêm ngặt.
- **Thuật toán di truyền**: không gian tổ hợp rời rạc mà PSO không bao phủ.
- **Swarm**: nhiều tác vụ độc lập với thời lượng thay đổi.
- **Supervisor**: tác vụ cần một kế hoạch toàn cục mạch lạc.
- **MAPPO**: bắt đầu ở đây cho MARL hợp tác.
- **Self-play**: các trò chơi tổng bằng không. League play khi các chiến lược tuần hoàn.

## Run the patterns
type: task-table
from: phases/16-multi-agent-and-swarms/19-swarm-optimization-pso-aco/code/main.py, phases/16-multi-agent-and-swarms/20-marl-maddpg-qmix-mappo/code/main.py, phases/16-multi-agent-and-swarms/09-parallel-swarm-networks/code/main.py, phases/09-reinforcement-learning/10-multi-agent-rl/code/main.py, phases/16-multi-agent-and-swarms/19-swarm-optimization-pso-aco/docs/en.md

| Tác vụ | Mã |
|---|---|
| Chạy bất kỳ demo bài học nào | `python3 code/main.py` |
| PSO trên 2 tham số prompt | `history = run_lmpso()` |
| Định tuyến ACO so với ngẫu nhiên | `run_amro_s(n_tasks=200, seed=0)` |
| In vệt | `print_pheromone_table(router)` |
| Số bước đến mục tiêu mỗi kiểu MARL | `bench(label, runner)` trên 500 lần thử |
| Lấy từ một hàng đợi dùng chung | `run_swarm(tasks, n_workers)` |
| Q độc lập trên lưới | `independent_q(episodes=1500)` |
| Q chung trên 16 hành động | `joint_q_learning(episodes=1500)` |

## PSO update
type: annotated-code
lang: python
from: phases/16-multi-agent-and-swarms/19-swarm-optimization-pso-aco/code/main.py

```python
w, c1, c2 = 0.6, 1.2, 1.2                  # inertia, cognitive, social
r1, r2 = rng.random(), rng.random()
cognitive = c1 * r1 * (p.p_best[d] - p.x[d])
social = c2 * r2 * (g_best_x[d] - p.x[d])
p.v[d] = w * p.v[d] + cognitive + social
p.x[d] += p.v[d]
p.x[d] = max(bounds[d][0], min(bounds[d][1], p.x[d]))  # clamp to bounds
f = fitness(p.x)                           # only an evaluator, no gradient
if f > p.p_best_fit:                       # then check g_best_fit
```

## ACO router
type: annotated-code
lang: python
from: phases/16-multi-agent-and-swarms/19-swarm-optimization-pso-aco/code/main.py

```python
router = PheromoneRouter(task_types, agents)   # every trail starts at 1.0
aco_agent = router.choose(tt, rng)             # sample by pheromone weight
aq = simulate_task(aco_agent, tt, rng)
router.deposit(tt, aco_agent, aq)
self.pheromones[task_type][a] *= (1.0 - self.decay)    # all agents decay
if quality >= self.quality_threshold:                   # quality gate
    self.pheromones[task_type][agent] += self.reinforce * quality
```

## CTDE pattern
type: architecture
from: phases/16-multi-agent-and-swarms/20-marl-maddpg-qmix-mappo/docs/en.md, phases/09-reinforcement-learning/10-multi-agent-rl/docs/en.md

```arch
node | state | 1,1 | Global state | all obs + joint action | store
node | critic | 2,1 | Centralized critic | training time only | model
node | o1 | 1,2 | Agent 1 obs | o_i |
node | a1 | 2,2 | Actor 1 | mu_i(o_i) | process
node | o2 | 3,2 | Agent 2 obs | o_i |
node | a2 | 4,2 | Actor 2 | mu_i(o_i) | process
edge | state | critic | train
edge | critic | a1 | gradient
edge | o1 | a1 | deploy
edge | o2 | a2 | deploy
edge | critic | a2 | gradient
```

## Defaults in the lesson code
type: defaults
from: phases/16-multi-agent-and-swarms/19-swarm-optimization-pso-aco/code/main.py, phases/09-reinforcement-learning/10-multi-agent-rl/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `n_particles` | 20 | Quần thể `run_lmpso` |
| `iterations` | 30 | Các vòng lặp PSO |
| `decay` | 0.05 | Suy giảm pheromone mỗi lần lắng đọng |
| `reinforce` | 0.2 | Lắng đọng là reinforce nhân chất lượng |
| `quality_threshold` | 0.6 | Không lắng đọng dưới nó |
| `n_tasks` | 200 | Các tác vụ được định tuyến trong `run_amro_s` |
| `epsilon` | 0.15 | Khám phá trong `independent_q` |
| `gamma` | 0.95 | Chiết khấu, với `alpha` 0.1 |

## Failure modes
type: troubleshooting
from: phases/16-multi-agent-and-swarms/19-swarm-optimization-pso-aco/docs/en.md, phases/16-multi-agent-and-swarms/09-parallel-swarm-networks/docs/en.md, phases/09-reinforcement-learning/10-multi-agent-rl/docs/en.md, phases/16-multi-agent-and-swarms/20-marl-maddpg-qmix-mappo/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Router khóa vào một agent tệ | Agent nhanh nhưng sai nhận pheromone | Gate chất lượng các lần lắng đọng |
| Fitness tốt nhất phân kỳ | Drift thảm họa sau dịch chuyển dữ liệu | Đặt lại hoặc tăng gấp đôi tốc độ suy giảm |
| Swarm quên các giải pháp tốt | Suy giảm quá nhanh | Suy giảm chậm hơn, giám sát fitness tốt nhất |
| Các tác vụ dài không bao giờ chạy | Đói hàng đợi | Hàng đợi ưu tiên với aging |
| Đầu ra tác vụ xuất hiện hai lần | Worker gặp sự cố giữa lần chạy | Các worker idempotent, hàng đợi bền vững |
| Các agent đuổi theo nhau | Drift chính sách, tính không dừng | Critic tập trung, các learning rate chậm |
| Replay cũ gây hại học | Các chuyển tiếp từ các đối thủ lỗi thời | Gán nhãn lại hoặc gán trọng số theo độ gần đây |
| Các agent đấu giá đặt giá bằng không | Reward hacking qua phối hợp | Thiết kế phần thưởng cẩn thận, các ràng buộc |

## Questions
type: qa
from: phases/16-multi-agent-and-swarms/19-swarm-optimization-pso-aco/docs/en.md, phases/16-multi-agent-and-swarms/20-marl-maddpg-qmix-mappo/docs/en.md, phases/09-reinforcement-learning/10-multi-agent-rl/docs/en.md

- **Tại sao không gradient cho các prompt?** Một prompt là một chuỗi rời rạc. PSO và ACO chỉ cần một bộ đánh giá.
- **Một PSO 20 hạt, 50 vòng lặp tốn bao nhiêu?** Khoảng $20 tại ~$0.02 mỗi lần gọi.
- **Tại sao QMIX phi tập trung hóa?** Trộn đơn điệu cho phép mỗi agent lấy argmax riêng.
- **Tại sao không huấn luyện MARL cho các agent LLM?** Hầu hết hệ thống prompt các chính sách. Chỉ huấn luyện với dữ liệu, phần thưởng và hạ tầng.
- **Tại sao demo joint-Q mở rộng chậm?** Không gian hành động của nó là `|A|² = 16` cho hai agent.

## Ship checklist
type: tips
from: phases/16-multi-agent-and-swarms/19-swarm-optimization-pso-aco/docs/en.md, phases/16-multi-agent-and-swarms/20-marl-maddpg-qmix-mappo/docs/en.md, phases/16-multi-agent-and-swarms/09-parallel-swarm-networks/docs/en.md

- Bắt đầu với 10-20 hạt và 20-50 vòng lặp.
- Ghi log các pheromone hoặc g_best mỗi vòng lặp.
- Xuất một chỉ số chi phí mỗi vòng lặp.
- Cấp cho mọi tác vụ swarm một trace ID. Áp dụng back-pressure khi hàng đợi tăng.
- Để đường thực thi chỉ thấy `o_i`.
- Ghi log luồng quan sát và hành động của mọi agent.
