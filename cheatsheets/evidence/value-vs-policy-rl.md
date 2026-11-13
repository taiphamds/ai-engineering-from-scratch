# Evidence: cheatsheets/value-vs-policy-rl.md

Abbreviations: R = phases/09-reinforcement-learning. L04 = R/04-q-learning-sarsa, L05 = R/05-dqn, L06 = R/06-policy-gradients-reinforce, L07 = R/07-actor-critic-a2c-a3c, L08 = R/08-ppo. d = docs/en.md, c = code/main.py.

## Four methods side by side (comparison, 7 rows)
- Học: bảng Q L04/d:70, Q(s, a; theta) neural L05/d:14, chính sách pi_theta L06/d:14, actor và critic L07/d:28-29
- Chọn hành động: epsilon-greedy L04/d:38, L05/d:115, lấy mẫu từ pi L06/d:14, L07/d:28
- Dữ liệu: off-policy so với on-policy L04/d:38, L04/d:46, replay L05/d:36, một lần cập nhật rồi bỏ đi L06/d:141, A2C một lần cập nhật L07/d:135, PPO K epoch L08/d:3, L08/d:60
- Mục tiêu: mục tiêu max L04/d:35, mạng mục tiêu theta^- L05/d:29-32, return G_t L06/d:27-30, GAE L07/d:47, L08/d:58
- Độ chệch và phương sai: độ chệch TD, phương sai thấp hơn L04/d:16, max bị chệch lên trên L04/d:126, phương sai REINFORCE L06/d:34, advantage TD có phương sai thấp hơn nhiều L07/d:34
- Hành động liên tục: argmax không hoạt động L06/d:12, chuyển sang SAC / TD3 L05/d:150, L05/d:181, chính sách Gaussian L06/d:61, L06/d:151
- GridWorld đồ chơi: ~2,000 episode L04/d:115, ~500 episode L05/d:131, ~500 episode với baseline L06/d:134, PPO epsilon 0.2, K 4 L08/d:189

## Use X when (tips, 8)
- Q-learning dạng bảng nhỏ, học trực tiếp chính sách tối ưu: L04/d:136
- SARSA / Expected SARSA on-policy đòi hỏi an toàn cao, thận trọng: L04/d:137
- DQN trạng thái nhiều chiều, off-policy tham chiếu: L04/d:138, L05/d:145
- REINFORCE hiếm khi được chạy, loss = -advantage * log_prob: L06/d:147, L06/d:158
- A2C dựa trên GPU chiếm ưu thế: L07/d:54, L07/d:126
- PPO mặc định cho MuJoCo, Atari, RLHF: L08/d:149-155
- SAC / TD3 điều khiển liên tục, DQN không có mạng chính sách: L05/d:150
- GRPO LLM suy luận, PPO không có critic: L08/d:157

## DQN training loop (architecture, 5 nodes)
- Môi trường, GridWorld 4x4: L05/c:5, L05/c:154
- Dung lượng replay buffer 2000: L05/c:122-123, L05/c:140-142
- Mạng online, minibatch 32, hành động epsilon-greedy: L05/c:119, L05/c:124, L05/c:137, L05/c:143-145
- Mạng mục tiêu là bản sao đóng băng, sao chép mỗi 200 bước: L05/c:120, L05/c:127, L05/c:147-148, L05/d:38
- train_step với sai số TD bình phương, y = r + gamma * max(q_next): L05/c:69, L05/c:85-88

## PPO training loop (flow, 8 steps)
1. N x T chuyển tiếp qua N môi trường: L08/d:57, L08/c:67
2. log_pi_old được lưu tại thời điểm rollout: L08/d:91, L08/c:82
3. GAE, đóng băng, chuẩn hóa: L08/d:58, L08/d:95, L08/c:128
4. K epoch trên các minibatch đã xáo trộn: L08/d:60, L08/c:123-127
5. ratio = exp(logp - rec["log_pi_old"]): L08/d:106, L08/c:134
6. các mẫu bị clip nhận gradient bằng không: L08/d:123, L08/c:136, L08/c:143-146
7. MSE giá trị và phần thưởng entropy, bước gradient: L08/d:62-63, L08/d:127
8. bỏ rollout: L08/d:64

## Value side: TD targets (annotated-code, 8 lines)
- a = epsilon_greedy(Q, s, rng, epsilon): L04/c:62
- s_next, r, done = step(s, a): L04/c:63
- best_next = max(Q[s_next].values()), mục tiêu: L04/c:68-69
- a_next và mục tiêu SARSA: L04/c:46-47
- Q[s][a] += alpha * (target - Q[s][a]): L04/c:48, L04/c:70
- cập nhật kết thúc không bootstrap: L04/c:44, L04/c:66

## Policy side: gradient, GAE, clip (annotated-code, 8 lines)
- G = r + gamma * G trong returns_to_go, đảo ngược: L06/c:74-81
- grad = onehot trừ probs: L06/c:97
- cập nhật theta: L06/c:99
- phần dư TD delta: L07/c:88
- cập nhật gae, lam=0.95: L07/c:82, L07/c:89
- ratio = math.exp(logp - rec["log_pi_old"]): L08/c:134
- điều kiện clip: L08/c:136
- pg_scale = 0.0 khi bị clip: L08/c:143-146

## Tasks in code (task-table, 8)
- sarsa(episodes, alpha=0.1, gamma=0.99, ...): L04/c:32
- q_learning(episodes, alpha=0.1, gamma=0.99, ...): L04/c:54
- train_step(online, target, mb, gamma, lr): L05/c:145
- target = clone(online): L05/c:148
- reinforce(episodes, use_baseline=True, ...): L06/c:84, L06/c:139
- gae_advantages(traj, gamma=0.99, lam=0.95): L07/c:82
- actor_critic(episodes, lam=0.95, ...): L07/c:104, L07/c:171
- mean_kl, clip_frac = ppo_update(...): L08/c:112, L08/c:216

## Key formulas (concepts, 8)
- Sai số TD: L04/d:30
- Mục tiêu SARSA với hành động tiếp theo: L04/d:43, L04/d:46
- Loss DQN: L05/d:29
- Mục tiêu Double DQN: L05/d:45
- Policy gradient: L06/d:27
- Advantage A = G - V(s), kỳ vọng không đổi: L07/d:14-17
- Tổng GAE, lambda 0 TD, lambda 1 MC: L07/d:47, L07/d:50
- Hàm thay thế được clip của PPO: L08/d:35

## Defaults (defaults, 8)
- alpha 0.1, epsilon 0.1, cố định alpha trong [0.05, 0.3]: L04/d:115, L04/d:124
- gamma 0.99 trong mã bài học: L04/d:69, L04/d:96, L07/d:90
- đồng bộ mục tiêu 10,000: L05/d:32, L05/d:140
- lambda 0.95 mặc định năm 2026: L07/d:50
- c_v 0.5: L07/d:62, L08/d:53
- c_e 0.01: L07/d:62, L08/d:53
- epsilon 0.2, 0.1 dè dặt, 0.3+ không ổn định: L08/d:45, L08/d:139
- K = 10, minibatch gồm 64: L08/d:66

## Troubleshooting (troubleshooting, 8)
- ước lượng quá cao từ max, Double DQN / Double Q-learning: L04/d:126, L05/d:137
- bộ ba chết chóc, giữ mạng mục tiêu và replay: L05/d:135
- gradient sớm trên ~20 mẫu, chờ vài nghìn chuyển tiếp: L05/d:139
- sụp đổ entropy, phần thưởng entropy, c_e > 0: L06/d:139, L07/d:136
- chuẩn hóa G về ~N(0, 1): L06/d:138
- critic ngẫu nhiên, khởi động critic, giảm LR actor: L07/d:132
- KL trung bình vượt 0.1, giảm K_EPOCHS hoặc LR: L08/d:133
- tỷ lệ clip ~0, tăng LR hoặc K_EPOCHS: L08/d:134

## Abbreviations (glossary, 8)
- TD: L04/d:16, L04/d:181
- Tuple SARSA: L04/d:46
- GLIE: L04/d:185
- DQN: L05/d:194
- GAE: L07/d:44, L07/d:193
- A2C, A3C: L07/d:52-54, L07/d:194-195
- TRPO: L08/d:16
- PPO: L08/d:1, L08/d:18

## Questions (qa, 6)
- max giả định chính sách greedy: L04/d:38
- SARSA tính đến nhiễu khám phá: L04/d:48
- argmax trên mô-men xoắn 10 chiều: L06/d:12
- baseline không chệch, E[b * grad log pi] = 0: L06/d:36
- clip dừng cập nhật sau khi lệch: L08/d:123
- dấu đảo ngược, tối thiểu hóa -L^CLIP: L08/d:145
