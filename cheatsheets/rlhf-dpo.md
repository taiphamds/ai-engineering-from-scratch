---
id: rlhf-dpo
title: RLHF, DPO and Preference Tuning
code: RD
subtitle: Mô hình phần thưởng cộng PPO đối chiếu với DPO và họ của nó. Các loss, thiết lập beta và KL, các chế độ thất bại và cách khắc phục.
hue: 20
sources: phases/09-reinforcement-learning/09-reward-modeling-rlhf, phases/10-llms-from-scratch/07-rlhf, phases/10-llms-from-scratch/08-dpo, phases/18-ethics-safety-alignment/03-direct-preference-optimization-family, phases/19-capstone-projects/40-dpo-from-scratch
source_hash: 72f1a1b5224c3ea9
---

## RLHF against DPO
type: comparison
from: phases/10-llms-from-scratch/08-dpo/docs/en.md

| Yếu tố | RLHF (PPO) | DPO |
|---|---|---|
| Các mô hình cần huấn luyện | 3: SFT, phần thưởng, chính sách | 1: chỉ chính sách |
| Các vòng lặp huấn luyện | 3: SFT, RM, PPO | 2: SFT, DPO |
| Các siêu tham số | lr, hệ số KL, tỷ lệ clip, RM lr, epoch | lr, beta, epoch |
| Mô hình phần thưởng | Huấn luyện riêng | Ngầm định trong các xác suất mô hình |
| Thuật toán | PPO, phức tạp và không ổn định | Học có giám sát, ổn định |
| Các mô hình trong bộ nhớ | 3-4 trong PPO | 2: hiện tại và tham chiếu |
| Tính toán | Ba vòng lặp | Khoảng một phần ba RLHF |
| Dữ liệu | Vòng lặp online với các đánh giá mới | Tập dữ liệu ưu tiên cố định |

## Use X when
type: tips
from: phases/10-llms-from-scratch/08-dpo/docs/en.md, phases/18-ethics-safety-alignment/03-direct-preference-optimization-family/docs/en.md, phases/09-reinforcement-learning/09-reward-modeling-rlhf/docs/en.md

- DPO: 5,000-20,000 cặp, tính toán giới hạn, hoặc nhiều thí nghiệm tập dữ liệu.
- RLHF: quy mô lớn, các phần thưởng đa mục tiêu, hoặc một vòng lặp đánh giá online lặp đi lặp lại.
- SimPO: độ chệch độ dài rõ ràng. Nó cũng loại bỏ mô hình tham chiếu.
- KTO: bạn chỉ có các nhãn tốt hoặc xấu không ghép cặp.
- ORPO: bạn muốn một giai đoạn từ mô hình nền, không có checkpoint SFT.
- BPO: các log DPO cho thấy các log-prob chosen suy giảm.
- IPO: các mức độ ưu tiên thay đổi rộng và DPO bão hòa.

## RLHF pipeline
type: architecture
from: phases/10-llms-from-scratch/07-rlhf/docs/en.md, phases/09-reinforcement-learning/09-reward-modeling-rlhf/docs/en.md

```arch
node | sft | 1,1 | SFT model | stage 1 | model
node | pairs | 1,2 | Preference pairs | prompt, chosen, rejected | store
node | policy | 2,1 | Policy | init from SFT | model
node | rm | 2,2 | Reward model | scalar head, Bradley-Terry | model
node | ref | 3,1 | Reference | frozen SFT copy | model
node | ppo | 3,2 | PPO update | reward minus beta KL | process
edge | sft | policy | initialize
edge | sft | ref | freeze
edge | pairs | rm | train
edge | policy | rm | response
edge | rm | ppo | reward
edge | ref | ppo | KL penalty
edge | ppo | policy | update
```

## One DPO epoch (capstone)
type: flow
from: phases/19-capstone-projects/40-dpo-from-scratch/code/main.py, phases/19-capstone-projects/40-dpo-from-scratch/docs/en.md

1. **Tham chiếu**: dưới `torch.no_grad()`, lưu các log-prob chosen và rejected một lần.
2. **Chính sách**: `sequence_log_prob` cộng các log-prob completion. Các token prompt không thêm gì.
3. **Biên**: `diff_w - diff_l`, log-ratio chosen trừ log-ratio rejected.
4. **Loss**: `-F.logsigmoid(beta * margin)` cho mỗi bộ ba.
5. **Bước**: `opt.zero_grad()`, `loss.backward()`, `opt.step()` trên Adam.
6. **Kiểm tra**: `run_demo` trả về 1 khi biên không tăng hoặc loss không giảm.

## DPO loss and reference freeze
type: annotated-code
lang: python
from: phases/19-capstone-projects/40-dpo-from-scratch/code/main.py

```python
diff_w = logp_w_pol - logp_w_ref            # chosen log-ratio
diff_l = logp_l_pol - logp_l_ref            # rejected log-ratio
margin = diff_w - diff_l                    # implicit reward gap over beta
z = beta * margin
loss = -F.logsigmoid(z)                     # stable -log sigmoid
policy.load_state_dict(reference.state_dict())  # start from equal weights
for p in reference.parameters():
    p.requires_grad = False                 # reference never moves
target = 1.0 / (2.0 * beta) if beta > 0 else 0.0
loss = (margin - target) ** 2               # IPO variant
```

## Reward model and KL reward (toy)
type: annotated-code
lang: python
from: phases/09-reinforcement-learning/09-reward-modeling-rlhf/code/main.py

```python
p = sigmoid(r_pos - r_neg)                  # Bradley-Terry P(chosen wins)
grad_scale = 1 - p
w[t] += lr * grad_scale * c                 # chosen tokens up, rejected down
kl_term = kl(probs_new, probs_ref)
reward = rm_score - beta * kl_term          # KL-penalized reward
advs = [(r - mean_r) / sd_r for r in rewards]  # normalized advantages
ratio = math.exp(logp - log_pi_old)
clipped = (adv > 0 and ratio > 1 + eps) or (adv < 0 and ratio < 1 - eps)
```

## Tasks in code
type: task-table
from: phases/09-reinforcement-learning/09-reward-modeling-rlhf/code/main.py, phases/09-reinforcement-learning/09-reward-modeling-rlhf/docs/en.md, phases/10-llms-from-scratch/08-dpo/code/main.py, phases/18-ethics-safety-alignment/03-direct-preference-optimization-family/code/main.py, phases/19-capstone-projects/40-dpo-from-scratch/code/main.py

| Tác vụ | Mã |
|---|---|
| Huấn luyện một RM Bradley-Terry | `train_rm(n_pairs=500, lr=0.1)` |
| Vòng lặp PPO-RLHF đồ chơi | `rlhf_loop(w, updates=300, beta=0.1)` |
| TRL PPO với KL thích nghi | `PPOConfig(init_kl_coef=0.05, target_kl=6.0)` |
| Huấn luyện DPO, bài học 10.08 | `dpo_train(..., lr=5e-6, beta=0.1)` |
| Quét beta | `betas=[0.01, 0.1, 0.3, 1.0]` |
| Log-prob phản hồi | `sequence_log_prob(policy, prompt, chosen)` |
| So sánh sáu loss | `python3 code/main.py` |
| Capstone từ đầu đến cuối | `sys.exit(run_demo())` |

## Losses
type: concepts
from: phases/09-reinforcement-learning/09-reward-modeling-rlhf/docs/en.md, phases/10-llms-from-scratch/08-dpo/docs/en.md, phases/18-ethics-safety-alignment/03-direct-preference-optimization-family/docs/en.md, phases/19-capstone-projects/40-dpo-from-scratch/docs/en.md

- **RM loss**: $-\log \sigma(R_\phi(x, y_+) - R_\phi(x, y_-))$, logistic theo cặp Bradley-Terry.
- **Phần thưởng ngầm định**: $r = \beta \log \frac{\pi^*(y \mid x)}{\pi_{\text{ref}}(y \mid x)} + \beta \log Z(x)$. $Z(x)$ triệt tiêu.
- **DPO**: $-\log \sigma(\beta (\log \frac{\pi(y_w)}{\pi_{\text{ref}}(y_w)} - \log \frac{\pi(y_l)}{\pi_{\text{ref}}(y_l)}))$
- **IPO**: sai số bình phương của chênh lệch log-ratio đối chiếu với $\frac{1}{2\beta}$. Chênh lệch giữ có giới hạn.
- **SimPO**: $\frac{\beta}{|y|} \log \pi(y \mid x)$ được chuẩn hóa độ dài với một biên $\gamma$. Không tham chiếu.
- **Dấu gradient**: $\partial L / \partial \log \pi_\theta(y_w) = -\beta (1 - \sigma(z))$. Chosen tăng.

## Defaults
type: defaults
from: phases/09-reinforcement-learning/09-reward-modeling-rlhf/docs/en.md, phases/10-llms-from-scratch/07-rlhf/docs/en.md, phases/10-llms-from-scratch/08-dpo/docs/en.md, phases/19-capstone-projects/40-dpo-from-scratch/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| RLHF KL β | 0.01-0.05 | Phạm vi điển hình |
| InstructGPT KL β | 0.02 | lr=1.5e-5, 4 epoch PPO |
| PPO clip ε | 0.2 | Tỷ lệ được clip về 1 ± ε |
| TRL `init_kl_coef` | 0.05 | Với `target_kl=6.0` |
| DPO β, bài học 10.08 | 0.1 | Điểm phù hợp nhất 0.1 đến 0.3 |
| DPO lr, bài học 10.08 | 5e-6 | 5 epoch |
| Capstone `DPOConfig` beta | 0.2 | lr 1e-3, 30 epoch |
| Capstone `warmup_epochs` | 8 | Pretrain tham chiếu trước |

## Troubleshooting
type: troubleshooting
from: phases/09-reinforcement-learning/09-reward-modeling-rlhf/docs/en.md, phases/10-llms-from-scratch/07-rlhf/docs/en.md, phases/10-llms-from-scratch/08-dpo/docs/en.md, phases/18-ethics-safety-alignment/03-direct-preference-optimization-family/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Phần thưởng tăng, đánh giá con người phẳng | Reward hacking | Dừng sớm, tăng β, mở rộng dữ liệu RM |
| Các phản hồi dài hơn | Hacking độ dài | Phần thưởng chuẩn hóa độ dài, hoặc SimPO |
| KL trung bình qua ~5-10 | Chính sách trôi khỏi SFT | β thích nghi nhắm đến một KL cố định |
| Chính sách hầu như không thay đổi | β quá cao | Giảm β |
| Log-prob chosen giảm trong DPO | Degraded Chosen Response | Mức phạt BPO trên phản hồi chosen |
| Chênh lệch DPO bùng nổ | Chênh lệch phần thưởng ngầm định không bị chặn | IPO, chênh lệch giới hạn tại 1/(2 beta) |
| Các điểm RM không đáng tin cậy | RM nhỏ hơn chính sách | RM ít nhất lớn bằng chính sách |
| ~30% nhãn nhiễu | Các ưu tiên mơ hồ | Dữ liệu được lọc theo đồng thuận, temperature BT |

## Questions
type: qa
from: phases/10-llms-from-scratch/07-rlhf/docs/en.md, phases/09-reinforcement-learning/09-reward-modeling-rlhf/docs/en.md, phases/10-llms-from-scratch/08-dpo/docs/en.md, phases/18-ethics-safety-alignment/03-direct-preference-optimization-family/docs/en.md

- **Tại sao các cặp, không phải điểm tuyệt đối?** Mọi người xếp hạng hai câu trả lời tốt. Họ chấm một câu trả lời kém.
- **Tại sao số hạng KL?** Nó giữ chính sách gần dữ liệu nơi RM được huấn luyện.
- **Tại sao RM đọc token cuối?** Causal mask cho phép nó thấy toàn bộ chuỗi.
- **Bao nhiêu lượt truyền xuôi mỗi cặp DPO?** Bốn: hai mô hình nhân hai phản hồi.
- **Các DAA có thoát tối ưu quá mức không?** Không. Thay vào đó chúng tối ưu quá mức tỷ lệ tham chiếu.
