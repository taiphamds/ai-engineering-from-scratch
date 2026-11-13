---
id: moe-hybrid-architectures
title: Mixture of Experts and Hybrid Architectures
code: MH
subtitle: Router, expert, cân bằng không có auxiliary loss, MLA, số đếm DeepSeek-V3 và các mô hình lai SSM Jamba. Các công thức và bộ tính toán stdlib.
hue: 168
sources: phases/07-transformers-deep-dive/11-mixture-of-experts, phases/10-llms-from-scratch/14-open-models-architecture-walkthroughs, phases/10-llms-from-scratch/20-deepseek-v3-walkthrough, phases/10-llms-from-scratch/21-jamba-hybrid-ssm-transformer
source_hash: 47145a3c1db1c893
---

## One MoE layer
type: architecture
from: phases/07-transformers-deep-dive/11-mixture-of-experts/docs/en.md, phases/10-llms-from-scratch/14-open-models-architecture-walkthroughs/docs/en.md

```arch
node | tok | 1,1 | Token hidden state | after attention + norm | client
node | router | 2,1 | Router | one linear layer, scores (N_tokens, E) | process
node | bias | 3,1 | scores + bias | selection only | store
node | topk | 4,1 | Top-k selection | k of E per token | process
node | shared | 1,2 | Shared expert | every token | model
node | e1 | 2,2 | Routed expert | SwiGLU FFN | model
node | e2 | 3,2 | Routed expert | SwiGLU FFN | model
node | sum | 4,2 | Weighted sum | gates from raw scores | process
edge | tok | router |
edge | router | bias |
edge | bias | topk |
edge | topk | e1 |
edge | topk | e2 |
edge | e1 | sum |
edge | e2 | sum |
edge | shared | sum |
```

## Aux-loss-free balance loop
type: flow
from: phases/07-transformers-deep-dive/11-mixture-of-experts/code/main.py, phases/07-transformers-deep-dive/11-mixture-of-experts/docs/en.md

1. **Khởi tạo**: `bias = [0.0] * n_experts`. Mức sử dụng mục tiêu là `n_tokens * top_k / n_experts`.
2. **Định tuyến**: chọn k cao nhất theo `scores + bias`.
3. **Gate**: softmax trên các điểm số gốc của các expert được chọn.
4. **Đếm**: `run_epoch` đếm số lần mỗi expert kích hoạt.
5. **Cập nhật**: trên mục tiêu, `bias[e] -= gamma`. Dưới mục tiêu, `bias[e] += gamma`.
6. **Lặp lại**: bản demo sử dụng `gamma=0.15` trong 10 vòng lặp.
7. **Kiểm tra**: entropy tăng về phía `ln(n_experts)`, cực đại đồng đều.

## The router in code
type: annotated-code
lang: python
from: phases/07-transformers-deep-dive/11-mixture-of-experts/code/main.py

```python
def route(hidden, W_router, top_k, bias):
    E = len(W_router)
    scores = [sum(h * w for h, w in zip(hidden, W_router[e])) for e in range(E)]
    biased = [s + b for s, b in zip(scores, bias)]   # bias moves selection
    top_idx = sorted(range(E), key=lambda i: -biased[i])[:top_k]
    chosen = [scores[i] for i in top_idx]   # original scores, not biased
    m = max(chosen)
    exps = [math.exp(c - m) for c in chosen]
    s = sum(exps)
    gates = [e / s for e in exps]   # softmax gates sum to 1
    return top_idx, gates
```

## Calculators in the lessons
type: task-table
from: phases/07-transformers-deep-dive/11-mixture-of-experts/code/main.py, phases/10-llms-from-scratch/14-open-models-architecture-walkthroughs/code/main.py, phases/10-llms-from-scratch/20-deepseek-v3-walkthrough/code/main.py, phases/10-llms-from-scratch/21-jamba-hybrid-ssm-transformer/code/main.py

| Tác vụ | Mã |
|---|---|
| Báo cáo DeepSeek-V3 | `print_report(name, cfg, ctx=131_072)` |
| Cân bằng các expert | `update_bias(bias, usage, target, gamma=0.15)` |
| Chấm điểm cân bằng định tuyến | `entropy(counts)` |
| Đếm bất kỳ config.json nào | `analyze(name, config)` |
| Đặt tên attention | `attention_scheme(config)` |
| Tổng DeepSeek-V3 | `compute_totals(cfg, ctx=None)` |
| Trạng thái SSM lai | `ssm_state_bytes(cfg, bytes_per_elem)` |
| KV cache lai | `kv_cache_bytes(cfg, ctx, bytes_per_elem)` |

## Formulas
type: concepts
from: phases/07-transformers-deep-dive/11-mixture-of-experts/docs/en.md, phases/10-llms-from-scratch/14-open-models-architecture-walkthroughs/docs/en.md, phases/10-llms-from-scratch/20-deepseek-v3-walkthrough/docs/en.md, phases/10-llms-from-scratch/21-jamba-hybrid-ssm-transformer/docs/en.md

- **Tham số MoE**: tổng là $E \times$ kích thước FFN. Hoạt động mỗi token là $k \times$ kích thước FFN.
- **Độ thưa**: hoạt động trên tổng. 37/671 ≈ 5.5% cho DeepSeek-V3.
- **Chi tiết nhỏ**: $\binom{256}{8} \approx 400$ nghìn tỷ tập expert mỗi token.
- **KV cache**: `2 * num_layers * num_kv_heads * head_dim * max_seq_len * bytes_per_element`
- **MLA cache**: `num_layers * kv_lora_rank * max_seq_len * bytes_per_element`
- **SSM**: $h_t = A h_{t-1} + B x_t$, $y_t = C h_t$. Bộ nhớ không đổi mỗi token.
- **Độ rộng SwiGLU**: `ff_dim = (2/3) * 4 * hidden = 8/3 * hidden`
- **Hỗn hợp Jamba**: `l = 8` là 1 attention trên 7 Mamba. `e = 2` là MoE ở cách mỗi lớp.

## DeepSeek-V3 config
type: annotated-code
lang: text
from: phases/10-llms-from-scratch/20-deepseek-v3-walkthrough/docs/en.md

```text
hidden_size: 7168              # embedding dimension
intermediate_size: 18432       # dense MLP, first 3 layers
moe_intermediate_size: 2048    # each expert MLP
num_hidden_layers: 61          # 3 dense + 58 MoE
first_k_dense_layers: 3        # dense MLP for stability
num_attention_heads: 128       # query heads
kv_lora_rank: 512              # MLA latent per token per layer
num_experts: 256               # routed experts per block
num_experts_per_tok: 8         # top-8 routing
shared_experts: 1              # always-on dense floor
mtp_module: 1                  # predicts t+2, 14B params
```

## Models side by side
type: comparison
from: phases/07-transformers-deep-dive/11-mixture-of-experts/docs/en.md, phases/10-llms-from-scratch/14-open-models-architecture-walkthroughs/docs/en.md, phases/10-llms-from-scratch/20-deepseek-v3-walkthrough/docs/en.md, phases/10-llms-from-scratch/21-jamba-hybrid-ssm-transformer/docs/en.md

| Yếu tố | Llama 3 70B | Mixtral 8x7B | DeepSeek V3 | Jamba |
|---|---|---|---|---|
| Họ | Transformer dày đặc | Transformer MoE | Transformer MoE | Mamba + attention + MoE |
| Tổng / hoạt động | 70B / 70B | 47B / 13B | 671B / 37B | 52B / 12B |
| Expert | Không có | 8 expert, top-2 | 256 + 1 dùng chung, top-8 | MoE ở cách mỗi lớp |
| Attention | GQA (64/8) | GQA | MLA | 1 trên 7 lớp Mamba |
| Ngữ cảnh | 128k | 32k | 128k | 256k trên một GPU 80GB |

## Memory numbers
type: concepts
from: phases/07-transformers-deep-dive/11-mixture-of-experts/docs/en.md, phases/10-llms-from-scratch/14-open-models-architecture-walkthroughs/docs/en.md, phases/10-llms-from-scratch/20-deepseek-v3-walkthrough/docs/en.md, phases/10-llms-from-scratch/21-jamba-hybrid-ssm-transformer/docs/en.md

- **Llama 3 8B tại 128k**: KV cache 17.2 GB. Các trọng số BF16 là 16 GB.
- **DeepSeek-V3 tại 128k**: MLA cache 7.6 GB. Một baseline GQA phải trả 30.5 GB.
- **32 lớp tại 256k**: MHA đầy đủ 128 GB. Jamba 1:7 chỉ cache 4 lớp attention, 16 GB.
- **Trạng thái SSM Jamba**: tổng 3.7 MB. Nó không tăng theo độ dài chuỗi.
- **671B trong fp16**: khoảng 1.3 TB VRAM. Tất cả các expert ở trên GPU.
- **Mô-đun MTP**: 14B thêm vào 671B. Chi phí phụ trội 2.1%.

## Calculator defaults
type: defaults
from: phases/10-llms-from-scratch/14-open-models-architecture-walkthroughs/code/main.py, phases/10-llms-from-scratch/14-open-models-architecture-walkthroughs/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `kv_lora_rank` | 512 | Latent MLA khi cấu hình bỏ qua nó |
| `activation` | gelu | `swiglu` và `geglu` thêm một ma trận gate |
| `norms_per_layer` | 2 | RMSNorm mỗi cái `h`, LayerNorm `2 * h` |
| `head_dim` | hidden_size / num_attention_heads | Gemma 2 9B đặt 256 |
| `layer_types` | full_attention | Mỗi lớp cache toàn bộ ngữ cảnh |
| `rope_theta` | 10k | Llama 3 tăng nó lên 500k |

## Troubleshooting
type: troubleshooting
from: phases/07-transformers-deep-dive/11-mixture-of-experts/docs/en.md, phases/10-llms-from-scratch/14-open-models-architecture-walkthroughs/docs/en.md, phases/10-llms-from-scratch/21-jamba-hybrid-ssm-transformer/docs/en.md, phases/10-llms-from-scratch/20-deepseek-v3-walkthrough/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| 90% token đi đến một expert | Mất cân bằng router | Bias cho từng expert, cập nhật bên ngoài loss |
| Chất lượng giảm khi có tải | Tràn dung lượng làm rơi token | Sử dụng cân bằng bias, không làm rơi token |
| Loss tác vụ chính trở nên tệ hơn | Auxiliary loss cân bằng tải | Sử dụng phương án không có auxiliary loss |
| Bias điều hướng các dự đoán | Các gate được tính từ điểm số có bias | Gate với `scores` thô |
| Độ trễ cao trên nhiều GPU | Lưu lượng expert all-to-all | Tránh MoE cho serving quan trọng về độ trễ |
| KV cache lớn hơn trọng số | MHA đầy đủ tại ngữ cảnh dài | Sử dụng GQA hoặc MLA |
| Mô hình lai thất bại trong truy xuất trong ngữ cảnh | Quá ít attention, 1:15 | Sử dụng 1:7 hoặc 1:8 |
| Số tham số thiếu 525M | LM head không buộc chưa được đếm | Đọc `tie_word_embeddings` |

## Use each design when
type: tips
from: phases/07-transformers-deep-dive/11-mixture-of-experts/docs/en.md, phases/10-llms-from-scratch/21-jamba-hybrid-ssm-transformer/docs/en.md, phases/10-llms-from-scratch/14-open-models-architecture-walkthroughs/docs/en.md

- Sử dụng MoE cho chất lượng hàng đầu với chi phí suy luận mỗi token thấp hơn.
- Sử dụng MoE khi bạn có VRAM và hạ tầng expert-parallel.
- Không sử dụng MoE ở biên, cho serving một người dùng quan trọng về độ trễ hoặc dưới 7B.
- Sử dụng mô hình lai tại ngữ cảnh 64k+ hoặc với ngân sách bộ nhớ một GPU.
- Không sử dụng mô hình lai dưới ngữ cảnh 16k hoặc cho attention từ mọi nơi đến mọi nơi.
- Sử dụng GQA hoặc MLA trên ~13B tham số.
- Đọc tỷ lệ lớp đầy đủ so với trượt trước trong một cấu hình cửa sổ trượt.

## Abbreviations
type: glossary
from: phases/07-transformers-deep-dive/11-mixture-of-experts/docs/en.md, phases/10-llms-from-scratch/14-open-models-architecture-walkthroughs/docs/en.md, phases/10-llms-from-scratch/20-deepseek-v3-walkthrough/docs/en.md, phases/10-llms-from-scratch/21-jamba-hybrid-ssm-transformer/docs/en.md

- **MoE**: Mixture of Experts. N MLP mỗi khối, một router chọn top-k mỗi token.
- **GQA**: Grouped-Query Attention. G nhóm Q head chia sẻ một K và một V.
- **MQA**: Multi-Query Attention. Một K và một V cho tất cả các head.
- **MLA**: Multi-Head Latent Attention. K và V trong một latent hạng thấp dùng chung.
- **MTP**: Multi-Token Prediction. Dự đoán $t+2$, một bản nháp suy đoán miễn phí.
- **SSM**: Mô hình không gian trạng thái. Một phép truy hồi với trạng thái kích thước cố định.
- **MIMO**: Nhiều đầu vào nhiều đầu ra. Các phép chiếu giá trị ma trận Mamba-3.

## Questions
type: qa
from: phases/07-transformers-deep-dive/11-mixture-of-experts/docs/en.md, phases/10-llms-from-scratch/20-deepseek-v3-walkthrough/docs/en.md, phases/10-llms-from-scratch/21-jamba-hybrid-ssm-transformer/docs/en.md

- **Tại sao bias chỉ tác động đến lựa chọn?** Nó hiệu chỉnh tải mà không điều hướng các dự đoán.
- **Các expert dùng chung làm gì?** Chúng nắm bắt kiến thức chung. Các expert được định tuyến chuyên môn hóa.
- **Tại sao 3 lớp V3 đầu tiên dày đặc?** Các lớp đầu bỏ qua router để ổn định.
- **Tại sao 1:7 trong Jamba?** Attention thực hiện nhớ lại chính xác. Mamba thực hiện phần lớn với chi phí thấp.
- **Điều gì thắng ở quy mô nghìn tỷ?** Transformer thuần + MLA + MoE, kiểu DeepSeek-V3.
