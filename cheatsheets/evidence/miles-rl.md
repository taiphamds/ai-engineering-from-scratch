# Evidence: cheatsheets/miles-rl.md

Abbreviations: F = manuals/miles-101, G = manuals/miles-101/capture/gpu.

## Run layout on one GPU (architecture, 15)
- Host docker run: F/front.md:13
- Container radixark/miles: F/front.md:13
- Engine rollout SGLang, mem 0.4: G/miles_grpo.py:41
- Trình huấn luyện FSDP trên một GPU: G/miles_grpo.py:42
- Bộ bảo vệ nhiệt tạm dừng ở 84 C: G/heat-guard.sh:24
- Watchdog 10 phép kiểm tra: G/watchdog.sh:4
- Launcher chạy job: G/miles_grpo.py:56
- Các dòng bước trong nhật ký lượt chạy: F/front.md:14
- Cạnh run: F/front.md:13
- Cạnh rollout: G/miles_grpo.py:41
- Cạnh samples: G/miles_grpo.py:56
- Cạnh lines: F/front.md:14
- Cạnh stop: G/watchdog.sh:33
- Cạnh pause: G/heat-guard.sh:24
- Cạnh start: G/miles_grpo.py:56

## One GRPO step (flow, 4)
- Rollout 8 câu trả lời cho 32 prompt: G/miles_grpo.py:35
- Phần thưởng math: G/miles_grpo.py:34
- Huấn luyện trên 256 mẫu: G/miles_grpo.py:36
- Theo dõi các lỗi 503 mỗi 30 giây: G/watchdog.sh:22, 36

## First run, four commands (annotated-code, 4)
- docker pull radixark/miles:latest: F/front.md:10
- mkdir thư mục thực hành và cache: F/front.md:11
- docker run với các GPU: F/front.md:13
- grep raw_reward mỗi bước: F/front.md:14

## Run and check a step (task-table, 8)
- Kéo image: F/front.md:10
- Tạo thư mục thực hành: F/front.md:11
- Bắt đầu một lượt chạy: F/front.md:13
- Đọc phần thưởng: F/front.md:14
- MILES_NUM_ROLLOUT: G/miles_grpo.py:13
- MILES_RUN: G/miles_grpo.py:14
- MILES_SEED: G/miles_grpo.py:17
- MILES_EXTRA_ARGS: G/miles_grpo.py:47

## Stop and guard (command-table, 2)
- docker stop "$name": G/watchdog.sh:33
- docker pause "$c": G/heat-guard.sh:24

## Defaults that matter (defaults, 8)
- MILES_NUM_ROLLOUT 12: G/miles_grpo.py:13
- MILES_MODEL Qwen3-0.6B: G/miles_grpo.py:11
- rollout-batch-size 32: G/miles_grpo.py:35
- n-samples-per-prompt 8: G/miles_grpo.py:35
- tỷ phần bộ nhớ 0.4: G/miles_grpo.py:41
- update-weight-buffer-size 536870912: G/miles_grpo.py:41
- Giới hạn watchdog 100: G/watchdog.sh:3
- Các phép kiểm tra watchdog 10: G/watchdog.sh:4

## Signals in the scripts (concepts, 5)
- Bộ bảo vệ nhiệt tạm dừng ở 84 C: G/heat-guard.sh:24
- Quy tắc tiếp tục 74 C, 45 giây, 120 giây: G/heat-guard.sh:19
- Strike khi hơn giới hạn: G/watchdog.sh:31
- Các lỗi được đếm dưới dạng các dòng 503: G/watchdog.sh:22
- Đường dẫn tệp hoàn tất: G/heat-guard.sh:3

## Fix the common failures (troubleshooting, 8)
- Watchdog thoát với mã 2 khi docker ps thất bại: G/watchdog.sh:18
- Watchdog docker logs failed, phép kiểm tra không được tính: G/watchdog.sh:29
- Các lỗi tiếp tục được đếm, watchdog dừng lượt chạy: G/watchdog.sh:22, 31, 33
- Bộ bảo vệ nhiệt không bao giờ tạm dừng, bộ lọc container: G/heat-guard.sh:23
- Bộ bảo vệ nhiệt thoát ngay, tệp hoàn tất: G/heat-guard.sh:3, 14
- Bộ bảo vệ nhiệt không tiếp tục, quy tắc 74 C: G/heat-guard.sh:19
- Container vẫn bị tạm dừng, giải phóng khi thoát: G/heat-guard.sh:7-12
- Lỗi bộ nhớ, tỷ phần bộ nhớ 0.4: G/miles_grpo.py:41

## Questions (qa, 4)
- Giới hạn 100 mặc định: G/watchdog.sh:3
- 10 phép kiểm tra mặc định: G/watchdog.sh:4
- Chờ 30 giây: G/watchdog.sh:36
- Bộ bảo vệ tiếp tục sau 45 giây hoặc 120 giây: G/heat-guard.sh:19

## Tips (tips, 5)
- Tên MILES_RUN duy nhất: G/miles_grpo.py:14
- 32 nhân 8 bằng batch toàn cục 256: G/miles_grpo.py:35, 36
- MILES_SEED cho các lượt chạy lặp lại: G/miles_grpo.py:17
- Cùng tên container cho watchdog: G/watchdog.sh:2
- Tệp hoàn tất queue2.done: G/heat-guard.sh:3, 14
