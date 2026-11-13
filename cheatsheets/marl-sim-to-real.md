---
id: marl-sim-to-real
title: Multi-Agent RL and Sim-to-Real
code: MR
subtitle: CTDE, phân rã giá trị, tự chơi, ngẫu nhiên hóa miền và các định dạng hành động VLA. Các công thức, số liệu và cách khắc phục.
hue: 60
sources: phases/09-reinforcement-learning/10-multi-agent-rl, phases/09-reinforcement-learning/11-sim-to-real-transfer, phases/16-multi-agent-and-swarms/20-marl-maddpg-qmix-mappo, phases/12-multimodal-ai/21-embodied-vlas-openvla-pi0-groot
source_hash: 8c321f58504cb71c
---

## Core ideas and formulas
type: concepts
from: phases/09-reinforcement-learning/10-multi-agent-rl/docs/en.md, phases/16-multi-agent-and-swarms/20-marl-maddpg-qmix-mappo/docs/en.md, phases/09-reinforcement-learning/11-sim-to-real-transfer/docs/en.md, phases/12-multimodal-ai/21-embodied-vlas-openvla-pi0-groot/docs/en.md

- **Trò chơi Markov**: $(S, A_1, \ldots, A_n, P, R_1, \ldots, R_n)$. Mỗi agent có phần thưởng riêng của nó.
- **Các loại phần thưởng**: giống hệt là hợp tác, tổng bằng không là đối kháng, hỗn hợp là tổng quát.
- **Tính không dừng**: $P(s' \mid s, a_i)$ phụ thuộc vào $\pi_{-i}$, và $\pi_{-i}$ thay đổi.
- **CTDE**: critic $Q(s, a_1, \ldots, a_n)$ trong huấn luyện. Chính sách $\pi_i$ chỉ đọc $o_i$.
- **QMIX**: $Q_{\text{tot}} = f(Q_1, \ldots, Q_n)$ với $\partial f / \partial Q_i \ge 0$.
- **COMA**: advantage là Q của tôi trừ Q kỳ vọng trên hành động của chính tôi.
- **Khoảng cách thực tế**: sự dịch chuyển giữa vật lý hoặc cảm nhận mô phỏng và thực.
- **Ngân sách điều khiển**: một vòng lặp 30 Hz cho 33ms mỗi hành động.

## MADDPG, QMIX, MAPPO
type: comparison
from: phases/16-multi-agent-and-swarms/20-marl-maddpg-qmix-mappo/docs/en.md, phases/09-reinforcement-learning/10-multi-agent-rl/docs/en.md

| Yếu tố | MADDPG | QMIX | MAPPO |
|---|---|---|---|
| Năm | 2017 | 2018 | 2022 |
| Ý tưởng | Critic theo từng agent thấy mọi quan sát và hành động | Trộn đơn điệu các Q theo từng agent | PPO với một hàm giá trị tập trung |
| Bối cảnh | Hợp tác, cạnh tranh, hỗn hợp | Chỉ hợp tác | Hợp tác |
| Môi trường thử nghiệm | Particle World | SMAC | Particle-world, SMAC, Football, Hanabi, MPE |
| Học | Off-policy, DDPG | Phân rã giá trị | On-policy, PPO |
| Đặc điểm chính | Critic tăng theo N, ~10 agent | Ràng buộc đơn điệu nghiêm ngặt | Ổn định, tinh chỉnh tối thiểu |
| Trạng thái | Giới thiệu CTDE | Thống trị trên SMAC | Đường cơ sở hợp tác mặc định |

## CTDE: train central, act local
type: architecture
from: phases/16-multi-agent-and-swarms/20-marl-maddpg-qmix-mappo/docs/en.md, phases/09-reinforcement-learning/10-multi-agent-rl/docs/en.md

```arch
node | o1 | 1,1 | Agent 1 obs | local only | client
node | o2 | 1,2 | Agent 2 obs | local only | client
node | act1 | 2,1 | Actor 1 | maps own obs to action | model
node | act2 | 2,2 | Actor 2 | maps own obs to action | model
node | env | 3,1 | Environment | joint action, shared reward
node | critic | 3,2 | Centralized critic | all obs and actions, training only | process
edge | o1 | act1 |
edge | o2 | act2 |
edge | act1 | env | action
edge | act2 | env | action
edge | env | critic | reward
edge | critic | act1 | gradient
edge | critic | act2 | gradient
```

## Sim-to-real recipe (quadruped)
type: flow
from: phases/09-reinforcement-learning/11-sim-to-real-transfer/docs/en.md

1. **Mô phỏng**: mô phỏng song song quy mô lớn, với trọng lực, ma sát, hệ số khuếch đại động cơ và tải trọng được ngẫu nhiên hóa.
2. **Giáo viên**: huấn luyện với thông tin đặc quyền, bản đồ địa hình và vận tốc thân thực.
3. **Học sinh**: chưng cất từ giáo viên chỉ với cảm nhận bản thể.
4. **Thích nghi**: thích nghi quan sát tùy chọn với một autoencoder trên IMU thực.
5. **Triển khai**: zero-shot trên 10+ môi trường.
6. **Dự phòng**: vài phút fine-tuning thực với PPO có ràng buộc an toàn.

## Independent against joint Q
type: annotated-code
lang: python
from: phases/09-reinforcement-learning/10-multi-agent-rl/code/main.py

```python
a1 = epsilon_greedy(Q1, s, rng, epsilon)       # each agent picks alone
a2 = epsilon_greedy(Q2, s, rng, epsilon)
s_next, r, done = step(s, (a1, a2))            # joint step, shared reward
target1 = r + gamma * max(Q1[s_next].values())
Q1[s][a1] += alpha * (target1 - Q1[s][a1])     # own Q table
reward = 10.0 if done else -1.0                # +10 when both arrive
joint_actions = [(a, b) for a in ACTIONS for b in ACTIONS]  # 16 pairs
ja = max(joint_actions, key=lambda a: Q[s][a]) # one greedy joint pick
```

## Domain randomization in code
type: annotated-code
lang: python
from: phases/09-reinforcement-learning/11-sim-to-real-transfer/code/main.py

```python
slip_ep = rng.uniform(slip_low, slip_high)     # new sim each episode
s_next, r, done = step(s, a, slip_ep, rng)     # slip moves perpendicular
Q_fixed = train_fixed(0.0, rng=rng)            # policy A, no DR
Q_dr = train_dr(0.0, 0.3, rng=rng)             # policy B, DR
for slip in (0.0, 0.1, 0.2, 0.3, 0.5, 0.7):    # 0.5 and 0.7 are OOD
    r_fixed = evaluate(Q_fixed, slip)
    r_dr = evaluate(Q_dr, slip)
```

## Four VLAs side by side
type: comparison
span: 2
from: phases/12-multimodal-ai/21-embodied-vlas-openvla-pi0-groot/docs/en.md

| Yếu tố | RT-2 | OpenVLA | π0 | GR00T N1 |
|---|---|---|---|---|
| Định dạng hành động | Các token văn bản, 256 bin | Các token 256 bin | Chuyên gia hành động flow-matching | Head hành động Hệ thống 1 |
| Backbone | VLM PaLM-X | Llama 7B, DINOv2 + SigLIP | VLM cộng transformer hành động nhỏ | VLM lớn cộng head hành động nhỏ |
| Tốc độ | 3-5 Hz | 4-5 Hz trên một A100 | ~5 bước khử nhiễu, khoảng 50 Hz | Hệ thống 1 ở 50-100 Hz, Hệ thống 2 ~1 Hz |
| Chi tiết | 10 token mỗi bước cho 10-DOF | Fine-tuning LoRA cho các robot mới | Chuỗi hành động 50 bước | Các lệnh khớp, >30 DOF |
| Dữ liệu | Web cộng robot, ~1:1 | Open X-Embodiment, web-với-robot ~0.5:1 | Open X-Embodiment, tỷ lệ tương tự | Dữ liệu sim-to-real từ Omniverse |

## Tasks in code
type: task-table
from: phases/09-reinforcement-learning/10-multi-agent-rl/code/main.py, phases/09-reinforcement-learning/11-sim-to-real-transfer/code/main.py, phases/16-multi-agent-and-swarms/20-marl-maddpg-qmix-mappo/code/main.py, phases/16-multi-agent-and-swarms/20-marl-maddpg-qmix-mappo/docs/en.md, phases/12-multimodal-ai/21-embodied-vlas-openvla-pi0-groot/code/main.py

| Tác vụ | Mã |
|---|---|
| Q độc lập cho hai agent | `independent_q(episodes=1500)` |
| Một Q trên 16 hành động chung | `joint_q_learning(episodes=1500)` |
| Huấn luyện với DR | `train_dr(0.0, 0.3, rng=rng)` |
| Đánh giá zero-shot ở một mức trượt | `evaluate(Q_dr, slip)` |
| Benchmark một mẫu CTDE | `bench(label, run_mappo_style)` |
| Chạy bản minh họa mẫu MARL | `python3 code/main.py` |
| Hành động thành 256 bin | `discretize(action, bins=256)` |
| Nén kiểu FAST | `fast_compress(trajectory, keep_coeff=4)` |

## Defaults in the lesson code
type: defaults
from: phases/09-reinforcement-learning/10-multi-agent-rl/code/main.py, phases/09-reinforcement-learning/11-sim-to-real-transfer/code/main.py, phases/16-multi-agent-and-swarms/20-marl-maddpg-qmix-mappo/code/main.py, phases/12-multimodal-ai/21-embodied-vlas-openvla-pi0-groot/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `alpha` | 0.1 | Các ví dụ minh họa MARL và DR |
| `gamma` | 0.95 | Các ví dụ minh họa MARL và DR |
| `epsilon`, `eps` | 0.15 | Khám phá ε-greedy |
| MARL `episodes` | 1500 | 3000 trong ví dụ minh họa DR |
| Khoảng trượt DR | Uniform[0.0, 0.3] | Chính sách B |
| `max_steps` | 50 | Bản minh họa mẫu CTDE, 500 lần thử |
| `bins` | 256 | Độ rộng bin 2/255 |
| `keep_coeff` | 4 | Các số hạng DCT tần số thấp mỗi chiều |

## Troubleshooting
type: troubleshooting
from: phases/09-reinforcement-learning/10-multi-agent-rl/docs/en.md, phases/09-reinforcement-learning/11-sim-to-real-transfer/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Các agent đuổi nhau | Mỗi phản ứng tốt nhất dịch chuyển | Critic tập trung, LR chậm, đóng băng một agent |
| Replay làm nó tệ hơn | Các đối thủ lỗi thời trong dữ liệu cũ | Gắn nhãn lại, hoặc đặt trọng số theo độ gần đây |
| Không ghi nhận đóng góp cho phần thưởng chung | Phân bổ đóng góp | Đường cơ sở COMA hoặc shaping theo agent |
| Tự chơi kẹt trong một chu kỳ | Chu kỳ thống trị | Chơi giải đấu với các đối thủ đa dạng |
| Chính sách DR quá thận trọng | Quá nhiều ngẫu nhiên hóa | Khớp phân phối thực dự kiến |
| DR không giúp ích | Tham số được ngẫu nhiên hóa sai | Đo hồ sơ robot thực trước |
| Học sinh không thể khớp giáo viên | Rò rỉ thông tin đặc quyền | Giữ giáo viên có thể hiện thực hóa từ quan sát |
| Chính sách làm hỏng phần cứng | Không có miền an toàn | Các giới hạn tốc độ, mô-men xoắn và khớp ở bên ngoài |

## Abbreviations
type: glossary
from: phases/09-reinforcement-learning/10-multi-agent-rl/docs/en.md, phases/09-reinforcement-learning/11-sim-to-real-transfer/docs/en.md, phases/12-multimodal-ai/21-embodied-vlas-openvla-pi0-groot/docs/en.md

- **CTDE**: Huấn luyện tập trung, thực thi phi tập trung.
- **IPPO**: PPO độc lập. Mỗi agent chạy PPO riêng.
- **COMA**: đa agent phản thực. Tách riêng đóng góp của tôi.
- **DR**: ngẫu nhiên hóa miền. Các tham số mô phỏng ngẫu nhiên trong huấn luyện.
- **SI**: nhận dạng hệ thống. Đo robot thực, khớp mô phỏng.
- **ADR**: Ngẫu nhiên hóa miền tự động. Mở rộng DR khi chính sách cải thiện.
- **VLA**: thị giác-ngôn ngữ-hành động. Ảnh và chỉ dẫn vào, các hành động ra.
- **FAST**: Bộ token hóa chuỗi hành động miền tần số. DCT, rồi lượng tử hóa.

## Rules of thumb
type: tips
from: phases/16-multi-agent-and-swarms/20-marl-maddpg-qmix-mappo/docs/en.md, phases/09-reinforcement-learning/10-multi-agent-rl/docs/en.md, phases/09-reinforcement-learning/11-sim-to-real-transfer/docs/en.md, phases/12-multimodal-ai/21-embodied-vlas-openvla-pi0-groot/docs/en.md

- Bắt đầu với MAPPO cho MARL hợp tác.
- Chỉ dùng Q độc lập cho các tác vụ liên kết lỏng.
- Dùng tự chơi cho các trò chơi tổng bằng không. Dùng chơi giải đấu cho các chu kỳ chiến lược.
- Ghi nhật ký luồng quan sát và hành động của mọi agent.
- Kiểm thử trên một biến thể mô phỏng giữ riêng trước khi bạn triển khai.
- Đánh dấu một khoảng DR rộng hơn 3× độ biến thiên thực đo được.
- Khép khoảng cách miền VLA bằng LoRA trên 100-1000 bản minh họa tác vụ.

## Questions
type: qa
from: phases/09-reinforcement-learning/10-multi-agent-rl/docs/en.md, phases/16-multi-agent-and-swarms/20-marl-maddpg-qmix-mappo/docs/en.md, phases/09-reinforcement-learning/11-sim-to-real-transfer/docs/en.md, phases/12-multimodal-ai/21-embodied-vlas-openvla-pi0-groot/docs/en.md

- **Q độc lập thất bại ở đâu?** Trên các tác vụ liên kết chặt, nơi một agent phải chờ.
- **Tại sao QMIX cho phép argmax cục bộ?** Bộ trộn đơn điệu theo từng Q của mỗi agent.
- **Huấn luyện hẹp làm gì?** Chỉ trượt 0.0 suy giảm mạnh ngay khi trượt thực trên 0.
- **Tại sao cùng fine-tuning một VLA?** Các mô hình chỉ dùng robot thất bại trên các chỉ dẫn mới.
- **Tại sao phân chia GR00T?** Lập kế hoạch chậm không chặn điều khiển nhanh.
