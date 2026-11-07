# Evidence: cheatsheets/attention-variants.md

Abbreviations: A = phases/07-transformers-deep-dive/15-attention-variants, K = phases/07-transformers-deep-dive/12-kv-cache-flash-attention, D = phases/10-llms-from-scratch/16-differential-attention-v2, N = phases/10-llms-from-scratch/17-native-sparse-attention. d = docs/en.md, c = code/main.py.

## Variants side by side (comparison, 6 rows)
- Attention đầy đủ, O(N^2), O(N) mỗi lớp, mức cơ sở: A/d:80
- SWA cửa sổ 1024, O(N W), O(W) mỗi lớp, -0.1 ppl tốt với lớp toàn cục: A/d:81
- Thưa cục bộ + bước nhảy, O(N sqrt N), hỗn hợp, tương tự SWA: A/d:82
- BigBird cục bộ + toàn cục + ngẫu nhiên, O(N) xấp xỉ, hỗn hợp, ngang đầy đủ tại ngữ cảnh 2×: A/d:83
- Native Sparse (DeepSeek-V3.2), O(N tỷ lệ hoạt động), O(N), trong 0.05 ppl: A/d:84
- Vi sai, O(2 N^2), O(2N), -5 đến -10% ppl: A/d:85

## Use X when (tips, 7)
- Attention đầy đủ đến ~16K hoặc chất lượng truy xuất tối quan trọng: A/d:176
- Pha trộn SWA + toàn cục trên 32K, mặc định năm 2026: A/d:177
- Attention khối thưa, kernel và mẫu tùy chỉnh, truy xuất và âm thanh: A/d:178
- Attention vi sai cho nhiễm sink, RAG ngữ cảnh dài, needle-in-haystack: A/d:179
- DIFF từ đầu cho ngữ cảnh hiệu dụng 64k trở lên: D/d:159
- NSA cho pre-training hoặc huấn luyện tiếp ở 64k trở lên: N/d:145
- Không DIFF hoặc NSA cho mô hình dense pretrained hoặc ngữ cảnh dưới 16k: D/d:164-165, N/d:150-151

## Mask builders (annotated-code, 12 lines)
- phần thân swa_mask, lo = max(0, i - window + 1), M[i][j] = 0.0: A/c:21-27
- window >= n khôi phục nhân quả đầy đủ: A/d:116
- chữ ký strided_mask và vòng lặp stride: A/c:30, 36-37
- mỗi token thứ stride quay về đầu: A/d:132
- các lời gọi render với window=4 và window=2, stride=3: A/c:110-111

## SWA with FlexAttention (annotated-code, 6 lines)
- các dòng import, swa_pattern, create_block_mask, flex_attention: A/d:163-169
- biên dịch thành kernel Triton tùy chỉnh: A/d:172

## NSA: three branches (architecture, 6 nodes, 7 edges)
- Nhánh nén, trung bình khối, N/l key: N/d:31, N/c:44-56, N/d:63
- Nhánh được chọn, top-k khối, k*l key: N/d:33, N/c:59-61, 148-149
- Cửa sổ trượt, W token cuối: N/d:35, N/c:75-79
- KV cache token hạt mịn được tải cho khối được chọn: N/c:64-72, N/d:49
- Gate, sigmoid, 3 trọng số: N/c:82-85
- Kết hợp out_cmp, out_sel, out_win: N/d:40, N/c:111-113

## Flash Attention tile loop (flow, 7 steps)
1. tải ô Q ~128 × 128 vào SRAM: K/d:77-78
2. tải K_tile, V_tile vào SRAM: K/d:79-80
3. S_tile = Q_tile @ K_tile^T: K/d:81
4. (max, sum) lũy tiến qua các ô: K/d:82, 89
5. điều chỉnh theo exp_old và thêm khối mới: K/c:50-54
6. ghi O_tile vào HBM, một lượt HBM mỗi ô: K/d:84, 87
7. giống từng bit, bộ nhớ O(N^2) xuống O(N): K/d:87, 89

## Tasks in code (task-table, 8)
- swa_mask(n, window): A/c:21
- strided_mask(n, window, stride): A/c:30
- count_nonmasked(M): A/c:41
- kv_cache_bytes(N, n_layers, n_heads_kv, d_head, dtype=2): K/c:100
- tiled_softmax_dot(q, Ks, Vs, tile=4): K/c:35
- snr(weights_row, signal_pos): D/c:113
- compute_param_diff(hidden=4096, n_heads=32, kv_heads=8): D/c:244
- count_nsa(N, l, k, W): N/c:148

## Numbers to know (defaults, 8)
- 4096 byte mỗi token mỗi lớp, 80 lớp, 8 head KV: K/d:45, 48
- 10 GiB tại 32K, GQA 8 head KV: K/d:45, 49
- Gemma 3 5:1 SWA:toàn cục, window=1024: A/d:46, 155
- KV SWA giảm 128× tại cửa sổ 1024, ngữ cảnh 128K: A/d:44
- Pha trộn Gemma-3 ~6x so với attention đầy đủ thuần: A/c:152
- lambda_init 0.8, được học mỗi head: D/d:58
- NSA W điển hình 512, l = 64, k = 16 tại 64k, 25x: N/d:35, 69
- NSA 3536 key tại 128k, giảm 36x: N/d:71

## Troubleshooting (8)
- Chỉ SWA thất bại truy xuất tầm xa, xen kẽ lớp đầy đủ 5:1: A/d:46
- trọng số tràn sang token 0, attention sink, attention vi sai: A/d:60-62, 201
- lạc ở giữa sau 32k, sàn nhiễu tăng, DIFF từ đầu hoặc LoRA trên Q: D/d:19-21, 159-160
- Decode DIFF V1 chậm hơn, cache value tải hai lần, V2: D/d:23, 66-70
- huấn luyện cuối không ổn định ở 70B trở lên, V1 RMSNorm, V2 bỏ nó: D/d:23, 74
- NSA không thể lắp thêm mà không huấn luyện tiếp: N/d:150
- dưới 16k chi phí phụ ba nhánh chi phối: N/d:151
- độ thưa lúc suy luận chỉ khôi phục một phần, mô hình chưa bao giờ định tuyến: N/d:21, 51

## Q&A (5)
- Flash Attention giấu bộ nhớ activation, không đổi chi phí số học: A/d:12
- Gradient NSA chảy qua điểm số nhánh nén, top_k chỉ chọn khối: N/d:49
- Sàn nhiễu DIFF tăng theo ngữ cảnh, nhỏ ở 4k: D/d:86
- DIFF V2 tăng head Q, không phải head KV, GQA có: D/d:92
- 32 + 128 + 128 = 288 key, ít hơn 3.5x tại l = 32, k = 4, w = 128: N/d:132

## Glossary (glossary, 7)
- SWA, W token cuối: A/d:196
- Trường tiếp nhận L × W: A/d:197
- Attention sink, các hàng có tổng 1, vị trí 0: A/d:201
- NSA, độ thưa khối được học, bỏ qua khối bằng không ở cấp kernel: A/d:199
- DSA, Deepseek Sparse Attention, kế nhiệm: N/d:138, 183
- HBM ~3 TB/s trên H100: K/d:72, 220
- SRAM theo SM, ~30 TB/s: K/d:72, 221
