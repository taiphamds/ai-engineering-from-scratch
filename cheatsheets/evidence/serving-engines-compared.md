# Evidence: cheatsheets/serving-engines-compared.md

Abbreviations: P17 = phases/17-infrastructure-and-production. L04 = P17/04-vllm-serving-internals, L06 = P17/06-sglang-radixattention, L07 = P17/07-tensorrt-llm-blackwell, L18 = P17/18-vllm-production-stack-lmcache, L28 = P17/28-self-hosted-serving-selection. d = docs/en.md, c = code/main.py.

## Engines side by side (comparison)
- Ý tưởng cốt lõi vLLM ba mặc định: L04/d:3. SGLang RadixAttention, bộ lập lịch nhận biết cache: L06/d:3, 113-115. TRT-LLM các trọng số NVFP4, FP8 KV, MTP: L07/d:3, 35-37. llama.cpp nhanh nhất trên CPU, hỗ trợ rộng nhất: L28/d:3, 29
- Lập lịch bộ lập lịch V1: L04/d:45. FCFS như vLLM lập lịch: L06/d:3. Theo chiều sâu, LRU cấp nhánh: L06/d:48-49. Prefill/decode tách rời: L07/d:44. Kiểm soát hoàn toàn threading: L28/d:3
- Phần cứng vLLM AMD ROCm: L28/d:39. SGLang cũng hoạt động trên AMD: L28/d:39. TRT-LLM chỉ NVIDIA: L28/d:123, L07/d:65. Apple Silicon Metal: L28/d:45
- 2,200-2,400 tok/s: L04/d:65. ~16,200 so với ~12,500: L06/d:55. $0.012/M trên GB200 NVL72: L07/d:51. Ollama chậm hơn 15-30%: L28/d:30
- HF safetensors, GGUF: L28/d:77. Biên dịch theo từng SKU GPU: L07/d:65
- Các điểm yếu: nặng tiền tố mặc định đến SGLang: L06/d:87. Các prompt duy nhất trở lại mức vLLM: L06/d:77-79. Không AMD, không Intel, không ARM: L07/d:65. Giai đoạn production là vLLM: L28/d:77

## Use each engine when (concepts)
- vLLM chat chung, 100+ người dùng: L28/d:32, 59. AMD hoặc phần cứng hỗn hợp: L28/d:39, L07/d:65
- SGLang các agent, RAG, các system prompt dài: L06/d:71-74, L28/d:61-63
- TRT-LLM chỉ NVIDIA, chi phối bởi chi phí trên Blackwell: L07/d:65, 69
- llama.cpp CPU, biên, Apple Silicon: L28/d:29, 37, 45
- Ollama laptop phát triển, không phải production dùng chung: L28/d:30, 81
- TGI chế độ bảo trì ngày 11 tháng Mười Hai, 2025, các triển khai hiện có: L28/d:71-73
- Offload CPU native, một engine với áp lực HBM: L18/d:51
- LMCache, nhiều engine chia sẻ các tiền tố: L18/d:51. Nặng preemption: L18/d:66

## The vLLM scheduler loop (annotated-code)
- các dòng vòng lặp: L04/d:74-91 (dòng trống và chú thích toàn dòng tại L04/d:83 được bỏ đi)
- 512 token, 1 token, các chú thích một lần gọi GPU hợp nhất: L04/d:87, 89, 91

## One request in the radix tree (flow)
1. system prompt cộng doc A cộng Question: Carol: L06/d:42
2. 124 khối được dùng lại: L06/d:42
3. 31 khối được dùng lại: L06/d:42
4. 4 khối cho Question: Carol: L06/d:42
5. 160 khối, tiết kiệm ~40x: L06/d:42
6. loại bỏ toàn bộ các nhánh từ các lá được sử dụng ngắn nhất: L06/d:49

## Production stack (architecture, 7 nodes, 6 edges)
- Nút client, các yêu cầu vào stack (dòng gần nhất, đường yêu cầu): L18/d:3
- Router nhận biết cache, các sự kiện KV: L18/d:31
- Các engine một mỗi GPU hoặc nhóm TP/PP: L18/d:32
- Connector API v0.9.0+, bất đồng bộ 0.11.0: L18/d:41, 43
- Máy chủ LMCache, CPU DRAM, dùng chung: L18/d:49
- Tầng Ceph/S3, đĩa bên dưới DRAM: L18/d:49, 116
- Khả năng quan sát Prometheus, Grafana, OTel: L18/d:34

## Precision and stack economics in main.py (comparison)
- Hàng HBM mỗi GB (80, 80, 192, 192): L07/c:22, 32-36
- Hàng băng thông HBM TB/s (3.35, 3.35, 8.00, 8.00): L07/c:23, 32-36
- Hàng bit trọng số (16, 8, 4, 4): L07/c:24, 32-36
- Hàng bit KV cache (16, 8, 8, 8): L07/c:25, 32-36
- Hàng hệ số MTP (1.0, 1.0, 1.8, 1.8): L07/c:26, 32-36
- Hàng hệ số tách rời (1.0, 1.0, 1.6, 2.5): L07/c:27, 32-36
- Hàng giá mỗi giờ GPU (2.50, 2.50, 4.80, 6.20): L07/c:28, 32-36

## Run the simulators (task-table)
- simulate_static(reqs, batch=16): L04/c:98
- simulate_continuous(reqs, chunked: bool): L04/c:124
- simulate(requests, scheduler), CACHE_AWARE: L06/c:87, 90
- workload_scrambled(n=80, docs=4): L06/c:132
- hbm_footprint_gb(params_b, active_b, seq_len, stack): L07/c:40
- cost_per_million_tokens(active_b, stack): L07/c:60
- simulate(config, reqs), LMCACHE: L18/c:41, 69
- pick_engine(hardware, scale, workload): L28/c:9

## Troubleshooting (troubleshooting)
- prompt dài đóng băng decode, chunked prefill, P99 ITL ~50 xuống ~15 ms: L04/d:49-51, 69
- 7% đến 74% bằng cách di chuyển nội dung động: L06/d:65-67, L06/c:170
- 6.4x cần thứ tự template nhất quán: L06/d:63
- HBM 100% với các preemption, prefill lại: L18/d:19. Offload native hoặc LMCache: L18/d:47-51
- chi phí phụ trội ~3-5% tại dung lượng thấp, không bật: L18/d:57, 70, 83
- Các trọng số FP4 làm suy giảm suy luận, các trọng số FP8 cộng các activation FP4: L07/d:59
- KV sang FP4 làm sụp đổ attention, KV trong FP8: L07/d:29, 37
- ma trận tương thích mỗi phiên bản: L04/d:61

## Q&A (qa)
- FCFS loại bỏ nhánh dài: L06/d:25, 51
- chunked prefill bảo vệ đuôi TTFT: L04/d:14, 47
- 7x từ băng thông, NVFP4, MTP, tách rời: L07/c:93-97
- dưới 1K token truyền > prefill lại: L18/d:71
- không có cờ, bộ cấp phát duy nhất: L04/d:33
- vLLM --enable-prefix-caching, SGLang lấy radix làm đầu: L06/d:87

## Glossary (glossary)
- ITL: L04/d:132
- TTFT: L04/d:131
- FCFS: L06/d:117
- NVFP4: L07/d:100
- MTP: L07/d:103
- MXFP8: L07/d:101
- Connector API: L18/d:110
- Preemption: L18/d:114
