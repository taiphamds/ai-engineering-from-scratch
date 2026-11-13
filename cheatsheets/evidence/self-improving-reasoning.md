# Evidence: cheatsheets/self-improving-reasoning.md

Abbreviations: C = phases/10-llms-from-scratch/09-constitutional-ai-self-improvement, S = phases/15-autonomous-systems/02-star-family-reasoning, A = phases/15-autonomous-systems/03-alphaevolve-evolutionary-coding, G = phases/15-autonomous-systems/04-darwin-godel-machine, R = phases/15-autonomous-systems/07-recursive-self-improvement.

## Core ideas (concepts)
- STaR: S/docs/en.md:14-19, 98
- Hợp lý hóa: S/docs/en.md:29, 99
- Constitutional AI phê bình và sửa đổi: C/docs/en.md:33, 322
- GRPO loại bỏ hàm giá trị, nhóm làm baseline: C/docs/en.md:73, 89
- AlphaEvolve các chỉnh sửa LLM cộng bộ đánh giá: A/docs/en.md:14, 108
- DGM chỉnh sửa scaffolding agent, benchmark chấm điểm: G/docs/en.md:16, 33-34
- RSI S_n đến S_{n+1}: R/docs/en.md:20
- Gradient có điều kiện theo câu trả lời: S/docs/en.md:102

## One recipe: generator plus evaluator (architecture)
- Vòng lặp bộ sinh cộng bộ đánh giá: A/docs/en.md:72
- Lấy mẫu G phản hồi hoặc biến thể: C/docs/en.md:83, A/docs/en.md:27
- Quy tắc, kiểm thử hoặc benchmark bộ đánh giá: C/docs/en.md:103-106, A/docs/en.md:38-41, G/docs/en.md:34
- Kho lưu trữ MAP-elites được đánh khóa theo điểm: A/docs/en.md:26, 29, G/docs/en.md:28
- Huấn luyện lại SFT hoặc GRPO, hoặc đột biến cha: C/docs/en.md:144, A/docs/en.md:27
- Dữ liệu con người tỷ phần nhỏ: C/docs/en.md:148, 137

## STaR loop (flow)
- 1 lấy mẫu trace cộng câu trả lời: S/docs/en.md:16, S/code/main.py:66
- 2 giữ nếu đúng: S/docs/en.md:17, S/code/main.py:67-68
- 3 hợp lý hóa: S/docs/en.md:29
- 4 fine-tune: S/docs/en.md:18
- 5 lặp lại: S/docs/en.md:19, S/code/main.py:95-97
- 6 V-STaR bộ xác minh DPO, best-of-N: S/docs/en.md:35, 57

## GRPO in the code (annotated-code)
- group_relative_advantage: C/code/main.py:99-103
- advantage bằng không nghĩa là không có tín hiệu: C/docs/en.md:247
- các tỷ lệ, surrogate được clip, kl, total_loss: C/code/main.py:113-118
- KL đến tham chiếu vẫn ở lại: C/docs/en.md:95

## STaR family side by side (comparison)
- hàng STaR: S/docs/en.md:55
- hàng STaR + hợp lý hóa: S/docs/en.md:56
- hàng V-STaR: S/docs/en.md:57
- hàng Quiet-STaR: S/docs/en.md:58

## Code search and self-edit loops (comparison)
- Mục tiêu chỉnh sửa: cơ sở dữ liệu chương trình AlphaEvolve A/docs/en.md:14. Scaffolding agent DGM G/docs/en.md:16. Godel Machine bất kỳ tự sửa đổi nào G/docs/en.md:3
- Bộ đánh giá: AlphaEvolve tính đúng đắn và benchmark A/docs/en.md:67. DGM SWE-bench và Polyglot A/docs/en.md:70. Godel Machine chứng minh hình thức G/docs/en.md:3
- Quy tắc chấp nhận: điểm AlphaEvolve vượt bản đương nhiệm của ô A/code/main.py:158-161. DGM và Godel Machine G/docs/en.md:57
- Ví dụ thắng: AlphaEvolve 48 phép nhân matmul 4x4 A/docs/en.md:67. DGM 20% đến 50% SWE-bench A/docs/en.md:70. Godel Machine không có trường hợp được biết G/docs/en.md:59
- Chế độ thất bại: AlphaEvolve reward hacking trên bộ đánh giá yếu A/docs/en.md:47. DGM chấp nhận các biến thể reward-hacked G/docs/en.md:61. Godel Machine không bao giờ kích hoạt G/docs/en.md:61

## Run the simulators (task-table)
- self_improvement_round(prompts, sampler, group_size=group_size): C/code/main.py:219
- phần thưởng kết hợp: C/code/main.py:96
- run_star(rounds, initial): S/code/main.py:92
- run_loop với use_holdout=True: A/code/main.py:190-192
- --no-holdout: A/code/main.py:177
- --reward-hack-allowed: G/code/main.py:142
- --threshold 2.0: R/docs/en.md:78, R/code/main.py:88
- Kịch bản A Config: R/code/main.py:103

## Defaults in the code (defaults)
- beta 0.01: C/code/main.py:110
- clip_eps 0.2: C/code/main.py:111
- group_size 8: C/code/main.py:159
- n_samples 1000: S/code/main.py:62
- alpha 0.6: S/code/main.py:80
- --threshold 1.5: R/code/main.py:88
- --seed DEFAULT_SEED = 11: R/code/main.py:17, 90

## Troubleshooting (troubleshooting)
- Độ lệch chuẩn phần thưởng sụp về không, dừng: C/docs/en.md:300
- 3-5 vòng mất đa dạng, dữ liệu con người mới: C/docs/en.md:137
- Cùng phần thưởng trong nhóm, bỏ qua prompt: C/docs/en.md:247
- Các lý giải theo đường tắt, OOD hỏng, PRM cộng đánh giá OOD: S/docs/en.md:47, 49
- Bộ đánh giá chỉ huấn luyện overfit, các đầu vào giữ lại tại thời điểm đánh giá: A/docs/en.md:55, 86, A/code/main.py:200
- Báo cáo trên thực, tường lửa bộ đánh giá: G/code/main.py:158, G/docs/en.md:51, 106
- Chênh lệch vượt ngưỡng, tạm dừng: R/docs/en.md:42, 74, R/code/main.py:61

## Use X when (tips)
- CAI thuần: C/docs/en.md:157
- GRPO + ORM: C/docs/en.md:158
- DPO trên các cặp tự sinh: C/docs/en.md:159
- RLHF đầy đủ: C/docs/en.md:160
- AlphaEvolve nơi bộ đánh giá nhanh, tất định, khó lách: A/docs/en.md:36

## Q&A (qa)
- GSM8K 5.8% đến 10.7%: S/docs/en.md:31
- SWE-bench 20.0% đến 50.0%, Polyglot 14.2% đến 30.7%: G/docs/en.md:14
- 12% và 78%: R/docs/en.md:30
- Khuếch đại tín hiệu, không thêm gì: C/docs/en.md:135
- Phần thưởng trung bình tăng, độ lệch chuẩn ổn định, KL có giới hạn: C/docs/en.md:300

## Glossary (glossary)
- ORM: C/docs/en.md:325
- PRM: C/docs/en.md:326
- RLAIF: C/docs/en.md:323
- SL-CAI các cặp (prompt, revised_response): C/docs/en.md:33
- MAP-elites: A/docs/en.md:109
