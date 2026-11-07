# Evidence: cheatsheets/distributed-training.md

Abbreviations: P10 = phases/10-llms-from-scratch, P19 = phases/19-capstone-projects. L05 = P10/05-scaling-distributed, L19 = P10/19-dualpipe-parallelism, L48 = P19/48-distributed-fsdp-ddp, L76 = P19/76-collective-ops-from-scratch, L77 = P19/77-data-parallel-ddp, L78 = P19/78-zero-parameter-sharding, L79 = P19/79-pipeline-parallel. d = docs/en.md, c = code/main.py.

## Four strategies side by side (comparison)
- Phân chia: batch L05/d:50, tham số gradient bộ tối ưu hóa L05/d:106, các lớp L05/d:96, ma trận trọng số L05/d:84,86
- Bộ nhớ mỗi GPU: bản sao đầy đủ, không giảm L05/d:54. 1/N L05/d:106. các lớp mỗi GPU L05/d:96. lát cắt của mỗi lớp L05/d:215
- Lưu lượng: all-reduce L05/d:279. all-gather và reduce-scatter L05/d:108,144. các activation tại ranh giới L05/d:98. all-reduce sau mỗi matmul L05/d:90
- Liên kết: chồng lấp với tính toán L05/d:52. nhiều hơn DP thông thường L05/d:121. giữa các node L05/d:98. NVLink L05/d:90
- Chi phí chính: bộ nhớ L05/d:54. gather mỗi lượt lan truyền xuôi L48/d:71. các bong bóng L05/d:100. độ trễ L05/d:90

## Use each one when (concepts)
- DDP: L48/d:19
- FSDP: L48/d:19
- ZeRO-1 mặc định, cùng băng thông, tiết kiệm tuyến tính: L78/d:95
- ZeRO-2 hoặc ZeRO-3 khi bộ nhớ shard tham số là một vấn đề: L78/d:95
- Song song tensor bên trong một node, các liên kết nhanh: L05/d:90, 207
- Pipeline giữa các node, băng thông thấp: L05/d:98, 208
- DualPipe MoE nặng EP ở quy mô nhiều nghìn GPU: L19/d:97, 103
- DualPipeV dense hoặc nhẹ EP, một bản sao: L19/d:94, 97

## ZeRO stages (comparison)
- Hàng được chia shard, không có gì đến các tham số: L78/d:40-43
- Hàng bộ nhớ mỗi rank: L78/d:40-43
- Hàng giao tiếp mỗi bước: L78/d:40-43
- Hàng tiết kiệm, ~4x, ~8x, ~Nx: L05/d:173-175
- Hàng tên PyTorch FSDP, SHARD_GRAD_OP là ZeRO-2, FULL_SHARD là ZeRO-3: L78/d:102

## Memory numbers (concepts)
- Adam 70B x 4 byte x 2 = 560GB: L05/d:44
- 16P byte thông thường: L78/d:58
- 4P + 12P/N, N=8 5.5P 65%: L78/d:58, 60
- FSDP 70B 8 GPU 105 GB, không vừa 80GB: L05/d:117, 119
- 7B 112 GB xuống 84 GB, bộ tối ưu hóa FP32: L05/d:197-198, 200
- per_gpu_batch_size x N: L05/d:56

## Pipeline schedules (comparison)
- Hàng các bản sao tham số: L19/d:94
- Hàng bong bóng so với các micro-batch: L19/d:95
- Hàng chồng lấp: L19/d:96
- các hàm mô phỏng bubble_1f1b, bubble_zero_bubble, bubble_dualpipe, bubble_dualpipev: L19/c:27, 38, 48, 57

## Collectives (comparison)
- Hàng byte mỗi rank: L76/d:43-47
- Hàng số bước: L76/d:43-47
- Hàng dùng khi: L76/d:43-47
- Hàng kích thước thông điệp, ring trên ~1 MB, tree dưới: L76/d:88

## Ring allreduce on a queue mesh (architecture, 4 nodes, 4 edges)
- rank 0 và hàng đợi 0 đến 1: L76/d:27
- rank 1 và hàng đợi 1 đến 2: L76/d:28-29
- rank 2 và hàng đợi 2 đến 3: L76/d:30-31
- rank 3 và hàng đợi 3 đến 0: L76/d:32-34
- mỗi rank sở hữu chỉ số chunk bằng rank của nó: L76/d:39
- mã ring: L76/c:87-117

## DDP worker loop (annotated-code)
- init_process_group gloo, init_method tệp, rank, world_size: L77/c:102-107
- torch.manual_seed(SEED): L77/c:108
- DistributedDataParallel broadcast các tham số: L77/c:110, 67-74
- offset lát cắt riêng: L77/c:117
- zero_grad, backward, sync_grads, step: L77/c:120, 123-125
- sync_grads all_reduce SUM rồi div_: L77/c:80-81

## Collective calls (task-table, 8)
- MASTER_PORT: L48/d:89
- init_process_group gloo: L48/d:90
- dist.broadcast(p.data, src=0): L77/c:74
- dist.all_reduce SUM: L77/c:80
- p.grad.data.div_(world_size): L48/d:107
- dist.reduce_scatter: L78/c:146
- dist.all_gather: L78/c:157
- bubble_fraction: L79/c:37

## Run the lessons (command-table, 7)
- lượt chạy bài 48, hai rank, ddp-demo.json: L48/d:123, 126
- --world-size 4 và độ phân tán 1e-3: L48/d:142
- --no-write: L48/c:384
- đầu ra bài 76: L76/d:75, 78
- đầu ra bài 77: L77/d:78, 81
- đầu ra bài 78: L78/d:82, 85
- đầu ra bài 79: L79/d:67, 70

## Defaults in the code (defaults, 8)
- --world-size 2: L48/c:379
- --backend gloo: L48/c:380
- --num-steps 6: L48/c:381
- --batch-size 8: L48/c:382
- nccl trên các GPU: L48/d:23
- RECV_TIMEOUT_S = 30.0: L76/c:29
- bucket DDP mặc định 25 MB: L76/d:94
- NUM_STAGES = 4: L79/c:27
- NUM_MICROBATCHES = 8: L79/c:28

## Troubleshooting (troubleshooting, 8)
- phân kỳ khi không có broadcast: L48/d:97
- seed chung, seed + rank: L77/d:60
- deadlock, find_unused_parameters=True: L77/d:87
- no_sync cho tích lũy: L77/d:91
- SUM không có phép chia tinh chỉnh lại LR: L77/d:52
- deadlock gửi-nhận pipeline, các rank chẵn và lẻ: L79/d:80
- cân bằng FLOP mỗi giai đoạn: L79/d:45
- 105 GB, 16 GPU hoặc activation checkpointing: L05/d:119

## Q&A (qa, 7)
- trung bình không phải tổng: L77/d:52
- độ chính xác hỗn hợp 25%: L05/d:453
- 27% tại M=8 N=4, 4.5% tại M=64: L79/d:21
- 1F1B cùng bong bóng, bộ nhớ activation được giới hạn: L79/d:41, 110
- reduce_scatter phân phối shard riêng: L78/d:64
- ZeRO-3 bằng FSDP: L05/d:177
- DualPipe quá mức cần thiết dưới 1k GPU: L19/d:103
