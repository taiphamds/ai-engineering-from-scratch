# Evidence: cheatsheets/moe-hybrid-architectures.md

Abbreviations: L11 = phases/07-transformers-deep-dive/11-mixture-of-experts, L14 = phases/10-llms-from-scratch/14-open-models-architecture-walkthroughs, L20 = phases/10-llms-from-scratch/20-deepseek-v3-walkthrough, L21 = phases/10-llms-from-scratch/21-jamba-hybrid-ssm-transformer. d = docs/en.md, c = code/main.py.

## One MoE layer (architecture, 8 nodes, 8 edges)
- Trạng thái ẩn token sau attention + norm: L11/d:34-35, L14/d:120
- Router, một lớp tuyến tính, điểm số (N_tokens, E): L11/d:35, L11/d:42
- scores + bias chỉ cho lựa chọn: L11/d:52, L11/d:110
- Lựa chọn top-k, k trong E mỗi token: L11/d:36, L14/d:121
- Expert dùng chung, mọi token đều đi qua: L11/d:56
- Expert được định tuyến đầu tiên là một FFN SwiGLU: L11/d:42
- Expert được định tuyến thứ hai là một FFN SwiGLU: L11/d:42
- Tổng có trọng số, các gate từ điểm số thô: L11/d:52, L14/d:125

## Aux-loss-free balance loop (flow, 7 steps)
1. bias = [0.0] * n_experts, target = n_tokens * top_k / n_experts: L11/c:113-114
2. lựa chọn theo các điểm số có bias: L11/c:43-44
3. softmax trên các điểm số gốc của các expert được chọn: L11/c:45-49
4. run_epoch đếm mức sử dụng: L11/c:75-81
5. bias[e] -= gamma trên mục tiêu, += gamma dưới mục tiêu: L11/c:65-72
6. gamma=0.15 cho các vòng lặp 1 đến 10: L11/c:122-123
7. entropy và entropy tối đa ln(n_experts): L11/c:84-89, L11/c:126; hội tụ về đồng đều: L11/d:114

## The router in code (annotated-code, 11 lines)
- thân hàm route: L11/c:35-50
- bias ảnh hưởng đến lựa chọn, không ảnh hưởng trọng số gate: L11/c:38-39, L11/d:110

## Calculators in the lessons (task-table, 8)
- print_report(name, cfg, ctx=131_072): L20/c:212, L20/c:235
- update_bias(bias, usage, target, gamma=0.15): L11/c:65, L11/c:123
- entropy(counts): L11/c:84
- analyze(name, config): L14/c:212
- attention_scheme(config): L14/c:127
- compute_totals(cfg, ctx=None): L20/c:141
- ssm_state_bytes(cfg, bytes_per_elem): L21/c:38
- kv_cache_bytes(cfg, ctx, bytes_per_elem): L21/c:33

## Formulas (concepts, 8)
- Tổng = E x kích thước FFN, hoạt động = k x kích thước FFN: L11/d:14
- Độ thưa 37/671 ≈ 5.5%: L11/d:162
- binom(256, 8) ≈ 400 nghìn tỷ: L11/d:62
- công thức KV cache: L14/d:214
- công thức MLA cache: L20/d:36
- Phép truy hồi SSM, bộ nhớ không đổi: L21/d:35-36, L21/d:40
- SwiGLU ff_dim = (2/3) * 4 * hidden = 8/3 * hidden: L14/d:85
- l = 8, e = 2: L21/d:50-51

## DeepSeek-V3 config (annotated-code, 11 lines)
- hidden_size 7168, số chiều embedding: L20/d:75, L20/d:95
- intermediate_size 18432, 3 lớp đầu tiên: L20/d:76, L20/d:97
- moe_intermediate_size 2048: L20/d:77, L20/d:102
- num_hidden_layers 61, 58 MoE còn lại: L20/d:78, L20/d:97
- first_k_dense_layers 3, MLP dày đặc để ổn định: L20/d:79, L20/d:179
- num_attention_heads 128 query head: L20/d:80, L20/d:98
- kv_lora_rank 512 latent: L20/d:83, L20/d:31
- num_experts 256: L20/d:84
- num_experts_per_tok 8, top-8: L20/d:85
- shared_experts 1, nền dày đặc: L20/d:86, L20/d:101
- mtp_module 1, dự đoán t+2, 14B: L20/d:90, L20/d:64, L20/d:183

## Models side by side (comparison, 5 rows)
- Họ: Llama 3 70B dày đặc, Mixtral và DeepSeek MoE: L14/d:149, L14/d:152, L14/d:156. Jamba kết hợp Transformer, Mamba, MoE: L21/d:12
- Tổng / hoạt động: 70B/70B, 47B/13B, 671B/37B: L14/d:149, 152, 156. Jamba 52B/12B: L21/d:23
- Expert: Mixtral 8 expert top-2, DeepSeek 256 top-8: L14/d:152, L14/d:156. 1 dùng chung: L11/d:56. Jamba MoE ở cách mỗi lớp: L21/d:51
- Attention: GQA (64/8), GQA, MLA: L14/d:149, 152, 156. Jamba 1 trên 7 Mamba: L21/d:50
- Ngữ cảnh: 128k, 32k, 128k: L14/d:149, 152, 156. Jamba 256k trên một GPU 80GB: L21/d:23

## Memory numbers (concepts, 6)
- Llama 3 8B 128k KV 17.2 GB, trọng số 16 GB: L14/d:218-220
- MLA 7.6 GB, GQA 30.5 GB: L20/d:38, L20/d:45
- MHA đầy đủ 32 lớp 256k 128 GB: L21/d:83. Chỉ 4 lớp attention đóng góp: L21/d:80. Jamba 1:7 tại 16 GB: L21/d:83
- Trạng thái SSM 3.7 MB, kích thước cố định: L21/d:81
- 671B cần ~1.3 TB fp16, tất cả các expert trên GPU: L11/d:79
- MTP 14B, 2.1%: L20/d:64

## Calculator defaults (defaults, 6)
- kv_lora_rank mặc định 512: L14/c:149
- activation mặc định "gelu"; swiglu/geglu sử dụng gate_and_up 2*h*ff: L14/c:188-193, L14/c:200
- norms_per_layer mặc định 2; rmsnorm norms * h nếu không norms * 2 * h: L14/c:204-209
- head_dim mặc định hidden_size // num_attention_heads: L14/c:139-140, L14/d:183. Gemma 2 9B 256: L14/d:183
- layer_types mặc định full_attention cho mọi lớp: L14/c:161-165, L14/d:222
- rope_theta mặc định 10k, Llama 3 500k: L14/d:193

## Troubleshooting (troubleshooting, 8)
- 90% token qua một expert, làm các expert khác thiếu tải: L11/d:46. Bias bên ngoài loss: L11/d:50
- Dung lượng và làm rơi token gây hại chất lượng: L11/d:49
- Auxiliary loss làm giảm nhẹ hiệu năng tác vụ chính: L20/d:54, không có auxiliary loss: L20/d:56
- Bias không được ảnh hưởng đến các trọng số gate: L11/d:52, L11/d:110
- Giao tiếp all-to-all chi phối độ trễ: L11/d:79. Không dành cho serving một người dùng quan trọng về độ trễ: L11/d:138
- MHA đầy đủ ở quy mô lớn là một thảm họa KV cache; GQA hoặc MLA: L14/d:104, L14/d:220
- Quá ít attention (1:15) thất bại trong truy xuất; 1:7 hoặc 1:8: L21/d:67-68
- LM head không buộc là 525M tham số bị bỏ sót: L14/d:184

## Use each design when (tips, 7)
- MoE cho chất lượng hàng đầu với chi phí suy luận thấp hơn: L11/d:132
- VRAM / hạ tầng expert-parallel: L11/d:133
- Không ở biên, một người dùng quan trọng về độ trễ, dưới 7B: L11/d:137-139
- Mô hình lai tại 64k+ hoặc ngân sách bộ nhớ một GPU: L21/d:105, L21/d:107
- Không dưới 16k hoặc cho attention từ mọi nơi đến mọi nơi: L21/d:111-112
- GQA hoặc MLA trên ~13B: L14/d:104
- Đọc tỷ lệ lớp đầy đủ so với trượt trước: L14/d:229

## Abbreviations (glossary, 7)
- MoE: L14/d:296
- GQA: L14/d:93, L14/d:294
- MQA: L14/d:91
- MLA: L14/d:95, L20/d:177
- MTP dự đoán t+2, bản nháp speculative-decoding miễn phí: L20/d:183
- Phép truy hồi SSM với trạng thái cố định: L21/d:173
- Các phép chiếu giá trị ma trận MIMO: L21/d:180

## Questions (qa, 5)
- Bias hiệu chỉnh mất cân bằng tải mà không điều hướng các dự đoán: L11/d:110
- Các expert dùng chung nắm bắt kiến thức chung, các expert được định tuyến chuyên môn hóa: L11/d:56
- k lớp dày đặc đầu tiên bỏ qua router để ổn định: L20/d:179
- Các lớp Transformer xử lý nhớ lại chính xác, Mamba phần lớn với chi phí thấp: L21/d:70
- Transformer thuần + MLA + MoE thắng ở quy mô nghìn tỷ: L21/d:113
