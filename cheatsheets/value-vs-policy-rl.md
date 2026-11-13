---
id: value-vs-policy-rl
title: Value Methods against Policy Methods
code: VM
subtitle: Q-learning, SARSA, DQN, REINFORCE, A2C và PPO cạnh nhau. Các mục tiêu, mặc định, chẩn đoán và cách khắc phục.
hue: 150
sources: phases/09-reinforcement-learning/04-q-learning-sarsa, phases/09-reinforcement-learning/05-dqn, phases/09-reinforcement-learning/06-policy-gradients-reinforce, phases/09-reinforcement-learning/07-actor-critic-a2c-a3c, phases/09-reinforcement-learning/08-ppo
source_hash: 7bd8a51529d66de6
---

## Four methods side by side
type: comparison
span: 2
from: phases/09-reinforcement-learning/04-q-learning-sarsa/docs/en.md, phases/09-reinforcement-learning/05-dqn/docs/en.md, phases/09-reinforcement-learning/06-policy-gradients-reinforce/docs/en.md, phases/09-reinforcement-learning/07-actor-critic-a2c-a3c/docs/en.md, phases/09-reinforcement-learning/08-ppo/docs/en.md

| Yếu tố | Q-learning, SARSA | DQN | REINFORCE | A2C, PPO |
|---|---|---|---|---|
| Học | Bảng Q | $Q(s, a; \theta)$ neural | Chính sách $\pi_\theta(a \mid s)$ | Actor $\pi_\theta$ cộng critic $V_\phi(s)$ |
| Chọn các hành động | ε-greedy trên Q | ε-greedy trên Q | Lấy mẫu từ $\pi_\theta$ | Lấy mẫu từ $\pi_\theta$ |
| Dữ liệu | Q-learning off-policy, SARSA on-policy | Off-policy, replay buffer | On-policy, một cập nhật | A2C một cập nhật, PPO K epoch |
| Mục tiêu | $r + \gamma \max_{a'} Q(s', a')$ | Tương tự, từ mạng mục tiêu $\theta^-$ | Return $G_t$ | Advantage GAE |
| Độ chệch và phương sai | Độ chệch bootstrap, phương sai thấp | Độ chệch max hướng lên | Không chệch, phương sai cao | Độ chệch critic, phương sai thấp hơn nhiều |
| Các hành động liên tục | Không | Không, định tuyến đến SAC hoặc TD3 | Có, chính sách Gaussian | Có, chính sách Gaussian |
| GridWorld đồ chơi | ~2,000 episode | ~500 episode | ~500 episode với một baseline | PPO với ε 0.2, K 4 |

## Use X when
type: tips
from: phases/09-reinforcement-learning/04-q-learning-sarsa/docs/en.md, phases/09-reinforcement-learning/05-dqn/docs/en.md, phases/09-reinforcement-learning/06-policy-gradients-reinforce/docs/en.md, phases/09-reinforcement-learning/07-actor-critic-a2c-a3c/docs/en.md, phases/09-reinforcement-learning/08-ppo/docs/en.md

- Q-learning: các môi trường dạng bảng nhỏ. Nó học chính sách tối ưu trực tiếp.
- SARSA hoặc Expected SARSA: các tác vụ on-policy quan trọng về an toàn. Chúng giữ thận trọng trong khám phá.
- DQN: trạng thái nhiều chiều với các hành động rời rạc. Nó là thuật toán off-policy tham chiếu.
- REINFORCE: đọc nó, hiếm khi chạy nó. `loss = -advantage * log_prob` là REINFORCE với một baseline.
- A2C: các môi trường song song theo batch trên một GPU. A2C dựa trên GPU chi phối A3C trong năm 2026.
- PPO: mặc định cho MuJoCo, Atari và RLHF cho LLM.
- SAC hoặc TD3: điều khiển liên tục. DQN không có mạng chính sách.
- GRPO: các LLM suy luận. Nó là một biến thể PPO không có critic.

## DQN training loop
type: architecture
from: phases/09-reinforcement-learning/05-dqn/docs/en.md, phases/09-reinforcement-learning/05-dqn/code/main.py

```arch
node | env | 1,1 | Environment | 4x4 GridWorld | client
node | buf | 2,1 | Replay buffer | capacity 2000 | store
node | online | 3,1 | Online net | weights theta | model
node | target | 3,2 | Target net | frozen copy | model
node | loss | 4,1 | train_step | squared TD error | process
edge | env | buf | transitions
edge | buf | online | minibatch 32
edge | online | env | ε-greedy action
edge | target | loss | y = r + γ max
edge | online | loss | q[a]
edge | online | target | clone every 200 steps
```

## PPO training loop
type: flow
from: phases/09-reinforcement-learning/08-ppo/docs/en.md, phases/09-reinforcement-learning/08-ppo/code/main.py

1. **Rollout**: thu thập N nhân T chuyển tiếp trên N môi trường song song.
2. **Snapshot**: lưu `log_pi_old` cho mỗi hành động tại thời điểm rollout.
3. **GAE**: tính các advantage, đóng băng chúng, chuẩn hóa mỗi batch.
4. **Các epoch**: trong K epoch, xáo trộn buffer thành các minibatch.
5. **Tỷ lệ**: `ratio = exp(logp - rec["log_pi_old"])`.
6. **Clip**: một mẫu vượt 1 ± ε ở phía có lợi nhận gradient bằng không.
7. **Các loss**: thêm MSE giá trị và thưởng entropy. Thực hiện bước gradient.
8. **Loại bỏ**: bỏ rollout và thu thập một cái mới.

## Value side: TD targets
type: annotated-code
lang: python
from: phases/09-reinforcement-learning/04-q-learning-sarsa/code/main.py

```python
a = epsilon_greedy(Q, s, rng, epsilon)     # behaviour action
s_next, r, done = step(s, a)
best_next = max(Q[s_next].values())        # Q-learning: greedy max
target = r + gamma * best_next
a_next = epsilon_greedy(Q, s_next, rng, epsilon)
target = r + gamma * Q[s_next][a_next]     # SARSA: the next action taken
Q[s][a] += alpha * (target - Q[s][a])      # same TD update for both
Q[s][a] += alpha * (r - Q[s][a])           # terminal step, no bootstrap
```

## Policy side: gradient, GAE, clip
type: annotated-code
lang: python
from: phases/09-reinforcement-learning/06-policy-gradients-reinforce/code/main.py, phases/09-reinforcement-learning/07-actor-critic-a2c-a3c/code/main.py, phases/09-reinforcement-learning/08-ppo/code/main.py

```python
G = r + gamma * G                           # reward-to-go, walked backwards
grad = (1.0 if i == a else 0.0) - probs[i]  # onehot minus probs
theta[i][j] += lr * adv * grad * x[j]       # REINFORCE ascent
delta = traj[t]["r"] + gamma * next_v - traj[t]["v"]  # TD residual
gae = delta + gamma * lam * gae             # GAE with lam=0.95
ratio = math.exp(logp - rec["log_pi_old"])  # PPO importance ratio
clipped = (adv > 0 and ratio > 1 + eps) or (adv < 0 and ratio < 1 - eps)
pg_scale = 0.0                              # clipped sample, no gradient
```

## Tasks in code
type: task-table
from: phases/09-reinforcement-learning/04-q-learning-sarsa/code/main.py, phases/09-reinforcement-learning/05-dqn/code/main.py, phases/09-reinforcement-learning/06-policy-gradients-reinforce/code/main.py, phases/09-reinforcement-learning/07-actor-critic-a2c-a3c/code/main.py, phases/09-reinforcement-learning/08-ppo/code/main.py

| Tác vụ | Mã |
|---|---|
| SARSA dạng bảng | `sarsa(episodes, alpha=0.1, gamma=0.99)` |
| Q-learning dạng bảng | `q_learning(episodes, alpha=0.1, gamma=0.99)` |
| Một bước gradient DQN | `train_step(online, target, mb, gamma, lr)` |
| Đồng bộ mạng mục tiêu | `target = clone(online)` |
| REINFORCE với baseline | `reinforce(episodes, use_baseline=True)` |
| Các advantage GAE | `gae_advantages(traj, gamma=0.99, lam=0.95)` |
| Huấn luyện A2C | `actor_critic(episodes, lam=0.95)` |
| Cập nhật PPO với chẩn đoán | `mean_kl, clip_frac = ppo_update(...)` |

## Key formulas
type: concepts
from: phases/09-reinforcement-learning/04-q-learning-sarsa/docs/en.md, phases/09-reinforcement-learning/05-dqn/docs/en.md, phases/09-reinforcement-learning/06-policy-gradients-reinforce/docs/en.md, phases/09-reinforcement-learning/07-actor-critic-a2c-a3c/docs/en.md, phases/09-reinforcement-learning/08-ppo/docs/en.md

- **Sai số TD**: $\delta = r + \gamma V(s') - V(s)$
- **Mục tiêu SARSA**: $r + \gamma Q(s', a')$ với hành động được thực hiện tiếp theo.
- **DQN loss**: $(r + \gamma \max_{a'} Q(s', a'; \theta^-) - Q(s, a; \theta))^2$
- **Double DQN**: $r + \gamma Q(s', \arg\max_{a'} Q(s', a'; \theta); \theta^-)$
- **Policy gradient**: $\nabla J = \mathbb{E}[G_t \nabla_\theta \log \pi_\theta(a_t \mid s_t)]$
- **Advantage**: $A = G - \hat{V}(s)$. Cùng kỳ vọng, phương sai thấp hơn.
- **GAE**: $A_t = \sum_l (\gamma \lambda)^l \delta_{t+l}$. λ 0 là TD, λ 1 là MC.
- **PPO clip**: $\min(r_t A_t, \mathrm{clip}(r_t, 1-\epsilon, 1+\epsilon) A_t)$

## Defaults
type: defaults
from: phases/09-reinforcement-learning/04-q-learning-sarsa/docs/en.md, phases/09-reinforcement-learning/05-dqn/docs/en.md, phases/09-reinforcement-learning/07-actor-critic-a2c-a3c/docs/en.md, phases/09-reinforcement-learning/08-ppo/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| α và ε dạng bảng | 0.1 | Ghim α trong [0.05, 0.3] |
| Chiết khấu γ | 0.99 | Mặc định trong mã bài học |
| Đồng bộ mục tiêu DQN | 10,000 | Các bước môi trường Atari |
| GAE λ | 0.95 | Mặc định năm 2026 |
| Trọng số giá trị `c_v` | 0.5 | A2C và PPO |
| Trọng số entropy `c_e` | 0.01 | A2C và PPO |
| PPO clip ε | 0.2 | 0.1 rụt rè, 0.3+ không ổn định |
| Các epoch PPO K | 10 | Các minibatch 64 |

## Troubleshooting
type: troubleshooting
from: phases/09-reinforcement-learning/04-q-learning-sarsa/docs/en.md, phases/09-reinforcement-learning/05-dqn/docs/en.md, phases/09-reinforcement-learning/06-policy-gradients-reinforce/docs/en.md, phases/09-reinforcement-learning/07-actor-critic-a2c-a3c/docs/en.md, phases/09-reinforcement-learning/08-ppo/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Các giá trị Q ước lượng quá cao | `max` trên Q nhiễu bị chệch lên | Double DQN hoặc Double Q-learning |
| DQN phân kỳ | Bộ ba chết chóc | Giữ mạng mục tiêu và replay buffer |
| DQN overfit sớm | Các gradient trên ~20 mẫu | Chờ vài nghìn chuyển tiếp |
| Chính sách dừng khám phá | Sụp đổ entropy | Thưởng entropy, `c_e` trên 0 |
| Policy gradient bùng nổ | Các return khổng lồ | Chuẩn hóa G về ~N(0, 1) mỗi batch |
| Actor học nhiễu | Critic vẫn ngẫu nhiên | Warmup critic, giảm LR actor |
| KL trung bình PPO qua 0.1 | Quá nhiều epoch hoặc LR cao | Giảm `K_EPOCHS` hoặc `LR` |
| Tỷ phần clip gần 0 | Clip không bao giờ kích hoạt | Tăng `LR` hoặc `K_EPOCHS` |

## Abbreviations
type: glossary
from: phases/09-reinforcement-learning/04-q-learning-sarsa/docs/en.md, phases/09-reinforcement-learning/05-dqn/docs/en.md, phases/09-reinforcement-learning/07-actor-critic-a2c-a3c/docs/en.md, phases/09-reinforcement-learning/08-ppo/docs/en.md

- **TD**: temporal difference. Cập nhật sau mỗi bước từ một mục tiêu bootstrap.
- **SARSA**: bộ (s, a, r, s', a'). TD on-policy.
- **GLIE**: Greedy in the Limit with Infinite Exploration. Điều kiện ε.
- **DQN**: Q-learning với một Q neural, replay buffer và mạng mục tiêu.
- **GAE**: Generalized Advantage Estimation. Tổng có trọng số các advantage n bước.
- **A2C, A3C**: actor-critic đồng bộ theo batch, hoặc bất đồng bộ theo luồng.
- **TRPO**: Trust Region Policy Optimization. Ràng buộc KL, các gradient liên hợp.
- **PPO**: Proximal Policy Optimization. Tỷ lệ importance được clip.

## Questions
type: qa
from: phases/09-reinforcement-learning/04-q-learning-sarsa/docs/en.md, phases/09-reinforcement-learning/06-policy-gradients-reinforce/docs/en.md, phases/09-reinforcement-learning/08-ppo/docs/en.md, phases/09-reinforcement-learning/07-actor-critic-a2c-a3c/docs/en.md

- **Tại sao Q-learning off-policy?** `max` giả định chính sách tham lam, bất kể hành động agent thực hiện.
- **Tại sao SARSA an toàn hơn trên vách đá?** Nó đặt nhiễu khám phá vào các giá trị Q của nó.
- **Tại sao các phương pháp giá trị yếu trên các hành động liên tục?** `argmax` trên một mô-men xoắn 10 chiều khó.
- **Tại sao một baseline không chệch?** Kỳ vọng baseline nhân gradient log-policy là 0.
- **Tại sao PPO có thể dùng lại một rollout?** Clip dừng cập nhật khi chính sách trôi quá xa.
- **Lỗi PPO phổ biến nhất?** Một dấu bị đảo. Tối thiểu hóa số âm của surrogate được clip.
