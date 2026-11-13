---
id: transformers-attention
title: Transformers and Attention
code: TA
subtitle: Tính attention, mask nó, tách các head, thêm các vị trí và xếp chồng khối. PyTorch và NumPy từ các bài học.
hue: 12
sources: phases/07-transformers-deep-dive/02-self-attention-from-scratch, phases/07-transformers-deep-dive/03-multi-head-attention, phases/07-transformers-deep-dive/04-positional-encoding, phases/07-transformers-deep-dive/05-full-transformer, phases/07-transformers-deep-dive/07-gpt-causal-language-modeling, phases/07-transformers-deep-dive/12-kv-cache-flash-attention, phases/07-transformers-deep-dive/13-scaling-laws, phases/07-transformers-deep-dive/14-build-a-transformer-capstone, phases/05-nlp-foundations-to-advanced/10-attention-mechanism, phases/19-capstone-projects/32-token-positional-embeddings, phases/19-capstone-projects/33-multihead-self-attention, phases/19-capstone-projects/34-transformer-block, phases/19-capstone-projects/35-gpt-model-assembly, phases/10-llms-from-scratch/04-pre-training-mini-gpt
source_hash: 06904d9e0a23754d
---

## One pre-LN decoder block
type: architecture
from: phases/19-capstone-projects/34-transformer-block/docs/en.md, phases/19-capstone-projects/34-transformer-block/code/main.py, phases/19-capstone-projects/35-gpt-model-assembly/docs/en.md

```arch
node | in | 1,1 | Input embedding | token + position, B, T, D
node | ln1 | 2,1 | LayerNorm 1 |
node | mha | 2,2 | Multi head causal attention | Q, K, V and mask
node | r1 | 1,2 | Add residual | x + attn(ln1(x))
node | ln2 | 1,3 | LayerNorm 2 |
node | mlp | 2,3 | Position wise MLP | D to 4D to D
node | r2 | 2,4 | Add residual | x + mlp(ln2(x))
node | out | 1,4 | Final LayerNorm, LM head | logits B, T, 50257
edge | in | ln1 |
edge | ln1 | mha |
edge | mha | r1 |
edge | r1 | ln2 |
edge | ln2 | mlp |
edge | mlp | r2 |
edge | r2 | out | x 12
```

## Attention forward
type: flow
from: phases/19-capstone-projects/33-multihead-self-attention/docs/en.md, phases/19-capstone-projects/33-multihead-self-attention/code/main.py

1. **qkv_proj**: một lớp tuyến tính ánh xạ `(B, T, D)` đến `(B, T, 3 * D)`.
2. **Tách**: chia thành Q, K, V, rồi đổi shape thành `(B, H, T, d_head)`.
3. **Các điểm số**: `q @ k.transpose(-2, -1)` cho `(B, H, T, T)`.
4. **Scale**: chia các điểm số cho `sqrt(d_head)`.
5. **Mask và softmax**: các mục tương lai nhận `-inf`, rồi softmax trên các key.
6. **Tổng có trọng số**: `weights @ V`, rồi gộp các head thành `(B, T, D)`.
7. **out_proj**: một lớp tuyến tính `(D, D)` trộn các head.

## Shapes
type: command-table
from: phases/19-capstone-projects/32-token-positional-embeddings/docs/en.md, phases/19-capstone-projects/33-multihead-self-attention/docs/en.md, phases/19-capstone-projects/35-gpt-model-assembly/docs/en.md, phases/05-nlp-foundations-to-advanced/10-attention-mechanism/docs/en.md

| Tensor | Shape |
|---|---|
| Các id token | `(B, T)`, int64 |
| Ma trận embedding token | `(V, D)` |
| Đầu vào attention | `(B, T, D)` |
| Đầu ra phép chiếu QKV | `(B, T, 3 * D)` |
| Q, K, V mỗi head | `(B, H, T, d_head)`, `d_head = D // H` |
| Các điểm số và trọng số | `(B, H, T, T)` |
| Các logit | `(B, T, 50257)` cho GPT-2 small |
| Các trọng số cross attention | `(batch, T_dec, T_enc)` |

## Key formulas
type: concepts
from: phases/07-transformers-deep-dive/02-self-attention-from-scratch/docs/en.md, phases/07-transformers-deep-dive/03-multi-head-attention/docs/en.md, phases/07-transformers-deep-dive/04-positional-encoding/docs/en.md, phases/07-transformers-deep-dive/07-gpt-causal-language-modeling/docs/en.md, phases/10-llms-from-scratch/04-pre-training-mini-gpt/docs/en.md

- **Attention**: $\text{Attention}(Q, K, V) = \mathop{\mathrm{softmax}}\left( \frac{Q K^T}{\sqrt{d_k}} \right) V$
- **Độ rộng head**: $d_{\text{head}} = d_{\text{model}} / n_{\text{heads}}$
- **Causal mask**: $M_{ij} = \begin{cases} 0 & \text{if } j \le i \\ -\infty & \text{if } j > i \end{cases}$
- **Sinusoidal chẵn**: $PE_{(pos, 2i)} = \sin\left(pos / 10000^{2i / d_{\text{model}}}\right)$
- **Sinusoidal lẻ**: $PE_{(pos, 2i+1)} = \cos\left(pos / 10000^{2i / d_{\text{model}}}\right)$
- **Góc RoPE**: $\theta_i = \text{base}^{-2i / d_{\text{head}}}$. Điểm phụ thuộc vào $(m - n)$.
- **ALiBi**: $\text{attn\_score}[i, j] = \frac{q_i \cdot k_j}{\sqrt{d}} - m_h \cdot |i - j|$
- **Softmax ổn định**: $\mathop{\mathrm{softmax}}(x - c) = \mathop{\mathrm{softmax}}(x)$

## Tasks in code
type: task-table
from: phases/19-capstone-projects/33-multihead-self-attention/code/main.py, phases/19-capstone-projects/32-token-positional-embeddings/code/main.py, phases/07-transformers-deep-dive/03-multi-head-attention/docs/en.md, phases/07-transformers-deep-dive/04-positional-encoding/docs/en.md, phases/19-capstone-projects/35-gpt-model-assembly/code/main.py

| Tác vụ | Mã |
|---|---|
| Áp dụng causal mask | `scores.masked_fill(mask_slice == 0, float("-inf"))` |
| Softmax trên các key | `F.softmax(scores, dim=-1)` |
| Gộp các head | `x.transpose(1, 2).contiguous().view(b, t, h * dh)` |
| Thêm các vị trí | `x = tok + pos.unsqueeze(0)` |
| Điền bảng sinusoidal | `pe[:, 0::2] = torch.sin(angle)` |
| Xoay Q và K | `apply_rope(x, pos, base=10000)` |
| Kernel hợp nhất với GQA | `scaled_dot_product_attention(q, k, v, is_causal=True, enable_gqa=True)` |
| Buộc LM head | `self.lm_head.weight = self.tok_embed.weight` |

## MultiHeadSelfAttention forward
type: annotated-code
lang: python
from: phases/19-capstone-projects/33-multihead-self-attention/code/main.py

```python
self.qkv_proj = nn.Linear(d_model, 3 * d_model, bias=True)  # Q, K, V in one matmul
causal_mask = torch.tril(torch.ones(max_context_length, max_context_length))
self.register_buffer("causal_mask", causal_mask, persistent=False)  # no grad
qkv = self.qkv_proj(x)                          # (B, T, 3D)
q, k, v = qkv.chunk(3, dim=-1)                  # three (B, T, D) views
q = self._split_heads(q)                        # (B, H, T, d_head)
k = self._split_heads(k)
v = self._split_heads(v)
scores = torch.matmul(q, k.transpose(-2, -1)) / math.sqrt(self.d_head)
mask_slice = self.causal_mask[:t, :t]           # top left (T, T)
scores = scores.masked_fill(mask_slice == 0, float("-inf"))
weights = F.softmax(scores, dim=-1)             # rows sum to 1
context = self._merge_heads(torch.matmul(weights, v))  # (B, T, D)
out = self.out_proj(context)                    # mixes the heads
```

## Defaults and numbers
type: defaults
from: phases/07-transformers-deep-dive/04-positional-encoding/docs/en.md, phases/19-capstone-projects/34-transformer-block/code/main.py, phases/07-transformers-deep-dive/03-multi-head-attention/docs/en.md, phases/19-capstone-projects/35-gpt-model-assembly/code/main.py, phases/19-capstone-projects/35-gpt-model-assembly/docs/en.md, phases/07-transformers-deep-dive/12-kv-cache-flash-attention/docs/en.md, phases/07-transformers-deep-dive/13-scaling-laws/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Cơ số sinusoidal và RoPE | 10000 | tăng cơ số RoPE cho ngữ cảnh dài hơn |
| mlp_expansion | 4 | MLP là D đến 4D đến D |
| d_head | 64 | 64 hoặc 128 trong production |
| Độ lệch chuẩn khởi tạo | 0.02 | Các trọng số Linear và Embedding |
| Tỷ lệ phép chiếu residual | 1 / sqrt(2 * num_layers) | out_proj và fc2 |
| GPT-2 small d_model | 768 | 12 head, 12 lớp, khoảng 124M |
| Byte KV mỗi token mỗi lớp | `2 * n_kv_heads * d_head * dtype_size` | tất cả các KV head, K và V |
| Tỷ lệ tối ưu tính toán | 20 | token mỗi tham số |

## Troubleshooting
type: troubleshooting
from: phases/19-capstone-projects/33-multihead-self-attention/code/main.py, phases/19-capstone-projects/33-multihead-self-attention/docs/en.md, phases/19-capstone-projects/34-transformer-block/docs/en.md, phases/19-capstone-projects/35-gpt-model-assembly/docs/en.md, phases/10-llms-from-scratch/04-pre-training-mini-gpt/docs/en.md, phases/05-nlp-foundations-to-advanced/10-attention-mechanism/docs/en.md, phases/07-transformers-deep-dive/04-positional-encoding/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `ValueError` trên d_model và n_heads | D không chia hết cho H | chọn H là ước của D |
| `seq_len` vượt max_context_length | T lớn hơn mask | cắt về context_length token cuối |
| Mô hình gian lận trên token tiếp theo | không có causal mask | mask tam giác trên với `-inf` |
| Softmax cho `inf` | `exp` của một số lớn | trừ giá trị tối đa của hàng trước |
| Học đình trệ | các điểm chưa được scale | chia cho `sqrt(d_head)` |
| Stack sâu phân kỳ | post-LN trên đường residual | sử dụng pre-LN |
| Buộc trọng số không tiết kiệm gì | các trọng số được sao chép, không chia sẻ | gán cùng tham số |
| Đầu ra tệ vượt độ dài được huấn luyện | các vị trí không ngoại suy | sử dụng RoPE với scaling cơ số |

## Abbreviations
type: glossary
from: phases/07-transformers-deep-dive/03-multi-head-attention/docs/en.md, phases/07-transformers-deep-dive/04-positional-encoding/docs/en.md, phases/07-transformers-deep-dive/05-full-transformer/docs/en.md, phases/07-transformers-deep-dive/12-kv-cache-flash-attention/docs/en.md

- **MHA**: Multi-head attention. N query head, N K/V head.
- **MQA**: Multi-Query Attention. Một phép chiếu K/V dùng chung.
- **GQA**: Grouped-Query Attention. Ít K/V head hơn, được lặp để khớp Q.
- **MLA**: Multi-head Latent Attention. K và V trong một latent hạng thấp.
- **RoPE**: Rotary Position Embeddings. Xoay Q và K theo vị trí.
- **ALiBi**: Attention with Linear Biases. Mức phạt khoảng cách trên các điểm.
- **RMSNorm**: LayerNorm không có trung bình.
- **KV cache**: K và V được lưu của mọi token tiền tố.

## Questions
type: qa
from: phases/07-transformers-deep-dive/02-self-attention-from-scratch/docs/en.md, phases/07-transformers-deep-dive/07-gpt-causal-language-modeling/docs/en.md, phases/07-transformers-deep-dive/04-positional-encoding/docs/en.md, phases/07-transformers-deep-dive/03-multi-head-attention/docs/en.md, phases/07-transformers-deep-dive/12-kv-cache-flash-attention/docs/en.md

- **Tại sao chia cho sqrt(d_k)?** Các tích vô hướng lớn làm softmax bão hòa và các gradient tiêu biến.
- **Tại sao -inf trong mask?** exp(-inf) = 0, nên các vị trí tương lai nhận trọng số bằng không.
- **Tại sao thêm các vị trí?** Chỉ attention là bất biến hoán vị.
- **Tại sao GQA?** Nó giảm bộ nhớ KV cache theo N/G với chất lượng gần đầy đủ.
- **Flash Attention có xấp xỉ không?** Không. Một (max, sum) chạy giữ nó chính xác.

## Tips
type: tips
from: phases/19-capstone-projects/33-multihead-self-attention/docs/en.md, phases/19-capstone-projects/33-multihead-self-attention/code/tests/test_attention.py, phases/19-capstone-projects/34-transformer-block/docs/en.md, phases/19-capstone-projects/35-gpt-model-assembly/docs/en.md, phases/05-nlp-foundations-to-advanced/10-attention-mechanism/docs/en.md

- Kiểm thử rằng các hàng trọng số cộng thành 1.
- Kiểm thử rằng các token tương lai không thay đổi các đầu ra quá khứ.
- Dự kiến một loss gần log(V) khi khởi tạo ngẫu nhiên.
- Đếm các tham số đối chiếu với mô hình tham chiếu.
- Đặt dropout sau softmax và sau lớp tuyến tính MLP thứ hai.
- Không sử dụng các trọng số attention làm bằng chứng suy luận.
