---
id: distributed-training
title: DDP, FSDP, ZeRO and Pipeline Parallel
code: DF
subtitle: Chọn một kiểu song song hóa, tính dung lượng bộ nhớ, nối các phép tập thể và sửa các lần treo. PyTorch gloo trên CPU.
hue: 280
sources: phases/10-llms-from-scratch/05-scaling-distributed, phases/10-llms-from-scratch/19-dualpipe-parallelism, phases/19-capstone-projects/48-distributed-fsdp-ddp, phases/19-capstone-projects/76-collective-ops-from-scratch, phases/19-capstone-projects/77-data-parallel-ddp, phases/19-capstone-projects/78-zero-parameter-sharding, phases/19-capstone-projects/79-pipeline-parallel
source_hash: a601a24bdbc9c6e0
---

## Four strategies side by side
type: comparison
span: 2
from: phases/10-llms-from-scratch/05-scaling-distributed/docs/en.md, phases/19-capstone-projects/48-distributed-fsdp-ddp/docs/en.md

| Yếu tố | DDP | FSDP hoặc ZeRO-3 | Pipeline | Song song tensor |
|---|---|---|---|---|
| Phân chia | batch | các tham số, gradient, bộ tối ưu hóa | mô hình theo các lớp | từng ma trận trọng số |
| Bộ nhớ mỗi GPU | bản sao đầy đủ, không giảm | 1/N của mỗi trạng thái | một nhóm lớp | một lát cắt của mỗi lớp |
| Lưu lượng | all-reduce các gradient | all-gather mỗi lớp, reduce-scatter | các activation tại ranh giới lớp | all-reduce sau mỗi matmul |
| Liên kết | chồng lấp với tính toán | nhiều hơn DP thông thường | băng thông thấp, giữa các node | NVLink bên trong một node |
| Chi phí chính | bộ nhớ | gather mỗi lượt lan truyền xuôi | các bong bóng pipeline | độ trễ sau mỗi lớp |

## Use each one when
type: concepts
from: phases/19-capstone-projects/48-distributed-fsdp-ddp/docs/en.md, phases/19-capstone-projects/78-zero-parameter-sharding/docs/en.md, phases/10-llms-from-scratch/05-scaling-distributed/docs/en.md, phases/10-llms-from-scratch/19-dualpipe-parallelism/docs/en.md

- **DDP**: mô hình vừa trên một thiết bị. Tập dữ liệu thì không.
- **FSDP**: mô hình cũng không vừa trên một thiết bị.
- **ZeRO-1**: mặc định. Cùng băng thông với DDP, mức giảm bộ nhớ tuyến tính theo N.
- **ZeRO-2 hoặc ZeRO-3**: bộ nhớ shard tham số cũng là một vấn đề.
- **Song song tensor**: bên trong một node. Nó cần các liên kết nhanh giữa các GPU.
- **Pipeline**: giữa các node. Nhu cầu băng thông thấp.
- **DualPipe**: MoE nặng EP ở quy mô nhiều nghìn GPU.
- **DualPipeV**: các mô hình dense hoặc nhẹ EP. Một bản sao tham số.

## ZeRO stages
type: comparison
span: 2
from: phases/19-capstone-projects/78-zero-parameter-sharding/docs/en.md, phases/10-llms-from-scratch/05-scaling-distributed/docs/en.md

| Yếu tố | DDP | ZeRO-1 | ZeRO-2 | ZeRO-3 |
|---|---|---|---|---|
| Được chia shard | không có gì | trạng thái bộ tối ưu hóa | optim + grads | optim + grads + params |
| Bộ nhớ mỗi rank | params + grads + optim | params + grads + optim/N | params + grads/N + optim/N | params/N + grads/N + optim/N |
| Giao tiếp mỗi bước | 1x allreduce | 1x reduce_scatter + 1x allgather | 1x reduce_scatter + 1x allgather | allgather và reduce_scatter mỗi lớp |
| Tiết kiệm | không có | giảm ~4x | giảm ~8x | giảm ~Nx |
| Tên PyTorch FSDP | không được liệt kê | không được liệt kê | `ShardingStrategy.SHARD_GRAD_OP` | `FULL_SHARD` |

## Memory numbers
type: concepts
from: phases/10-llms-from-scratch/05-scaling-distributed/docs/en.md, phases/19-capstone-projects/78-zero-parameter-sharding/docs/en.md

- **Các trạng thái Adam**: m và v trong FP32. 70B x 4 byte x 2 = 560GB.
- **Thông thường, độ chính xác hỗn hợp**: 16P byte mỗi rank.
- **ZeRO-1**: 4P + 12P/N byte. Tại N=8 đó là 5.5P, giảm 65%.
- **FSDP, 70B trên 8 GPU**: 105 GB mỗi GPU. Vẫn trên 80GB.
- **Độ chính xác hỗn hợp, 7B**: 112 GB xuống 84 GB. Bộ tối ưu hóa vẫn ở FP32.
- **Kích thước batch hiệu dụng**: per_gpu_batch_size x N.

## Pipeline schedules
type: comparison
from: phases/10-llms-from-scratch/19-dualpipe-parallelism/docs/en.md, phases/10-llms-from-scratch/19-dualpipe-parallelism/code/main.py

| Yếu tố | 1F1B | Zero Bubble | DualPipe | DualPipeV |
|---|---|---|---|---|
| Các bản sao tham số | 1 | 1 | 2 | 1 |
| Bong bóng so với các micro-batch | tăng | tăng | không đổi | tăng ít |
| Chồng lấp | tối thiểu | một phần | đầy đủ | một phần |
| Bộ mô phỏng | `bubble_1f1b` | `bubble_zero_bubble` | `bubble_dualpipe` | `bubble_dualpipev` |

## Collectives
type: comparison
from: phases/19-capstone-projects/76-collective-ops-from-scratch/docs/en.md

| Yếu tố | Ring allreduce | Tree allreduce | Allgather | Reduce_scatter |
|---|---|---|---|---|
| Byte mỗi rank | 2T(N-1)/N | T log2(N) | T(N-1)/N | T(N-1)/N |
| Số bước | 2(N-1) | 2 log2(N) | N-1 | N-1 |
| Dùng khi | T lớn | T nhỏ, độ trễ cao | gỡ shard ZeRO | chia shard gradient ZeRO |
| Kích thước thông điệp | trên ~1 MB | dưới ~1 MB | bất kỳ | bất kỳ |

## Ring allreduce on a queue mesh
type: architecture
from: phases/19-capstone-projects/76-collective-ops-from-scratch/docs/en.md, phases/19-capstone-projects/76-collective-ops-from-scratch/code/main.py

```arch
node | r0 | 1,1 | rank 0 | owns chunk 0 | process
node | r1 | 2,1 | rank 1 | owns chunk 1 | process
node | r2 | 2,2 | rank 2 | owns chunk 2 | process
node | r3 | 1,2 | rank 3 | owns chunk 3 | process
edge | r0 | r1 | queue 0 to 1
edge | r1 | r2 | queue 1 to 2
edge | r2 | r3 | queue 2 to 3
edge | r3 | r0 | queue 3 to 0
```

## DDP worker loop
type: annotated-code
lang: python
from: phases/19-capstone-projects/77-data-parallel-ddp/code/main.py

```python
dist.init_process_group(
    backend="gloo",
    init_method=f"file://{init_file}",  # file rendezvous
    rank=rank,
    world_size=world_size,
)
torch.manual_seed(SEED)  # same init on every rank
ddp = DistributedDataParallel(model, world_size=world_size)  # broadcasts params
for step in range(steps):
    offset = step * world_size * batch + rank * batch  # own slice
    optim.zero_grad(set_to_none=True)
    loss.backward()
    ddp.sync_grads()  # all_reduce SUM, then div_ by world_size
    optim.step()
```

## Collective calls
type: task-table
span: 2
from: phases/19-capstone-projects/48-distributed-fsdp-ddp/docs/en.md, phases/19-capstone-projects/77-data-parallel-ddp/code/main.py, phases/19-capstone-projects/78-zero-parameter-sharding/code/main.py, phases/19-capstone-projects/79-pipeline-parallel/code/main.py, phases/19-capstone-projects/77-data-parallel-ddp/docs/en.md

| Tác vụ | Mã |
|---|---|
| Đặt cổng rendezvous | `os.environ["MASTER_PORT"] = str(port)` |
| Khởi động một nhóm CPU | `dist.init_process_group(backend="gloo", rank=rank, world_size=world_size)` |
| Cùng các tham số trên mọi rank | `dist.broadcast(p.data, src=0)` |
| Tổng các gradient | `dist.all_reduce(p.grad.data, op=dist.ReduceOp.SUM)` |
| Trung bình các gradient | `p.grad.data.div_(world_size)` |
| Shard gradient ZeRO-1 | `dist.reduce_scatter(local_grad, chunks, op=dist.ReduceOp.SUM)` |
| Lấy lại các tham số ZeRO-1 | `dist.all_gather(gathered, self.master_shard)` |
| Bong bóng GPipe | `bubble_fraction(num_stages, num_microbatches)` |

## Run the lessons
type: command-table
from: phases/19-capstone-projects/48-distributed-fsdp-ddp/docs/en.md, phases/19-capstone-projects/48-distributed-fsdp-ddp/code/main.py, phases/19-capstone-projects/76-collective-ops-from-scratch/docs/en.md, phases/19-capstone-projects/77-data-parallel-ddp/docs/en.md, phases/19-capstone-projects/78-zero-parameter-sharding/docs/en.md, phases/19-capstone-projects/79-pipeline-parallel/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `python3 code/main.py` | Bài 48: hai rank gloo, ghi `outputs/ddp-demo.json` |
| `--world-size 4` | Bài 48: bốn rank. Độ phân tán tham số giữ dưới 1e-3 |
| `--no-write` | Bài 48: bỏ qua tệp JSON |
| `python3 code/main.py` | Bài 76: lưới hàng đợi so với gloo, bộ đếm byte |
| `python3 code/main.py` | Bài 77: tiến trình đơn so với DDP trên 4 rank |
| `python3 code/main.py` | Bài 78: loss và bảng bộ nhớ ZeRO-1 |
| `python3 code/main.py` | Bài 79: biểu đồ Gantt và tỷ lệ phần trăm bong bóng |

## Defaults in the code
type: defaults
from: phases/19-capstone-projects/48-distributed-fsdp-ddp/code/main.py, phases/19-capstone-projects/48-distributed-fsdp-ddp/docs/en.md, phases/19-capstone-projects/76-collective-ops-from-scratch/code/main.py, phases/19-capstone-projects/76-collective-ops-from-scratch/docs/en.md, phases/19-capstone-projects/79-pipeline-parallel/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `--world-size` | 2 | Các rank Bài 48 |
| `--backend` | `gloo` | Dùng `nccl` trên các GPU |
| `--num-steps` | 6 | Các bước huấn luyện Bài 48 |
| `--batch-size` | 8 | Mỗi rank |
| `RECV_TIMEOUT_S` | 30.0 | Thời hạn nhận của lưới hàng đợi |
| Kích thước bucket DDP | 25 MB | Một allreduce mỗi bucket |
| `NUM_STAGES` | 4 | Pipeline Bài 79 |
| `NUM_MICROBATCHES` | 8 | Pipeline Bài 79 |

## Troubleshooting
type: troubleshooting
from: phases/19-capstone-projects/48-distributed-fsdp-ddp/docs/en.md, phases/19-capstone-projects/77-data-parallel-ddp/docs/en.md, phases/19-capstone-projects/79-pipeline-parallel/docs/en.md, phases/10-llms-from-scratch/05-scaling-distributed/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Các rank phân kỳ từ bước một | Mỗi rank dùng khởi tạo riêng của nó | `dist.broadcast(tensor, src=0)` khi xây dựng |
| Mọi rank thấy cùng các batch | Một seed chung để xáo trộn | `torch.manual_seed(seed + rank)` để xáo trộn |
| Allreduce deadlock | Các tham số bị bỏ qua không có gradient | `find_unused_parameters=True` |
| Tích lũy chậm | Allreduce trên mọi microbatch | Bọc các microbatch trong `no_sync()` |
| LR hỏng khi N thay đổi | SUM không có phép chia | Chia cho world_size |
| Pipeline treo trên đường truyền | Mọi giai đoạn gửi trước khi nhận | Các rank chẵn gửi trước, các rank lẻ nhận trước |
| Một giai đoạn chặn mọi chu kỳ | Các giai đoạn chia theo số tham số | Cân bằng FLOP mỗi giai đoạn |
| FSDP 70B vượt 80GB trên 8 GPU | 105 GB mỗi GPU | 16 GPU hoặc activation checkpointing |

## Q&A
type: qa
from: phases/19-capstone-projects/77-data-parallel-ddp/docs/en.md, phases/10-llms-from-scratch/05-scaling-distributed/docs/en.md, phases/19-capstone-projects/79-pipeline-parallel/docs/en.md, phases/19-capstone-projects/78-zero-parameter-sharding/docs/en.md, phases/10-llms-from-scratch/19-dualpipe-parallelism/docs/en.md

- **Tại sao trung bình mà không phải tổng?** Một LR được tinh chỉnh tại một rank sau đó hoạt động tại bốn rank.
- **Độ chính xác hỗn hợp có giảm một nửa bộ nhớ không?** Không. Nó tiết kiệm khoảng 25%.
- **Bong bóng GPipe tại M=8, N=4?** 27%. Tại M=64, N=4 nó là 4.5%.
- **GPipe hay 1F1B?** Cùng bong bóng. 1F1B giới hạn bộ nhớ activation.
- **Tại sao reduce_scatter trong ZeRO?** Mỗi rank chỉ nhận tổng shard của riêng nó.
- **ZeRO-3 có giống FSDP không?** Có. Cơ chế giống nhau.
- **DualPipe dưới 1k GPU?** Quá mức cần thiết. Các bong bóng là một tỷ phần nhỏ của chi phí.
