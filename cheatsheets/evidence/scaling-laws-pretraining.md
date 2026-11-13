# Evidence: cheatsheets/scaling-laws-pretraining.md

Abbreviations: L13 = phases/07-transformers-deep-dive/13-scaling-laws, L03 = phases/10-llms-from-scratch/03-data-pipelines, L04 = phases/10-llms-from-scratch/04-pre-training-mini-gpt. d = docs/en.md, c = code/main.py.

## Data pipeline (architecture, 8 nodes, 7 edges)
- Văn bản thô, Common Crawl ~250 TB thô: L03/d:37, L03/d:65
- Loại bỏ HTML, giữ văn bản nhìn thấy được: L03/d:66, L03/d:83
- Phát hiện ngôn ngữ, lid.176.bin, độ tin cậy 0.8: L03/d:67, L03/d:85
- Bộ lọc chất lượng, dựa trên perplexity hoặc các heuristic: L03/d:68, L03/d:87, L03/d:218
- Khử trùng lặp, MinHash + LSH: L03/d:69, L03/d:97
- Loại bỏ PII, regex và NER: L03/d:70, L03/d:91
- Tokenize + đóng gói với EOS giữa các tài liệu: L03/d:135, L03/d:296-302
- DataLoader, các batch ngẫu nhiên; các chuỗi và mask: L03/d:321, L03/d:326-344

## Formulas (concepts, 8)
- C ≈ 6 × N × D: L13/d:17, L13/d:148
- L(N, D) = A/N^α + B/D^β + E: L13/d:33-35
- α ≈ 0.34, β ≈ 0.28, E ≈ 1.69, A ≈ 406, B ≈ 411: L13/d:39-41
- N_opt ~ C^0.5, D_opt ~ C^0.5: L03/d:166-171. D/N ≈ 20: L13/d:49, L13/d:53
- Jaccard, ngưỡng 0.8: L03/d:125, L03/d:282-283
- Tỷ lệ nén 3-4 ký tự mỗi token: L03/d:389
- Loss bắt đầu ln(256) = 5.55: L04/d:435
- scaling sqrt(64) = 8: L04/d:144

## Models against Chinchilla (comparison, 5 rows)
- GPT-3 175B trên ~300B, khoảng 1.7 token mỗi tham số: L13/d:19
- Chinchilla 70B, 1.4T, Có (theo thiết kế): L13/d:21, L03/d:178. 20 token mỗi tham số: L13/d:21
- Llama 3 8B trên 15T, 1,875 token mỗi tham số, 94× vượt: L13/d:23
- GPT-3 huấn luyện thiếu: L03/d:177, L13/d:21
- Các luật Kaplan ủng hộ đẩy N: L13/d:19. Chinchilla tối thiểu hóa loss mỗi FLOP: L13/d:57, L13/d:149. Mô hình nhỏ hơn serve rẻ hơn: L13/d:23, L03/d:182

## Compute-optimal against over-trained (comparison, 6 rows)
- Tối thiểu hóa loss huấn luyện mỗi FLOP huấn luyện; suy luận chi phối tổng chi phí: L13/d:57-59
- 20 so với 100–500 token mỗi tham số theo khối lượng serving: L13/d:53, L13/d:65
- Huấn luyện trả một lần, suy luận mãi mãi; huấn luyện vượt mức chi thêm FLOP pretrain: L13/d:57, L13/d:150
- Chi phí suy luận tăng theo N: L13/c:89, L13/c:70
- compute_optimal(C) và chinchilla_loss(N_under, D_over): L13/c:62-65
- Chinchilla 70B trên 1.4T, Llama 3 8B trên 15T: L13/d:21, L13/d:59

## Run the data pipeline (annotated-code, 10 lines)
- generate_sample_corpus: L03/c:338
- clean_text: L03/c:342. Loại bỏ HTML, các URL, thu gọn các khoảng trắng: L03/c:8-14
- quality_filter: L03/c:346. Độ dài, chữ hoa, các ký tự đặc biệt: L03/d:218
- deduplicate(filtered_docs, threshold=0.8): L03/c:353
- SimpleTokenizer, train_bpe(all_text, num_merges=100): L03/c:360-362
- tokenize_corpus nối thêm tokenizer.eos_id: L03/c:367, L03/c:163
- pack_sequences(token_ids, seq_length, pad_id=0), seq_length = 128: L03/c:372-373
- PreTrainingDataLoader(sequences, masks, batch_size), batch_size = 4, shuffle=True mặc định: L03/c:377-378, L03/c:183
- compute_statistics(...): L03/c:395

## One training step (flow, 7 steps)
1. seq_len + 1 token, input_ids bỏ cuối, target_ids bỏ đầu: L04/c:202-208
2. np.triu(np.full((seq_len, seq_len), -1e9), k=1): L04/c:210
3. các embedding, khối, ln_f, các logit với token_embed.T: L04/c:211-218
4. cross_entropy_loss(logits, target_ids), log-softmax đã trừ giá trị tối đa: L04/c:220, L04/c:120-131
5. Lượt truyền ngược cho tất cả các tham số: L04/d:203
6. block.ffn.W1 -= lr * gW1: L04/c:256-261
7. Warmup trong 2,000 bước, giảm cosine: L04/d:206

## Functions in the lessons (task-table, 7)
- chinchilla_loss(N, D): L13/c:16
- compute_optimal(C_flops, n_grid=200): L13/c:20
- get_shingles(text, k=5): L03/c:30
- lsh_buckets(signature, bands=16): L03/c:50
- train_mini_gpt(corpus, num_steps=200): L04/d:489
- parameter_breakdown(): L04/c:273
- memory_estimate(): L04/c:300

## Defaults (defaults, 8)
- min_words 50: L03/c:17. Các trang sơ khai: L03/d:218
- max_ratio_caps 0.3: L03/c:17. TOÀN CHỮ HOA: L03/d:218
- max_ratio_special 0.1: L03/c:17. Nhiễu ký hiệu: L03/d:218
- num_hashes 128: L03/c:37, L03/c:61
- bands 16: L03/c:50, L03/c:61. Nhiều band hơn tăng recall: L03/d:289
- threshold 0.8: L03/c:61
- vocab_size 50257, MiniGPT 768 chiều, 12 head, 12 lớp: L04/c:82-83
- max_seq_len=1024: L04/c:83. Cửa sổ ngữ cảnh 1024 cho GPT-2: L04/d:465

## Troubleshooting (troubleshooting, 8)
- Các bản trùng lặp gây ghi nhớ và lặp lại; Llama loại bỏ ~38%: L03/d:89, L03/d:127
- Mô hình xuất các thẻ HTML khi không làm sạch: L03/d:61
- Các token từ Tài liệu A không nên attend đến Tài liệu B; mask chéo khối: L03/d:158
- Mức sử dụng dưới 90% nghĩa là lãng phí padding: L03/d:391, L03/d:133-135
- Tiếng Anh với độ tin cậy dưới 0.8 có lẽ không phải tiếng Anh sạch: L03/d:85
- Learning rate cao lúc bắt đầu gây phân kỳ; warmup: L04/d:206
- exp(large_number) tràn, trừ giá trị tối đa: L04/d:261
- Các gradient tiêu biến khi không có các kết nối residual: L04/d:85, L04/d:526

## GPT-2 Small numbers (concepts, 7)
- 124,438,272 với buộc trọng số: L04/d:23, L04/d:219
- Các embedding token (50257, 768) 38,597,376: L04/d:212
- Mỗi khối 7,080,960; attention 2,359,296; FFN 4,718,592: L04/d:214-218
- 12 head có 64 chiều, FFN 768 đến 3,072: L04/d:109, L04/d:339
- Buộc trọng số tiết kiệm 38M: L04/d:221, L04/d:525
- KV cache 18,432 giá trị mỗi token, khoảng 75MB tại 1024 trong FP32: L04/d:152
- khởi tạo độ lệch chuẩn 0.02: L04/d:244

## Use scaling laws to decide (tips, 7)
- Dưới 20 token mỗi tham số, bão hòa: L13/d:122
- Ngân sách suy luận, mô hình nhỏ hơn huấn luyện lâu hơn: L13/d:123
- Vượt 1000× tối ưu Chinchilla, nhiễu: L13/d:124
- Loss liên tục đáng tin cậy, các bước nhảy benchmark là artifact bộ chấm: L13/d:73
- Muon, MoE, tuyển chọn dữ liệu dịch chuyển các hằng số, không phải tiệm cận: L13/d:87, L13/d:129
- ~5–10 nghìn tỷ token tiếng Anh sau lọc: L13/d:128
- Hỗn hợp Llama 3 50/25/13/8/4: L03/d:45

## Questions (qa, 4)
- E là loss không thể giảm, entropy của dữ liệu: L13/d:151
- Chi phí huấn luyện một lần, suy luận mãi mãi: L13/d:57
- Padding lãng phí tính toán; đóng gói và mask: L03/d:133-135, L03/d:158
- Decode phụ thuộc bộ nhớ, prefill phụ thuộc tính toán: L04/d:158-160
