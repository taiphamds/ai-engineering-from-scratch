# Evidence: cheatsheets/transformers-attention.md

Abbreviations: P07 = phases/07-transformers-deep-dive, P19 = phases/19-capstone-projects, P05A = phases/05-nlp-foundations-to-advanced/10-attention-mechanism, P10G = phases/10-llms-from-scratch/04-pre-training-mini-gpt.

## Architecture: One pre-LN decoder block
- in "Input embedding, token + position, B, T, D": P19/35-gpt-model-assembly/docs/en.md:28-32, P19/34-transformer-block/docs/en.md:30
- ln1 "LayerNorm 1": P19/34-transformer-block/docs/en.md:30
- mha "Multi head causal attention": P19/34-transformer-block/docs/en.md:31, 62
- r1 "Add residual", x + attn(ln1(x)): P19/34-transformer-block/docs/en.md:32-33, P19/34-transformer-block/code/main.py:154
- ln2 "LayerNorm 2": P19/34-transformer-block/docs/en.md:34
- mlp "Position wise MLP, D to 4D to D": P19/34-transformer-block/docs/en.md:35
- r2 "Add residual", x + mlp(ln2(x)): P19/34-transformer-block/docs/en.md:36-37, P19/34-transformer-block/code/main.py:155
- out "Final LayerNorm, LM head, logits B, T, 50257": P19/35-gpt-model-assembly/docs/en.md:38-40
- cạnh "x 12": P19/35-gpt-model-assembly/docs/en.md:34-37

## Flow: Attention forward
1. qkv_proj D đến 3D: P19/33-multihead-self-attention/docs/en.md:25, 35; code/main.py:47, 76
2. chia chunk và đổi shape (B, H, T, d_head): P19/33-multihead-self-attention/code/main.py:55-57, 77-81; docs/en.md:57
3. các điểm số (B, H, T, T): P19/33-multihead-self-attention/docs/en.md:59, 77
4. chia cho sqrt(d_head): P19/33-multihead-self-attention/docs/en.md:63, 78; code/main.py:83
5. mask -inf, softmax trên các key: P19/33-multihead-self-attention/docs/en.md:67, 79-80; code/main.py:84-87
6. weights @ V, gộp thành (B, T, D): P19/33-multihead-self-attention/docs/en.md:41, 88; code/main.py:90-91
7. out_proj (D, D) trộn các head: P19/33-multihead-self-attention/docs/en.md:88; code/main.py:93

## Shapes
- Các id token (B, T), int64: P19/32-token-positional-embeddings/docs/en.md:31, 51
- Embedding token (V, D): P19/32-token-positional-embeddings/docs/en.md:49
- Đầu vào (B, T, D): P19/33-multihead-self-attention/docs/en.md:31
- Đầu ra QKV (B, T, 3 * D): P19/33-multihead-self-attention/docs/en.md:25
- Q, K, V (B, H, T, d_head), d_head = D // H: P19/33-multihead-self-attention/docs/en.md:31
- Các điểm số và trọng số (B, H, T, T): P19/33-multihead-self-attention/docs/en.md:59, 92
- Các logit (B, T, 50257): P19/35-gpt-model-assembly/docs/en.md:40
- Các trọng số cross attention (batch, T_dec, T_enc): P05A/docs/en.md:194

## Key formulas
- Attention: P07/02-self-attention-from-scratch/docs/en.md:163
- Độ rộng head: P07/03-multi-head-attention/docs/en.md:22
- Causal mask M_ij: P07/07-gpt-causal-language-modeling/docs/en.md:29
- Sinusoidal chẵn: P07/04-positional-encoding/docs/en.md:34
- Sinusoidal lẻ: P07/04-positional-encoding/docs/en.md:35
- Góc RoPE, (m - n): P07/04-positional-encoding/docs/en.md:47, 50
- ALiBi: P07/04-positional-encoding/docs/en.md:59
- Softmax ổn định: P10G/docs/en.md:261

## Tasks in code
- masked_fill: P19/33-multihead-self-attention/code/main.py:85
- F.softmax: P19/33-multihead-self-attention/code/main.py:87
- gộp các head: P19/33-multihead-self-attention/code/main.py:61
- tok + pos.unsqueeze(0): P19/33-multihead-self-attention/code/main.py:173
- điền sin pe: P19/32-token-positional-embeddings/code/main.py:112
- apply_rope: P07/04-positional-encoding/docs/en.md:104
- scaled_dot_product_attention: P07/03-multi-head-attention/docs/en.md:120
- buộc lm_head: P19/35-gpt-model-assembly/code/main.py:137

## Annotated code: MultiHeadSelfAttention forward
- qkv_proj: P19/33-multihead-self-attention/code/main.py:47
- causal_mask tril, register_buffer: 52-53
- qkv, chunk, tách các head: 76-81
- scores, mask_slice, masked_fill, softmax: 83-87
- gộp matmul(weights, v): 90-91 (hai dòng nguồn được nối thành một)
- out_proj: 93; "trộn các head" P19/33-multihead-self-attention/docs/en.md:88

## Defaults and numbers
- base 10000: P07/04-positional-encoding/docs/en.md:34, 47, 172
- mlp_expansion 4: P19/34-transformer-block/code/main.py:30
- d_head 64 (hoặc 128): P07/03-multi-head-attention/docs/en.md:132
- độ lệch chuẩn khởi tạo 0.02: P19/35-gpt-model-assembly/code/main.py:147, 151
- 1 / sqrt(2 * num_layers): P19/35-gpt-model-assembly/docs/en.md:105
- d_model 768, 12 head, 12 lớp, 124M: P19/35-gpt-model-assembly/code/main.py:28-30; docs/en.md:13
- 2 * n_kv_heads * d_head * dtype_size: P07/12-kv-cache-flash-attention/docs/en.md:32
- 20 token mỗi tham số: P07/13-scaling-laws/docs/en.md:53

## Troubleshooting
- ValueError d_model / n_heads: P19/33-multihead-self-attention/code/main.py:36-39
- seq_len vượt max_context_length: P19/33-multihead-self-attention/code/main.py:73-74; cắt P19/35-gpt-model-assembly/docs/en.md:132
- mô hình gian lận khi không có mask: P19/34-transformer-block/docs/en.md:62; sửa P19/33-multihead-self-attention/docs/en.md:67
- softmax inf, trừ giá trị tối đa: P10G/docs/en.md:261
- học đình trệ khi không scaling: P19/33-multihead-self-attention/docs/en.md:63
- post-LN phân kỳ, sửa bằng pre-LN: P19/34-transformer-block/docs/en.md:58
- buộc trọng số sao chép so với chia sẻ: P19/35-gpt-model-assembly/docs/en.md:109
- ngoại suy, scaling cơ số RoPE: P07/04-positional-encoding/docs/en.md:39, 52

## Abbreviations
- MHA: P07/03-multi-head-attention/docs/en.md:34
- MQA: P07/03-multi-head-attention/docs/en.md:152
- GQA: P07/03-multi-head-attention/docs/en.md:153
- MLA: P07/03-multi-head-attention/docs/en.md:154
- RoPE: P07/04-positional-encoding/docs/en.md:19, 170
- ALiBi: P07/04-positional-encoding/docs/en.md:20, 171
- RMSNorm: P07/05-full-transformer/docs/en.md:162
- KV cache: P07/12-kv-cache-flash-attention/docs/en.md:219

## Questions
- sqrt(d_k): P07/02-self-attention-from-scratch/docs/en.md:112
- -inf: P07/07-gpt-causal-language-modeling/docs/en.md:32
- bất biến hoán vị: P07/04-positional-encoding/docs/en.md:3, 12
- GQA N/G: P07/03-multi-head-attention/docs/en.md:39
- Flash chính xác qua (max, sum): P07/12-kv-cache-flash-attention/docs/en.md:89

## Tips
- các hàng cộng thành 1: P19/33-multihead-self-attention/code/tests/test_attention.py:78-83
- các token tương lai không thay đổi đầu ra quá khứ: P19/33-multihead-self-attention/code/tests/test_attention.py:85-91
- loss gần log(V): P19/33-multihead-self-attention/docs/en.md:98
- đếm các tham số đối chiếu với tham chiếu: P19/35-gpt-model-assembly/docs/en.md:22
- dropout ở hai nơi: P19/34-transformer-block/docs/en.md:107
- các trọng số attention không phải giải thích: P05A/docs/en.md:175
