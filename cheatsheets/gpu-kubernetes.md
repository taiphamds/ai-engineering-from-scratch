---
id: gpu-kubernetes
title: GPU Autoscaling on Kubernetes
code: GP
subtitle: Các node với Karpenter, các gang với KAI Scheduler, các replica theo độ sâu hàng đợi, định tuyến nhận biết cache, các storyboard sự kiện.
hue: 212
sources: phases/17-infrastructure-and-production/03-gpu-autoscaling-kubernetes, phases/17-infrastructure-and-production/10-cold-start-mitigation, phases/17-infrastructure-and-production/11-multi-region-kv-locality, projects/kubernetes-event-storyboard
source_hash: 70134a16f41f0991
---

## Tasks
type: task-table
from: phases/17-infrastructure-and-production/03-gpu-autoscaling-kubernetes, phases/17-infrastructure-and-production/10-cold-start-mitigation, phases/17-infrastructure-and-production/11-multi-region-kv-locality

| Tác vụ | Mã |
|---|---|
| Ngăn trục xuất job GPU | `consolidationPolicy: WhenEmpty` |
| Hợp nhất các node trống sau một giờ | `consolidateAfter: 1h` |
| Tránh mặc định trục xuất | không phải `WhenEmptyOrUnderutilized` |
| Không scale theo duty cycle | không phải `DCGM_FI_DEV_GPU_UTIL` |
| Giữ một replica sẵn sàng | `min_workers=1` |
| Khởi động các node với các trọng số trên NVMe | ID snapshot trong `EC2NodeClass` |
| Định tuyến theo tiền tố được cache | `kv.cache.block_added` |
| So sánh ba bộ scale | `simulate(strategy, reqs)` |

## Safe disruption for GPU pools
type: annotated-code
lang: yaml
from: phases/17-infrastructure-and-production/03-gpu-autoscaling-kubernetes/docs/en.md

```yaml
# Karpenter NodePool, GPU pool
disruption:
  consolidationPolicy: WhenEmpty  # never evict a running job
  consolidateAfter: 1h  # consolidate empty nodes after an hour
```

## Three autoscaling layers
type: architecture
from: phases/17-infrastructure-and-production/03-gpu-autoscaling-kubernetes

```arch
node | pend | 1,1 | Pending pods | need 8 H100s | client
node | karp | 2,1 | Karpenter | NodePool, ~45-60s | process
node | node | 3,1 | GPU node | NVLink domain | gpu
node | kai | 2,2 | KAI Scheduler | gang, topology, queues | process
node | app | 1,3 | Dynamo Planner / llm-d WVA | replicas | process
node | sig | 2,3 | Signals | queue depth, KV utilization | queue
node | vllm | 3,3 | vLLM replicas | serve requests | model
edge | pend | karp | provision
edge | karp | node | add node
edge | pend | kai | all or nothing
edge | kai | node | place
edge | sig | app | consume
edge | app | vllm | scale
edge | vllm | sig | publish
```

## Scaling strategies in main.py
type: comparison
span: 2
from: phases/17-infrastructure-and-production/03-gpu-autoscaling-kubernetes/code/main.py, phases/17-infrastructure-and-production/03-gpu-autoscaling-kubernetes/docs/en.md

| Yếu tố | DUTY_CYCLE | QUEUE_DEPTH | KAI_GANG |
|---|---|---|---|
| Tín hiệu | `DCGM_FI_DEV_GPU_UTIL` | `len(queue)` | `len(queue)` |
| Tăng quy mô khi | `util > TARGET_GPU_UTIL` | `qd > 5` | `qd > 3` |
| Bước tăng | `replicas_target += 1` | `max(1, qd // 5)` | `max(2, qd // 3)` |
| Giảm quy mô khi | `util < 20` | `qd == 0` | `qd == 0` |
| Kết quả | Loại các yêu cầu | Phản ứng với backlog | Tránh các lần đình trệ do cấp phát một phần |

## Simulator constants
type: defaults
from: phases/17-infrastructure-and-production/03-gpu-autoscaling-kubernetes/code/main.py, phases/17-infrastructure-and-production/11-multi-region-kv-locality/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `NODE_PROVISION_SEC` | 50 | Karpenter ~45-60s |
| `CLUSTER_AUTOSCALER_SEC` | 110 | Đối chiếu chậm hơn |
| `MODEL_LOAD_SEC` | 45 | Các trọng số 70B cộng khởi tạo engine |
| `HPA_TICK_SEC` | 15 | Khoảng thời gian vòng lặp điều khiển |
| `TARGET_GPU_UTIL` | 70 | Mục tiêu duty-cycle |
| `MAX_REPLICAS` | 16 | Trần replica |
| `CACHE_HIT_MS` | 80 | TTFT với tiền tố thường trú |
| `CACHE_MISS_MS` | 800 | TTFT trên prefill lạnh |

## Cache-aware routing
type: flow
from: phases/17-infrastructure-and-production/11-multi-region-kv-locality

1. **Router**: băm tiền tố, ví dụ 512 token đầu tiên.
2. **Các replica**: công bố các sự kiện KV-cache khi chúng cấp phát và trục xuất các block.
3. **vLLM Router**: lập chỉ mục `kv.cache.block_added` thành hàm băm tiền tố tới replica.
4. **Router**: gửi yêu cầu đến replica có khớp.
5. **Router**: khi không có khớp, chọn độ sâu hàng đợi nhỏ nhất.
6. **Router toàn cục**: thêm RTT vào chi phí trúng cache. Nó giữ cục bộ khi chi phí vượt `CACHE_MISS_MS`.
7. **Lưu trú**: phân vùng các router theo ranh giới lưu trú trước cache.

## Troubleshooting
type: troubleshooting
from: phases/17-infrastructure-and-production/03-gpu-autoscaling-kubernetes, phases/17-infrastructure-and-production/11-multi-region-kv-locality, phases/17-infrastructure-and-production/10-cold-start-mitigation

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| HPA không bao giờ scale ở 100% | Duty cycle che giấu 10 hoặc 100 yêu cầu | Scale theo độ sâu hàng đợi hoặc mức sử dụng KV |
| HPA bộ nhớ không bao giờ giảm quy mô | vLLM cấp phát trước KV cache | Loại bộ nhớ khỏi các tín hiệu |
| 7 trong 8 pod chờ và đốt tiền | Không có gang scheduling | KAI Scheduler, tất cả hoặc không có gì |
| Suy luận đang chạy bị trục xuất | `WhenEmptyOrUnderutilized` | `WhenEmpty` cộng `consolidateAfter: 1h` |
| Yêu cầu hết thời gian chờ lúc 2 giờ sáng | Cấp phát node mất 3 phút | Karpenter cộng một pool ấm |
| Tỷ lệ trúng cache giảm xuống 8% | Bộ cân bằng tải round-robin | Router nhận biết cache |
| Replica từ chối khởi động trong DR | Tokenizer hoặc cấu hình lượng tử hóa không được đồng bộ | Sao lưu manifest DR ba tệp |
| Một HPA cho prefill và decode | Hai lớp pod, hai tác nhân kích hoạt | HPA theo vai trò trên các `Services` riêng biệt |

## Event storyboard project
type: annotated-code
lang: bash
span: 2
from: projects/kubernetes-event-storyboard/README.md, projects/kubernetes-event-storyboard/stages/01-parse-snapshots/docs/en.md

```bash
python3 scripts/project_test.py kubernetes-event-storyboard --init /tmp/kubernetes-event-storyboard-work
python3 scripts/project_test.py kubernetes-event-storyboard --stage 1 --path /tmp/kubernetes-event-storyboard-work --strict
python3 scripts/project_test.py kubernetes-event-storyboard --all --solution --strict
cd projects/kubernetes-event-storyboard/solution
go run . --input fixtures/rollout.json --out /tmp/context-pack.json  # Go pack
node --experimental-strip-types cli.ts /tmp/context-pack.json /tmp/timeline.html  # HTML
kubectl get events -A -o json  # export your own snapshot
```

## Storyboard stages
type: flow
from: projects/kubernetes-event-storyboard/solution/main.go, projects/kubernetes-event-storyboard/solution/main.ts, projects/kubernetes-event-storyboard/stages

1. **Phân tích**: `Parse([]byte)(Bundle,error)` kiểm tra `observedAt` và cả hai mảng items.
2. **Nhóm**: `Group(Bundle)([]Row,error)` giữ số đếm lớn nhất theo từng UID sự kiện, rồi cộng tổng.
3. **Kết nối**: lần theo ownerReferences đến `deployment.kubernetes.io/revision`.
4. **Xuất**: `Export(Bundle)(Pack,error)` ghi `schemaVersion` 1 với các thông tin được che.
5. **parsePack**: `parsePack(text)` kiểm tra phiên bản, các số đếm và thứ tự thời gian.
6. **timeline**: `timeline(pack)` trả về HTML được escape với một bộ lọc Warning.

## Storyboard errors
type: command-table
from: projects/kubernetes-event-storyboard/solution/main.go, projects/kubernetes-event-storyboard/solution/main.ts

| Lệnh | Chức năng |
|---|---|
| `bundle exceeds one MiB` | Đầu vào trên 1<<20 byte |
| `trailing JSON` | Dữ liệu thừa sau bundle |
| `observedAt must be RFC3339` | Dấu thời gian chụp không hợp lệ |
| `invalid occurrence range or count` | Cuối trước đầu, hoặc số đếm dưới 1 |
| `event UID changed identity` | UID được dùng lại cho đối tượng hoặc lý do khác |
| `invalid or duplicate workload UID` | UID workload rỗng hoặc lặp lại |
| `invalid context pack` | TypeScript từ chối pack Go |

## Q&A
type: qa
from: phases/17-infrastructure-and-production/03-gpu-autoscaling-kubernetes, phases/17-infrastructure-and-production/11-multi-region-kv-locality, projects/kubernetes-event-storyboard/stages

- **Karpenter hay Cluster Autoscaler?** Karpenter là ~45-60s. Cluster Autoscaler là ~90-120s cho các node GPU.
- **Tín hiệu nào cho các pod prefill?** Độ sâu hàng đợi. Các pod decode scale theo áp lực KV cache.
- **Định tuyến giữa các vùng?** Hiếm khi. Khứ hồi 440 ms vượt khoản tiết kiệm từ 800 xuống 80 ms.
- **Round-robin tốn gì?** Trúng cache là ~80 ms, trượt là ~800 ms. Một khoảng cách 10x.
- **Hai snapshot với số đếm 2 và 4?** Một chuỗi. Số đếm là 4, không phải 6.
- **Tìm thấy hai phiên bản?** Phiên bản vẫn không rõ. Không bao giờ đoán từ các tên.

## Tips
type: tips
from: phases/17-infrastructure-and-production/11-multi-region-kv-locality, phases/17-infrastructure-and-production/03-gpu-autoscaling-kubernetes, phases/17-infrastructure-and-production/10-cold-start-mitigation

- Sao lưu `tokenizer.json` hoặc `tokenizer.model` cùng các trọng số.
- Sao lưu `quantize_config.json` và `vllm_config.yaml`.
- Chạy một cuộc diễn tập DR hằng quý.
- Chạy KAI làm một scheduler thứ cấp. Chú thích các workload để dùng nó.
- Giữ một workload song song tensor trên một miền NVLink.
- Chỉ cấp `min_workers=1-2` cho các đường trò chuyện trực tiếp và giọng nói.
