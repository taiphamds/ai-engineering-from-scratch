# Evidence: cheatsheets/positional-encoding.md

Abbreviations: PE = phases/07-transformers-deep-dive/04-positional-encoding, CE = phases/19-capstone-projects/32-token-positional-embeddings, OM = phases/10-llms-from-scratch/14-open-models-architecture-walkthroughs. d = docs/en.md, c = code/main.py.

## Side by side (comparison, 5 rows)
- Sinusoidal tuyệt đối, kém, miễn phí, transformer gốc, BERT ban đầu: PE/d:68. Được cộng vào các embedding: PE/d:39. Tổng: CE/d:45
- Tuyệt đối học được, không có, rất nhỏ, GPT-2, GPT-3: PE/d:69. Bảng tra cứu: CE/d:25
- RoPE, tốt với scaling, miễn phí, Llama 2/3/4, Qwen 2/3, Mistral, DeepSeek-V3, Kimi: PE/d:70. Xoay Q và K: PE/d:43
- RoPE + YaRN, xuất sắc, giai đoạn fine-tune, Qwen2-1M, Llama 3.1 128K: PE/d:71
- ALiBi, xuất sắc, miễn phí, BLOOM, MPT, Baichuan: PE/d:72. Tác động lên các điểm số attention: PE/d:56-59

## Where each scheme acts (architecture, 8 nodes, 7 edges)
- Các id token (B, T): CE/d:31, 35
- Embedding token (B, T, D): CE/d:31, 51
- Cộng PE tuyệt đối trước attention, sinusoidal hoặc learned: PE/d:39, CE/d:25, 79
- Q và K, RoPE xoay Q và K: PE/d:43, 116
- Các điểm số q tích vô hướng k trên sqrt d: PE/d:12, 59
- Bias ALiBi trừ m_h nhân khoảng cách: PE/d:59, 62
- Softmax rồi nhân V: PE/d:12, 131
- RoPE và ALiBi tác động tại bước attention: CE/d:106

## The three schemes in code (annotated-code, 12 lines)
- def sinusoidal_pe(n, d, base=10000.0): PE/c:11
- theta = pos / (base ** (2 * i / d)): PE/c:15
- pe[pos][2 * i] = math.sin(theta), pe[pos][2 * i + 1] = math.cos(theta): PE/c:16-17
- def apply_rope(x, pos, base=10000.0): PE/c:21. gọi trên Q và K: PE/d:116
- c = math.cos(theta), out[2 * i] = a * c - b * s, out[2 * i + 1] = a * s + b * c: PE/c:27, 31-32
- def alibi_slopes(n_heads) và biểu thức độ dốc: PE/c:40-41
- row.append(float("-inf")) cho causal và j > i: PE/c:52-53
- row.append(-m * abs(i - j)): PE/c:55

## Tasks in code (task-table, 8)
- sinusoidal_pe(n, d, base=10000.0): PE/c:11
- apply_rope(x, pos, base=10000.0): PE/c:21
- alibi_bias(n_heads, seq_len, causal=True): PE/c:44
- LearnedPositionalEmbedding(max_context_length, d_model): CE/c:54-62, 214
- SinusoidalPositionalEmbedding(max_context_length, d_model), buffer: CE/c:91, 103, 215
- EmbeddingComposer(token_emb, learned_pos): CE/c:217
- neighbour_cosine_curve(table, max_offset=8): CE/c:169
- python3 code/main.py: CE/c:11

## Check the RoPE relative property (flow, 6)
1. rng.gauss(0, 1), d = 16: PE/c:73-75
2. apply_rope(q, pq), apply_rope(k, pk): PE/c:80-81. cùng hàm: PE/d:116
3. dot(q_rot, k_rot), các cặp (3, 5), (7, 9), (100, 102), (1024, 1026): PE/c:77, 82
4. gap=2 các tích vô hướng khớp nhau: PE/c:84. trong sai số dấu phẩy động: PE/d:135
5. pos=4096, pos=4098, base 10000, 100000, 1_000_000: PE/c:95-97
6. base lớn hơn xoay chậm hơn, không quấn pha: PE/c:99

## Defaults and numbers (defaults, 8)
- base 10000.0: PE/c:11, 21
- rope_theta 500000.0, tăng từ 10k: OM/d:173, 193
- causal True, che j > i: PE/c:44, 52-53
- DEFAULT_INIT_STD 0.02: CE/c:23
- max_offset 8: CE/c:169
- max_context_length 128, DemoConfig: CE/c:195, 198
- d_model 64, thử 32: CE/c:197, CE/d:114
- bảng học được GPT-2 1024, ngữ cảnh 1025 vượt quá điểm cuối: OM/d:65

## Long context with RoPE (concepts, 6)
- bộ điều chỉnh tỷ lệ tần số base, tăng để mở rộng ngữ cảnh: PE/d:172
- NTK-aware base * (scale_factor)^(d/(d-2)), 4K đến 16K+: PE/d:149
- YaRN bảo toàn entropy attention, Llama 3.1 128K: PE/d:150, 174
- LongRoPE tìm kiếm tiến hóa, Phi-3-Long: PE/d:151
- Nội suy vị trí, fine-tune 1–5B token: PE/d:152
- Llama 3 8K đến 128K: PE/d:52. 8k đến 128k với scaling: OM/d:67

## Config fields to read (command-table, 8)
- rope_theta tần số cơ sở RoPE: OM/d:193
- max_position_embeddings độ dài ngữ cảnh huấn luyện: OM/d:192
- model.config.rope_scaling, kiểu yarn, hệ số: PE/d:144
- "position": "rope-yarn", Qwen 2.5 72B: OM/c:87, 93
- "position": "rope-sliding", Gemma 2 9B: OM/c:55, 61. Lai: OM/d:75
- "position": "learned", GPT-2 Small, 1024: OM/c:22, 26, 28
- sliding_window W token cuối: OM/d:185, OM/c:64
- layer_types đầy đủ hoặc trượt: OM/d:185, OM/c:63

## Troubleshooting (troubleshooting, 8)
- seq_len exceeds max_context_length: CE/c:76-78, 119-121
- d_model must be even for sinusoidal: CE/c:97-98
- token and positional embeddings must share d_model: CE/c:147-148
- các token bị xáo trộn cho đầu ra bị xáo trộn, không có tín hiệu vị trí: PE/d:12, 16
- mô hình học được vượt quá độ dài đã huấn luyện, hàng không tồn tại: CE/d:59, OM/d:65-67
- sinusoidal thất bại vượt quá max_len: PE/d:39
- xoay cả Q và K với cùng hàm: PE/d:116
- tăng base cho ngữ cảnh dài, quấn pha: PE/d:172, PE/c:99. YaRN: PE/d:150

## Use X when (tips, 6)
- RoPE cho decoder mới, mọi Llama, Mistral, Qwen, DeepSeek, và Gemma: OM/d:75, PE/d:22
- RoPE + YaRN, giai đoạn fine-tune: PE/d:71
- ALiBi, ngoại suy, không cần embedding: PE/d:20, 171
- sinusoidal không tham số, mang tính lịch sử: CE/d:71, PE/d:22
- tuyệt đối học được giới hạn bởi ngữ cảnh tối đa, GPT-2: CE/d:59, OM/d:65
- RoPE và ALiBi tại bước chiếu attention: CE/d:106

## Questions (qa, 6)
- không nhận biết thứ tự, các hàng bị xáo trộn: PE/d:12
- hệ số cos((m-n) theta_i): PE/d:116
- tổng giữ D không đổi: CE/d:45
- learned thêm max_context_length * D, sinusoidal bằng không: CE/d:100
- RoPE thắng: không thay đổi kiến trúc, tương đối, núm base: PE/d:74
- learned gần ngẫu nhiên khi khởi tạo, sinusoidal giảm trơn: CE/d:102
