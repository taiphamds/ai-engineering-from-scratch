---
id: attention-variants
title: Attention Variants Compared
code: AV
subtitle: Attention đầy đủ, cửa sổ trượt, bước nhảy, BigBird, vi sai và thưa nguyên bản. Chi phí, KV cache, mã, cách sửa.
hue: 265
sources: phases/07-transformers-deep-dive/12-kv-cache-flash-attention, phases/07-transformers-deep-dive/15-attention-variants, phases/10-llms-from-scratch/16-differential-attention-v2, phases/10-llms-from-scratch/17-native-sparse-attention
source_hash: 2d7b00775e872f21
---

## Variants side by side
type: comparison
from: phases/07-transformers-deep-dive/15-attention-variants/docs/en.md

| Biến thể | Tính toán | KV cache | Chất lượng so với đầy đủ |
|---|---|---|---|
| Attention đầy đủ | `O(N^2)` | `O(N)` mỗi lớp | mức cơ sở |
| SWA, cửa sổ 1024 | N nhân W | `O(W)` mỗi lớp | -0.1 ppl, tốt với lớp toàn cục |
| Thưa cục bộ + bước nhảy | N nhân căn N | hỗn hợp | tương tự SWA |
| BigBird, cục bộ + toàn cục + ngẫu nhiên | `O(N)` xấp xỉ | hỗn hợp | ngang đầy đủ ở ngữ cảnh 2× |
| Native Sparse (DeepSeek-V3.2) | N nhân tỷ lệ hoạt động | `O(N)` | trong 0.05 ppl |
| Vi sai | 2 nhân N bình phương | `O(2N)` | -5 đến -10% ppl |

## Use X when
type: tips
from: phases/07-transformers-deep-dive/15-attention-variants/docs/en.md, phases/10-llms-from-scratch/16-differential-attention-v2/docs/en.md, phases/10-llms-from-scratch/17-native-sparse-attention/docs/en.md

- **Attention đầy đủ**: mọi lớp đến ngữ cảnh ~16K, hoặc khi chất lượng truy xuất là tối quan trọng.
- **Pha trộn SWA + toàn cục**: ngữ cảnh dài trên 32K. Mặc định năm 2026 trên 32K.
- **Attention khối thưa**: kernel tùy chỉnh, mẫu tùy chỉnh. Cho truy xuất và âm thanh.
- **Attention vi sai**: attention sink gây hại, như trong RAG ngữ cảnh dài và needle-in-haystack.
- **DIFF từ đầu**: mô hình mới nhắm ngữ cảnh hiệu dụng 64k trở lên.
- **NSA**: pre-training hoặc huấn luyện tiếp nhắm ngữ cảnh 64k trở lên.
- **Không DIFF hoặc NSA**: mô hình dense pretrained, hoặc ngữ cảnh dưới 16k.

## Mask builders
type: annotated-code
lang: python
from: phases/07-transformers-deep-dive/15-attention-variants/code/main.py, phases/07-transformers-deep-dive/15-attention-variants/docs/en.md

```python
def swa_mask(n, window):
    M = [[NEG_INF] * n for _ in range(n)]
    for i in range(n):
        lo = max(0, i - window + 1)  # window >= n gives full causal
        for j in range(lo, i + 1):
            M[i][j] = 0.0  # 0.0 attends, NEG_INF masks
    return M

def strided_mask(n, window, stride):  # local window, then:
        for j in range(0, i + 1, stride):
            M[i][j] = 0.0  # every stride-th token back to 0

render(swa_mask(8, window=4), "sliding window (W=4)")
render(strided_mask(8, window=2, stride=3), "local (W=2) + strided (stride=3)")
```

## SWA with FlexAttention
type: annotated-code
lang: python
from: phases/07-transformers-deep-dive/15-attention-variants/docs/en.md

```python
from torch.nn.attention.flex_attention import flex_attention, create_block_mask

def swa_pattern(b, h, q_idx, kv_idx):
    return (q_idx - kv_idx < 1024) & (q_idx >= kv_idx)  # window 1024, causal

mask = create_block_mask(swa_pattern, B=batch, H=heads, Q_LEN=n, KV_LEN=n)
out = flex_attention(q, k, v, block_mask=mask)  # compiles to a Triton kernel
```

## NSA: three branches
type: architecture
from: phases/10-llms-from-scratch/17-native-sparse-attention/docs/en.md, phases/10-llms-from-scratch/17-native-sparse-attention/code/main.py

```arch
node | q | 1,2 | Query | one per position | client
node | cmp | 2,1 | Compressed branch | block means, N/l keys | process
node | sel | 2,2 | Selected branch | top-k blocks, k*l keys | process
node | win | 2,3 | Sliding window | last W tokens | process
node | kv | 3,2 | KV cache | fine-grained tokens | store
node | gate | 4,2 | Gate | sigmoid, 3 weights | model
edge | q | cmp | attend
edge | cmp | sel | top_k_blocks
edge | q | win | attend
edge | kv | sel | load blocks
edge | sel | gate | out_sel
edge | cmp | gate | out_cmp
edge | win | gate | out_win
```

## Flash Attention tile loop
type: flow
from: phases/07-transformers-deep-dive/12-kv-cache-flash-attention/docs/en.md, phases/07-transformers-deep-dive/12-kv-cache-flash-attention/code/main.py

1. **Vòng lặp ngoài**: tải một ô Q, khoảng 128 × 128, vào SRAM.
2. **Vòng lặp trong**: tải từng ô K và ô V vào SRAM.
3. **SRAM**: tính `S_tile = Q_tile @ K_tile^T`.
4. **SRAM**: giữ `(max, sum)` lũy tiến qua các ô.
5. **SRAM**: điều chỉnh đầu ra cũ theo `exp_old` và thêm khối mới.
6. **HBM**: ghi `O_tile` vào HBM. Một lượt HBM mỗi ô.
7. **Kết quả**: giống từng bit với attention tiêu chuẩn, bộ nhớ O(N) không phải O(N^2).

## Tasks in code
type: task-table
from: phases/07-transformers-deep-dive/15-attention-variants/code/main.py, phases/07-transformers-deep-dive/12-kv-cache-flash-attention/code/main.py, phases/10-llms-from-scratch/16-differential-attention-v2/code/main.py, phases/10-llms-from-scratch/17-native-sparse-attention/code/main.py

| Tác vụ | Mã |
|---|---|
| Causal mask SWA | `swa_mask(n, window)` |
| Mask cục bộ cộng bước nhảy | `strided_mask(n, window, stride)` |
| Đếm ô được chú ý | `count_nonmasked(M)` |
| Byte KV cache | `kv_cache_bytes(N, n_layers, n_heads_kv, d_head, dtype=2)` |
| Softmax kiểu Flash | `tiled_softmax_dot(q, Ks, Vs, tile=4)` |
| Tín hiệu trên nhiễu của hàng | `snr(weights_row, signal_pos)` |
| Tham số DIFF V1 và V2 | `compute_param_diff(hidden=4096, n_heads=32, kv_heads=8)` |
| Key NSA mỗi query | `count_nsa(N, l, k, W)` |

## Numbers to know
type: defaults
from: phases/07-transformers-deep-dive/12-kv-cache-flash-attention/docs/en.md, phases/07-transformers-deep-dive/15-attention-variants/docs/en.md, phases/07-transformers-deep-dive/15-attention-variants/code/main.py, phases/10-llms-from-scratch/16-differential-attention-v2/docs/en.md, phases/10-llms-from-scratch/17-native-sparse-attention/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Llama 3 70B KV mỗi token mỗi lớp | 4096 byte | 80 lớp, 8 head KV, fp16 |
| Llama 3 70B KV, ngữ cảnh 32K | 10 GiB | GQA với 8 head KV |
| Pha trộn lớp Gemma 3 | 5:1 SWA:toàn cục | window=1024 |
| KV SWA ở ngữ cảnh 128K | 128× | cửa sổ 1024, W token cuối |
| KV pha trộn Gemma-3 | ~6x | so với attention đầy đủ thuần |
| DIFF `lambda_init` | 0.8 | được học trên mỗi head |
| Cửa sổ NSA `W` | 512 | `l = 64, k = 16` tại 64k, 25x |
| NSA ở 128k | 3536 key | giảm 36x |

## Troubleshooting
type: troubleshooting
from: phases/07-transformers-deep-dive/15-attention-variants/docs/en.md, phases/10-llms-from-scratch/16-differential-attention-v2/docs/en.md, phases/10-llms-from-scratch/17-native-sparse-attention/docs/en.md, phases/07-transformers-deep-dive/12-kv-cache-flash-attention/docs/en.md

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| Mô hình SWA thất bại truy xuất tầm xa | Không lớp toàn cục | Xen kẽ lớp đầy đủ, 5:1 |
| Trọng số tràn sang token 0 | Attention sink từ softmax | Attention vi sai |
| Lạc ở giữa sau 32k | Sàn nhiễu softmax tăng theo N | DIFF từ đầu, hoặc LoRA trên Q |
| Decode DIFF V1 chậm hơn mức cơ sở | Cache value tải hai lần | DIFF V2 |
| Huấn luyện cuối không ổn định ở 70B trở lên | RMSNorm mỗi head V1 | V2 bỏ nó |
| NSA trên mô hình dense pretrained | Không thể lắp thêm | Huấn luyện tiếp |
| Không lợi ích NSA dưới 16k | Chi phí phụ ba nhánh | Attention đầy đủ |
| Độ thưa lúc suy luận cho tăng tốc nhỏ | Mô hình chưa bao giờ định tuyến qua nó | Độ thưa được huấn luyện nguyên bản |

## Q&A
type: qa
from: phases/07-transformers-deep-dive/15-attention-variants/docs/en.md, phases/10-llms-from-scratch/16-differential-attention-v2/docs/en.md, phases/10-llms-from-scratch/17-native-sparse-attention/docs/en.md, phases/07-transformers-deep-dive/12-kv-cache-flash-attention/docs/en.md

- **Flash Attention có cắt tính toán không?** Không. Nó giấu bộ nhớ activation. Mọi token vẫn chú ý đến mọi token.
- **Tại sao NSA huấn luyện được?** Gradient chảy qua điểm số nhánh nén. `top_k` chỉ chọn khối để tải.
- **Tại sao DIFF giúp nhiều hơn ở 128k?** Sàn nhiễu tăng theo ngữ cảnh. Ở 4k nó nhỏ.
- **DIFF V2 có tương thích GQA không?** Có. V2 thêm head Q, không phải head KV.
- **Key NSA ở 1024 token, l 32, k 4, w 128?** 32 + 128 + 128 = 288 key, ít hơn 3.5x.

## Glossary
type: glossary
span: 2
from: phases/07-transformers-deep-dive/15-attention-variants/docs/en.md, phases/07-transformers-deep-dive/12-kv-cache-flash-attention/docs/en.md, phases/10-llms-from-scratch/17-native-sparse-attention/docs/en.md

- **SWA**: sliding window attention. Mỗi query chú ý đến W token cuối của nó.
- **Trường tiếp nhận**: chồng SWA L lớp với cửa sổ W thấy đến L × W token.
- **Attention sink**: các hàng có tổng bằng 1, nên query không có thông tin đặt trọng số lên vị trí 0.
- **NSA**: Native Sparse Attention. Độ thưa khối được học, các khối bằng không được bỏ qua trong kernel.
- **DSA**: Deepseek Sparse Attention, kế nhiệm của NSA.
- **HBM**: High Bandwidth Memory. Khoảng 3 TB/s trên H100.
- **SRAM**: bộ nhớ trên chip theo SM. Khoảng 30 TB/s.
