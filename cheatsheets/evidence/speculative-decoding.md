# Evidence: cheatsheets/speculative-decoding.md

Abbreviations: L16 = phases/07-transformers-deep-dive/16-speculative-decoding, L15 = phases/10-llms-from-scratch/15-speculative-decoding-eagle3, L18 = phases/10-llms-from-scratch/18-multi-token-prediction, L25 = phases/10-llms-from-scratch/25-speculative-decoding, P17 = phases/17-infrastructure-and-production/05-eagle3-speculative-decoding, C14 = phases/19-capstone-projects/14-speculative-decoding-server. d = docs/en.md, c = code/main.py.

## Draft types side by side (comparison, 7 rows)
- Bản nháp: LLM nhỏ riêng, các LM head bổ sung trên bộ xác minh, hợp nhất đặc trưng nhiều lớp + TTT: L15/d:67-71. MTP 1 khối transformer + phép chiếu: L18/d:106
- Huấn luyện khi nào: EAGLE-3 sau pre-training, MTP trong pre-training: L18/d:104. Medusa cần giai đoạn SFT: L16/d:69. Vanilla dùng lại mô hình nhỏ hiện có: L15/d:67
- Chi phí huấn luyện: Không có, ~1B token SFT, ~60-200B token: L15/d:67-71. MTP làm huấn luyện chậm khoảng 10%: L18/d:92
- α: 0.55-0.70, 0.65-0.75, 0.88-0.92: L15/d:67-71. MTP 0.80+ tại độ sâu 1: L18/d:107
- Tăng tốc: 1.8-2.3×, 2-3×, 3.5-6.5×: L15/d:67-71. MTP 1.8×: L18/d:75, L18/d:96
- Mô hình thứ hai: Medusa không mô hình thứ hai: L16/d:69. MTP phần của mô hình: L18/d:100. EAGLE-3 bản nháp tí hon: L16/d:73
- Các trọng số hiện có: EAGLE-3 có, MTP không (huấn luyện lại): L18/d:105. Medusa cần fine-tune: L16/d:177

## One speculative step (flow, 7 steps)
1. Bản nháp đề xuất N với p_1..p_N: L16/d:32
2. Bộ xác minh chạy một lần, q_1..q_{N+1}: L16/d:33
3. Chấp nhận với min(1, q_i(d_i)/p_i(d_i)) từ trái sang phải: L16/d:34
4. Phần dư (q_j - p_j)_+ được chuẩn hóa, loại bỏ các bản nháp sau: L16/d:35
5. Token thưởng từ q_{N+1}: L16/d:36
6. Quay lui cache về tiền tố được chấp nhận: L16/d:79, L15/d:59
7. Phân phối giống hệt bộ xác minh: L16/d:14, L15/d:23

## The loop in code (annotated-code, 13 lines)
- Thân vòng lặp từ spec_step: L15/c:81-97
- ratio và min(1.0, ratio): L15/c:85-86
- kv.extend(1) khi chấp nhận: L15/c:88
- sample(residual(q, p), rng) và kv.truncate_to(prefix_len + len(emitted)): L15/c:90-92
- return emitted, 1: L15/c:93
- bonus = sample(q, rng): L15/c:95-96

## Serving stack (architecture, 8 nodes, 7 edges)
- Đầu vào yêu cầu: C14/d:28
- Máy chủ vLLM hoặc SGLang, một replica mỗi GPU: C14/d:31, C14/d:23
- Bản nháp: các head EAGLE-3, dự phòng ngram: C14/d:33
- Mục tiêu được lượng tử hóa FP8 hoặc INT4: C14/d:34-35
- Lượt xác minh, batch k token nháp: C14/d:38
- Luồng token, tiền tố được chấp nhận, lấy mẫu lại hậu tố bị từ chối: C14/d:40-42
- Các chỉ số Prometheus: tỷ lệ chấp nhận, thời gian chờ hàng đợi, độ trễ p50/p99: C14/d:45
- HPA trên chỉ số thời gian chờ hàng đợi: C14/d:48, C14/d:23

## Commands (command-table, 4)
- vllm serve với method eagle và num_speculative_tokens 5: L16/d:162-163
- method draft_model với meta-llama/Llama-3.2-1B-Instruct: L16/d:166-167
- method eagle3: L15/d:125-130
- python main.py --vocab 64 --alpha 0.75 --k 4 --samples 50000: L25/c:22. Ba điều file chứng minh: L25/c:1-17

## Functions in the lessons (task-table, 8)
- residual(q, p): L16/c:25, L15/c:33
- spec_step(q, p, N, kv, rng): L15/c:61
- expected_tokens_per_verify(alpha, N): L15/c:148, L16/c:108
- wall_time_per_token(alpha, N, c): L15/c:156
- expected_speedup(p): P17/c:23
- tree_attention_mask(tree): L25/c:145
- chi_square(observed, expected): L16/c:80, L15/c:122
- m.acceptance_rate(k): C14/c:111, C14/c:178

## Speedup math (concepts, 8)
- công thức E[accepted]: L15/d:39-41
- α = 0.8, K = 4 cho 3.36: L25/d:60
- (N * c + 1) / E[accepted], c = cost(draft) / cost(verifier): L15/d:37, L15/d:43
- α là đòn bẩy lớn nhất duy nhất: L15/d:45
- S(alpha, K) = (1 + K*alpha) / (1 + verify_overhead): P17/d:64
- alpha_breakeven = verify_overhead / K; tăng theo mức đồng thời: P17/d:64
- L_MTP = λ/D Σ L_k, lambda 0.3 rồi 0.1: L18/d:63-67

## Script defaults (defaults, 6)
- --vocab mặc định 32, >= 2: L25/c:188-189
- --alpha mặc định 0.75, trong (0, 1]: L25/c:190-191
- --k mặc định 4, >= 1: L25/c:192-193
- --samples mặc định 20000: L25/c:194-195
- --seed mặc định 0: L25/c:196
- simulate_tail n_tokens mặc định 1000: P17/c:42

## Troubleshooting (troubleshooting, 7)
- EAGLE-3 chủ động chọn, speculative_config phải được đặt: P17/d:25
- P99 có thể tệ hơn, các bản nháp bị từ chối hai lượt, theo dõi P99 ITL: P17/d:56
- α < 0.55: tắt hoặc huấn luyện một bản nháp chuyên miền: P17/d:37, P17/d:51
- Lấy mẫu temperature cao nơi α sụp đổ: L15/d:145, L25/d:111, L25/d:184
- Mức đồng thời cao, batching lấp đầy FLOP: L25/d:112, P17/d:35. Hòa vốn tăng theo mức đồng thời: P17/d:64
- Cache sau vị trí j-1 sai, cắt: L15/d:59, L15/d:110
- Các mô hình rất nhỏ (< 3B), bản nháp không rẻ hơn nhiều: L15/d:143

## Use each draft when (tips, 7)
- Vanilla: prototype nhanh, không huấn luyện: L16/d:176
- Medusa: bạn có thể fine-tune bộ xác minh: L16/d:177
- EAGLE-2/3: production, tốc độ tối đa: L16/d:178
- Lookahead: không bản nháp, không huấn luyện, không tham số bổ sung, 1.3–1.6×: L16/d:179
- MTP: kiểm soát pipeline pre-training, hidden size ít nhất 4096: L18/d:160-162
- Độ trễ chat, mã và JSON, sinh dạng dài: L15/d:137-139
- Dưới 50 token, batch-1 offline: P17/d:68-69

## Abbreviations (glossary, 7)
- α tỷ lệ chấp nhận: L16/d:204
- K độ dài nháp điển hình 4-8: P17/d:99
- EAGLE bản nháp trạng thái ẩn: L16/d:208
- TTT, bản nháp được cấp các đầu ra của chính nó: L15/d:173
- Mô-đun MTP dự đoán trước k vị trí: L18/d:189
- P99 ITL, không phải P50: P17/d:56
- HPA tự động scale theo thời gian chờ hàng đợi thay vì CPU: C14/d:23

## Questions (qa, 5)
- Không đánh đổi chất lượng, phân phối giống hệt: L15/d:23, L16/d:14
- Decode phụ thuộc bộ nhớ, tính toán nhàn rỗi: L15/d:19, P17/d:19
- accepted_tokens_per_request chia cho độ dài nháp được yêu cầu: P17/d:50
- EAGLE-3 loại bỏ feature-prediction loss, training-time test: L15/d:55, L15/d:172
- MTP tuần tự bảo toàn chuỗi nhân quả, dùng được làm bản nháp: L18/d:73
