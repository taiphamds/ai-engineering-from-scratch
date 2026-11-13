---
id: reinforcement-learning
title: Reinforcement Learning
code: RL
subtitle: MDP, các phương pháp giá trị, policy gradient, PPO, RLHF và GRPO. Các công thức, dòng cập nhật và chẩn đoán từ Phase 9.
hue: 75
sources: phases/09-reinforcement-learning/01-mdps-states-actions-rewards, phases/09-reinforcement-learning/02-dynamic-programming, phases/09-reinforcement-learning/03-monte-carlo-methods, phases/09-reinforcement-learning/04-q-learning-sarsa, phases/09-reinforcement-learning/05-dqn, phases/09-reinforcement-learning/06-policy-gradients-reinforce, phases/09-reinforcement-learning/07-actor-critic-a2c-a3c, phases/09-reinforcement-learning/08-ppo, phases/09-reinforcement-learning/09-reward-modeling-rlhf, phases/09-reinforcement-learning/12-rl-for-games
source_hash: a115ea75e61f42aa
---

## PPO training loop
type: architecture
from: phases/09-reinforcement-learning/08-ppo/docs/en.md, phases/09-reinforcement-learning/08-ppo/code/main.py, phases/09-reinforcement-learning/07-actor-critic-a2c-a3c/docs/en.md

```arch
node | envs | 1,1 | N parallel envs | T steps each
node | actor | 2,1 | Actor | softmax policy
node | buf | 1,2 | Rollout buffer | s, a, r, log_pi_old
node | critic | 2,2 | Critic | v_old per state
node | gae | 1,3 | GAE | advantages, returns
node | clip | 2,3 | Clipped surrogate | K epochs, minibatches
node | diag | 1,4 | Diagnostics | mean KL, clip fraction
edge | actor | envs | action
edge | envs | buf | transition
edge | critic | buf | value
edge | buf | gae |
edge | gae | clip | advantage
edge | clip | actor | update
edge | clip | diag |
```

## RLHF in three stages
type: flow
from: phases/09-reinforcement-learning/09-reward-modeling-rlhf/docs/en.md

1. **SFT**: fine tune mô hình nền trên các minh họa của con người.
2. **Dữ liệu ưu tiên**: thu thập các hàng prompt, chosen và rejected.
3. **Mô hình phần thưởng**: huấn luyện một head vô hướng trên mô hình SFT với Bradley-Terry loss.
4. **Chính sách và tham chiếu**: bắt đầu chính sách từ SFT. Đóng băng một bản sao làm tham chiếu.
5. **Phần thưởng**: điểm RM trừ $\beta$ nhân KL đến tham chiếu.
6. **PPO**: cập nhật chính sách cấp token đối chiếu với phần thưởng đó.
7. **Giám sát**: theo dõi KL trung bình. Qua khoảng 5 đến 10, drift hoặc reward hacking bắt đầu.

## Value formulas
type: concepts
from: phases/09-reinforcement-learning/01-mdps-states-actions-rewards/docs/en.md, phases/09-reinforcement-learning/02-dynamic-programming/docs/en.md, phases/09-reinforcement-learning/04-q-learning-sarsa/docs/en.md, phases/09-reinforcement-learning/05-dqn/docs/en.md

- **MDP**: bộ $(S, A, P, R, \gamma)$ với tính chất Markov.
- **Return**: $G_t = r_t + \gamma r_{t+1} + \gamma^2 r_{t+2} + \ldots$
- **Bellman V**: $V^\pi(s) = \sum_a \pi(a \mid s) \sum_{s', r} P(s', r \mid s, a) [r + \gamma V^\pi(s')]$
- **Lặp giá trị**: $V(s) \leftarrow \max_a \sum_{s',r} P(s',r \mid s,a) [r + \gamma V(s')]$
- **TD(0)**: $V(s) \leftarrow V(s) + \alpha [r + \gamma V(s') - V(s)]$
- **Q-learning**: $Q(s, a) \leftarrow Q(s, a) + \alpha [r + \gamma \max_{a'} Q(s', a') - Q(s, a)]$
- **SARSA**: $Q(s, a) \leftarrow Q(s, a) + \alpha [r + \gamma Q(s', a') - Q(s, a)]$
- **DQN loss**: $(r + \gamma \max_{a'} Q(s', a'; \theta^-) - Q(s, a; \theta))^2$ trên các mẫu replay.

## Policy formulas
type: concepts
from: phases/09-reinforcement-learning/06-policy-gradients-reinforce/docs/en.md, phases/09-reinforcement-learning/07-actor-critic-a2c-a3c/docs/en.md, phases/09-reinforcement-learning/08-ppo/docs/en.md, phases/09-reinforcement-learning/09-reward-modeling-rlhf/docs/en.md, phases/09-reinforcement-learning/12-rl-for-games/docs/en.md

- **Policy gradient**: $\nabla J(\theta) = \mathbb{E}[ \sum_t G_t \cdot \nabla_\theta \log \pi_\theta(a_t \mid s_t) ]$
- **Advantage TD**: $\delta_t = r_{t+1} + \gamma V(s_{t+1}) - V(s_t)$
- **GAE**: $A_t^{\text{GAE}} = \sum_{l=0}^{\infty} (\gamma \lambda)^l \delta_{t+l}$
- **Tỷ lệ PPO**: $r_t(\theta) = \pi_\theta(a_t \mid s_t) / \pi_{\theta_{\text{old}}}(a_t \mid s_t)$
- **PPO clip**: $\mathbb{E}_t [ \min( r_t A_t, \mathop{\mathrm{clip}}(r_t, 1-\epsilon, 1+\epsilon) A_t ) ]$
- **Bradley-Terry**: $L(\phi) = -\mathbb{E}[ \log \sigma(R_\phi(x, y_+) - R_\phi(x, y_-)) ]$
- **Phần thưởng RLHF**: $R_\phi(x, y) - \beta \cdot \mathrm{KL}(\pi_\theta \Vert \pi_{\text{ref}})$
- **Advantage GRPO**: $A_i = (r_i - \text{mean}_r) / \text{std}_r$ trên $G$ mẫu của một prompt.

## Choose a method
type: command-table
from: phases/09-reinforcement-learning/02-dynamic-programming/docs/en.md, phases/09-reinforcement-learning/04-q-learning-sarsa/docs/en.md, phases/09-reinforcement-learning/05-dqn/docs/en.md, phases/09-reinforcement-learning/08-ppo/docs/en.md, phases/09-reinforcement-learning/09-reward-modeling-rlhf/docs/en.md, phases/09-reinforcement-learning/12-rl-for-games/docs/en.md

| Tình huống | Phương pháp |
|---|---|
| MDP dạng bảng nhỏ, mô hình đã biết | lặp giá trị hoặc lặp chính sách |
| MDP dạng bảng nhỏ, chỉ các mẫu | Q-learning |
| On-policy, quan trọng về an toàn | SARSA hoặc Expected SARSA |
| Trạng thái nhiều chiều, các hành động rời rạc | DQN, với Double DQN trong production |
| Điều khiển liên tục | PPO với chính sách Gaussian, hoặc SAC và TD3 |
| Alignment LLM từ các ưu tiên | DPO trước, RLHF-PPO với mức phạt KL |
| Suy luận toán và mã LLM | GRPO với một phần thưởng bộ xác minh |
| Các trò chơi bàn cờ hai người | AlphaZero hoặc MuZero |

## Update lines
type: task-table
from: phases/09-reinforcement-learning/03-monte-carlo-methods/docs/en.md, phases/09-reinforcement-learning/04-q-learning-sarsa/docs/en.md, phases/09-reinforcement-learning/05-dqn/docs/en.md, phases/09-reinforcement-learning/09-reward-modeling-rlhf/docs/en.md, phases/09-reinforcement-learning/12-rl-for-games/docs/en.md

| Tác vụ | Mã |
|---|---|
| Return, quét ngược | `G = r + gamma * G` |
| Khám phá với epsilon greedy | `if random() < epsilon: return choice(ACTIONS)` |
| Mục tiêu Q-learning | `target = r + (gamma * max(Q[s_next].values()) if not done else 0.0)` |
| Mục tiêu SARSA | `target = r + (gamma * Q[s_next][a_next] if not done else 0.0)` |
| Bước TD | `Q[s][a] += alpha * (target - Q[s][a])` |
| Đồng bộ mạng mục tiêu DQN | `if steps % sync_every == 0: target = copy(online)` |
| Phần thưởng RLHF với KL | `reward = dot(w, bag([token])) - beta * kl(probs, probs_ref)` |
| Advantage nhóm GRPO | `advs = [(r - mean_r) / std_r for r in rewards]` |

## PPO clipped update
type: annotated-code
lang: python
from: phases/09-reinforcement-learning/08-ppo/code/main.py

```python
for rec, adv in zip(mb, adv_norm):                 # advantages normalized per minibatch
    x = rec["x"]
    probs = softmax(logits(theta, x))              # current policy
    logp = math.log(max(probs[rec["a"]], 1e-12))
    ratio = math.exp(logp - rec["log_pi_old"])     # new over old probability
    clipped = (adv > 0 and ratio > 1 + eps) or (adv < 0 and ratio < 1 - eps)
    pg_scale = 0.0 if clipped else ratio * adv     # clipped means zero gradient
    for action in range(N_ACTIONS):
        grad_logpi = (1.0 if action == rec["a"] else 0.0) - probs[action]
        for j in range(N_FEAT):
            theta[action][j] += lr_a * pg_scale * grad_logpi * x[j]
    err = rec["ret"] - value(w, x)                 # critic error
    for j in range(N_FEAT):
        w[j] += lr_v * err * x[j]                  # critic step
```

## Defaults and numbers
type: defaults
from: phases/09-reinforcement-learning/01-mdps-states-actions-rewards/docs/en.md, phases/09-reinforcement-learning/04-q-learning-sarsa/docs/en.md, phases/09-reinforcement-learning/07-actor-critic-a2c-a3c/docs/en.md, phases/09-reinforcement-learning/08-ppo/docs/en.md, phases/09-reinforcement-learning/09-reward-modeling-rlhf/docs/en.md, phases/09-reinforcement-learning/12-rl-for-games/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Chiết khấu $\gamma$ | 0.99 | chân trời khoảng $1 / (1 - \gamma)$, nên 100 bước |
| $\alpha$ và $\epsilon$ dạng bảng | 0.1 | Q-learning và SARSA trên GridWorld 4x4 |
| PPO clip $\epsilon$ | 0.2 | 0.1 quá rụt rè, 0.3 và hơn không ổn định |
| Hệ số giá trị $c_v$ | 0.5 | PPO và A2C |
| Hệ số entropy $c_e$ | 0.01 | PPO và A2C |
| GAE $\lambda$ | 0.95 | 0 là TD, 1 là MC |
| RLHF KL $\beta$ | 0.01-0.05 | giữ chính sách gần SFT |
| Kích thước nhóm GRPO $G$ | 8 | 8 đến 64 là tiêu chuẩn, dưới 4 nhiễu |

## Troubleshooting
type: troubleshooting
from: phases/09-reinforcement-learning/04-q-learning-sarsa/docs/en.md, phases/09-reinforcement-learning/05-dqn/docs/en.md, phases/09-reinforcement-learning/06-policy-gradients-reinforce/docs/en.md, phases/09-reinforcement-learning/07-actor-critic-a2c-a3c/docs/en.md, phases/09-reinforcement-learning/08-ppo/docs/en.md, phases/09-reinforcement-learning/09-reward-modeling-rlhf/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| KL trung bình qua 0.1 | chính sách trôi xa chính sách cũ | giảm `K_EPOCHS` hoặc `LR` |
| Tỷ phần clip gần 0 | clip không bao giờ kích hoạt | tăng `LR` hoặc `K_EPOCHS` |
| Tỷ phần clip 0.5 hoặc hơn | overfit vào rollout | giảm `LR` hoặc `K_EPOCHS` |
| Phần thưởng tăng, đánh giá con người giảm | reward hacking RM | dừng sớm, tăng $\beta$, mở rộng dữ liệu RM |
| Các phản hồi dài hơn | RM thưởng độ dài | phần thưởng chuẩn hóa độ dài |
| Các giá trị Q quá cao | độ chệch max trên Q nhiễu | Double DQN |
| DQN phân kỳ | bộ ba chết chóc | giữ mạng mục tiêu và replay buffer |
| Chính sách dừng khám phá | sụp đổ entropy | thưởng entropy với $c_e > 0$ |

## Abbreviations
type: glossary
from: phases/09-reinforcement-learning/01-mdps-states-actions-rewards/docs/en.md, phases/09-reinforcement-learning/04-q-learning-sarsa/docs/en.md, phases/09-reinforcement-learning/05-dqn/docs/en.md, phases/09-reinforcement-learning/07-actor-critic-a2c-a3c/docs/en.md, phases/09-reinforcement-learning/08-ppo/docs/en.md, phases/09-reinforcement-learning/09-reward-modeling-rlhf/docs/en.md, phases/09-reinforcement-learning/12-rl-for-games/docs/en.md

- **MDP**: Markov Decision Process. Các trạng thái, hành động, chuyển tiếp, phần thưởng, chiết khấu.
- **TD**: Temporal Difference. Cập nhật từ một mục tiêu bootstrap một bước.
- **DQN**: Deep Q-Network. Q-learning với replay, mạng mục tiêu và reward clipping.
- **A2C**: Advantage Actor-Critic. Các môi trường song song theo batch đồng bộ.
- **GAE**: Generalized Advantage Estimation. Tổng có trọng số các phần dư TD.
- **PPO**: Proximal Policy Optimization. Tỷ lệ importance được clip, nhiều epoch.
- **RLHF**: Reinforcement Learning from Human Feedback. SFT, rồi RM, rồi PPO.
- **GRPO**: Group Relative Policy Optimization. Biến thể PPO không có critic.

## Questions
type: qa
from: phases/09-reinforcement-learning/03-monte-carlo-methods/docs/en.md, phases/09-reinforcement-learning/04-q-learning-sarsa/docs/en.md, phases/09-reinforcement-learning/06-policy-gradients-reinforce/docs/en.md, phases/09-reinforcement-learning/09-reward-modeling-rlhf/docs/en.md, phases/09-reinforcement-learning/12-rl-for-games/docs/en.md

- **On-policy hay off-policy?** On-policy học từ dữ liệu của chính nó. Off-policy học từ dữ liệu của một chính sách khác.
- **Q-learning hay SARSA?** Q-learning bootstrap trên max. SARSA sử dụng hành động tiếp theo nó thực hiện và thận trọng hơn.
- **Tại sao trừ một baseline?** Nó giữ gradient không chệch và giảm phương sai.
- **Tại sao KL trong RLHF?** Nó giữ chính sách gần dữ liệu nơi RM được huấn luyện.
- **Tại sao GRPO cho suy luận?** Không có mạng giá trị, nên một nửa bộ nhớ. Chuẩn hóa theo prompt phù hợp các phần thưởng thưa.

## Tips
type: tips
from: phases/09-reinforcement-learning/01-mdps-states-actions-rewards/docs/en.md, phases/09-reinforcement-learning/02-dynamic-programming/docs/en.md, phases/09-reinforcement-learning/05-dqn/docs/en.md, phases/09-reinforcement-learning/07-actor-critic-a2c-a3c/docs/en.md, phases/09-reinforcement-learning/08-ppo/docs/en.md

- Viết năm bộ MDP trước khi bạn viết một vòng lặp huấn luyện.
- Kiểm tra một agent dạng bảng đối chiếu với giá trị DP $V^{\ast}$.
- Giảm $\epsilon$ từ 1.0 xuống 0.01 trong 10% huấn luyện đầu tiên.
- Chuẩn hóa các advantage mỗi batch về trung bình bằng không và độ lệch chuẩn đơn vị.
- Tính tỷ lệ bằng exp(log_new trừ log_old) để ổn định về số.
- Bắt đầu PPO với $K = 10$ epoch và các minibatch 64.
