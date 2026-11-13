---
id: llm-pipeline-capstone
title: End-to-End LLM and Fine-Tuning Pipeline
code: EE
subtitle: Lập kế hoạch, chạy và kiểm soát một DAG giai đoạn được băm. Thay head, mask loss SFT và loss DPO từ các capstone, với các mặc định.
hue: 215
sources: phases/10-llms-from-scratch/13-building-complete-llm-pipeline, phases/19-capstone-projects/07-end-to-end-fine-tuning-pipeline, phases/19-capstone-projects/38-classifier-finetuning, phases/19-capstone-projects/39-instruction-tuning-sft, phases/19-capstone-projects/40-dpo-from-scratch
source_hash: 2d1fd91ad69bc1db
---

## Commands
type: command-table
from: phases/10-llms-from-scratch/13-building-complete-llm-pipeline/docs/en.md, phases/10-llms-from-scratch/13-building-complete-llm-pipeline/code/main.py, phases/19-capstone-projects/07-end-to-end-fine-tuning-pipeline/docs/en.md, phases/19-capstone-projects/07-end-to-end-fine-tuning-pipeline/code/main.py, phases/19-capstone-projects/38-classifier-finetuning/code/main.py, phases/19-capstone-projects/39-instruction-tuning-sft/code/main.py, phases/19-capstone-projects/40-dpo-from-scratch/code/main.py

| Lệnh | Chức năng |
|---|---|
| `python code/main.py plan` | Xác thực manifest, in DAG và các cổng |
| `python code/main.py run` | Chạy các giai đoạn, in JSON manifest |
| `python code/main.py gate` | Áp dụng các cổng đánh giá. In `SHIP` hoặc `HOLD` |
| `python code/main.py` | Minh họa: lập kế hoạch, chạy, một cổng đạt và một cổng thất bại |
| `./pipeline.sh config/llama3.3-8b-domainX.yaml` | Capstone 07: dữ liệu đến model card |
| `run_demo()` | Các capstone 38 đến 40. Thoát với mã không khi thành công |

## Twelve-stage DAG
type: architecture
span: 2
from: phases/10-llms-from-scratch/13-building-complete-llm-pipeline/docs/en.md, phases/10-llms-from-scratch/13-building-complete-llm-pipeline/code/main.py

```arch
node | tok | 1,1 | 01-02 Tokenizer | vocab, merges | store
node | data | 2,1 | 03 Dataset | sharded | store
node | base | 3,1 | 04-05 Checkpoint | pre-train, scale | gpu
node | sft | 4,1 | 06 SFT model | checkpoint + recipe | gpu
node | ppo | 4,2 | 07 Reward + PPO | policy | gpu
node | dpo | 3,2 | 08 DPO | policy | gpu
node | cai | 2,2 | 09 CAI / GRPO | refined policy | gpu
node | eval | 1,2 | 10 Eval report | scores, diffs | process
node | quant | 2,3 | 11 Quantized | weights + delta | store
node | srv | 3,3 | 12 Server spec | endpoint | process
node | gate | 1,3 | Ship gate | SHIP or HOLD | client
edge | tok | data |
edge | data | base |
edge | base | sft |
edge | sft | ppo |
edge | sft | dpo |
edge | ppo | cai |
edge | dpo | cai |
edge | cai | eval |
edge | cai | quant |
edge | quant | srv |
edge | eval | gate |
edge | srv | gate |
```

## What the orchestrator does
type: flow
from: phases/10-llms-from-scratch/13-building-complete-llm-pipeline/docs/en.md, phases/10-llms-from-scratch/13-building-complete-llm-pipeline/code/main.py

1. **Bộ điều phối**: phân giải DAG từ manifest.
2. **Bộ điều phối**: bỏ qua một giai đoạn nếu đầu ra của nó đã tồn tại ở hàm băm đúng.
3. **Giai đoạn**: chạy. Bộ điều phối đo thời gian thực và chi phí.
4. **Bộ điều phối**: kiểm tra hàm băm đầu ra so với hàm băm đầu vào giai đoạn tiếp theo.
5. **CostTracker**: dừng với `halted_over_budget` khi tổng chi phí vượt ngân sách.
6. **Khi thất bại**: ghi một manifest từng phần và thoát với mã khác không.

## Manifest and gates
type: annotated-code
lang: yaml
from: phases/10-llms-from-scratch/13-building-complete-llm-pipeline/docs/en.md

```yaml
pipeline_version: 1.2.3
seed: 42
git_commit: a1b2c3d4
stages:
  01_tokenizer:
    input_hash: sha256:...  # output hash of the stage before
    output_hash: sha256:...  # input hash of the next stage
gates:
  mmlu:      >= baseline + 0.5   # no regression
  humaneval: >= baseline + 1.0
  safety_refusal_rate: <= 0.05
  kl_from_reference: <= 25.0  # KL budget gate
  cost_total_usd: <= 50000
```

## Gate defaults in main.py
type: defaults
from: phases/10-llms-from-scratch/13-building-complete-llm-pipeline/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `mmlu` | 65.0 | op `>=` |
| `humaneval` | 40.0 | op `>=` |
| `truthfulqa` | 50.0 | op `>=` |
| `safety_refusal_rate` | 0.05 | op `<=` |
| `kl_from_reference` | 25.0 | op `<=` |
| `cost_total_usd` | 50000.0 | op `<=` |
| `budget_usd` | 50000.0 | Lượt chạy dừng trên mức đó |
| `seed` | 42 | Trong `Manifest` |

## The three capstones side by side
type: comparison
span: 2
from: phases/19-capstone-projects/38-classifier-finetuning, phases/19-capstone-projects/39-instruction-tuning-sft, phases/19-capstone-projects/40-dpo-from-scratch

| Yếu tố | 38 Thay head phân loại | 39 SFT chỉ dẫn | 40 DPO |
|---|---|---|---|
| Xây dựng | Phần thân + mean pool + head 2 lớp | `TinyGPT` được huấn luyện trên các token phản hồi | Chính sách so với một tham chiếu được đóng băng |
| Dữ liệu | 800 SMS, 640 huấn luyện, 160 kiểm thử | 200 cặp, 160 huấn luyện, 40 kiểm thử | 12 bộ ba (prompt, chosen, rejected) |
| Mô hình | tầng ẩn 64, 4 head, 2 block, tối đa 32 | tầng ẩn 96, 2 block | tầng ẩn 64, 2 block |
| Huấn luyện | 20 epoch chỉ head, 20 đầy đủ | 20 epoch, lr 5e-4 | 30 epoch, beta 0.2, lr 1e-3 |
| Thước đo | Precision, recall, F1, nhầm lẫn | Khớp chính xác theo danh mục | Biên chosen trừ rejected |
| Kiểm tra | Chỉ head và đầy đủ đều báo cáo | Khớp chính xác tăng qua các epoch | Loss giảm, biên tăng |

## Key calls in the capstones
type: task-table
span: 2
from: phases/19-capstone-projects/38-classifier-finetuning/code/main.py, phases/19-capstone-projects/39-instruction-tuning-sft/code/main.py, phases/19-capstone-projects/40-dpo-from-scratch/code/main.py

| Tác vụ | Mã |
|---|---|
| Đóng băng phần thân để huấn luyện chỉ head | `freeze_body(model)` |
| Pool các trạng thái ẩn với mask | `mean_pool(h, mask)` |
| Pad một batch và mask các nhãn bằng -100 | `sft_collate(batch)` |
| Loss nhân quả trên các token phản hồi | `shifted_loss(logits, labels)` |
| Chấm điểm một phần hoàn thành dưới một mô hình | `sequence_log_prob(...)` |
| Loss DPO và biên phần thưởng ngầm định | `dpo_loss(lp_w_pol, lp_l_pol, lp_w_ref, lp_l_ref, beta=cfg.beta)` |
| Bắt đầu chính sách từ tham chiếu | `policy.load_state_dict(reference.state_dict())` |

## DPO loss
type: annotated-code
lang: python
from: phases/19-capstone-projects/40-dpo-from-scratch/code/main.py

```python
diff_w = logp_w_pol - logp_w_ref  # chosen log-ratio
diff_l = logp_l_pol - logp_l_ref  # rejected log-ratio
margin = diff_w - diff_l  # implicit reward difference
z = beta * margin
loss = -F.logsigmoid(z)  # numerically stable
for p in reference.parameters():
    p.requires_grad = False  # reference never trains
reference.eval()
```

## Capstone 07 log lines
type: command-table
from: phases/19-capstone-projects/07-end-to-end-fine-tuning-pipeline/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `280k accepted (seed=7)` | Các hàng giai đoạn dữ liệu được giữ |
| `val loss 1.42 -> 1.03` | SFT, 3 epoch trên 8xH100 |
| `1 epoch, beta=0.08, 4xH100` | Lượt chạy DPO |
| `GPTQ-INT4 4.6 GB, AWQ-INT4 4.8 GB` | Các kích thước lượng tử hóa |
| `EAGLE-3 acceptance 0.74` | Kiểm tra giải mã suy đoán |
| `p99 126ms @ bs=8` | Độ trễ đuôi tại batch 8 |
| `MMLU-Pro +3.2, MT-Bench-v2 +0.41` | Mức tăng đánh giá so với mô hình nền |

## Troubleshooting
type: troubleshooting
from: phases/10-llms-from-scratch/13-building-complete-llm-pipeline/docs/en.md, phases/10-llms-from-scratch/13-building-complete-llm-pipeline/code/main.py, phases/19-capstone-projects/39-instruction-tuning-sft/docs/en.md, phases/19-capstone-projects/38-classifier-finetuning/docs/en.md, phases/19-capstone-projects/40-dpo-from-scratch/docs/en.md, phases/19-capstone-projects/07-end-to-end-fine-tuning-pipeline/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `HOLD: missing metric <metric>` | Báo cáo đánh giá không có giá trị | Thêm thước đo vào giai đoạn đánh giá |
| `input hash missing for stage` | Artifact thượng nguồn không có trong kho | Chạy lại giai đoạn thượng nguồn |
| `halted_over_budget` | Tổng chi phí trên `budget_usd` | Sửa ước tính chi phí tại thời điểm lập kế hoạch |
| Mô hình DPO được gửi qua đường SFT | Các artifact không có kiểu | Các artifact có kiểu và chữ ký giai đoạn |
| Mô hình học dự đoán chỉ dẫn | Không có mask loss | `-100` trên chỉ dẫn, pad, ranh giới |
| Fine-tuning đầy đủ overfit 800 ví dụ | Dữ liệu nhỏ rửa trôi phần thân | Chỉ huấn luyện head |
| Độ chính xác MMLU-Pro nhảy vọt | Nhiễm bẩn trong dữ liệu huấn luyện | Kiểm tra MinHash, từ chối bất kỳ chồng lấp nào |
| DPO thích các phần hoàn thành ngắn | Thiên lệch độ dài | Chia log-prob cho độ dài phần hoàn thành |

## Rollback and tips
type: tips
from: phases/10-llms-from-scratch/13-building-complete-llm-pipeline/docs/en.md, phases/19-capstone-projects/40-dpo-from-scratch/docs/en.md

- Chạy `plan` trước mỗi lần. Nó miễn phí. `run` tốn kém.
- Rẻ để chạy lại: tokenizer, đánh giá, lượng tử hóa, máy chủ suy luận.
- Trung bình: SFT, DPO, CAI. Giữ mô hình nền.
- Tốn kém: tiền huấn luyện. Dùng checkpoint tốt cuối cùng.
- Một thất bại ở giai đoạn 06 làm vô hiệu 06 đến 12. Ở giai đoạn 11, chỉ 11 và 12.
- Định địa chỉ các artifact bằng hàm băm. Một tên tệp như `latest.pt` là một cái bẫy tự gây hại.
- FLOP tiền huấn luyện: 6 x tham số x token.

## Q&A
type: qa
from: phases/10-llms-from-scratch/13-building-complete-llm-pipeline/docs/en.md, phases/19-capstone-projects/40-dpo-from-scratch/docs/en.md, phases/19-capstone-projects/39-instruction-tuning-sft/docs/en.md

- **Hai cổng nào bắt phần lớn các thảm họa?** Một cổng hồi quy và một cổng ngân sách KL.
- **Có thể tái lập hay tất định?** Có thể tái lập. Các float khác nhau ở mức 1e-5.
- **Tại sao log Z(x) triệt tiêu khỏi DPO?** Nó giống nhau cho chosen và rejected.
- **Tại sao greedy cho khớp chính xác?** Temperature làm thước đo ngẫu nhiên.
