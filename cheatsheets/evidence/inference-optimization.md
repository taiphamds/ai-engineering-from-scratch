# Evidence: cheatsheets/inference-optimization.md

Abbreviations: P07 = phases/07-transformers-deep-dive/12-kv-cache-flash-attention, P10 = phases/10-llms-from-scratch/12-inference-optimization, Q11 = phases/10-llms-from-scratch/11-quantization, P04 = phases/17-infrastructure-and-production/04-vllm-serving-internals, P08 = phases/17-infrastructure-and-production/08-inference-metrics-goodput, c = code/main.py.

## Architecture: Inference pipeline (6 nodes, 6 edges)
- Hàng đợi yêu cầu và thời điểm đến: P04/c:125
- PrefixCache trie prompt dùng chung: P10/c:184-190
- Tiếp nhận các block KV trống: P04/c:134
- KVCache K và V mỗi token: P10/c:5-19, 21-29
- Prefill prompt chia chunk: P04/c:150
- Decode một token mỗi bước: P10/c:150-151

## One decode step (flow, 4 steps)
1. Ghi K và V mới: P10/c:73
2. Đọc các lát cắt cache đến độ dài: P10/c:21-29
3. Attention trên tiền tố được cache: P10/c:79
4. Tiến trên decode một token: P10/c:76-77

## Core softmax update (annotated-code, 3 facts)
- Cực đại chạy: P07/c:46
- Đổi tỷ lệ lại các tổng cũ: P07/c:47-50
- Tổng chạy: P07/c:51-52

## Task reference (task-table, 6)
- chữ ký kv_cache_bytes: P07/c:100
- chữ ký tiled_softmax_dot: P07/c:35
- chữ ký simulate_continuous_batching: P10/c:122
- PrefixCache max_entries: P10/c:185
- chữ ký speculative_decode: P10/c:260
- chữ ký memory_budget: P10/c:347

## Defaults (defaults, 8)
- dtype=2 trong kv_cache_bytes: P07/c:100
- tile=4: P07/c:35
- max_entries=1000: P10/c:185
- num_speculative=5: P10/c:260
- acceptance_rate=0.8: P10/c:239
- CHUNK_SIZE = 512: P04/c:25
- KV_BLOCK_SIZE = 16: P04/c:26
- KV_BLOCKS_AVAILABLE = 1800: P04/c:27

## Formulas (concepts, 5)
- Các byte KV cache: P07/c:100-102
- KV mỗi token: P10/c:38-39
- Softmax với cực đại chạy: P07/c:46-52
- Làm tròn lên số block: P04/c:52
- Thang lượng tử hóa: Q11/c:88

## Troubleshooting (troubleshooting, 6)
- Tra cứu tiền tố trượt: P10/c:202-218
- Trie ngừng chèn: P10/c:224-225
- Các slot nhàn rỗi của batch tĩnh: P10/c:112-116
- Đình trệ do prefill không chia chunk: P04/c:150
- Suy đoán chậm hơn ở tỷ lệ chấp nhận thấp: P10/c:282-290, 305
- Mô hình không vừa: P10/c:352-353

## Glossary (glossary, 5)
- KV cache: P10/c:5-19
- Prefill: P04/c:80
- Decode: P04/c:89-91
- TTFT: P04/c:87
- ITL: P04/c:93

## Questions (qa, 4)
- Tại sao lưu K và V: P10/c:73
- Lãng phí batching tĩnh: P10/c:112
- Chia chunk prefill: P04/c:150
- Bất đồng công cụ TPOT: P08/c:30-38

## Tips (tips, 4)
- P99 và ba giới hạn mỗi yêu cầu: P08/c:85-91
- Suy ra kích thước chunk và số block: P04/c:25-27
- Tiền tố prompt dùng chung: P10/c:202-203
- Kiểm tra bộ nhớ KV so với ngân sách: P10/c:347-358
