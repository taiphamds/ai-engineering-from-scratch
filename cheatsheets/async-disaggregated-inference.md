---
id: async-disaggregated-inference
title: Async, Hogwild and Disaggregated Inference
code: AD
subtitle: Chia sẻ, tách, định tuyến và offload KV cache. Công thức, số liệu điểm giao và trường hợp mỗi phương pháp thua.
hue: 170
sources: phases/10-llms-from-scratch/22-async-hogwild-inference, phases/17-infrastructure-and-production/11-multi-region-kv-locality, phases/17-infrastructure-and-production/17-disaggregated-prefill-decode, phases/17-infrastructure-and-production/18-vllm-production-stack-lmcache
source_hash: 72cc74e8fb23f65f
---

## Core ideas
type: concepts
from: phases/10-llms-from-scratch/22-async-hogwild-inference/docs/en.md, phases/17-infrastructure-and-production/17-disaggregated-prefill-decode/docs/en.md, phases/17-infrastructure-and-production/11-multi-region-kv-locality/docs/en.md, phases/17-infrastructure-and-production/18-vllm-production-stack-lmcache/docs/en.md

- **Prefill**: một lượt truyền xuôi trên toàn bộ prompt. Bị giới hạn bởi tính toán.
- **Decode**: một token mỗi lần. Đọc mọi trọng số. Bị giới hạn bởi băng thông bộ nhớ.
- **Hogwild!**: N bản sao của một LLM ghi vào một KV cache dùng chung.
- **Phối hợp nổi lên**: mô hình suy luận chia công việc mà không fine-tuning.
- **RoPE**: vị trí là phép quay, nên các mục cache dùng chung vẫn hợp lệ.
- **Phân tách**: pool prefill và pool decode. KV di chuyển giữa chúng.
- **Định tuyến nhận biết cache**: gửi yêu cầu đến replica giữ tiền tố của nó.
- **Offloading KV**: KV cache rời GPU đến DRAM CPU, rồi đĩa.

## Four methods side by side
type: comparison
span: 2
from: phases/10-llms-from-scratch/22-async-hogwild-inference/docs/en.md, phases/17-infrastructure-and-production/17-disaggregated-prefill-decode/docs/en.md, phases/17-infrastructure-and-production/11-multi-region-kv-locality/docs/en.md, phases/17-infrastructure-and-production/18-vllm-production-stack-lmcache/docs/en.md

| Yếu tố | Hogwild! | Phân tách | Định tuyến nhận biết cache | LMCache |
|---|---|---|---|---|
| Chức năng | N worker, một KV cache dùng chung | Prefill và decode trên các pool riêng | Định tuyến theo khớp hash tiền tố | KV xuyên engine trên DRAM CPU + đĩa |
| Thắng khi | Suy luận dài, p cao | Prompt >512 token + đầu ra >200 token | Tiền tố lặp qua các replica | KV vượt HBM |
| Thua khi | Chat tương tác ngắn | Cụm nhỏ (< 4 GPU) | RTT xuyên vùng lớn hơn prefill tiết kiệm | Ngữ cảnh ngắn (<1K token) |
| Con số | 1.8x tại p = 0.7, N = 4 | ~6x DeepSeek-R1 trên GB200 NVL72 | ~80 ms hit so với ~800 ms miss | Chi phí phụ 3-5% ở áp lực thấp |
| Trạng thái | Nghiên cứu, tháng Tư 2026 | Dynamo 1.0 GA, llm-d 0.5 | vLLM Router, router llm-d | Đường đi bất đồng bộ vLLM 0.11.0 |

## Disaggregated serving stack
type: architecture
from: phases/17-infrastructure-and-production/17-disaggregated-prefill-decode/docs/en.md, phases/17-infrastructure-and-production/18-vllm-production-stack-lmcache/docs/en.md, phases/17-infrastructure-and-production/11-multi-region-kv-locality/docs/en.md

```arch
node | client | 1,1 | Client | request | client
node | router | 2,1 | Router | cache-aware, KV events | process
node | prefill | 3,1 | Prefill pool | compute-heavy | gpu
node | decode | 3,2 | Decode pool | memory-heavy | gpu
node | lmc | 2,2 | LMCache | CPU DRAM + Ceph/S3 | store
edge | client | router | prompt
edge | router | prefill | prompt only
edge | prefill | decode | KV over NIXL
edge | decode | lmc | unused KV
edge | decode | client | tokens
```

## One Hogwild! step
type: flow
from: phases/10-llms-from-scratch/22-async-hogwild-inference/docs/en.md, phases/10-llms-from-scratch/22-async-hogwild-inference/code/main.py

1. **Prompt**: nói với mỗi worker nó là một trong N phiên bản và tránh công việc dư thừa.
2. **Worker**: đọc toàn bộ cache dùng chung, kể cả token của worker khác.
3. **Worker**: thấy công việc đã xong và chọn mục tiêu con khác.
4. **Worker**: ghi một token tại vị trí cache tiếp theo.
5. **Cache**: thứ tự đến từ thời điểm lần ghi đến. Không có chỉ mục theo worker.
6. **Worker khác**: thấy token ngay ở bước tiếp theo.

## Cost models in the code
type: annotated-code
lang: python
from: phases/10-llms-from-scratch/22-async-hogwild-inference/code/main.py, phases/17-infrastructure-and-production/17-disaggregated-prefill-decode/code/main.py

```python
def expected_speedup(T_serial: int, p: float, c: int, N: int,
                     steps_per_worker: int) -> float:
    parallel = T_serial * ((1 - p) + p / N) + c * N  # Amdahl plus coordination
    return T_serial / parallel

def ms_disaggregated(prompt: int, output: int, use_rdma: bool = True) -> float:
    prefill_ms = prompt / PREFILL_TOK_PER_MS
    kv_bytes = prompt * KV_BYTES_PER_TOKEN_70B_FP8
    transport = NIXL_RDMA_GB_S if use_rdma else NIXL_TCP_GB_S
    transfer_ms = (kv_bytes / 1e9) / transport * 1000  # the transfer tax
    decode_ms = output / DECODE_TOK_PER_MS_DECODE_GPU  # faster decode pool
    return prefill_ms + transfer_ms + decode_ms
```

## Run the simulators
type: task-table
span: 2
from: phases/10-llms-from-scratch/22-async-hogwild-inference/code/main.py, phases/17-infrastructure-and-production/11-multi-region-kv-locality/code/main.py, phases/17-infrastructure-and-production/17-disaggregated-prefill-decode/code/main.py, phases/17-infrastructure-and-production/18-vllm-production-stack-lmcache/code/main.py

| Tác vụ | Mã |
|---|---|
| Mức cơ sở Hogwild!, một worker | `run_hogwild(n_workers=1, step_budget=200, target_per_category=100, coordination_weight=0.8)` |
| Hogwild! với hai worker | `run_hogwild(n_workers=2, step_budget=200, target_per_category=100, coordination_weight=0.8)` |
| Quét phối hợp | `for cw in (0.0, 0.2, 0.5, 0.8, 1.0):` |
| So sánh ba router | `for strategy in ("ROUND_ROBIN", "REGIONAL", "GLOBAL"):` |
| Thời gian yêu cầu đặt chung | `ms_colocated(prompt, output)` |
| Phân tách qua TCP | `ms_disaggregated(prompt, output, use_rdma=False)` |
| So sánh cấu hình offload | `for cfg in ("NATIVE_ONLY", "CPU_OFFLOAD", "LMCACHE"):` |

## Constants in the simulators
type: defaults
from: phases/17-infrastructure-and-production/11-multi-region-kv-locality/code/main.py, phases/17-infrastructure-and-production/17-disaggregated-prefill-decode/code/main.py, phases/17-infrastructure-and-production/18-vllm-production-stack-lmcache/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `CACHE_HIT_MS` | 80 | TTFT khi tiền tố cư trú |
| `CACHE_MISS_MS` | 800 | TTFT với prefill nguội |
| `REPLICAS_PER_REGION` | 4 | Ba vùng |
| `PREFILL_TOK_PER_MS` | 40.0 | Mỗi GPU |
| `KV_BYTES_PER_TOKEN_70B_FP8` | 125_000 | Kích thước KV mỗi token |
| `NIXL_RDMA_GB_S` | 100 | Tốc độ truyền RDMA |
| `NIXL_TCP_GB_S` | 10 | Tốc độ dự phòng TCP |
| `KV_BLOCK_TOKENS` | 16 | Token mỗi khối KV |

## Troubleshooting
type: troubleshooting
from: phases/17-infrastructure-and-production/11-multi-region-kv-locality/docs/en.md, phases/17-infrastructure-and-production/17-disaggregated-prefill-decode/docs/en.md, phases/17-infrastructure-and-production/18-vllm-production-stack-lmcache/docs/en.md, phases/10-llms-from-scratch/22-async-hogwild-inference/docs/en.md

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| Tỷ lệ hit tiền tố giảm xuống 8% | ALB round-robin | Router nhận biết cache theo hash tiền tố |
| Replica từ chối khởi động sau failover | Không tokenizer hoặc cấu hình lượng tử hóa | Manifest DR ba file |
| Phân tách chậm hơn | Prompt ngắn, thuế truyền | Đặt chung prompt < 512 token |
| Cùng prompt 2K được prefill lại | Preemption ở HBM 100% | LMCache hoặc offload CPU tích hợp |
| Route xuyên vùng tăng TTFT | Lượt đi về 440 ms | Giữ định tuyến trong vùng |
| Yêu cầu EU được phục vụ ở us-east-1 | Router bỏ qua nơi cư trú | Phân vùng router theo nơi cư trú |
| Mức tăng tốc Hogwild! dưới 1 | Worker làm trùng công việc | Dùng mô hình suy luận |
| Lợi ích Hogwild! dưới 1.3x | Phối hợp chi phối | Quay về một worker |

## Use X when
type: tips
from: phases/17-infrastructure-and-production/17-disaggregated-prefill-decode/docs/en.md, phases/17-infrastructure-and-production/18-vllm-production-stack-lmcache/docs/en.md, phases/10-llms-from-scratch/22-async-hogwild-inference/docs/en.md

- Dùng Dynamo cho orchestrator được quản lý ở trên stack.
- Dùng llm-d cho các thành phần nguyên thủy Kubernetes-native.
- Dùng offload CPU tích hợp khi một engine chịu áp lực HBM.
- Dùng LMCache khi nhiều engine chia sẻ tiền tố.
- Chỉ dùng Hogwild! trên một node. Xuyên node là thảm họa độ trễ.
- Đẩy Hogwild! lên N=4 chỉ khi hai worker cho trên 1.5x.

## Q&A
type: qa
from: phases/10-llms-from-scratch/22-async-hogwild-inference/docs/en.md, phases/17-infrastructure-and-production/17-disaggregated-prefill-decode/docs/en.md, phases/17-infrastructure-and-production/11-multi-region-kv-locality/docs/en.md

- **Chi phí truyền KV?** 20-80 ms cho KV prompt 4K trên 70B FP8 qua NIXL.
- **Hogwild! với spec decode?** Các mức tăng tốc nhân nhau. 3x và 1.8x cho 5.4x.
- **Tại sao tối thiểu hóa prefill cộng mạng?** Route xuyên vùng thêm lượt đi về 440 ms vào yêu cầu. So sánh nó với prefill mà cache hit tiết kiệm.
- **Điều gì làm hỏng DR trong 32% trường hợp?** Thiếu tokenizer hoặc cấu hình lượng tử hóa.
- **Lãng phí đặt chung?** 20-40% thời gian GPU trên tài nguyên sai.

## Glossary
type: glossary
from: phases/17-infrastructure-and-production/17-disaggregated-prefill-decode/docs/en.md, phases/17-infrastructure-and-production/11-multi-region-kv-locality/docs/en.md, phases/10-llms-from-scratch/22-async-hogwild-inference/docs/en.md

- **NIXL**: transport Dynamo cho KV. RDMA/InfiniBand hoặc dự phòng TCP.
- **RTT**: thời gian đi về. ~75 ms US-EU, ~220 ms US-APAC.
- **p**: tỷ lệ công việc có thể chạy song song.
- **c**: chi phí phối hợp bổ sung tính bằng token cho mỗi worker.
- **UCCL**: lớp mạng llm-d 0.5.
