# Evidence: cheatsheets/reinforcement-learning.md

P09 = phases/09-reinforcement-learning. L01 = P09/01-mdps-states-actions-rewards, L02 = P09/02-dynamic-programming, L03 = P09/03-monte-carlo-methods, L04 = P09/04-q-learning-sarsa, L05 = P09/05-dqn, L06 = P09/06-policy-gradients-reinforce, L07 = P09/07-actor-critic-a2c-a3c, L08 = P09/08-ppo, L09 = P09/09-reward-modeling-rlhf, L12 = P09/12-rl-for-games. All doc paths are docs/en.md.

## Architecture: PPO training loop (7 nodes)
- envs "N parallel envs, T steps each": L08/docs/en.md:57; L08/code/main.py:67 (n_envs, horizon)
- actor "Actor, softmax policy": L08/code/main.py:34-42, 73; L07/docs/en.md:28
- buf "Rollout buffer, s, a, r, log_pi_old": L08/docs/en.md:60, 76-89; L08/code/main.py:76-83
- critic "Critic, v_old per state": L08/code/main.py:81; L07/docs/en.md:29
- gae "GAE, advantages, returns": L08/docs/en.md:58, 93-95; L08/code/main.py:90-100
- clip "Clipped surrogate, K epochs, minibatches": L08/docs/en.md:60-63, 66; L08/code/main.py:123-127
- diag "Diagnostics, mean KL, clip fraction": L08/docs/en.md:131-134; L08/code/main.py:157-158
- các cạnh action, transition, value, advantage, update: L08/docs/en.md:57-64

## Flow: RLHF in three stages
1. SFT trên các minh họa của con người: L09/docs/en.md:24
2. các hàng prompt, chosen, rejected: L09/docs/en.md:28, 132
3. head vô hướng trên mô hình SFT, Bradley-Terry loss: L09/docs/en.md:30-36
4. chính sách từ SFT, tham chiếu đóng băng: L09/docs/en.md:40
5. điểm RM trừ beta KL: L09/docs/en.md:43
6. PPO trên chính sách cấp token: L09/docs/en.md:46
7. KL trung bình qua khoảng 5 đến 10: L09/docs/en.md:116

## Concepts: Value formulas
- bộ MDP: L01/docs/en.md:181
- Return: L01/docs/en.md:32
- Bellman V: L01/docs/en.md:38
- Lặp giá trị: L02/docs/en.md:34
- TD(0): L04/docs/en.md:27
- Q-learning: L04/docs/en.md:35
- SARSA: L04/docs/en.md:43
- DQN loss trên replay D: L05/docs/en.md:29, 32

## Concepts: Policy formulas
- Policy gradient: L06/docs/en.md:27 (chỉ số dưới quỹ đạo được bỏ đi)
- Advantage TD delta_t: L07/docs/en.md:34
- GAE: L07/docs/en.md:47
- tỷ lệ PPO: L08/docs/en.md:27 (viết inline như một thương)
- PPO clip: L08/docs/en.md:35 (đối số theta được bỏ đi)
- Bradley-Terry: L09/docs/en.md:32
- phần thưởng RLHF: L09/docs/en.md:43
- advantage GRPO trên G mẫu: L12/docs/en.md:57

## Command table: Choose a method
- mô hình đã biết dạng bảng, VI hoặc PI: L02/docs/en.md:153
- chỉ các mẫu dạng bảng, Q-learning: L04/docs/en.md:136
- on-policy quan trọng về an toàn, SARSA hoặc Expected SARSA: L04/docs/en.md:137
- nhiều chiều, DQN, Double DQN trong production: L04/docs/en.md:138; L05/docs/en.md:137
- điều khiển liên tục, PPO Gaussian hoặc SAC và TD3: L08/docs/en.md:153; L04/docs/en.md:139
- alignment LLM, DPO trước, RLHF-PPO với KL: L09/docs/en.md:179, 186; L08/docs/en.md:155
- suy luận LLM, GRPO với bộ xác minh: L09/docs/en.md:180
- các trò chơi bàn cờ, AlphaZero hoặc MuZero: L12/docs/en.md:160

## Task table: Update lines
- G = r + gamma * G: L03/docs/en.md:80
- epsilon greedy: L03/docs/en.md:116-117 (hai dòng được nối)
- mục tiêu Q-learning: L04/docs/en.md:103
- mục tiêu SARSA: L04/docs/en.md:83
- bước TD: L04/docs/en.md:84, 104
- đồng bộ mục tiêu DQN: L05/docs/en.md:126-127 (hai dòng được nối)
- phần thưởng RLHF với KL: L09/docs/en.md:109
- advantage GRPO: L12/docs/en.md:123

## Annotated code: PPO clipped update (14 lines)
- rút gọn từ L08/code/main.py:130-155. Giữ 130-134, 136, 148-155. Các dòng 143-146 (if not clipped ... else 0.0) được nối thành một biểu thức điều kiện. clip_hits và các dòng kl 137-141 được bỏ đi.
- chú thích "các advantage được chuẩn hóa mỗi minibatch": L08/code/main.py:128
- chú thích "được clip nghĩa là gradient bằng không": L08/docs/en.md:123
- chú thích "xác suất mới trên cũ": L08/docs/en.md:30

## Defaults and numbers
- gamma 0.99, chân trời 1/(1 - gamma), 100 bước: L01/docs/en.md:28, 120
- alpha và epsilon dạng bảng 0.1, GridWorld 4x4: L04/docs/en.md:115
- PPO clip 0.2, 0.1 rụt rè, 0.3 không ổn định: L08/docs/en.md:45, 139
- c_v 0.5: L08/docs/en.md:53; L07/docs/en.md:62
- c_e 0.01: L08/docs/en.md:53; L07/docs/en.md:62
- GAE lambda 0.95, 0 là TD, 1 là MC: L07/docs/en.md:50
- RLHF beta 0.01-0.05, giữ chính sách gần SFT: L09/docs/en.md:45
- GRPO G 8, 8 đến 64 tiêu chuẩn, dưới 4 nhiễu: L12/docs/en.md:117, 147

## Troubleshooting
- KL trung bình qua 0.1, giảm K_EPOCHS hoặc LR: L08/docs/en.md:133, 140
- tỷ phần clip gần 0, tăng LR hoặc K_EPOCHS: L08/docs/en.md:134
- tỷ phần clip 0.5 và hơn, giảm chúng: L08/docs/en.md:134
- phần thưởng tăng, đánh giá con người giảm: L09/docs/en.md:166
- hacking độ dài: L09/docs/en.md:167
- độ chệch max, Double DQN: L04/docs/en.md:126; L05/docs/en.md:137
- bộ ba chết chóc, giữ mạng mục tiêu và replay: L05/docs/en.md:135
- sụp đổ entropy, thưởng entropy: L06/docs/en.md:139; L07/docs/en.md:136

## Abbreviations (glossary)
- MDP: L01/docs/en.md:1, 181
- TD: L04/docs/en.md:1, 16
- DQN replay, mạng mục tiêu, reward clipping: L05/docs/en.md:1, 14-18
- A2C đồng bộ, các môi trường song song theo batch: L07/docs/en.md:52, 126
- GAE tổng có trọng số các phần dư TD: L07/docs/en.md:44-47
- PPO tỷ lệ được clip, nhiều epoch: L08/docs/en.md:1, 3
- RLHF SFT, RM, PPO: L09/docs/en.md:16
- GRPO Group Relative Policy Optimization, không critic: L12/docs/en.md:57, 209

## Questions
- on-policy so với off-policy: L03/docs/en.md:201-202
- Q-learning max so với hành động tiếp theo SARSA, thận trọng: L04/docs/en.md:32, 38, 46, 48
- baseline không chệch, phương sai thấp hơn: L06/docs/en.md:34-36
- KL giữ chính sách gần dữ liệu RM: L09/docs/en.md:48
- GRPO giảm một nửa bộ nhớ, chuẩn hóa theo prompt, phần thưởng thưa: L12/docs/en.md:76

## Tips
- năm bộ MDP trước: L01/docs/en.md:144
- kiểm tra đối chiếu với DP V*: L02/docs/en.md:16; L04/docs/en.md:119
- epsilon 1.0 xuống 0.01 trong 10% đầu tiên: L05/docs/en.md:136
- chuẩn hóa các advantage mỗi batch: L07/docs/en.md:133; L08/docs/en.md:142
- exp(log_new - log_old) để ổn định về số: L08/docs/en.md:144
- K = 10 epoch, các minibatch 64: L08/docs/en.md:66
