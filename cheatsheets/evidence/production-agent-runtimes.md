# Evidence: cheatsheets/production-agent-runtimes.md

Abbreviations: L29 = phases/14-agent-engineering/29-production-runtimes, L12 = phases/15-autonomous-systems/12-durable-execution, L22 = phases/16-multi-agent-and-swarms/22-production-scaling-queues-checkpoints, DJ = projects/durable-agent-jobs, CA = projects/cloud-agent-with-aws-strands. d = docs/en.md, c = code/main.py.

## Pick the runtime shape (concepts, 8)
- Yêu cầu-phản hồi, HTTP đồng bộ, người dùng chờ, <30s: L29/d:25-26, 130
- Streaming, SSE hoặc WebSocket, độ trễ token đầu tiên, độ trễ đuôi: L29/d:32, 35
- Thực thi bền vững, được checkpoint sau mỗi bước, tự động tiếp tục: L29/d:39
- Dựa trên hàng đợi, producer / pool worker / DLQ, độ sâu hàng đợi, kích thước DLQ: L29/d:49, 133
- Hướng sự kiện, đăng ký các trigger, độ trễ từ sự kiện đến bắt đầu: L29/d:53, 56
- Theo lịch, dạng cron, kết hợp với thực thi bền vững: L29/d:60-61
- Workflow điều phối tất định, activity là một đơn vị được ghi log (lần gọi LLM, lần gọi công cụ): L12/d:25-26, 101-102
- Hiệu dụng đúng một lần = giao ít nhất một lần + consumer idempotent: L22/d:96

## Durable job store (architecture, 6 nodes, 5 edges)
- enqueue --store DIR --input FILE: DJ/API.md:7
- ledger.lock, jobs.json, inputs/<id>.json, effects/<id>.json, bất biến: DJ/API.md:16
- Các trường Job ID, State, Version: DJ/API.md:16
- đọc-sửa-ghi dưới cùng một advisory lock: DJ/API.md:18
- worker ClaimNext, nhận rồi thực thi: DJ/API.md:18
- xuất bản biên nhận trong effects: DJ/API.md:16, 20
- các pha worker claim, effect, complete: DJ/README.md:3

## Job lifecycle in the stages (flow, 7)
1. NewJob regex ^[a-z][a-z0-9-]{0,63}$, State queued, phiên bản không: DJ/solution/stage1.go:6, 9
2. ClaimJob phiên bản dự kiến và queued, nếu không ErrConflict: DJ/solution/stage2.go:6-7
3. Attempts >= maxAttempts cho ErrLimit: DJ/solution/stage2.go:12-13
4. Version++, Attempts++, LeaseUntil = now + ttl, State running: DJ/solution/stage2.go:15-18
5. Finish cần phiên bản, running, now < LeaseUntil (nếu không xung đột), đặt completed: DJ/solution/stage3.go:4-7
6. Reclaim khi running và now >= LeaseUntil, queued, Version++: DJ/solution/stage3.go:12-18
7. Save: ValidateJobs, CreateTemp, f.Sync(), os.Rename, giới hạn 4*1024*1024: DJ/solution/stage4.go:28, 35-38, 45, 54

## Durable jobs CLI (command-table, 8)
- go build -o /tmp/durable-jobs . trong solution: DJ/README.md:30-31
- enqueue --store --input, enqueue lặp lại giống hệt là an toàn: DJ/README.md:33, 38
- worker --store --max-jobs 100: DJ/README.md:34
- status --store, các công việc, các effect có sẵn và phạm vi: DJ/README.md:35, DJ/API.md:9
- --crash-after effect thoát 86, biên nhận đã tồn tại: DJ/README.md:45, 51
- --crash-after claim, khôi phục trước khi một đầu ra tồn tại: DJ/README.md:51
- --now-ms 111 --lease-ms 10, đồng hồ logic: DJ/README.md:47, 53
- go run . demo, tự động hóa chuỗi effect-sự cố: DJ/README.md:51

## Run the demos (task-table, 5)
- python3 code/main.py: L29/d:100
- --all --solution --strict: DJ/README.md:65, CA/README.md:31
- python3 cli.py samples/input.json: CA/README.md:33
- --mode aws, adapter AWS CLI chủ động chọn: CA/README.md:46
- strands-agents==1.57.1: CA/README.md:66, CA/requirements-framework.txt:1

## Activity replay from an event log (annotated-code, 10 lines)
- @activity("call_llm") và thân call_llm: L12/c:77-80
- hit = log.lookup(name, args), trả về hit["result"]: L12/c:55-58
- log.append started, result = fn(*args), log.append done: L12/c:59-62
- lookup khớp name, args và status done: L12/c:42-45

## Checkpoint per super-step (annotated-code, 8 lines)
- CheckpointStore(db_path), bảng SQLite checkpoints: L22/c:22-26, 163
- store.write(thread_id, super_step, dict(state)): L22/c:34, 67
- latest sử dụng ORDER BY super_step DESC: L22/c:41-43
- restored = store.latest(thread_id), super_step += 1: L22/c:54-57
- run_agent_with_checkpoint(store, "t-1", crash_at=3, goal=5), tiếp tục goal=5: L22/c:167, 176
- asyncio.gather trên sim_llm_call_async: L22/c:126

## Scoped cloud reader contract (annotated-code, 9 lines)
- ALLOWED = {"inventory.list", "metrics.read", "logs.read"}: CA/solution/plan.py:8
- validate_plan một đến mười hành động, chỉ đọc, trong phạm vi: CA/solution/plan.py:11-21
- execute(plan, provider, max_steps=5, max_chars=4000), budget_exhausted: CA/solution/executor.py:11, 18, 22
- request_key sha256 của JSON [operation, resource]: CA/solution/retry.py:12-15
- cached_read(..., retries=2), cache hit attempts 0, chỉ thử lại TimeoutError: CA/solution/retry.py:18-29
- run(payload, provider) các biên nhận với cached và attempts: CA/solution/cli.py:85-99
- parse_model_plan gọi validate_plan: CA/API.md:29

## Defaults (defaults, 7)
- --lease-ms 30000: DJ/API.md:14, DJ/solution/main.go:68
- --max-attempts 3, hòa giải thủ công tại giới hạn: DJ/API.md:14, DJ/README.md:72
- --max-jobs 1: DJ/API.md:14, DJ/solution/main.go:70
- --delay-ms 0, phạm vi 0..60000: DJ/API.md:14, DJ/solution/main.go:71, 76
- --now-ms -1 nghĩa là thời gian thực hiện tại: DJ/API.md:14
- max_steps 5, max_chars 4000: CA/solution/executor.py:11
- retries 2 trong cached_read, run truyền retries mặc định 1: CA/solution/retry.py:18, CA/solution/cli.py:91

## Troubleshooting (troubleshooting, 8)
- Yêu cầu-phản hồi cho một tác vụ 5 phút, người dùng ngắt, các lần thử lại chồng chất: L29/d:78
- Không có DLQ, các công việc thất bại biến mất: L29/d:79
- Công việc nền không minh bạch không xuất trace: L29/d:80, các span OpenTelemetry GenAI: L29/d:74
- Vòng lặp while True ngây thơ thực thi lại các công cụ và tính tiền lại các lần gọi LLM: L12/d:3, 14
- Hoàn thành lỗi thời thất bại, Finish xung đột trên phiên bản hoặc lease: DJ/README.md:53, DJ/solution/stage3.go:4-5
- Giới hạn --max-attempts, các công việc vẫn nhìn thấy để hòa giải thủ công: DJ/API.md:14, DJ/README.md:72
- Đồng hồ thời gian thực trong quyết định workflow phân kỳ, đăng ký như tác dụng phụ: L12/d:91, 108
- ~1MB mỗi luồng, 10,000 lần gọi là 10GB, bất đồng bộ cho I/O: L22/d:75-77

## Questions (qa, 6)
- PostgreSQL tồn tại qua các lần triển khai, SQLite chỉ phát triển cục bộ, Redis tạm thời trừ khi cấu hình AOF/snapshot: L12/d:48-50
- Thực thi bền vững không phù hợp cho các lần chạy ngắn không có đầu vào con người, truy xuất chỉ đọc: L12/d:63-64
- Suy giảm 35 phút chưa được sửa, HITL mới khi vào lại, các công tắc ngắt ngân sách: L12/d:59
- Thực thi ít nhất một lần, biên nhận chỉ làm effect này idempotent: DJ/README.md:72
- Hai lần đọc provider cho ba bước, cache cục bộ yêu cầu: CA/README.md:38
- incident-summary completed v4, attempts 2, reused_effect: true: DJ/README.md:51

## Tips (tips, 7)
- FastAPI + Postgres cho đến khi bạn đo thấy nó thất bại: L22/d:148
- Khóa khử trùng lặp mỗi lần chạy trong mọi lần gọi có tác dụng phụ: L22/d:98
- Mẫu outbox cho các khoản thanh toán và các lần gọi API bên ngoài: L22/d:150
- Triển khai rainbow, không bao giờ dừng các lần chạy agent đang thực hiện: L22/d:151
- Bất đồng bộ cho lớp I/O, các luồng chỉ cho hậu xử lý phụ thuộc CPU: L22/d:153
- Một hệ thống file POSIX cục bộ, không phải NFS: DJ/README.md:70
- Không chỉnh sửa các file lưu trữ trong khi các worker chạy: DJ/API.md:22
