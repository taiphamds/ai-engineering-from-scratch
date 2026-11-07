# Evidence: cheatsheets/async-disaggregated-inference.md

Abbreviations: H = phases/10-llms-from-scratch/22-async-hogwild-inference, M = phases/17-infrastructure-and-production/11-multi-region-kv-locality, D = phases/17-infrastructure-and-production/17-disaggregated-prefill-decode, L = phases/17-infrastructure-and-production/18-vllm-production-stack-lmcache.

## Core ideas (concepts)
- Prefill bị giới hạn bởi tính toán: D/docs/en.md:29
- Decode bị giới hạn bởi băng thông bộ nhớ, đọc toàn bộ trọng số: D/docs/en.md:31
- Hogwild! N worker, một cache dùng chung: H/docs/en.md:27, 35
- Phối hợp nổi lên không cần fine-tuning: H/docs/en.md:50, 183
- Phép quay RoPE giữ cache dùng chung hợp lệ: H/docs/en.md:58, 60
- Các pool phân tách, truyền KV: D/docs/en.md:23
- Định tuyến nhận biết cache theo khớp hash tiền tố: M/docs/en.md:31, 114
- Offloading KV đến DRAM CPU rồi đĩa: L/docs/en.md:3

## Four methods side by side (comparison)
- Hàng chức năng: H/docs/en.md:27 (Hogwild!), D/docs/en.md:23 (phân tách), M/docs/en.md:31 (định tuyến), L/docs/en.md:112 (LMCache)
- Hàng thắng khi: H/docs/en.md:84, D/docs/en.md:105, M/docs/en.md:45, L/docs/en.md:59
- Hàng thua khi: H/docs/en.md:90, D/docs/en.md:86, M/docs/en.md:54, L/docs/en.md:71
- Hàng con số: H/docs/en.md:78 (1.8x), D/docs/en.md:102 (~6x), M/docs/en.md:85 (80 ms so với 800 ms), L/docs/en.md:57 (chi phí phụ 3-5%)
- Hàng trạng thái: H/docs/en.md:97 (nghiên cứu tháng Tư 2026), D/docs/en.md:56 (Dynamo 1.0 GA), D/docs/en.md:67 (llm-d 0.5), M/docs/en.md:33 (vLLM Router), M/docs/en.md:35 (router llm-d), L/docs/en.md:43 (0.11.0 bất đồng bộ)

## Disaggregated serving stack (architecture)
- Node client, yêu cầu vào và token ra: D/docs/en.md:39, 49
- Node router, nhận biết cache và tiêu thụ sự kiện KV: L/docs/en.md:31, M/docs/en.md:33
- Node pool prefill, nặng tính toán, chỉ nhận prompt: D/docs/en.md:42, 45
- Node pool decode, nặng bộ nhớ, nhận KV qua NIXL: D/docs/en.md:44-45
- Node LMCache trên DRAM CPU + Ceph/S3: L/docs/en.md:49. KV không dùng đến nằm trong nó: L/docs/en.md:76

## One Hogwild! step (flow)
- 1 prompt dùng chung: H/docs/en.md:41
- 2 đọc cache: H/docs/en.md:35, 132
- 3 chọn mục tiêu con khác: H/docs/en.md:41, 133; H/code/main.py:61-63
- 4 ghi một token: H/docs/en.md:35, 134
- 5 thứ tự theo lần ghi đến, không chỉ mục theo worker: H/docs/en.md:37
- 6 worker khác thấy nó ngay: H/docs/en.md:27

## Cost models in the code (annotated-code)
- expected_speedup: H/code/main.py:124-127
- Amdahl cộng phối hợp: H/docs/en.md:67-68
- ms_disaggregated: D/code/main.py:25-31
- thuế truyền: D/docs/en.md:52. pool decode nhanh hơn: D/code/main.py:13

## Run the simulators (task-table)
- run_hogwild n_workers=1: H/code/main.py:139-140
- run_hogwild n_workers=2: H/code/main.py:150-151
- quét phối hợp: H/code/main.py:163
- ba router: M/code/main.py:148
- ms_colocated: D/code/main.py:19, 46
- ms_disaggregated use_rdma=False: D/code/main.py:48
- cấu hình offload: L/code/main.py:113

## Constants in the simulators (defaults)
- CACHE_HIT_MS 80: M/code/main.py:21
- CACHE_MISS_MS 800: M/code/main.py:22
- REPLICAS_PER_REGION 4: M/code/main.py:20. Ba vùng: M/code/main.py:19
- PREFILL_TOK_PER_MS 40.0 mỗi GPU: D/code/main.py:11
- KV_BYTES_PER_TOKEN_70B_FP8 125_000: D/code/main.py:14
- NIXL_RDMA_GB_S 100: D/code/main.py:15
- NIXL_TCP_GB_S 10: D/code/main.py:16
- KV_BLOCK_TOKENS 16: L/code/main.py:21

## Troubleshooting (troubleshooting)
- Tỷ lệ hit 8%, ALB round-robin: M/docs/en.md:19. Cách sửa router nhận biết cache: M/docs/en.md:31
- Replica từ chối khởi động, thiếu tokenizer và cấu hình lượng tử hóa: M/docs/en.md:23. Manifest ba file: M/docs/en.md:71-75
- Prompt ngắn, thuế truyền: D/docs/en.md:52, 85
- Cùng prompt 2K được prefill lại tại HBM 100%: L/docs/en.md:19. Cách sửa: L/docs/en.md:23, 47, 66
- Lượt đi về 440 ms, giữ trong vùng: M/docs/en.md:54
- Nơi cư trú: M/docs/en.md:81
- Mức tăng tốc dưới 1 khi không phối hợp, mô hình không suy luận: H/docs/en.md:146, 92
- Dưới 1.3x quay lại: H/docs/en.md:156

## Use X when (tips)
- Dynamo cho orchestrator được quản lý ở trên stack: D/docs/en.md:69
- llm-d cho thành phần nguyên thủy Kubernetes-native: D/docs/en.md:69
- Offload CPU tích hợp khi một engine chịu áp lực HBM: L/docs/en.md:51
- LMCache khi nhiều engine chia sẻ tiền tố: L/docs/en.md:51
- Hogwild! chỉ trên một node, thảm họa độ trễ xuyên node: H/docs/en.md:93
- Đẩy Hogwild! lên N=4 chỉ khi hai worker cho trên 1.5x: H/docs/en.md:157

## Q&A (qa)
- 20-80 ms cho KV prompt 4K trên 70B FP8: D/docs/en.md:52, 106
- Spec decode 3x và Hogwild! 1.8x cho 5.4x: H/docs/en.md:159
- prefill_time + network_latency, lượt đi về 440 ms: M/docs/en.md:54
- 32% thất bại DR do thiếu cấu hình tokenizer/lượng tử hóa: M/docs/en.md:64-67, 87
- 20-40% thời gian GPU bị lãng phí: D/docs/en.md:21

## Glossary (glossary)
- NIXL RDMA/InfiniBand hoặc dự phòng TCP: D/docs/en.md:52, 133
- RTT 75 ms US-EU, 220 ms US-APAC: M/docs/en.md:121
- p tỷ lệ có thể song song hóa: H/docs/en.md:185
- c chi phí phối hợp bổ sung mỗi worker: H/docs/en.md:184
- UCCL lớp mạng llm-d 0.5: D/docs/en.md:139
