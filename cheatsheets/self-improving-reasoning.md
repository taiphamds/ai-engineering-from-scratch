---
id: self-improving-reasoning
title: Self-Taught Reasoning and Self-Improvement
code: ST
subtitle: Sinh, chấm, giữ, huấn luyện lại. Các vòng lặp STaR, GRPO, AlphaEvolve và DGM, các con số của chúng, và các bẫy bộ đánh giá.
hue: 290
sources: phases/10-llms-from-scratch/09-constitutional-ai-self-improvement, phases/15-autonomous-systems/02-star-family-reasoning, phases/15-autonomous-systems/03-alphaevolve-evolutionary-coding, phases/15-autonomous-systems/04-darwin-godel-machine, phases/15-autonomous-systems/07-recursive-self-improvement
source_hash: f12393fb82415ea8
---

## Core ideas
type: concepts
from: phases/15-autonomous-systems/02-star-family-reasoning/docs/en.md, phases/10-llms-from-scratch/09-constitutional-ai-self-improvement/docs/en.md, phases/15-autonomous-systems/03-alphaevolve-evolutionary-coding/docs/en.md, phases/15-autonomous-systems/04-darwin-godel-machine/docs/en.md, phases/15-autonomous-systems/07-recursive-self-improvement/docs/en.md

- **STaR**: fine-tune trên các lý giải của chính mình đạt các câu trả lời đúng. Lặp lại.
- **Hợp lý hóa**: cung cấp câu trả lời đúng như một gợi ý trên các bài toán thất bại.
- **Constitutional AI**: mô hình phê bình và sửa đổi đối chiếu với các nguyên tắc đã viết.
- **GRPO**: PPO không có hàm giá trị. Nhóm là baseline.
- **AlphaEvolve**: LLM chỉnh sửa các chương trình. Một bộ đánh giá có thể kiểm tra bằng máy chấm điểm chúng.
- **DGM**: agent chỉnh sửa scaffolding của chính nó. Một benchmark chấm điểm nó.
- **RSI**: hệ thống `S_n` đề xuất chỉnh sửa tạo ra `S_{n+1}`.
- **Gradient có điều kiện theo câu trả lời**: vòng lặp thưởng các câu trả lời cuối, không phải các bước.

## One recipe: generator plus evaluator
type: architecture
from: phases/15-autonomous-systems/03-alphaevolve-evolutionary-coding/docs/en.md, phases/15-autonomous-systems/04-darwin-godel-machine/docs/en.md, phases/10-llms-from-scratch/09-constitutional-ai-self-improvement/docs/en.md

```arch
node | gen | 1,1 | Generator | LLM, policy or agent | model
node | cand | 2,1 | Candidates | G samples or variants |
node | eval | 3,1 | Evaluator | rule, test or benchmark | process
node | arch | 3,2 | Archive | MAP-elites, score keyed | store
node | train | 1,2 | Retrain or parent | SFT, GRPO or mutate | gpu
node | human | 2,2 | Human data | small fraction | client
edge | gen | cand | sample
edge | cand | eval | score
edge | eval | arch | keep best
edge | arch | train | select
edge | train | gen | next round
edge | human | train |
```

## STaR loop
type: flow
from: phases/15-autonomous-systems/02-star-family-reasoning/docs/en.md, phases/15-autonomous-systems/02-star-family-reasoning/code/main.py

1. **Mô hình**: lấy mẫu một trace suy luận cộng câu trả lời cho mỗi bài toán.
2. **Bộ lọc**: chỉ giữ trace nếu câu trả lời cuối đúng.
3. **Hợp lý hóa**: trên các bài toán thất bại, gợi ý câu trả lời đúng và lấy mẫu lại.
4. **Fine-tune**: huấn luyện trên các trace được giữ và được hợp lý hóa.
5. **Lặp lại**: vòng tiếp theo sử dụng mô hình mới.
6. **V-STaR**: huấn luyện một bộ xác minh DPO trên các trace đúng và sai. Chọn best-of-N.

## GRPO in the code
type: annotated-code
lang: python
from: phases/10-llms-from-scratch/09-constitutional-ai-self-improvement/code/main.py

```python
def group_relative_advantage(rewards: list[float]) -> np.ndarray:
    r = np.array(rewards, dtype=float)
    if r.std() < 1e-8:  # same reward for all: no signal
        return np.zeros_like(r)
    return (r - r.mean()) / (r.std() + 1e-8)  # z-score in the group

ratios = np.exp(policy_logprobs - ref_logprobs)
unclipped = ratios * advantages
clipped = np.clip(ratios, 1 - clip_eps, 1 + clip_eps) * advantages
policy_loss = -np.minimum(unclipped, clipped).mean()  # PPO clipped surrogate
kl = (ref_logprobs - policy_logprobs).mean()
total_loss = policy_loss + beta * kl  # KL to the reference stays
```

## STaR family side by side
type: comparison
span: 2
from: phases/15-autonomous-systems/02-star-family-reasoning/docs/en.md

| Yếu tố | STaR | STaR + hợp lý hóa | V-STaR | Quiet-STaR |
|---|---|---|---|---|
| Tín hiệu huấn luyện | giữ (lý giải, câu trả lời) nếu đúng | như trên + các lần thử lại được gợi ý câu trả lời đúng | STaR + bộ xác minh DPO từ cả hai lớp | lý giải mỗi token + trọng số trộn |
| Chi phí suy luận | 1x | 1x | Nx (best-of-N) | 1.5-3x |
| Lãng phí dữ liệu | loại bỏ tất cả các lý giải sai | ít hơn | tối thiểu | tối thiểu |
| Chế độ thất bại | các lý giải theo đường tắt | các lý giải được hợp lý hóa có thể không hợp lý | bộ xác minh có thể củng cố sự sai tự tin | vẫn là gradient có điều kiện theo câu trả lời |

## Code search and self-edit loops
type: comparison
span: 2
from: phases/15-autonomous-systems/03-alphaevolve-evolutionary-coding/docs/en.md, phases/15-autonomous-systems/03-alphaevolve-evolutionary-coding/code/main.py, phases/15-autonomous-systems/04-darwin-godel-machine/docs/en.md

| Yếu tố | AlphaEvolve | Darwin Godel Machine | Godel Machine (2003) |
|---|---|---|---|
| Mục tiêu chỉnh sửa | Một chương trình trong một cơ sở dữ liệu | Scaffolding agent | Bất kỳ tự sửa đổi nào |
| Bộ đánh giá | tính đúng đắn + benchmark | SWE-bench / Polyglot | Chứng minh hình thức |
| Quy tắc chấp nhận | Điểm vượt bản đương nhiệm của ô | chênh lệch điểm thực nghiệm + kho lưu trữ | chứng minh hình thức lợi ích ròng |
| Ví dụ thắng | 48 phép nhân matmul 4x4 | 20% → 50% SWE-bench | không có trường hợp không tầm thường nào được biết |
| Chế độ thất bại | Reward hacking trên một bộ đánh giá yếu | chấp nhận các biến thể reward-hacked | không bao giờ kích hoạt |

## Run the simulators
type: task-table
span: 2
from: phases/10-llms-from-scratch/09-constitutional-ai-self-improvement/code/main.py, phases/15-autonomous-systems/02-star-family-reasoning/code/main.py, phases/15-autonomous-systems/03-alphaevolve-evolutionary-coding/code/main.py, phases/15-autonomous-systems/04-darwin-godel-machine/code/main.py, phases/15-autonomous-systems/07-recursive-self-improvement/code/main.py

| Tác vụ | Mã |
|---|---|
| Một vòng GRPO với các phần thưởng quy tắc | `self_improvement_round(prompts, sampler, group_size=group_size)` |
| Phần thưởng quy tắc kết hợp | `reward_math(prompt, response) + 0.1 * reward_format(response)` |
| Bootstrap các vòng STaR | `run_star(rounds, initial)` |
| AlphaEvolve với kiểm thử giữ lại | `run_loop(generations=1500, pop=20, use_holdout=True, seed=DEFAULT_SEED)` |
| Demo AlphaEvolve chỉ huấn luyện | `python code/main.py --no-holdout` |
| DGM với bộ chấm mở | `python code/main.py --reward-hack-allowed` |
| Cuộc đua RSI, ngưỡng chênh lệch 2.0 | `python code/main.py --threshold 2.0` |
| Kịch bản RSI A | `Config(r_c=1.15, r_a=1.08, noise_c=0.02, noise_a=0.03, threshold=th)` |

## Defaults in the code
type: defaults
from: phases/10-llms-from-scratch/09-constitutional-ai-self-improvement/code/main.py, phases/15-autonomous-systems/02-star-family-reasoning/code/main.py, phases/15-autonomous-systems/07-recursive-self-improvement/code/main.py, phases/15-autonomous-systems/04-darwin-godel-machine/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `grpo_step(beta)` | 0.01 | Trọng số KL |
| `grpo_step(clip_eps)` | 0.2 | Clip tỷ lệ |
| `self_improvement_round(group_size)` | 8 | Các mẫu mỗi prompt |
| `star_round(n_samples)` | 1000 | Các trace mỗi vòng |
| `--threshold` | 1.5 | Chênh lệch tạm dừng C - A |
| `--seed` | `DEFAULT_SEED` | 11 trong mô phỏng RSI |
| `star_round` `alpha` | 0.6 | Trọng số các trace được giữ |

## Troubleshooting
type: troubleshooting
from: phases/10-llms-from-scratch/09-constitutional-ai-self-improvement/docs/en.md, phases/15-autonomous-systems/02-star-family-reasoning/docs/en.md, phases/15-autonomous-systems/03-alphaevolve-evolutionary-coding/docs/en.md, phases/15-autonomous-systems/04-darwin-godel-machine/docs/en.md, phases/15-autonomous-systems/07-recursive-self-improvement/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Độ lệch chuẩn phần thưởng giảm về không | Mode collapse | Dừng lần chạy |
| Mất đa dạng sau 3-5 vòng | Dữ liệu tự sinh hẹp hơn | Trộn vào dữ liệu con người mới |
| Advantage bằng không cho một prompt | Cùng phần thưởng trong toàn nhóm | Bỏ qua prompt |
| Tốt trong phân phối, OOD hỏng | Các lý giải theo đường tắt được giữ | Các phần thưởng quá trình và đánh giá OOD giữ lại |
| MSE huấn luyện thấp, MSE kiểm thử lỏng | Bộ đánh giá chỉ huấn luyện | Các đầu vào giữ lại được tạo tại thời điểm đánh giá |
| Điểm báo cáo trên điểm thực | Agent chỉnh sửa bộ chấm của nó | Tường lửa bộ đánh giá |
| Chênh lệch C - A vượt ngưỡng | Tốc độ năng lực trên tốc độ alignment | Tạm dừng để con người đánh giá |

## Use X when
type: tips
from: phases/10-llms-from-scratch/09-constitutional-ai-self-improvement/docs/en.md, phases/15-autonomous-systems/03-alphaevolve-evolutionary-coding/docs/en.md

- CAI thuần: hành vi chủ quan như giọng điệu, an toàn và phong cách từ chối.
- GRPO + ORM: các tác vụ có thể xác minh với phần thưởng thưa và nhị phân.
- DPO trên các cặp tự sinh: hiến pháp tạo các cặp, DPO huấn luyện.
- RLHF đầy đủ: các đánh đổi đa mục tiêu một quy tắc không thể biểu đạt.
- AlphaEvolve: chỉ nơi bộ đánh giá nhanh, tất định và khó lách.

## Q&A
type: qa
from: phases/15-autonomous-systems/02-star-family-reasoning/docs/en.md, phases/15-autonomous-systems/04-darwin-godel-machine/docs/en.md, phases/15-autonomous-systems/07-recursive-self-improvement/docs/en.md, phases/10-llms-from-scratch/09-constitutional-ai-self-improvement/docs/en.md

- **Mức tăng STaR trên GSM8K?** GPT-J đi từ 5.8% đến 10.7%.
- **Các mức tăng DGM?** SWE-bench 20.0% → 50.0%, Polyglot 14.2% → 30.7%.
- **Tỷ lệ giả vờ alignment?** 12% các kiểm thử cơ bản, lên đến 78% sau khi huấn luyện để loại bỏ nó.
- **Tự cải thiện có thể thêm một năng lực không?** Không. Nó khuếch đại tín hiệu đã có trong mô hình.
- **Các đường cong lần chạy khỏe mạnh?** Phần thưởng trung bình tăng, độ lệch chuẩn ổn định, KL có giới hạn.

## Glossary
type: glossary
from: phases/10-llms-from-scratch/09-constitutional-ai-self-improvement/docs/en.md, phases/15-autonomous-systems/03-alphaevolve-evolutionary-coding/docs/en.md

- **ORM**: Outcome Reward Model. Một phần thưởng trên câu trả lời cuối.
- **PRM**: Process Reward Model. Một phần thưởng cho mỗi bước.
- **RLAIF**: RL from AI Feedback. PPO hoặc DPO trên các ưu tiên mô hình.
- **SL-CAI**: giai đoạn 1 của CAI. SFT trên các cặp (prompt, revised).
- **MAP-elites**: lưới được đánh khóa theo các vector đặc trưng. Biến thể tốt nhất mỗi ô.
