---
id: serving-engines-compared
title: Serving Engines Compared
code: SN
subtitle: vLLM, SGLang, TRT-LLM và llama.cpp cạnh nhau. Các bộ lập lịch, tái sử dụng KV, độ chính xác, offload và lựa chọn.
hue: 262
sources: phases/17-infrastructure-and-production/04-vllm-serving-internals, phases/17-infrastructure-and-production/06-sglang-radixattention, phases/17-infrastructure-and-production/07-tensorrt-llm-blackwell, phases/17-infrastructure-and-production/18-vllm-production-stack-lmcache, phases/17-infrastructure-and-production/28-self-hosted-serving-selection
source_hash: b662bf5b651f8306
---

## Engines side by side
type: comparison
span: 2
from: phases/17-infrastructure-and-production/04-vllm-serving-internals, phases/17-infrastructure-and-production/06-sglang-radixattention, phases/17-infrastructure-and-production/07-tensorrt-llm-blackwell, phases/17-infrastructure-and-production/28-self-hosted-serving-selection

| Yếu tố | vLLM | SGLang | TRT-LLM | llama.cpp |
|---|---|---|---|---|
| Ý tưởng cốt lõi | PagedAttention, continuous batching, chunked prefill | RadixAttention, bộ lập lịch nhận biết cache | Các trọng số NVFP4, FP8 KV, MTP | Nhanh nhất trên CPU, hỗ trợ mô hình rộng nhất |
| Lập lịch | Bộ lập lịch V1, FCFS | Điều phối theo chiều sâu, LRU cấp nhánh | Prefill/decode tách rời | Kiểm soát hoàn toàn threading |
| Phần cứng | NVIDIA, AMD ROCm | NVIDIA, AMD | Chỉ NVIDIA, Blackwell | CPU, Apple Silicon Metal |
| Con số nổi bật | 2,200-2,400 tok/s, 70B FP8, H100 | ~16,200 so với ~12,500 tok/s trên 8B | $0.012/M token trên GB200 NVL72 | Ollama chậm hơn 15-30% |
| Định dạng trọng số | HF safetensors | HF safetensors | Biên dịch theo từng SKU GPU | GGUF |
| Điểm yếu | Lưu lượng nặng tiền tố | Các prompt duy nhất, trở lại mức vLLM | Không AMD, không Intel, không ARM | Không phải giai đoạn production của pipeline |

## Use each engine when
type: concepts
from: phases/17-infrastructure-and-production/28-self-hosted-serving-selection, phases/17-infrastructure-and-production/06-sglang-radixattention, phases/17-infrastructure-and-production/07-tensorrt-llm-blackwell, phases/17-infrastructure-and-production/18-vllm-production-stack-lmcache

- **vLLM**: chat chung, 100+ người dùng, các GPU AMD hoặc phần cứng hỗn hợp.
- **SGLang**: các agent, RAG và chat chia sẻ các tiền tố dài.
- **TRT-LLM**: hạ tầng chỉ NVIDIA và công việc chi phối bởi chi phí trên Blackwell.
- **llama.cpp**: CPU, biên hoặc Apple Silicon.
- **Ollama**: một người dùng trên một laptop phát triển. Không phải production dùng chung.
- **TGI**: chỉ các triển khai hiện có. Chế độ bảo trì từ ngày 11 tháng Mười Hai, 2025.
- **Offload CPU native**: một engine có áp lực HBM.
- **LMCache**: nhiều engine chia sẻ các tiền tố, hoặc preemption nặng.

## The vLLM scheduler loop
type: annotated-code
lang: python
from: phases/17-infrastructure-and-production/04-vllm-serving-internals/docs/en.md

```python
while True:
    finished = [s for s in RUNNING if s.is_done()]
    for s in finished: release_blocks(s); RUNNING.remove(s)  # free blocks
    while WAITING and have_free_blocks_for(WAITING[0]):  # admit on free KV
        s = WAITING.pop(0)
        allocate_initial_blocks(s)
        RUNNING.append(s)
    batch = []
    for s in RUNNING:
        if s.in_prefill:
            batch.append(next_prefill_chunk(s))  # e.g. 512 tokens
        else:
            batch.append(decode_one_token(s))  # 1 token
    run_forward(batch)  # one fused GPU call
```

## One request in the radix tree
type: flow
from: phases/17-infrastructure-and-production/06-sglang-radixattention/docs/en.md

1. **Yêu cầu**: system prompt cộng "Context: <doc A>" cộng "Question: Carol".
2. **Bộ lập lịch**: đi trên cây. Tiền tố system khớp, 124 khối được dùng lại.
3. **Bộ lập lịch**: nhánh doc A khớp, 31 khối được dùng lại.
4. **Bộ cấp phát**: chỉ cấp các khối mới cho "Question: Carol", 4 khối.
5. **Kết quả**: prefill 4 khối, không phải 160. Prefill ít hơn khoảng 40x.
6. **Loại bỏ**: loại bỏ toàn bộ các nhánh từ các lá được sử dụng ngắn nhất.

## Production stack
type: architecture
from: phases/17-infrastructure-and-production/18-vllm-production-stack-lmcache/docs/en.md

```arch
node | client | 1,1 | Client | requests | client
node | router | 2,1 | Router | cache-aware, KV events | process
node | eng | 3,1 | vLLM engines | one per GPU or TP/PP group | gpu
node | conn | 3,2 | Connector API | v0.9.0+, async in 0.11.0 | process
node | lmc | 2,2 | LMCache server | CPU DRAM, shared | store
node | ceph | 1,2 | Ceph/S3 tier | disk below DRAM | store
node | obs | 3,3 | Observability | Prometheus, Grafana, OTel | process
edge | client | router | HTTP
edge | router | eng | route
edge | eng | conn | offload
edge | conn | lmc | store
edge | lmc | ceph | spill
edge | eng | obs | scrape
```

## Precision and stack economics in main.py
type: comparison
span: 2
from: phases/17-infrastructure-and-production/07-tensorrt-llm-blackwell

| Yếu tố | H100 + BF16 + vLLM | H100 + FP8 + vLLM | B200 + NVFP4 + FP8 + TRT-LLM | GB200 NVL72 + TRT-LLM + Dyn |
|---|---|---|---|---|
| HBM mỗi GPU, GB | 80 | 80 | 192 | 192 |
| Băng thông HBM, TB/s | 3.35 | 3.35 | 8.00 | 8.00 |
| Bit trọng số | 16 | 8 | 4 | 4 |
| Bit KV cache | 16 | 8 | 8 | 8 |
| Hệ số MTP | 1.0 | 1.0 | 1.8 | 1.8 |
| Hệ số tách rời | 1.0 | 1.0 | 1.6 | 2.5 |
| Giá mỗi giờ GPU | 2.50 | 2.50 | 4.80 | 6.20 |

## Run the simulators
type: task-table
from: phases/17-infrastructure-and-production/04-vllm-serving-internals/code/main.py, phases/17-infrastructure-and-production/06-sglang-radixattention/code/main.py, phases/17-infrastructure-and-production/07-tensorrt-llm-blackwell/code/main.py, phases/17-infrastructure-and-production/18-vllm-production-stack-lmcache/code/main.py, phases/17-infrastructure-and-production/28-self-hosted-serving-selection/code/main.py

| Tác vụ | Mã |
|---|---|
| Batching tĩnh | `simulate_static(reqs, batch=16)` |
| Liên tục cộng chia chunk | `simulate_continuous(reqs, chunked=True)` |
| Thứ tự radix nhận biết cache | `simulate(requests, "CACHE_AWARE")` |
| Thứ tự tiền tố bị xáo trộn | `workload_scrambled(n=80, docs=4)` |
| Dung lượng HBM mỗi stack | `hbm_footprint_gb(params_b, active_b, seq_len, stack)` |
| Chi phí mỗi triệu token | `cost_per_million_tokens(active_b, stack)` |
| LMCache dưới áp lực HBM | `simulate("LMCACHE", reqs)` |
| Engine cho các ràng buộc của bạn | `pick_engine(hardware, scale, workload)` |

## Troubleshooting
type: troubleshooting
from: phases/17-infrastructure-and-production/04-vllm-serving-internals, phases/17-infrastructure-and-production/06-sglang-radixattention, phases/17-infrastructure-and-production/07-tensorrt-llm-blackwell, phases/17-infrastructure-and-production/18-vllm-production-stack-lmcache

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Decode đình trệ trong một prompt dài | Prefill đóng băng decode | Chunked prefill. ITL P99 ~50 ms xuống ~15 ms |
| Tỷ lệ hit 7% trên các prompt dùng chung | Nội dung động trong tiền tố | Các phần bất biến trước. 7% đến 74% |
| Mức tăng 6.4x biến mất | Thứ tự template thay đổi mỗi yêu cầu | Cố định một thứ tự thành phần |
| HBM 100%, cùng prompt được prefill lại | Preemption loại bỏ KV | Offload CPU native hoặc LMCache |
| Chậm hơn 3-5% với LMCache | Áp lực HBM nhỏ | Tắt LMCache |
| Độ chính xác giảm sau NVFP4 | Các trọng số FP4 trên các tác vụ suy luận | Các trọng số FP8 cộng các activation FP4 |
| Attention sụp đổ tại FP4 KV | KV cần dải động | Giữ KV cache trong FP8 |
| Các tính năng hỏng cùng nhau | Tổ hợp không trong ma trận | Kiểm tra ma trận cho phiên bản của bạn |

## Q&A
type: qa
from: phases/17-infrastructure-and-production/04-vllm-serving-internals, phases/17-infrastructure-and-production/06-sglang-radixattention, phases/17-infrastructure-and-production/07-tensorrt-llm-blackwell, phases/17-infrastructure-and-production/18-vllm-production-stack-lmcache

- **Tại sao FCFS không phù hợp cho lưu lượng tiền tố?** Nó loại bỏ nhánh nóng để nhận một yêu cầu tiền tố ngắn.
- **Chunked prefill bảo vệ gì?** Đuôi TTFT và ITL, không phải thông lượng trung bình.
- **Chênh lệch TRT-LLM 7x đến từ đâu?** Băng thông HBM, các trọng số NVFP4, MTP và tách rời.
- **LMCache cho các prompt dưới 1K token?** Không. Thời gian truyền nhiều hơn prefill lại.
- **Bạn có bật PagedAttention không?** Không có cờ. Nó là bộ cấp phát duy nhất vLLM cung cấp.
- **vLLM có dùng lại các tiền tố không?** Có, với `--enable-prefix-caching`. SGLang lấy radix làm đầu.

## Glossary
type: glossary
from: phases/17-infrastructure-and-production/04-vllm-serving-internals, phases/17-infrastructure-and-production/06-sglang-radixattention, phases/17-infrastructure-and-production/07-tensorrt-llm-blackwell, phases/17-infrastructure-and-production/18-vllm-production-stack-lmcache

- **ITL**: độ trễ giữa các token. Thời gian giữa hai token decode.
- **TTFT**: thời gian token đầu tiên. Prefill cộng hàng đợi cộng mạng.
- **FCFS**: đến trước phục vụ trước. Phá tính cục bộ tiền tố.
- **NVFP4**: định dạng microscaling 4 bit NVIDIA cho các trọng số và activation.
- **MTP**: dự đoán nhiều token. Bản nháp tích hợp TRT-LLM.
- **MXFP8**: biến thể microscaling FP8 trên Blackwell Tensor Cores.
- **Connector API**: giao diện kho KV có thể cắm vào của vLLM 0.9.0+.
- **Preemption**: xáo trộn KV cache khi HBM đầy.
