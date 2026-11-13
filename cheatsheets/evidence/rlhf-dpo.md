# Evidence: cheatsheets/rlhf-dpo.md

Abbreviations: RM9 = phases/09-reinforcement-learning/09-reward-modeling-rlhf, L07 = phases/10-llms-from-scratch/07-rlhf, L08 = phases/10-llms-from-scratch/08-dpo, FAM = phases/18-ethics-safety-alignment/03-direct-preference-optimization-family, CAP = phases/19-capstone-projects/40-dpo-from-scratch. d = docs/en.md, c = code/main.py.

## RLHF against DPO (comparison, 8 rows)
- Các mô hình cần huấn luyện 3 so với 1: L08/d:123
- Các vòng lặp huấn luyện 3 so với 2: L08/d:124
- Các siêu tham số: L08/d:125
- Mô hình phần thưởng riêng so với ngầm định: L08/d:126
- PPO phức tạp, không ổn định so với có giám sát, ổn định: L08/d:127, L08/d:129
- 3-4 mô hình so với 2 trong bộ nhớ: L08/d:128, L08/d:131
- DPO khoảng một phần ba tính toán: L08/d:137
- Vòng lặp online RLHF so với tập dữ liệu cố định DPO: L08/d:147

## Use X when (tips, 7)
- DPO cho 5,000-20,000 cặp, tính toán giới hạn, lặp nhanh: L08/d:135-139
- RLHF cho quy mô lớn, phần thưởng phức tạp, alignment lặp đi lặp lại: L08/d:143-147
- SimPO nếu độ chệch độ dài rõ ràng: FAM/d:117, loại bỏ tham chiếu: L08/d:157
- KTO cho phản hồi nhị phân không ghép cặp: FAM/d:118
- ORPO một giai đoạn, không có checkpoint SFT riêng: FAM/d:103, FAM/d:119
- BPO cho các log-prob chosen suy giảm: FAM/d:120
- IPO khi các mức độ thay đổi và DPO bão hòa: FAM/d:121

## RLHF pipeline (architecture, 6 nodes)
- Mô hình SFT, giai đoạn 1: L07/d:37, L07/d:45-47
- Các cặp ưu tiên (prompt, winner, loser), những người chú thích: L07/d:51-52, L07/d:79
- Chính sách được khởi tạo từ SFT: L07/d:57, RM9/d:40
- Mô hình phần thưởng, head vô hướng, Bradley-Terry: L07/d:75, L07/d:81, RM9/d:36
- Tham chiếu SFT đóng băng: L07/d:58, RM9/d:40
- Cập nhật PPO với phần thưởng trừ beta KL: L07/d:61-63, L07/d:122

## One DPO epoch (flow, 6 steps)
1. các log-prob tham chiếu được lưu một lần dưới torch.no_grad(): CAP/c:462-470
2. sequence_log_prob cộng các log-prob completion, không có đóng góp vị trí prompt: CAP/c:195-233, CAP/d:150, CAP/c:481-482
3. margin = diff_w - diff_l: CAP/c:250-252
4. loss = -F.logsigmoid(z), z = beta * margin: CAP/c:253-255
5. opt.zero_grad(), loss.backward(), opt.step() trên Adam: CAP/c:461, CAP/c:484-486
6. run_demo trả về 1 khi biên không tăng hoặc loss không giảm: CAP/c:552-558

## DPO loss and reference freeze (annotated-code, 10 lines)
- diff_w, diff_l, margin, z, loss: CAP/c:250-255
- policy.load_state_dict(reference.state_dict()): CAP/c:372
- vòng lặp requires_grad = False: CAP/c:374-375
- mục tiêu và loss IPO: CAP/c:277-278

## Reward model and KL reward (annotated-code, 8 lines)
- p = sigmoid(r_pos - r_neg), grad_scale = 1 - p: RM9/c:41-42
- w[t] += lr * grad_scale * c: RM9/c:44
- kl_term và reward = rm_score - beta * kl_term: RM9/c:104-105
- các advantage được chuẩn hóa: RM9/c:110-113
- tỷ lệ và điều kiện được clip: RM9/c:118-119

## Tasks in code (task-table, 8)
- train_rm(n_pairs=500, lr=0.1): RM9/c:34
- rlhf_loop(w, updates=300, beta=0.1, ...): RM9/c:90
- PPOConfig(... init_kl_coef=0.05, target_kl=6.0, adap_kl_ctrl=True): RM9/d:150-151
- dpo_train(..., num_epochs=5, lr=5e-6, beta=0.1): L08/c:141-147
- betas=[0.01, 0.1, 0.3, 1.0]: L08/c:457
- sequence_log_prob(policy, prompt, chosen): CAP/c:481
- python3 code/main.py cho bộ so sánh sáu loss: FAM/c:10
- sys.exit(run_demo()): CAP/c:562-563

## Losses (concepts, 6)
- Bradley-Terry loss RM: RM9/d:30-32
- phần thưởng ngầm định, Z(x) triệt tiêu: L08/d:50, L08/d:64, FAM/d:34-37
- DPO loss: L08/d:69, FAM/d:46-49
- IPO, mục tiêu 1/(2 beta), có giới hạn: FAM/d:63, FAM/d:66
- SimPO, chuẩn hóa độ dài, biên gamma, không tham chiếu: FAM/d:80-90
- dấu gradient -beta (1 - sigma(z)): CAP/d:95-98

## Defaults (defaults, 8)
- RLHF beta 0.01-0.05: RM9/d:45
- InstructGPT beta 0.02, lr=1.5e-5, 4 epoch PPO: L07/d:113
- PPO clip epsilon 0.2: L07/d:136
- TRL init_kl_coef 0.05, target_kl=6.0: RM9/d:150-151
- DPO beta 0.1, điểm phù hợp nhất 0.1 đến 0.3: L08/d:289, L08/d:507
- DPO lr 5e-6, 5 epoch: L08/d:340
- DPOConfig beta 0.2, lr 1e-3, epoch 30: CAP/c:357-359
- warmup_epochs 8, pretrain tham chiếu: CAP/c:361

## Troubleshooting (troubleshooting, 8)
- phần thưởng tăng, đánh giá con người phẳng, dừng sớm, tăng beta, mở rộng dữ liệu: RM9/d:166
- hacking độ dài, phần thưởng chuẩn hóa độ dài: RM9/d:167, SimPO FAM/d:90
- KL qua ~5-10: RM9/d:116, beta thích nghi RM9/d:169
- beta quá cao, hầu như không thay đổi: RM9/d:169
- Degraded Chosen Response, BPO: FAM/d:55, FAM/d:107
- chênh lệch không bị chặn, giới hạn IPO 1/(2 beta): FAM/d:54, FAM/d:66
- RM ít nhất lớn bằng chính sách: RM9/d:168
- ~30% nhãn nhiễu, dữ liệu được lọc theo đồng thuận, temperature BT: RM9/d:170

## Questions (qa, 5)
- theo cặp so với các điểm tuyệt đối: L07/d:89
- KL giữ chính sách gần đa tạp RM: RM9/d:48
- token cuối thấy toàn bộ chuỗi: L07/d:268
- bốn lượt truyền xuôi mỗi cặp: L08/d:273
- Các DAA vẫn tối ưu quá mức: FAM/d:111-113
