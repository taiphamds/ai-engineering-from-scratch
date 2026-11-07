# Evidence: cheatsheets/alignment-training.md

Abbreviations: A = phases/18-ethics-safety-alignment/01-instruction-following-alignment-signal, B = phases/18-ethics-safety-alignment/03-direct-preference-optimization-family, C = phases/18-ethics-safety-alignment/05-constitutional-ai-rlaif, D = phases/10-llms-from-scratch/07-rlhf, E = phases/10-llms-from-scratch/08-dpo. d = docs/en.md, c = code/main.py.

## RLHF vs RLAIF vs DPO (comparison, 8 rows)
- Tín hiệu ưu tiên: người gán nhãn A/d:21, D/d:39. Mô hình phản hồi đọc nguyên tắc C/d:33. Ưu tiên của con người hoặc AI C/d:69
- Mô hình phần thưởng: bắt buộc (huấn luyện riêng) và ngầm định E/d:126. RM trên ưu tiên do AI tạo C/d:33
- Thuật toán RL: PPO (phức tạp, không ổn định) và học có giám sát (ổn định) E/d:127. PPO theo RM C/d:33
- Mô hình cần huấn luyện: 3 (SFT + phần thưởng + chính sách) và 1 (chỉ chính sách) E/d:123. RLAIF giống RLHF: "Mọi thứ khác là pipeline của InstructGPT" C/d:33, 35
- Mô hình trong bộ nhớ: 3-4 và 2 (hiện tại + tham chiếu) E/d:128
- Siêu tham số: E/d:125
- Vòng lặp trực tuyến: RLHF huấn luyện lại RM trên đánh giá mới, DPO dùng tập dữ liệu cố định, CAI dùng tính chất lặp E/d:147
- Thất bại chính: reward hacking A/d:53. Goodhart còn tồn tại, xu nịnh giảm C/d:41. Tỷ lệ chính sách tham chiếu bị tối ưu quá mức B/d:113

## DPO family losses (comparison, 6 rows)
- Dữ liệu: KTO không ghép cặp E/d:153, 163, B/d:76. Cặp cho IPO, SimPO, ORPO B/d:63, 83-87, 99, E/d:164-165
- Chính sách tham chiếu: công thức IPO dùng pi_ref B/d:63. KTO Có, ORPO Không, SimPO Không E/d:163-165, B/d:80, 103
- Sửa vấn đề: khoảng cách không giới hạn B/d:54, 66. Dữ liệu không ghép cặp B/d:76. Thiên kiến độ dài B/d:90. Một giai đoạn, không checkpoint SFT riêng B/d:103
- Dạng loss: IPO sai số bình phương, 1/(2 beta) B/d:60-66. KTO lý thuyết triển vọng, ác cảm mất mát B/d:70-76. SimPO chuẩn hóa độ dài với biên gamma B/d:80-90. ORPO NLL cộng lambda tỷ số odds B/d:94-101
- Hàm đồ chơi: B/c:206, 212, 215, 218
- Mặc định đồ chơi: train_dpo beta 0.1 B/c:77 (IPO dùng train_dpo). train_kto beta 0.1 B/c:130. train_simpo beta 1.5, gamma 0.5 B/c:112-113. train_orpo lam 0.1 B/c:151

## Use X when (tips, 8 bullets)
- DPO với 5,000-20,000 cặp: E/d:135. Khoảng một phần ba lượng tính toán: E/d:137
- SimPO khi thiên kiến độ dài rõ ràng: B/d:117
- KTO cho phản hồi nhị phân không ghép cặp: B/d:118
- ORPO cho pipeline một giai đoạn từ mô hình cơ sở: B/d:119
- BPO cho log-prob của câu trả lời được chọn suy giảm trong log DPO: B/d:120
- IPO khi cường độ ưu tiên biến thiên rộng và DPO bão hòa: B/d:121
- RLHF cho nhiều chiều của "tốt hơn" hoặc vòng lặp trực tuyến: E/d:145, 147
- RLAIF thay người gán nhãn bằng mô hình đọc nguyên tắc tường minh: C/d:19

## InstructGPT pipeline (architecture, 8 nodes, 10 edges)
- Mô hình cơ sở hoàn thành văn bản: A/d:19. Cơ sở sang SFT: D/d:37, 46
- SFT với cross-entropy trên cặp prompt-phản hồi: A/d:27
- Cặp ưu tiên (prompt, bên thắng, bên thua) sinh từ SFT: D/d:51
- Người gán nhãn xếp hạng K completion: A/d:33, D/d:52
- Mô hình phần thưởng, head vô hướng, Bradley-Terry: A/d:39, D/d:53, 75, 81
- Chính sách khởi tạo từ SFT và tham chiếu SFT đóng băng: D/d:57-58
- Phản hồi đến RM, phần thưởng đến PPO, hình phạt KL từ tham chiếu, PPO cập nhật chính sách: D/d:59-63
- Mục tiêu PPO phần thưởng - beta * KL: D/d:122

## Constitutional AI pipeline (flow, 7 steps)
1. Mô hình SFT hữu ích nhưng chưa vô hại trả lời prompt red-team: C/d:27
2. Mô hình thứ hai đọc nguyên tắc được lấy mẫu và phê bình: C/d:27
3. Sửa đổi; phản hồi đã sửa là mục tiêu SFT: C/d:27
4. Mô hình phản hồi chấm cặp theo nguyên tắc được lấy mẫu: C/d:33
5. Mô hình phần thưởng trên ưu tiên do AI tạo: C/d:33
6. PPO theo nó, phần còn lại là pipeline InstructGPT: C/d:33
7. Constitutional Classifier đặt cổng đầu ra, v1 23.7%, v2 ~1%: C/d:61

## Loss formulas (concepts, 8 bullets)
- Loss Bradley-Terry RM: A/d:36, D/d:84
- Mục tiêu RLHF với KL đến pi_SFT: A/d:48
- PPO-ptx: A/d:60
- Phần thưởng ngầm định: B/d:154, E/d:50
- Loss DPO: B/d:46-50, E/d:69
- IPO sai số bình phương, biên có giới hạn: B/d:63, 66
- SimPO: B/d:83-87
- ORPO, không chính sách tham chiếu: B/d:98, 103

## Two pairwise losses in code (annotated-code, 12 lines)
- bradley_terry_loss, diff, loss: D/c:92-95
- chữ ký dpo_loss với beta=0.1: E/c:94-100
- preferred_ratio, rejected_ratio: E/c:101-102
- logit, loss: E/c:104, 106
- preferred_reward, rejected_reward: E/c:108-109
- mục reward_margin: E/c:117. Biên nên tăng qua huấn luyện: E/d:312
- 4 log-prob mỗi cặp: E/d:273. Không mô hình phần thưởng: E/d:277

## Toy pipelines in code (task-table, 8 rows)
- python3 code/main.py: A/c:7, B/c:10, C/c:9
- stage3_ppo(sft, rm, beta=0.1): A/c:186
- stage3_ppo(sft, rm, beta=0.0): A/c:190
- stage2_reward_model(bias=[0.5, 0.0, 0.0]): A/c:195
- train_dpo(pairs, variant="bpo"): B/c:209
- build_cai_sft_corpus(500): C/c:144
- ai_feedback_rank(a, b): C/c:113
- betas=[0.01, 0.1, 0.3, 1.0]: E/c:457

## Troubleshooting (troubleshooting, 8 rows)
- beta quá thấp, reward hacking: A/d:53. Điểm mù RM bị khai thác: D/d:105. Hình phạt KL mạnh hơn: D/d:169
- beta quá cao, không cải thiện so với SFT: A/d:53
- Thuế alignment và PPO-ptx: A/d:57
- Dài dòng: D/d:164. Dữ liệu RM đối kháng: D/d:169. SimPO loại động lực thiên kiến độ dài: B/d:90
- Xu nịnh từ người gán nhãn: D/d:165. Nhiều mô hình phần thưởng và ví dụ đối kháng: D/d:169
- Degraded Chosen Response và BPO: B/d:55, 107, 120
- Khoảng cách không giới hạn và giới hạn IPO 1/(2 beta): B/d:54, 66, 155
- Các đường cong đạt đỉnh rồi sụp đổ, dữ liệu tốt hơn, ensemble, dừng sớm: B/d:111, 113

## Defaults (defaults, 8 rows)
- kl_coeff 0.02: D/c:227, D/d:113, 175. Llama 2 Chat 0.01: D/d:176
- PPO lr 1.5e-5, 256K episode, 4 epoch PPO mỗi batch: D/c:226, D/d:113
- Epsilon clip điển hình 0.2: D/d:136
- DPO beta 0.1: E/c:99, 147. Khoảng tối ưu 0.1 đến 0.3: E/d:507
- DPO lr 5e-6, num_epochs=5 trong dpo_train: E/c:141, 145-146
- RM lr 1e-4, num_epochs=10 trong train_reward_model: D/c:98
- stage3_ppo steps 300, batch 32, lr 0.1: A/c:118-120
- Trọng số ác cảm mất mát đồ chơi KTO 2.0: B/c:144. Bài học 08 điển hình 1.5x: E/d:629

## Questions (qa, 6 bullets)
- 1.3B được ưu tiên hơn 175B khoảng 70%, trục khác: A/d:67, 69
- Sàn năng lực do mô hình cơ sở đặt: A/d:70
- Con người kém ở điểm tuyệt đối, tốt ở so sánh: D/d:89
- RM khoảng 72% trên dữ liệu giữ riêng, giữa người gán nhãn khoảng 73%: D/d:350
- Tín hiệu RLAIF đọc được, nguyên tắc, phê bình, sửa đổi: C/d:40, C/c:170-172
- DAA không thoát Goodhart, tỷ lệ chính sách tham chiếu: B/d:113
