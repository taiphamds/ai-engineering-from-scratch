# Evidence: cheatsheets/llm-pipeline-capstone.md

Abbreviations: P = phases/10-llms-from-scratch/13-building-complete-llm-pipeline, F = phases/19-capstone-projects/07-end-to-end-fine-tuning-pipeline, K = phases/19-capstone-projects/38-classifier-finetuning, S = phases/19-capstone-projects/39-instruction-tuning-sft, D = phases/19-capstone-projects/40-dpo-from-scratch.

## Commands (command-table)
- các lệnh plan, run, gate: P/docs/en.md:220-222
- plan xác thực, in DAG và các cổng: P/code/main.py:117-134, 216-218
- run in JSON manifest: P/code/main.py:220-223
- gate in SHIP hoặc HOLD: P/code/main.py:225-230, P/docs/en.md:227
- không có đối số chạy bản minh họa với cổng đạt và thất bại: P/code/main.py:212, 232-269
- ./pipeline.sh config/llama3.3-8b-domainX.yaml: F/docs/en.md:96, F/code/main.py:150
- run_demo thoát với mã không: K/code/main.py:617, S/code/main.py:676, D/code/main.py:563, K/docs/en.md:125

## Twelve-stage DAG (architecture)
- 01-02 Tokenizer: P/docs/en.md:35, P/code/main.py:21-22
- 03 Tập dữ liệu: P/docs/en.md:36, P/code/main.py:23
- 04-05 Checkpoint: P/docs/en.md:37-38, P/code/main.py:24-25
- 06 Mô hình SFT: P/docs/en.md:39, P/code/main.py:26
- 07 Phần thưởng + PPO: P/docs/en.md:40, P/code/main.py:27
- 08 DPO: P/docs/en.md:41, P/code/main.py:28
- 09 CAI / GRPO: P/docs/en.md:42, P/code/main.py:29
- 10 Báo cáo đánh giá: P/docs/en.md:44, P/code/main.py:30
- 11 Đã lượng tử hóa: P/docs/en.md:45, P/code/main.py:31
- 12 Đặc tả máy chủ: P/docs/en.md:46, P/code/main.py:32
- Cổng phát hành, SHIP hoặc HOLD: P/docs/en.md:47-48, P/code/main.py:229
- Các trường khóa artifact (vocab, merges, scores, các trọng số lượng tử hóa, endpoint): P/docs/en.md:85-93

## What the orchestrator does (flow)
- 1 phân giải DAG: P/docs/en.md:121
- 2 bỏ qua tại hàm băm đúng: P/docs/en.md:122
- 3 chạy, đo thời gian thực và chi phí: P/docs/en.md:123
- 4 xác minh hàm băm đầu ra: P/docs/en.md:124
- 5 CostTracker dừng, halted_over_budget: P/docs/en.md:211, P/code/main.py:151-160
- 6 manifest từng phần, thoát khác không: P/docs/en.md:125

## Manifest and gates (annotated-code)
- pipeline_version, seed, git_commit, stages, 01_tokenizer, các hàm băm: P/docs/en.md:63-70
- hàm băm đầu ra của giai đoạn N là đầu vào của N+1: P/docs/en.md:75
- các cổng mmlu, humaneval, safety_refusal_rate, kl_from_reference, cost_total_usd: P/docs/en.md:102-108
- cổng ngân sách KL: P/docs/en.md:113

## Gate defaults in main.py (defaults)
- mmlu 65.0 op >=: P/code/main.py:37
- humaneval 40.0 op >=: P/code/main.py:38
- truthfulqa 50.0 op >=: P/code/main.py:39
- safety_refusal_rate 0.05 op <=: P/code/main.py:40
- kl_from_reference 25.0 op <=: P/code/main.py:41
- cost_total_usd 50000.0 op <=: P/code/main.py:42
- budget_usd 50000.0, dừng trên mức đó: P/code/main.py:65; P/code/main.py:152
- seed 42 trong Manifest: P/code/main.py:60

## The three capstones side by side (comparison)
- Xây dựng: K/docs/en.md:121, K/code/main.py:141-151; S/docs/en.md:134, 46; D/docs/en.md:13, 108
- Dữ liệu: K/docs/en.md:71-73; S/docs/en.md:50, 61; D/docs/en.md:102, 149
- Mô hình: K/docs/en.md:111, K/code/main.py:473-477; S/docs/en.md:103, S/code/main.py:454-456; D/code/main.py:353-355
- Huấn luyện: K/code/main.py:478-479; S/code/main.py:459-460; D/code/main.py:357-359
- Thước đo: K/docs/en.md:124; S/docs/en.md:61, S/code/main.py:590; D/docs/en.md:153
- Kiểm tra: K/docs/en.md:125; S/docs/en.md:105; D/docs/en.md:104, D/code/main.py:557

## Key calls in the capstones (task-table)
- freeze_body(model): K/code/main.py:173
- mean_pool(h, mask): K/code/main.py:133, 149-150
- sft_collate với -100: S/code/main.py:397-402
- shifted_loss: S/code/main.py:432
- sequence_log_prob: D/code/main.py:195
- lần gọi dpo_loss: D/code/main.py:483
- policy.load_state_dict(reference.state_dict()): D/code/main.py:372

## DPO loss (annotated-code)
- diff_w, diff_l, margin, z, loss: D/code/main.py:250-255
- vòng lặp đóng băng tham chiếu và eval: D/code/main.py:374-376

## Capstone 07 log lines (command-table)
- 280k accepted (seed=7): F/docs/en.md:97
- val loss 1.42 -> 1.03, 3 epoch, 8xH100: F/docs/en.md:98
- 1 epoch, beta=0.08, 4xH100: F/docs/en.md:99
- GPTQ-INT4 4.6 GB, AWQ-INT4 4.8 GB: F/docs/en.md:100
- EAGLE-3 acceptance 0.74: F/docs/en.md:101
- p99 126ms @ bs=8: F/docs/en.md:101
- MMLU-Pro +3.2, MT-Bench-v2 +0.41: F/docs/en.md:102

## Troubleshooting (troubleshooting)
- HOLD: missing metric: P/code/main.py:188-190
- input hash missing for stage: P/code/main.py:144-146
- halted_over_budget trên budget_usd, ước tính lúc lập kế hoạch: P/code/main.py:152-157, P/docs/en.md:143, 225
- Đầu ra giai đoạn 08 được dùng làm đầu vào giai đoạn 06, các artifact có kiểu: P/docs/en.md:95
- Mô hình dự đoán chỉ dẫn khi không có mask, -100 trên chỉ dẫn, pad, ranh giới: S/docs/en.md:142, 76-78
- Fine-tuning đầy đủ overfit dữ liệu nhỏ, chỉ head là lựa chọn đúng: K/docs/en.md:48, 131
- MMLU-Pro nhảy vọt do nhiễm bẩn, MinHash từ chối chồng lấp: F/docs/en.md:127, 77
- Thiên lệch độ dài, chia cho độ dài phần hoàn thành: D/docs/en.md:162

## Rollback and tips (tips)
- plan trước, miễn phí so với tốn kém: P/docs/en.md:225
- Rẻ để chạy lại: P/docs/en.md:176
- Trung bình, giữ mô hình nền: P/docs/en.md:177
- Tốn kém, dùng checkpoint tốt cuối cùng: P/docs/en.md:178
- Vô hiệu hóa ở giai đoạn 06 và giai đoạn 11: P/docs/en.md:180
- latest.pt cái bẫy tự gây hại, bằng hàm băm: P/docs/en.md:135
- 6 x tham số x token: P/docs/en.md:143

## Q&A (qa)
- Cổng hồi quy và cổng ngân sách KL: P/docs/en.md:113
- Có thể tái lập không phải tất định, mức 1e-5: P/docs/en.md:153
- log Z(x) triệt tiêu: D/docs/en.md:52
- Greedy cho khớp chính xác: S/docs/en.md:114
