---
id: training-memory-checkpoints
title: Training Memory, Accumulation and Checkpoints
code: TM
subtitle: Sửa các bước NaN, giới hạn bộ nhớ, tỷ lệ tích lũy và các lần tiếp tục bị hỏng. Clip, AMP, tính lại, các checkpoint nguyên tử.
hue: 20
sources: phases/10-llms-from-scratch/34-gradient-checkpointing, phases/19-capstone-projects/45-gradient-clipping-amp, phases/19-capstone-projects/46-gradient-accumulation, phases/19-capstone-projects/47-checkpoint-save-resume, phases/19-capstone-projects/80-checkpoint-sharded-resume, phases/19-capstone-projects/81-end-to-end-distributed-train
source_hash: 0ea0fe65eca26d48
---

## Training symptoms
type: troubleshooting
from: phases/19-capstone-projects/45-gradient-clipping-amp/docs/en.md, phases/19-capstone-projects/46-gradient-accumulation/docs/en.md, phases/19-capstone-projects/47-checkpoint-save-resume/docs/en.md, phases/10-llms-from-scratch/34-gradient-checkpointing/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Loss đi thẳng đứng sau một batch | Norm gradient tăng vọt, không clip | `clip_grad_norm_` tại `max_norm = 1.0` |
| Mọi trọng số là NaN sau một bước | Tràn FP16 cho Inf, rồi NaN | `torch.amp.GradScaler` bỏ qua bước |
| Hệ số scaling không bao giờ thay đổi | Không có `scaler.update()` trên đường bỏ qua | Gọi `scaler.update()` mỗi bước |
| Clip tác động lên các gradient đã scale | Clip chạy trước unscale | Gọi `scaler.unscale_(optimizer)` trước |
| Hàng trăm lần bỏ qua mỗi epoch | Mô hình vượt phạm vi FP16 | Cảnh báo tỷ lệ bỏ qua trên 5 phần trăm |
| Bước optimizer lớn gấp 16 lần | Loss micro-batch chưa chia | Chia loss cho `accum_steps` |
| Đường cong loss tiếp tục khác | Không có trạng thái RNG trong checkpoint | Lưu đầu ra `capture_rng_state()` |
| Các activation không vừa trong bộ nhớ | Backprop giữ mọi activation | `torch.utils.checkpoint.checkpoint(fn, input)` |

## Checkpoint load failures
type: troubleshooting
from: phases/19-capstone-projects/80-checkpoint-sharded-resume/docs/en.md, phases/19-capstone-projects/80-checkpoint-sharded-resume/code/main.py, phases/19-capstone-projects/47-checkpoint-save-resume/code/main.py, phases/19-capstone-projects/47-checkpoint-save-resume/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `world_size mismatch` | Tiếp tục trên một world size khác | Tiếp tục trên cùng world size |
| `sha256 mismatch on rank` | Shard bị cắt giữa lúc flush | Ghi vào .tmp, fsync, rồi đổi tên |
| `shard file missing` | Ít file rank hơn các shard manifest | Liệt kê các shard, xác minh mỗi cái tồn tại |
| `unknown schema` | Schema payload không bắt đầu với ckpt | Phân nhánh các migration theo chuỗi schema |
| Loss thành NaN 100 bước sau tiếp tục | Shard một phần đằng sau một manifest hiện có | Ghi nguyên tử cộng sha256 khi tải |
| Đĩa đầy giữa lần chạy | Không luân phiên | `rotate_checkpoints` giữ K gần nhất |

## Safe AMP step
type: annotated-code
lang: python
from: phases/19-capstone-projects/45-gradient-clipping-amp/code/main.py, phases/19-capstone-projects/45-gradient-clipping-amp/docs/en.md

```python
optimizer.zero_grad(set_to_none=True)  # grads to None
with torch.amp.autocast(device_type="cuda"):  # FP16 forward
    loss = loss_fn(model(inputs), targets)
if not torch.isfinite(loss).all().item():  # check before backward
    return skip("non_finite_loss")  # no scaler.update here
scaler.scale(loss).backward()  # scaled backward
scaler.unscale_(optimizer)  # unscale before the clip
if has_non_finite_grad(model.parameters()):
    scaler.update()  # halves the factor
    return skip("non_finite_grad")
pre, post = clip_global_l2_norm(params, max_norm)
scaler.step(optimizer)
scaler.update()  # doubles or halves
```

## Accumulate, sync on the last
type: annotated-code
lang: python
from: phases/19-capstone-projects/46-gradient-accumulation/code/main.py, phases/19-capstone-projects/46-gradient-accumulation/docs/en.md

```python
accum_steps = len(micro_batches)
zero_grads(model)
for i, (x, y) in enumerate(micro_batches):
    is_last = i == accum_steps - 1
    if no_sync_until_last and not is_last:
        with no_sync_context(model):  # DDP skips the all-reduce
            loss = loss_scaled_for_accum(model(x), y, accum_steps, loss_fn)
            loss.backward()  # grads add into param.grad
    else:
        loss = loss_scaled_for_accum(model(x), y, accum_steps, loss_fn)
        loss.backward()  # one sync per effective step
optimizer.step()  # once per effective batch
```

## Tasks in code
type: task-table
span: 2
from: phases/19-capstone-projects/45-gradient-clipping-amp/docs/en.md, phases/19-capstone-projects/45-gradient-clipping-amp/code/main.py, phases/19-capstone-projects/46-gradient-accumulation/code/main.py, phases/10-llms-from-scratch/34-gradient-checkpointing/docs/en.md, phases/19-capstone-projects/47-checkpoint-save-resume/code/main.py, phases/19-capstone-projects/80-checkpoint-sharded-resume/code/main.py

| Tác vụ | Mã |
|---|---|
| Clip về một norm L2 toàn cục | `clip_grad_norm_(parameters, max_norm)` |
| Ghi log hệ số scaling | `scaler.get_scale()` |
| Scale một loss micro-batch | `loss_scaled_for_accum(logits, target, accum_steps, loss_fn)` |
| Tính lại một đoạn trong truyền ngược | `checkpoint(fn, input)` |
| Lưu trạng thái đầy đủ một cách nguyên tử | `save_checkpoint(model, optimizer, scheduler, state, out_path)` |
| Tải một file không đáng tin cậy | `torch.load(path, map_location="cpu", weights_only=True)` |
| Lưu và tải các shard mỗi rank | `save_sharded(per_rank_state, dest_dir, step)` |
| Tiếp tục và xác minh mọi shard | `load_sharded(src_dir, expected_world_size)` |

## Sharded atomic save
type: architecture
from: phases/19-capstone-projects/80-checkpoint-sharded-resume/docs/en.md, phases/19-capstone-projects/80-checkpoint-sharded-resume/code/main.py

```arch
node | s0 | 1,1 | rank 0 state | param and optimiser shard | gpu
node | s1 | 1,2 | rank 1 state | one file per rank | gpu
node | t0 | 2,1 | rank0.bin.tmp | write, flush, fsync | store
node | t1 | 2,2 | rank1.bin.tmp | write, flush, fsync | store
node | man | 3,1 | manifest.json.tmp | world_size, step, shards | store
node | ren | 3,2 | os.replace | shards first, manifest last | process
node | load | 4,1 | load_sharded | sha256 check per shard | process
edge | s0 | t0 |
edge | s1 | t1 |
edge | t0 | man | sha256
edge | t1 | man | sha256
edge | man | ren |
edge | ren | load | resume
```

## Save and resume mid epoch
type: flow
from: phases/19-capstone-projects/47-checkpoint-save-resume/docs/en.md, phases/19-capstone-projects/47-checkpoint-save-resume/code/main.py

1. **save_checkpoint**: đóng gói mô hình, optimizer, scheduler, các bộ đếm và RNG.
2. **atomic_save**: ghi một file tạm, rồi gọi `os.replace`.
3. **load_checkpoint**: gọi `torch.load` với `weights_only=True`.
4. **restore_rng_state**: khôi phục RNG Python, NumPy và torch.
5. **Vòng lặp huấn luyện**: tiếp tục từ `batch_in_epoch`. Diff loss dưới 1e-4.

## Run the lessons
type: command-table
from: phases/19-capstone-projects/45-gradient-clipping-amp/docs/en.md, phases/19-capstone-projects/46-gradient-accumulation/docs/en.md, phases/19-capstone-projects/46-gradient-accumulation/code/main.py, phases/19-capstone-projects/47-checkpoint-save-resume/code/main.py, phases/19-capstone-projects/80-checkpoint-sharded-resume/docs/en.md, phases/19-capstone-projects/81-end-to-end-distributed-train/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `python3 code/main.py` | Bài học 45: 20 bước, các hàng gắn thẻ STEP hoặc SKIP |
| `--num-steps 100` | Bài học 46: quét dài hơn cho đường cong |
| `--accum-grid 1,2,4,8,16` | Bài học 46: các bước tích lũy để quét |
| `--total-steps 24 --interrupt-at 10` | Bài học 47: cửa sổ demo tiếp tục |
| `python3 code/main.py` | Bài học 80: 4 shard cộng manifest, tải lại bằng nhau từng byte |
| `python3 code/main.py` | Bài học 81: 20 bước, 4 rank, RESUME VERIFIED |

## Defaults in the code
type: defaults
from: phases/19-capstone-projects/45-gradient-clipping-amp/code/main.py, phases/10-llms-from-scratch/34-gradient-checkpointing/code/main.py, phases/19-capstone-projects/80-checkpoint-sharded-resume/code/main.py, phases/19-capstone-projects/47-checkpoint-save-resume/code/main.py, phases/19-capstone-projects/81-end-to-end-distributed-train/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `DEFAULT_MAX_NORM` | 1.0 | Ngưỡng clip của `AmpTrainState` |
| `amp_dtype` trên cpu | `torch.bfloat16` | `torch.float16` trên cuda |
| `window` | 1000 | Các bước trong `rolling_skip_rate` |
| `k` | 4 | Các lớp mỗi đoạn checkpoint |
| `attention_fraction` | 0.15 | Tỷ phần tính lại, chế độ chọn lọc |
| `keep_last` | 5 | Các checkpoint mà `rotate_checkpoints` giữ |
| `CHECKPOINT_SCHEMA` | ckpt.v1 | Chuỗi schema trong payload |
| `CHECKPOINT_STEP` | 10 | Bước lưu shard của bài học 81 |

## Memory and cost numbers
type: concepts
from: phases/10-llms-from-scratch/34-gradient-checkpointing/docs/en.md, phases/19-capstone-projects/46-gradient-accumulation/docs/en.md, phases/19-capstone-projects/81-end-to-end-distributed-train/docs/en.md

- **Các activation mỗi lớp**: khoảng `12 * B * L * d` số thực.
- **d=8192, L=8192, B=1**: khoảng 1.6 GB mỗi lớp trong BF16. 64 lớp là khoảng 103 GB.
- **Checkpointing đầy đủ**: thêm khoảng 33% FLOP. Một bước là 4 đơn vị, không phải 3.
- **Checkpointing chọn lọc**: chỉ tính lại attention. Chi phí phụ trội khoảng 5%.
- **Quy tắc sqrt(L)**: một checkpoint mỗi sqrt(L) lớp. 8 checkpoint cho L=64.
- **Batch hiệu dụng**: `micro_batch * accum_steps`, nhân world size song song dữ liệu.
- **Bộ nhớ optimizer ZeRO-1**: 12P/N byte mỗi rank.

## Q&A
type: qa
from: phases/19-capstone-projects/45-gradient-clipping-amp/docs/en.md, phases/19-capstone-projects/46-gradient-accumulation/docs/en.md, phases/19-capstone-projects/47-checkpoint-save-resume/docs/en.md, phases/19-capstone-projects/80-checkpoint-sharded-resume/docs/en.md, phases/10-llms-from-scratch/34-gradient-checkpointing/docs/en.md

- **Tại sao GradScaler CPU không làm gì?** Autocast CPU sử dụng BF16. Nó không cần loss scaling.
- **Khi nào hệ số thay đổi?** Nó tăng gấp đôi sau các đoạn sạch. Nó giảm một nửa trên mỗi lần bỏ qua.
- **Tích lũy có tiết kiệm thời gian không?** Không. Tăng gấp đôi `accum_steps` và thời gian thực mỗi bước tăng gấp đôi.
- **Tại sao `weights_only=True`?** Một file `.pt` là một pickle. Unpickling chạy mã. Sử dụng torch 2.6 hoặc mới hơn.
- **Tại sao một file mỗi rank?** Băng thông ghi mở rộng. 4 giờ trên một rank là 4 phút trên 64.

## Tips
type: tips
from: phases/19-capstone-projects/45-gradient-clipping-amp/docs/en.md, phases/19-capstone-projects/47-checkpoint-save-resume/docs/en.md, phases/19-capstone-projects/81-end-to-end-distributed-train/docs/en.md

- Khớp thiết bị autocast với thiết bị optimizer.
- Ném `ValueError`, không assert. `python -O` loại bỏ các assert.
- Trên một bước nhảy loss trên 2x, rollback về checkpoint trước.
