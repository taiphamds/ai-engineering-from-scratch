---
id: inference-optimization
title: Inference Optimization: KV Cache, Quantization, Batching
code: IO
subtitle: KV cache, lượng tử hóa, batching và suy đoán. Các công thức, số liệu scheduler và các lỗi làm tốn độ trễ.
hue: 200
sources: phases/07-transformers-deep-dive/12-kv-cache-flash-attention, phases/10-llms-from-scratch/11-quantization, phases/10-llms-from-scratch/12-inference-optimization, phases/17-infrastructure-and-production/04-vllm-serving-internals, phases/17-infrastructure-and-production/05-eagle3-speculative-decoding, phases/17-infrastructure-and-production/08-inference-metrics-goodput, phases/17-infrastructure-and-production/09-production-quantization
source_hash: 24eabbf93445b948
---

## Inference pipeline
type: architecture
from: phases/10-llms-from-scratch/12-inference-optimization/code/main.py, phases/17-infrastructure-and-production/04-vllm-serving-internals/code/main.py

```arch
node | req | 1,1 | Request | queue and arrival | client
node | pc | 1,2 | PrefixCache | shared prompt trie | store
node | admit | 2,1 | Admit | free KV blocks | process
node | kv | 2,2 | KVCache | K and V per token | store
node | pre | 3,1 | Prefill | chunked prompt | gpu
node | dec | 3,2 | Decode | one token per step | gpu
edge | req | admit | arrive
edge | pc | pre | reuse prefix
edge | admit | pre | blocks free
edge | pre | dec | prompt done
edge | dec | kv | append
edge | kv | dec | read
```

## One decode step
type: flow
from: phases/10-llms-from-scratch/12-inference-optimization/code/main.py

1. **Ghi**: `kv_cache.update` lưu K và V mới cho từng lớp.
2. **Đọc**: Cache trả về các lát cắt đến độ dài hiện tại.
3. **Attention**: `scaled_dot_product_attention` chạy trên tiền tố được cache.
4. **Tiến**: Trong một lần decode một token, `kv_cache.advance(1)` dịch độ dài.

## Core softmax update
type: annotated-code
lang: python
from: phases/07-transformers-deep-dive/12-kv-cache-flash-attention/code/main.py

```python
new_m = max(m, *scores)                      # running max
if m == float("-inf"):
    exp_old = 0.0
else:
    exp_old = math.exp(m - new_m)            # rescale old sums
exp_new = [math.exp(sc - new_m) for sc in scores]
s = s * exp_old + sum(exp_new)               # running sum
```

## Task reference
type: task-table
from: phases/07-transformers-deep-dive/12-kv-cache-flash-attention/code/main.py, phases/10-llms-from-scratch/12-inference-optimization/code/main.py

| Tác vụ | Mã |
|---|---|
| Đếm các byte KV cache | `kv_cache_bytes(N, n_layers, n_heads_kv, d_head, dtype=2)` |
| Đầu ra attention chia ô | `tiled_softmax_dot(q, Ks, Vs, tile=4)` |
| Mô phỏng batching | `simulate_continuous_batching(requests, batch_size)` |
| Cache một tiền tố dùng chung | `PrefixCache(max_entries=1000)` |
| Suy đoán các token | `speculative_decode(draft_model, target_model, context, num_speculative=5)` |
| Kiểm tra bộ nhớ chứa vừa | `memory_budget(config, gpu_memory_gb)` |

## Defaults
type: defaults
from: phases/07-transformers-deep-dive/12-kv-cache-flash-attention/code/main.py, phases/10-llms-from-scratch/12-inference-optimization/code/main.py, phases/17-infrastructure-and-production/04-vllm-serving-internals/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `dtype` trong `kv_cache_bytes` | 2 | Byte mỗi giá trị. fp16 hoặc bf16 |
| `tile` trong `tiled_softmax_dot` | 4 | Các key mỗi ô |
| `max_entries` trong `PrefixCache` | 1000 | Giới hạn node trie |
| `num_speculative` | 5 | Các token nháp mỗi vòng |
| `acceptance_rate` trong `DraftModel` | 0.8 | Tỷ lệ chấp nhận mô phỏng |
| `CHUNK_SIZE` | 512 | Các token prefill mỗi lát cắt |
| `KV_BLOCK_SIZE` | 16 | Các token mỗi block KV |
| `KV_BLOCKS_AVAILABLE` | 1800 | Ngân sách block minh họa |

## Formulas
type: concepts
from: phases/07-transformers-deep-dive/12-kv-cache-flash-attention/code/main.py, phases/10-llms-from-scratch/12-inference-optimization/code/main.py, phases/10-llms-from-scratch/11-quantization/code/main.py, phases/17-infrastructure-and-production/04-vllm-serving-internals/code/main.py

- **Các byte KV cache**: `2 * N * n_layers * n_heads_kv * d_head * dtype`.
- **KV mỗi token**: hai tensor nhân các lớp, các head KV, kích thước head và kích thước phần tử.
- **Softmax với cực đại chạy**: đầu ra khớp một softmax đầy đủ. Chỉ một ô được giữ.
- **Số block**: làm tròn lên của tổng token chia cho kích thước block.
- **Thang lượng tử hóa**: giá trị tuyệt đối lớn nhất chia cho giá trị lớn nhất của khoảng số nguyên.

## Troubleshooting
type: troubleshooting
from: phases/10-llms-from-scratch/12-inference-optimization/code/main.py, phases/17-infrastructure-and-production/04-vllm-serving-internals/code/main.py

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Tra cứu tiền tố trả về 0 | Các token đầu khác nhau, nên việc duyệt trie dừng | Giữ prompt dùng chung giống hệt từ token đầu tiên |
| Trie ngừng chèn | Đã đạt `max_entries` | Tăng `max_entries` |
| Các slot batch nhàn rỗi | Batch tĩnh chờ đầu ra dài nhất | Dùng continuous batching |
| Decode đình trệ trên một prompt dài | Prefill không chia chunk | Đặt `chunked` để prefill dùng `CHUNK_SIZE` |
| Suy đoán chậm hơn | Tỷ lệ chấp nhận thấp | Đo tỷ lệ trước khi bật nó |
| Mô hình không vừa | Các trọng số vượt bộ nhớ GPU | Lượng tử hóa hoặc thêm các GPU |

## Glossary
type: glossary
from: phases/10-llms-from-scratch/12-inference-optimization/code/main.py, phases/17-infrastructure-and-production/04-vllm-serving-internals/code/main.py

- **KV cache**: Các key và value được lưu cho các token trước, để chúng không được tính lại.
- **Prefill**: Xử lý toàn bộ prompt trước token đầu ra đầu tiên.
- **Decode**: Tạo một token đầu ra mỗi bước.
- **TTFT**: Thời gian đến token đầu tiên. Được đặt khi prefill kết thúc.
- **ITL**: Độ trễ giữa các token. Thời gian giữa các token đầu ra.

## Questions
type: qa
from: phases/10-llms-from-scratch/12-inference-optimization/code/main.py, phases/17-infrastructure-and-production/04-vllm-serving-internals/code/main.py, phases/17-infrastructure-and-production/08-inference-metrics-goodput/code/main.py

- **Tại sao lưu K và V?** Mỗi bước decode đọc chúng thay vì tính lại tiền tố.
- **Tại sao batching tĩnh lãng phí?** Mỗi hàng chờ độ dài đầu ra lớn nhất.
- **Tại sao chia chunk prefill?** Một prompt dài sẽ chặn các token decode của các yêu cầu khác.
- **Tại sao các công cụ benchmark bất đồng về TPOT?** Một công cụ tính thời gian TTFT vào tốc độ còn công cụ kia thì không.

## Tips
type: tips
from: phases/17-infrastructure-and-production/08-inference-metrics-goodput/code/main.py, phases/17-infrastructure-and-production/04-vllm-serving-internals/code/main.py, phases/10-llms-from-scratch/12-inference-optimization/code/main.py

- Báo cáo độ trễ P99, không phải trung bình. Kiểm tra từng yêu cầu so với cả ba giới hạn.
- Suy ra kích thước chunk và số block từ các hằng số scheduler.
- Giữ tiền tố prompt dùng chung giống hệt giữa các yêu cầu.
- Kiểm tra bộ nhớ KV so với ngân sách trước khi tăng kích thước batch.
