---
id: positional-encoding
title: Positional Encoding: Sinusoidal, RoPE, ALiBi
code: PR
subtitle: Chọn, xây dựng và kiểm tra một phương án vị trí. Sinusoidal, learned, RoPE, YaRN và ALiBi cạnh nhau, trong Python.
hue: 285
sources: phases/07-transformers-deep-dive/04-positional-encoding, phases/19-capstone-projects/32-token-positional-embeddings, phases/10-llms-from-scratch/14-open-models-architecture-walkthroughs
source_hash: c52bb51c4688d3d8
---

## Side by side
type: comparison
from: phases/07-transformers-deep-dive/04-positional-encoding/docs/en.md, phases/19-capstone-projects/32-token-positional-embeddings/docs/en.md

| Phương án | Tác động lên | Ngoại suy | Chi phí huấn luyện | Được sử dụng bởi |
|---|---|---|---|---|
| Sinusoidal tuyệt đối | Các embedding, tổng | kém | miễn phí | transformer gốc, BERT ban đầu |
| Tuyệt đối học được | Các embedding, tra cứu | không có | rất nhỏ | GPT-2, GPT-3 |
| RoPE | Xoay Q và K | tốt với scaling | miễn phí | Llama 2/3/4, Qwen 2/3, Mistral, DeepSeek-V3, Kimi |
| RoPE + YaRN | Xoay Q và K | xuất sắc | giai đoạn fine-tune | Qwen2-1M, Llama 3.1 128K |
| ALiBi | Các điểm số attention | xuất sắc | miễn phí | BLOOM, MPT, Baichuan |

## Where each scheme acts
type: architecture
from: phases/07-transformers-deep-dive/04-positional-encoding/docs/en.md, phases/19-capstone-projects/32-token-positional-embeddings/docs/en.md

```arch
node | ids | 1,1 | Token ids | (B, T) | client
node | tok | 2,1 | Token embedding | (B, T, D) | store
node | abs | 3,1 | Add absolute PE | sinusoidal or learned | process
node | qk | 4,1 | Q and K | per head | process
node | rope | 4,2 | RoPE | rotate Q and K | process
node | score | 3,2 | Scores | q dot k over sqrt d | process
node | alibi | 2,2 | ALiBi bias | minus m_h times distance | process
node | soft | 1,2 | Softmax | then times V | process
edge | ids | tok | lookup
edge | tok | abs | sum
edge | abs | qk | X
edge | qk | rope | pos
edge | rope | score | dot
edge | score | alibi | add
edge | alibi | soft |
```

## The three schemes in code
type: annotated-code
lang: python
from: phases/07-transformers-deep-dive/04-positional-encoding/code/main.py

```python
def sinusoidal_pe(n, d, base=10000.0):  # add to embeddings
    theta = pos / (base ** (2 * i / d))  # one frequency per pair i
    pe[pos][2 * i] = math.sin(theta)  # even dim
    pe[pos][2 * i + 1] = math.cos(theta)  # odd dim
def apply_rope(x, pos, base=10000.0):  # call on Q and on K
    c = math.cos(theta)  # same theta as above
    out[2 * i] = a * c - b * s  # 2D rotation of pair i
    out[2 * i + 1] = a * s + b * c
def alibi_slopes(n_heads):  # one slope per head
    return [2 ** (-8 * (h + 1) / n_heads) for h in range(n_heads)]
row.append(-m * abs(i - j))  # bias for head slope m
row.append(float("-inf"))  # causal and j > i
```

## Tasks in code
type: task-table
span: 2
from: phases/07-transformers-deep-dive/04-positional-encoding/code/main.py, phases/19-capstone-projects/32-token-positional-embeddings/code/main.py, phases/19-capstone-projects/32-token-positional-embeddings/docs/en.md

| Tác vụ | Mã |
|---|---|
| Bảng sinusoidal, n vị trí | `sinusoidal_pe(n, d, base=10000.0)` |
| Xoay một vector Q hoặc K | `apply_rope(x, pos, base=10000.0)` |
| Bias ALiBi mỗi head | `alibi_bias(n_heads, seq_len, causal=True)` |
| Bảng học được, một hàng mỗi vị trí | `LearnedPositionalEmbedding(max_context_length, d_model)` |
| Bảng cố định như một buffer | `SinusoidalPositionalEmbedding(max_context_length, d_model)` |
| Cộng các vector token và vị trí | `EmbeddingComposer(token_emb, learned_pos)` |
| Chẩn đoán độ tương đồng lân cận | `neighbour_cosine_curve(table, max_offset=8)` |
| Chạy bản demo | `python3 code/main.py` |

## Check the RoPE relative property
type: flow
from: phases/07-transformers-deep-dive/04-positional-encoding/code/main.py, phases/07-transformers-deep-dive/04-positional-encoding/docs/en.md

1. **Các vector**: lấy mẫu `q` và `k` với `rng.gauss(0, 1)`, `d = 16`.
2. **Xoay**: `apply_rope(q, pq)` và `apply_rope(k, pk)` với cùng hàm.
3. **Điểm số**: `dot(q_rot, k_rot)` cho các cặp (3, 5), (7, 9), (100, 102), (1024, 1026).
4. **Kỳ vọng**: tất cả các hàng với gap=2 cho cùng tích vô hướng trong sai số dấu phẩy động.
5. **Quét base**: chấm điểm tại `pos=4096` và `pos=4098` cho base 10000, 100000, 1_000_000.
6. **Đọc**: base lớn hơn cho phép xoay chậm hơn và ngữ cảnh dài hơn không bị quấn pha.

## Defaults and numbers
type: defaults
from: phases/07-transformers-deep-dive/04-positional-encoding/code/main.py, phases/19-capstone-projects/32-token-positional-embeddings/code/main.py, phases/10-llms-from-scratch/14-open-models-architecture-walkthroughs/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `base` | `10000.0` | Sinusoidal và RoPE |
| `rope_theta` | `500000.0` | Llama 3 8B, tăng từ 10k |
| `causal` | `True` | `alibi_bias` che `j > i` |
| `DEFAULT_INIT_STD` | `0.02` | Khởi tạo bảng học được |
| `max_offset` | `8` | `neighbour_cosine_curve` |
| `max_context_length` | `128` | `DemoConfig` |
| `d_model` | `64` | Thử 32, quan sát các dải |
| Bảng học được GPT-2 | 1024 | Ngữ cảnh 1025 vượt quá điểm cuối |

## Long context with RoPE
type: concepts
from: phases/07-transformers-deep-dive/04-positional-encoding/docs/en.md, phases/10-llms-from-scratch/14-open-models-architecture-walkthroughs/docs/en.md

- **base**: bộ điều chỉnh tỷ lệ tần số RoPE. Tăng nó để mở rộng ngữ cảnh khi suy luận.
- **NTK-aware**: điều chỉnh tỷ lệ `base` thành `base * (scale_factor)^(d/(d-2))` khi mở rộng từ 4K đến 16K+.
- **YaRN**: nội suy theo từng chiều bảo toàn entropy attention. Llama 3.1 128K sử dụng nó.
- **LongRoPE**: tìm kiếm tiến hóa chọn các hệ số tỷ lệ theo từng chiều. Phi-3-Long sử dụng nó.
- **Nội suy vị trí**: thu nhỏ các vị trí theo hệ số mở rộng. Fine-tune trong 1–5B token.
- **Kết quả**: Llama 3 mở rộng từ ngữ cảnh 8K đến 128K với RoPE scaling.

## Config fields to read
type: command-table
from: phases/10-llms-from-scratch/14-open-models-architecture-walkthroughs/docs/en.md, phases/10-llms-from-scratch/14-open-models-architecture-walkthroughs/code/main.py, phases/07-transformers-deep-dive/04-positional-encoding/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `rope_theta` | Tần số cơ sở RoPE |
| `max_position_embeddings` | Độ dài ngữ cảnh huấn luyện |
| `model.config.rope_scaling` | Kiểu và hệ số scaling, ví dụ yarn |
| `"position": "rope-yarn"` | Qwen 2.5 72B trong bộ tính toán |
| `"position": "rope-sliding"` | Gemma 2 9B, RoPE cộng các lớp trượt |
| `"position": "learned"` | GPT-2 Small, 1024 vị trí |
| `sliding_window` | W token cuối cho các lớp trượt |
| `layer_types` | Những lớp nào là đầy đủ hoặc trượt |

## Troubleshooting
type: troubleshooting
from: phases/19-capstone-projects/32-token-positional-embeddings/code/main.py, phases/19-capstone-projects/32-token-positional-embeddings/docs/en.md, phases/07-transformers-deep-dive/04-positional-encoding/docs/en.md, phases/07-transformers-deep-dive/04-positional-encoding/code/main.py, phases/10-llms-from-scratch/14-open-models-architecture-walkthroughs/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `seq_len <n> exceeds max_context_length <L>` | Đầu vào dài hơn bảng | Tăng `max_context_length` |
| `d_model must be even for sinusoidal` | `d_model` lẻ | Sử dụng một `d_model` chẵn |
| `token and positional embeddings must share d_model` | Hai độ rộng | Xây dựng cả hai với một `d_model` |
| Đầu ra giống nhau cho các token bị xáo trộn | Không có tín hiệu vị trí | Thêm một phương án vị trí |
| Mô hình học được thất bại vượt quá độ dài đã huấn luyện | Hàng không tồn tại | Sử dụng RoPE với scaling |
| Sinusoidal thất bại vượt quá `max_len` | Không huấn luyện tại các vị trí đó | Sử dụng RoPE hoặc ALiBi |
| Cùng khoảng cách, các điểm số RoPE khác nhau | Chỉ xoay Q hoặc K | Xoay cả hai với `apply_rope` |
| Ngữ cảnh dài suy giảm với RoPE | Quấn pha tại base nhỏ | Tăng `base`, thử YaRN |

## Use X when
type: tips
from: phases/07-transformers-deep-dive/04-positional-encoding/docs/en.md, phases/19-capstone-projects/32-token-positional-embeddings/docs/en.md, phases/10-llms-from-scratch/14-open-models-architecture-walkthroughs/docs/en.md

- Sử dụng RoPE cho một mô hình decoder mới. Mọi Llama, Mistral, Qwen, DeepSeek, và Gemma đều sử dụng RoPE.
- Sử dụng RoPE + YaRN khi bạn mở rộng ngữ cảnh và có thể trả cho một giai đoạn fine-tune.
- Sử dụng ALiBi khi ngoại suy độ dài quan trọng nhất và bạn muốn không có embedding.
- Sử dụng sinusoidal khi bạn muốn một bảng đầu vào không tham số. Nó mang tính lịch sử đối với các mô hình hàng đầu.
- Sử dụng tuyệt đối học được chỉ với một ngữ cảnh tối đa cố định, như trong GPT-2.
- Áp dụng RoPE và ALiBi tại bước attention, không phải tại đầu vào.

## Questions
type: qa
from: phases/07-transformers-deep-dive/04-positional-encoding/docs/en.md, phases/19-capstone-projects/32-token-positional-embeddings/docs/en.md, phases/10-llms-from-scratch/14-open-models-architecture-walkthroughs/docs/en.md

- **Tại sao attention cần vị trí?** Nó không nhận biết thứ tự. Các hàng của `X` bị xáo trộn cho các hàng đầu ra bị xáo trộn.
- **Tại sao RoPE là tương đối?** Tích vô hướng nhận một cos của khoảng cách nhân theta trên mỗi cặp.
- **Cộng hay nối?** Cộng. Nó giữ `D` không đổi qua mạng.
- **Chi phí tham số?** Learned thêm `max_context_length * D`. Sinusoidal thêm một lượng bằng không.
- **Tại sao RoPE thắng?** Không thay đổi kiến trúc, vị trí tương đối, và một núm `base` cho ngữ cảnh dài.
- **Learned so với sinusoidal khi khởi tạo?** Các lân cận learned trông ngẫu nhiên. Sinusoidal giảm trơn.
