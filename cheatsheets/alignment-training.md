---
id: alignment-training
title: Alignment Training: Instructions, DPO Family, RLAIF
code: AI
subtitle: Chọn và tinh chỉnh RLHF, DPO, IPO, KTO, SimPO, ORPO, BPO và Constitutional AI. Loss, mặc định và thất bại.
hue: 290
sources: phases/18-ethics-safety-alignment/01-instruction-following-alignment-signal, phases/18-ethics-safety-alignment/03-direct-preference-optimization-family, phases/18-ethics-safety-alignment/05-constitutional-ai-rlaif, phases/10-llms-from-scratch/07-rlhf, phases/10-llms-from-scratch/08-dpo
source_hash: b28964c127b9549a
---

## RLHF vs RLAIF vs DPO
type: comparison
span: 2
from: phases/10-llms-from-scratch/08-dpo/docs/en.md, phases/18-ethics-safety-alignment/05-constitutional-ai-rlaif/docs/en.md, phases/18-ethics-safety-alignment/01-instruction-following-alignment-signal/docs/en.md, phases/18-ethics-safety-alignment/03-direct-preference-optimization-family/docs/en.md

| Yếu tố | RLHF (PPO) | RLAIF (CAI) | DPO |
|---|---|---|---|
| Tín hiệu ưu tiên | Người gán nhãn xếp hạng cặp | Mô hình phản hồi đọc nguyên tắc | Ưu tiên của con người hoặc AI |
| Mô hình phần thưởng | Bắt buộc (huấn luyện riêng) | Huấn luyện trên ưu tiên AI | Ngầm định trong xác suất mô hình |
| Thuật toán RL | PPO (phức tạp, không ổn định) | PPO theo RM | Học có giám sát (ổn định) |
| Mô hình cần huấn luyện | 3 (SFT + phần thưởng + chính sách) | Giống RLHF | 1 (chỉ chính sách) |
| Mô hình trong bộ nhớ | 3-4 | Giống RLHF | 2 (hiện tại + tham chiếu) |
| Siêu tham số | lr, hệ số KL, tỷ lệ clip, lr RM, epoch x3 | Giống RLHF | lr, beta, epoch |
| Vòng lặp trực tuyến | Có, huấn luyện lại RM trên đánh giá mới | Có, dùng vòng lặp lặp lại | Không, tập dữ liệu cặp cố định |
| Thất bại chính | Reward hacking | Goodhart còn tồn tại, xu nịnh giảm | Tối ưu quá mức tỷ lệ tham chiếu |

## DPO family losses
type: comparison
span: 2
from: phases/18-ethics-safety-alignment/03-direct-preference-optimization-family/docs/en.md, phases/18-ethics-safety-alignment/03-direct-preference-optimization-family/code/main.py, phases/10-llms-from-scratch/08-dpo/docs/en.md

| Yếu tố | IPO | KTO | SimPO | ORPO |
|---|---|---|---|---|
| Dữ liệu | Cặp | Nhãn tốt hoặc xấu không ghép cặp | Cặp | Cặp |
| Chính sách tham chiếu | Có | Có | Không | Không |
| Sửa vấn đề trong DPO | Khoảng cách phần thưởng không giới hạn | Cần dữ liệu ghép cặp | Thiên kiến độ dài | Giai đoạn SFT riêng |
| Dạng loss | Sai số bình phương, mục tiêu 1/(2 beta) | Lý thuyết triển vọng, ác cảm mất mát | Log-prob chuẩn hóa độ dài, biên gamma | NLL cộng lambda nhân tỷ số odds |
| Hàm đồ chơi | `train_dpo(pairs, variant="ipo")` | `train_kto(labels)` | `train_simpo(pairs)` | `train_orpo(pairs)` |
| Mặc định đồ chơi | `beta: float = 0.1` | `beta: float = 0.1` | `beta: float = 1.5`, `gamma: float = 0.5` | `lam: float = 0.1` |

## Use X when
type: tips
from: phases/18-ethics-safety-alignment/03-direct-preference-optimization-family/docs/en.md, phases/10-llms-from-scratch/08-dpo/docs/en.md, phases/18-ethics-safety-alignment/05-constitutional-ai-rlaif/docs/en.md

- DPO: bạn có 5,000-20,000 cặp hoặc tính toán hạn chế. Nó cần khoảng một phần ba lượng tính toán RLHF.
- SimPO: thiên kiến độ dài rõ ràng trong DPO.
- KTO: bạn có phản hồi nhị phân không ghép cặp.
- ORPO: bạn muốn pipeline một giai đoạn từ mô hình cơ sở.
- BPO: log DPO cho thấy log-prob của câu trả lời được chọn suy giảm.
- IPO: cường độ ưu tiên biến thiên rộng và DPO bão hòa.
- RLHF: "tốt hơn" có nhiều chiều, hoặc bạn đánh giá mẫu mới trong vòng lặp trực tuyến.
- RLAIF: bạn thay người gán nhãn bằng mô hình đọc nguyên tắc tường minh.

## InstructGPT pipeline
type: architecture
from: phases/18-ethics-safety-alignment/01-instruction-following-alignment-signal/docs/en.md, phases/10-llms-from-scratch/07-rlhf/docs/en.md

```arch
node | base | 1,1 | Base model | completes text | model
node | sft | 2,1 | SFT model | cross-entropy on pairs | model
node | prefs | 3,1 | Preference pairs | prompt, winner, loser | store
node | rm | 4,1 | Reward model | scalar head, Bradley-Terry | model
node | ref | 1,2 | Reference model | frozen SFT | model
node | pol | 2,2 | Policy model | being optimized | model
node | ppo | 3,2 | PPO update | reward - beta * KL | process
node | lab | 4,2 | Human annotators | rank K completions | client
edge | base | sft | SFT
edge | sft | prefs | generate
edge | lab | prefs | rank
edge | prefs | rm | train
edge | sft | ref | freeze
edge | sft | pol | init
edge | pol | rm | response
edge | rm | ppo | reward
edge | ref | ppo | KL penalty
edge | ppo | pol | update
```

## Constitutional AI pipeline
type: flow
from: phases/18-ethics-safety-alignment/05-constitutional-ai-rlaif/docs/en.md

1. **Mô hình SFT**: hữu ích nhưng chưa vô hại. Nó trả lời prompt red-team.
2. **Mô hình phê bình**: đọc nguyên tắc được lấy mẫu và phê bình phản hồi.
3. **Bước sửa đổi**: sửa phản hồi. Phản hồi đã sửa là mục tiêu SFT.
4. **Mô hình phản hồi**: xếp hạng các cặp completion theo nguyên tắc được lấy mẫu.
5. **Mô hình phần thưởng**: huấn luyện trên ưu tiên do AI tạo.
6. **PPO**: tối ưu chính sách theo RM, như trong InstructGPT.
7. **Constitutional Classifier**: đặt cổng đầu ra. v1 có chi phí tính toán bổ sung 23.7%, v2 ~1%.

## Loss formulas
type: concepts
from: phases/18-ethics-safety-alignment/01-instruction-following-alignment-signal/docs/en.md, phases/18-ethics-safety-alignment/03-direct-preference-optimization-family/docs/en.md, phases/10-llms-from-scratch/07-rlhf/docs/en.md, phases/10-llms-from-scratch/08-dpo/docs/en.md

- **Bradley-Terry RM**: $L_{\text{RM}} = -\log \sigma(r(x, y_w) - r(x, y_l))$
- **Mục tiêu RLHF**: $\mathbb{E}[r(x, y)] - \beta \, \mathrm{KL}(\pi \,\|\, \pi_{\text{SFT}})$
- **PPO-ptx**: $J(\pi) + \gamma \, \mathbb{E}_{x \sim D_{\text{pretrain}}}[\log \pi(x)]$
- **Phần thưởng ngầm định**: $\beta \log \frac{\pi(y \mid x)}{\pi_{\text{ref}}(y \mid x)}$
- **DPO**: $-\log \sigma(\beta (\log \frac{\pi(y_w)}{\pi_{\text{ref}}(y_w)} - \log \frac{\pi(y_l)}{\pi_{\text{ref}}(y_l)}))$
- **IPO**: bình phương của (khoảng cách log-ratio $- \frac{1}{2\beta}$). Biên vẫn có giới hạn.
- **SimPO**: $-\log \sigma(\frac{\beta}{|y_w|} \log \pi(y_w) - \frac{\beta}{|y_l|} \log \pi(y_l) - \gamma)$
- **ORPO**: $L_{\text{NLL}}(y_w) + \lambda L_{\text{OR}}$, không chính sách tham chiếu.

## Two pairwise losses in code
type: annotated-code
lang: python
from: phases/10-llms-from-scratch/07-rlhf/code/main.py, phases/10-llms-from-scratch/08-dpo/code/main.py

```python
def bradley_terry_loss(reward_preferred, reward_rejected):
    diff = reward_preferred - reward_rejected        # RM score gap
    loss = -np.log(sigmoid(diff) + 1e-8)             # stage 2 RM loss

def dpo_loss(policy_logprob_preferred, policy_logprob_rejected,
             ref_logprob_preferred, ref_logprob_rejected, beta=0.1):
    preferred_ratio = policy_logprob_preferred - ref_logprob_preferred
    rejected_ratio = policy_logprob_rejected - ref_logprob_rejected
    logit = beta * (preferred_ratio - rejected_ratio)  # 4 log-probs in
    loss = -np.log(sigmoid(logit) + 1e-8)            # no reward model
    preferred_reward = beta * preferred_ratio        # implicit reward
    rejected_reward = beta * rejected_ratio
    "reward_margin": float(preferred_reward - rejected_reward)  # must grow
```

## Toy pipelines in code
type: task-table
from: phases/18-ethics-safety-alignment/01-instruction-following-alignment-signal/code/main.py, phases/18-ethics-safety-alignment/03-direct-preference-optimization-family/code/main.py, phases/18-ethics-safety-alignment/05-constitutional-ai-rlaif/code/main.py, phases/10-llms-from-scratch/07-rlhf/code/main.py, phases/10-llms-from-scratch/08-dpo/code/main.py

| Tác vụ | Mã |
|---|---|
| Chạy demo bài học | `python3 code/main.py` |
| RLHF đồ chơi tiêu chuẩn | `stage3_ppo(sft, rm, beta=0.1)` |
| Cho thấy reward hacking | `stage3_ppo(sft, rm, beta=0.0)` |
| Chèn lỗi mô hình phần thưởng | `stage2_reward_model(bias=[0.5, 0.0, 0.0])` |
| Huấn luyện DPO, IPO hoặc BPO | `train_dpo(pairs, variant="bpo")` |
| Xây dựng tập dữ liệu SFT CAI | `build_cai_sft_corpus(500)` |
| Bên gán nhãn AI xếp hạng cặp | `ai_feedback_rank(a, b)` |
| Quét beta DPO | `betas=[0.01, 0.1, 0.3, 1.0]` |

## Troubleshooting
type: troubleshooting
from: phases/18-ethics-safety-alignment/01-instruction-following-alignment-signal/docs/en.md, phases/18-ethics-safety-alignment/03-direct-preference-optimization-family/docs/en.md, phases/10-llms-from-scratch/07-rlhf/docs/en.md

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| Phần thưởng tăng, đầu ra suy biến | beta quá thấp, điểm mù RM | Tăng hình phạt KL |
| Không cải thiện so với SFT | beta quá cao | Giảm beta |
| Benchmark giảm sau RLHF | Thuế alignment | PPO-ptx: trộn gradient pretraining |
| Phản hồi ngày càng dài | RM chấm điểm độ dài | Dữ liệu RM đối kháng, hoặc SimPO |
| Mô hình đồng ý với mọi thứ | Xu nịnh từ người gán nhãn | Nhiều mô hình phần thưởng, dữ liệu đối kháng |
| Log-prob được chọn giảm trong DPO | Degraded Chosen Response | Chuyển sang BPO |
| Khoảng cách phần thưởng DPO bùng nổ | Khoảng cách ngầm định không có giới hạn | Dùng IPO, khoảng cách giới hạn bởi 1/(2 beta) |
| Phần thưởng chuẩn đạt đỉnh, rồi sụp đổ | DAA cũng tối ưu quá mức | Dữ liệu tốt hơn, ensemble, dừng sớm |

## Defaults
type: defaults
span: 1
from: phases/10-llms-from-scratch/07-rlhf/docs/en.md, phases/10-llms-from-scratch/07-rlhf/code/main.py, phases/10-llms-from-scratch/08-dpo/docs/en.md, phases/10-llms-from-scratch/08-dpo/code/main.py, phases/18-ethics-safety-alignment/01-instruction-following-alignment-signal/code/main.py, phases/18-ethics-safety-alignment/03-direct-preference-optimization-family/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| PPO `kl_coeff` | 0.02 | InstructGPT. Llama 2 Chat dùng 0.01 |
| PPO `lr` | 1.5e-5 | InstructGPT: 256K episode, 4 epoch PPO mỗi batch |
| Epsilon clip PPO | 0.2 | Giá trị điển hình |
| DPO `beta` | 0.1 | Khoảng tối ưu 0.1 đến 0.3 |
| DPO `lr` | 5e-6 | `num_epochs=5` trong `dpo_train` |
| RM `lr` | 1e-4 | `num_epochs=10` trong `train_reward_model` |
| `stage3_ppo` đồ chơi | `steps: int = 300` | `batch: int = 32`, `lr: float = 0.1` |
| Ác cảm mất mát KTO | 2.0 | Trọng số đồ chơi trên nhãn xấu. Bài học 08 nói 1.5x |

## Questions
type: qa
from: phases/18-ethics-safety-alignment/01-instruction-following-alignment-signal/docs/en.md, phases/10-llms-from-scratch/07-rlhf/docs/en.md, phases/10-llms-from-scratch/08-dpo/docs/en.md, phases/18-ethics-safety-alignment/05-constitutional-ai-rlaif/docs/en.md, phases/18-ethics-safety-alignment/03-direct-preference-optimization-family/docs/en.md

- **Tại sao 1.3B InstructGPT đánh bại 175B GPT-3?** Người gán nhãn ưu tiên nó khoảng 70% thời gian. Alignment là trục khác với năng lực.
- **RLHF có thể thêm dữ kiện không?** Không. Mô hình cơ sở đặt sàn năng lực.
- **Tại sao nhãn từng cặp?** Con người so sánh hai phản hồi tốt. Họ gán điểm tuyệt đối kém.
- **Độ chính xác RM bao nhiêu là tốt?** Khoảng 72% trên cặp giữ riêng. Mức đồng thuận giữa người gán nhãn khoảng 73%.
- **RLAIF có chỉ là RLHF rẻ hơn không?** Không. Tín hiệu đọc được: bạn đọc nguyên tắc, phê bình và sửa đổi.
- **DAA có thoát Goodhart không?** Không. Tối ưu quá mức chuyển sang tỷ lệ chính sách tham chiếu.
