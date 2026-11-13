---
id: miles-rl
title: RL Post-Training with Miles
code: PM
subtitle: Chạy GRPO trên một GPU, theo dõi lượt chạy, dừng một engine đã chết và khắc phục các lỗi thường gặp.
hue: 205
sources: manuals/miles-101
source_hash: b3fd372636af8146
---

## Run layout on one GPU
type: architecture
from: manuals/miles-101/front.md, manuals/miles-101/capture/gpu/miles_grpo.py, manuals/miles-101/capture/gpu/watchdog.sh, manuals/miles-101/capture/gpu/heat-guard.sh

```arch
node | host | 1,1 | Host | docker run | client
node | box | 2,1 | Container | radixark/miles | process
node | eng | 3,1 | Rollout engine | SGLang, mem 0.4 | gpu
node | trn | 4,1 | Trainer | FSDP on one GPU | gpu
node | guard | 1,2 | Heat guard | pause at 84 C | process
node | wd | 2,2 | Watchdog | 10 checks | queue
node | launch | 3,2 | Launcher | execute_train | process
node | log | 4,2 | Run log | step lines | store
edge | host | box | run
edge | box | eng | rollout
edge | eng | trn | samples
edge | trn | log | lines
edge | wd | box | stop
edge | guard | host | pause
edge | launch | eng | start
```

## One GRPO step
type: flow
from: manuals/miles-101/capture/gpu/miles_grpo.py, manuals/miles-101/capture/gpu/watchdog.sh

1. **Rollout**: engine viết 8 câu trả lời cho mỗi trong 32 prompt.
2. **Phần thưởng**: `--rm-type math` chấm điểm từng câu trả lời.
3. **Huấn luyện**: một cập nhật trên 256 mẫu.
4. **Theo dõi**: watchdog đếm các lỗi 503 mỗi 30 giây.

## First run, four commands
type: annotated-code
lang: bash
from: manuals/miles-101/front.md

```bash
docker pull radixark/miles:latest                 # the tag moves, so record the digest
mkdir -p ~/miles-lab/runs ~/.cache/huggingface    # lab folder and model cache
docker run --rm --name miles-plain --gpus all     # start the container with the GPUs
grep -o "'rollout/raw_reward': [0-9.]*" runs/plain.log   # reward of each step
```

## Run and check a step
type: task-table
from: manuals/miles-101/front.md, manuals/miles-101/capture/gpu/miles_grpo.py

| Tác vụ | Mã |
|---|---|
| Kéo image | `docker pull radixark/miles:latest` |
| Tạo thư mục thực hành | `mkdir -p ~/miles-lab/runs ~/.cache/huggingface` |
| Bắt đầu một lượt chạy | `docker run --rm --name miles-plain --gpus all` |
| Đọc phần thưởng | `grep -o "'rollout/raw_reward': [0-9.]*" runs/plain.log` |
| Đặt số bước | `-e MILES_NUM_ROLLOUT=<steps>` |
| Đặt tên lượt chạy | `-e MILES_RUN=<name>` |
| Cố định seed | `-e MILES_SEED=<seed>` |
| Thêm các cờ Miles | `-e MILES_EXTRA_ARGS="<flags>"` |

## Stop and guard
type: command-table
from: manuals/miles-101/capture/gpu/watchdog.sh, manuals/miles-101/capture/gpu/heat-guard.sh

| Lệnh | Chức năng |
|---|---|
| `docker stop "$name"` | Watchdog dừng lượt chạy sau khi đạt số strike. |
| `docker pause "$c"` | Bộ bảo vệ nhiệt tạm dừng container ở 84 C. |

## Defaults that matter
type: defaults
from: manuals/miles-101/capture/gpu/miles_grpo.py, manuals/miles-101/capture/gpu/watchdog.sh

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `MILES_NUM_ROLLOUT` | 12 | Các bước trong một lượt chạy |
| `MILES_MODEL` | Qwen3-0.6B | Mô hình mà launcher tải xuống |
| `--rollout-batch-size` | 32 | Các prompt mỗi bước |
| `--n-samples-per-prompt` | 8 | Các câu trả lời mỗi prompt |
| `--sglang-mem-fraction-static` | 0.4 | Phần bộ nhớ GPU của engine |
| `--update-weight-buffer-size` | 536870912 | Kích thước bucket theo byte |
| Giới hạn watchdog | 100 | Các lỗi trong 60 giây được tính thành một strike |
| Các phép kiểm tra watchdog | 10 | Các strike liên tiếp trước khi dừng |

## Signals in the scripts
type: concepts
from: manuals/miles-101/capture/gpu/heat-guard.sh, manuals/miles-101/capture/gpu/watchdog.sh

- **Bộ bảo vệ nhiệt**: tạm dừng container khi GPU đạt 84 C.
- **Quy tắc tiếp tục**: bộ bảo vệ tiếp tục ở 74 C hoặc thấp hơn sau 45 giây, hoặc sau tối đa 120 giây.
- **Strike**: một phép kiểm tra đếm hơn 100 dòng `503 Service Unavailable`.
- **Các lỗi**: các dòng 503 được đếm trong 60 giây cuối của nhật ký container.
- **Tệp hoàn tất**: bộ bảo vệ dừng khi `queue2.done` tồn tại.

## Fix the common failures
type: troubleshooting
from: manuals/miles-101/capture/gpu/watchdog.sh, manuals/miles-101/capture/gpu/heat-guard.sh, manuals/miles-101/capture/gpu/miles_grpo.py

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Watchdog thoát với mã 2 | Docker ps thất bại, nên watchdog không thể thấy lượt chạy | Khởi động Docker, rồi khởi động lại watchdog |
| Watchdog in docker logs failed | Một phép kiểm tra không thể đọc các nhật ký | Phép kiểm tra không được tính. Xác nhận tên container |
| Lượt chạy tiếp tục với các lỗi 503 | Engine rollout chết và trình huấn luyện tiếp tục gửi yêu cầu | Watchdog dừng nó sau 10 strike. Đọc các dòng engine phía trên 503 đầu tiên |
| Bộ bảo vệ nhiệt không bao giờ tạm dừng | Image container không phải radixark/miles:latest | Bắt đầu lượt chạy với radixark/miles:latest |
| Bộ bảo vệ nhiệt thoát ngay | Tệp hoàn tất tồn tại từ một phiên trước | Loại queue2.done nếu không có hàng đợi nào dùng nó |
| Container vẫn bị tạm dừng | Bộ bảo vệ dừng trong khi nó giữ một lần tạm dừng | Bộ bảo vệ tiếp tục container khi thoát. Khởi động lại bộ bảo vệ |
| Bộ bảo vệ nhiệt không tiếp tục | GPU giữ trên 74 C | Nó tiếp tục sau tối đa 120 giây. Kiểm tra nhiệt độ GPU |
| Bắt đầu thất bại với một lỗi bộ nhớ | Phần bộ nhớ engine quá cao cho GPU | Hạ `--sglang-mem-fraction-static` |

## Questions
type: qa
from: manuals/miles-101/capture/gpu/watchdog.sh, manuals/miles-101/capture/gpu/heat-guard.sh

- **Tại sao giới hạn là 100?** Đó là số lỗi mặc định mỗi 60 giây. Các lỗi trên mức đó được tính thành một strike.
- **Tại sao 10 phép kiểm tra?** Mười strike liên tiếp dừng lượt chạy.
- **Tại sao 30 giây?** Mỗi phép kiểm tra watchdog chờ 30 giây.
- **Tại sao bộ bảo vệ chờ trước khi tiếp tục?** Nó tiếp tục ở 74 C sau 45 giây, hoặc sau tối đa 120 giây.

## Tips
type: tips
from: manuals/miles-101/capture/gpu/miles_grpo.py, manuals/miles-101/capture/gpu/watchdog.sh, manuals/miles-101/capture/gpu/heat-guard.sh

- Cấp cho mỗi lượt chạy một tên `MILES_RUN` duy nhất.
- Giữ 32 prompt nhân 8 câu trả lời bằng batch toàn cục 256.
- Đặt `MILES_SEED` cho các lượt chạy lặp lại.
- Khởi động watchdog với cùng tên container như lượt chạy.
- Loại `queue2.done` trước khi bạn khởi động bộ bảo vệ, nếu không có hàng đợi nào dùng nó.
