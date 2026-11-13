# Evidence: cheatsheets/training-memory-checkpoints.md

Abbreviations: L34 = phases/10-llms-from-scratch/34-gradient-checkpointing, L45 = phases/19-capstone-projects/45-gradient-clipping-amp, L46 = phases/19-capstone-projects/46-gradient-accumulation, L47 = phases/19-capstone-projects/47-checkpoint-save-resume, L80 = phases/19-capstone-projects/80-checkpoint-sharded-resume, L81 = phases/19-capstone-projects/81-end-to-end-distributed-train, d = docs/en.md, c = code/main.py.

## Training symptoms (troubleshooting, 8)
- Loss thẳng đứng sau một batch, clip tại norm 1.0, `max_norm = 1.0`: L45/d:19, L45/d:89. `clip_grad_norm_`: L45/d:45
- Tràn FP16 cho Inf rồi các trọng số NaN, GradScaler bỏ qua bước: L45/d:21, L45/d:49
- Hệ số scaling không bao giờ thay đổi, quên `update()` trên đường bỏ qua, chạy mỗi bước: L45/d:93
- Clip trước unscale tác động lên các gradient đã scale, thứ tự `scaler.unscale_(optimizer)` rồi clip: L45/d:23
- Hàng trăm lần bỏ qua mỗi epoch, cảnh báo trên 5 phần trăm: L45/d:87
- Bước optimizer lớn gấp 16 lần, chia loss cho `accum_steps`: L46/d:21, L46/d:38
- Đường cong loss tiếp tục khác khi không có trạng thái RNG, `capture_rng_state`: L47/d:21, L47/d:93
- Backprop giữ mọi activation, `torch.utils.checkpoint.checkpoint(fn, input)`: L34/d:12, L34/d:97

## Checkpoint load failures (troubleshooting, 6)
- `world_size mismatch` khi world-size thay đổi, thất bại rõ ràng: L80/c:166-169, L80/d:61
- `sha256 mismatch on rank`, ghi một phần, tmp rồi fsync rồi đổi tên: L80/c:199-203, L80/d:55, L80/d:63
- `shard file missing`, ít file rank hơn shard, xác minh mỗi cái tồn tại: L80/c:196-197, L80/d:62
- `unknown schema`, schema phải bắt đầu với ckpt, các migration phân nhánh theo schema: L47/c:202-203, L47/d:128
- NaN 100 bước sau tiếp tục từ shard một phần với manifest hiện có: L80/d:55, L80/d:65
- Đĩa đầy giữa lần chạy khi không luân phiên, giữ K cuối, `rotate_checkpoints`: L80/d:100, L80/c:212-213

## Safe AMP step (annotated-code, 13 lines)
- `zero_grad(set_to_none=True)`: L45/c:207, L45/d:101
- `torch.amp.autocast(device_type="cuda")`: L45/d:99, L45/c:209
- kiểm tra tính hữu hạn của loss trước truyền ngược: L45/c:213, L45/d:55
- non_finite_loss bỏ qua không có scaler.update: L45/c:214-221
- `scaler.scale(loss).backward()`: L45/c:224. `scaler.unscale_`: L45/c:227
- `has_non_finite_grad`, update giảm một nửa, non_finite_grad: L45/c:229-239, L45/d:93
- `clip_global_l2_norm`: L45/c:255. `scaler.step`, `scaler.update`: L45/c:257-258. tăng gấp đôi hoặc giảm một nửa: L45/d:38

## Accumulate, sync on the last (annotated-code, 12 lines)
- accum_steps, zero_grads, enumerate, is_last: L46/c:109-113
- no_sync_until_last, no_sync_context bỏ qua all-reduce: L46/c:114-118, L46/c:141-147, L46/d:41
- loss_scaled_for_accum và truyền ngược trên micro-batch cuối: L46/c:120-122. các gradient cộng vào param.grad: L46/d:38
- optimizer.step một lần mỗi batch hiệu dụng: L46/c:126, L46/d:39

## Tasks in code (task-table, 8)
- `clip_grad_norm_(parameters, max_norm)`: L45/d:45
- `scaler.get_scale()`: L45/d:59
- `loss_scaled_for_accum(logits, target, accum_steps, loss_fn)`: L46/c:91
- `checkpoint(fn, input)`: L34/d:97
- `save_checkpoint(model, optimizer, scheduler, state, out_path)`: L47/c:165-170
- `torch.load(path, map_location="cpu", weights_only=True)`: L47/c:201
- `save_sharded(per_rank_state, dest_dir, step)`: L80/c:105
- `load_sharded(src_dir, expected_world_size)`: L80/c:159

## Sharded atomic save (architecture, 7 nodes, 6 edges)
- trạng thái rank 0, shard tham số và optimizer: L80/d:21, L80/d:27
- trạng thái rank 1, một file mỗi rank: L80/d:28-30
- rank0.bin.tmp, ghi, flush, fsync: L80/d:27, L80/c:123-128
- rank1.bin.tmp, ghi, flush, fsync: L80/d:28, L80/c:123-128
- manifest.json.tmp với world_size, step, shards: L80/d:31, L80/d:38-48, L80/c:140-148
- os.replace các shard trước, manifest cuối: L80/c:151-154, L80/d:32
- load_sharded sha256 mỗi shard: L80/c:159, L80/c:198-203
- sha256 mỗi shard được ghi trong manifest: L80/c:121, L80/d:51

## Save and resume mid epoch (flow, 5)
1. save_checkpoint đóng gói mô hình, optimizer, scheduler, các bộ đếm, RNG: L47/c:174-188, L47/d:101
2. atomic_save file tạm rồi os.replace: L47/c:110-122, L47/d:97
3. load_checkpoint torch.load weights_only=True: L47/c:201, L47/d:103
4. restore_rng_state Python, NumPy, torch: L47/c:89-101
5. tiếp tục từ batch_in_epoch, diff dưới 1e-4: L47/d:81, L47/d:119

## Run the lessons (command-table, 6)
- Bài học 45 `python3 code/main.py`, 20 bước, STEP hoặc SKIP: L45/d:73, L45/d:78-81
- Bài học 46 `--num-steps 100`: L46/d:129, L46/c:315
- Bài học 46 `--accum-grid 1,2,4,8,16`: L46/c:314
- Bài học 47 `--total-steps 24 --interrupt-at 10`: L47/c:451-452
- Bài học 80 4 file shard cộng manifest, bằng nhau từng byte: L80/d:87-90
- Bài học 81 20 bước, 4 rank, RESUME VERIFIED: L81/d:3, L81/d:75-78

## Defaults in the code (defaults, 8)
- DEFAULT_MAX_NORM 1.0, được AmpTrainState sử dụng: L45/c:34, L45/c:144
- amp_dtype torch.bfloat16 trên cpu, torch.float16 trên cuda: L45/c:164
- window 1000 trong rolling_skip_rate: L45/c:306
- k 4: L34/c:49
- attention_fraction 0.15, chọn lọc: L34/c:76-79
- keep_last 5 trong rotate_checkpoints: L80/c:212
- CHECKPOINT_SCHEMA ckpt.v1: L47/c:34
- CHECKPOINT_STEP 10: L81/c:37

## Memory and cost numbers (concepts, 7)
- `12 * B * L * d` số thực mỗi lớp: L34/d:12
- d=8192, L=8192, B=1: 1.6 GB/lớp BF16, 64 lớp 103 GB: L34/d:14
- Checkpointing đầy đủ 33%, 4 đơn vị so với 3: L34/d:38, L34/d:69
- Chọn lọc chi phí phụ trội 5%, chỉ attention: L34/d:46, L34/d:72-76
- quy tắc sqrt(L), 8 checkpoint cho L=64: L34/d:40
- Batch hiệu dụng micro_batch * accum_steps, nhân world size: L46/d:12, L46/d:141
- ZeRO-1 12P/N byte mỗi rank: L81/d:21

## Q&A (qa, 5)
- Stub GradScaler CPU, BF16 không cần loss scaling: L45/d:51
- Hệ số tăng gấp đôi sau các đoạn sạch, giảm một nửa khi bỏ qua: L45/d:123
- Tăng gấp đôi accum_steps tăng gấp đôi thời gian thực mỗi bước: L46/d:76
- weights_only=True, .pt là một pickle, torch 2.6 hoặc mới hơn: L47/d:103
- Các file mỗi rank, 4 giờ trên một rank, 4 phút trên 64: L80/d:21

## Tips (tips, 3)
- Thiết bị autocast khớp thiết bị optimizer: L45/d:99
- ValueError không assert, python -O loại bỏ các assert: L47/d:103
- Loss nhảy hơn 2x, rollback về checkpoint trước: L81/d:86
