---
id: production-agent-runtimes
title: Production Agent Runtimes and Queues
code: PA
subtitle: Chọn một dạng runtime, checkpoint và phát lại, lease và fence các công việc, thử lại các lần đọc có phạm vi. Python và Go.
hue: 30
sources: phases/14-agent-engineering/29-production-runtimes, phases/15-autonomous-systems/12-durable-execution, phases/16-multi-agent-and-swarms/22-production-scaling-queues-checkpoints, projects/durable-agent-jobs, projects/cloud-agent-with-aws-strands
source_hash: e1799546605e724e
---

## Pick the runtime shape
type: concepts
from: phases/14-agent-engineering/29-production-runtimes/docs/en.md, phases/15-autonomous-systems/12-durable-execution/docs/en.md, phases/16-multi-agent-and-swarms/22-production-scaling-queues-checkpoints/docs/en.md

- **Yêu cầu-phản hồi**: HTTP đồng bộ. Người dùng chờ. Chỉ các tác vụ ngắn (<30s).
- **Streaming**: SSE hoặc WebSocket. Theo dõi độ trễ token đầu tiên và độ trễ đuôi.
- **Thực thi bền vững**: trạng thái được checkpoint sau mỗi bước. Tự động tiếp tục khi thất bại.
- **Dựa trên hàng đợi**: producer, pool worker, DLQ. Theo dõi độ sâu hàng đợi và kích thước DLQ.
- **Hướng sự kiện**: agent đăng ký các trigger. Theo dõi độ trễ từ sự kiện đến bắt đầu.
- **Theo lịch**: dạng cron. Kết hợp với thực thi bền vững.
- **Workflow và activity**: mã điều phối tất định. Mỗi lần gọi LLM hoặc công cụ là một activity được ghi log.
- **Hiệu dụng đúng một lần**: giao ít nhất một lần cộng với một consumer idempotent.

## Durable job store
type: architecture
from: projects/durable-agent-jobs/API.md, projects/durable-agent-jobs/README.md

```arch
node | enq | 1,1 | enqueue | --store, --input | client
node | lock | 2,1 | ledger.lock | advisory lock | store
node | jobs | 3,1 | jobs.json | ID, State, Version | store
node | wrk | 1,2 | worker | claim, effect, complete | process
node | inp | 2,2 | inputs/<id>.json | immutable input | store
node | eff | 3,2 | effects/<id>.json | immutable receipt | store
edge | enq | lock | read-modify-write
edge | lock | jobs | snapshot
edge | enq | inp | text
edge | wrk | lock | ClaimNext
edge | wrk | eff | receipt
```

## Job lifecycle in the stages
type: flow
from: projects/durable-agent-jobs/solution/stage1.go, projects/durable-agent-jobs/solution/stage2.go, projects/durable-agent-jobs/solution/stage3.go, projects/durable-agent-jobs/solution/stage4.go

1. **NewJob**: ID phải khớp `^[a-z][a-z0-9-]{0,63}$`. Trạng thái là queued, phiên bản 0.
2. **ClaimJob**: cần phiên bản dự kiến và trạng thái queued. Nếu không `ErrConflict`.
3. **ClaimJob**: `Attempts >= maxAttempts` cho `ErrLimit`.
4. **ClaimJob**: `Version++`, `Attempts++`, `LeaseUntil = now + ttl`, trạng thái running.
5. **Finish**: phiên bản hiện tại, trạng thái running và `now < LeaseUntil`. Trạng thái completed.
6. **Reclaim**: running và `now >= LeaseUntil`. Trạng thái queued, `Version++` fence worker cũ.
7. **Save**: `ValidateJobs`, ghi tạm, `f.Sync()`, `os.Rename`. Giới hạn 4 MiB.

## Durable jobs CLI
type: command-table
from: projects/durable-agent-jobs/README.md, projects/durable-agent-jobs/API.md

| Lệnh | Chức năng |
|---|---|
| `go build -o /tmp/durable-jobs .` | Build binary tham chiếu trong `solution` |
| `enqueue --store <dir> --input <file>` | Thêm các công việc. Giao lại giống hệt là an toàn |
| `worker --store <dir> --max-jobs 100` | Nhận và chạy tối đa 100 công việc |
| `status --store <dir>` | Hiển thị các công việc, các effect có sẵn và phạm vi |
| `--crash-after effect` | Thoát 86 sau khi biên nhận tồn tại |
| `--crash-after claim` | Thoát 86 trước khi một đầu ra tồn tại |
| `--now-ms 111 --lease-ms 10` | Đồng hồ logic. Lease cũ đã hết hạn |
| `go run . demo` | Chạy chuỗi effect-sự cố |

## Run the demos
type: task-table
from: phases/14-agent-engineering/29-production-runtimes/docs/en.md, projects/durable-agent-jobs/README.md, projects/cloud-agent-with-aws-strands/README.md, projects/cloud-agent-with-aws-strands/requirements-framework.txt

| Tác vụ | Mã |
|---|---|
| Chạy một bản demo bài học | `python3 code/main.py` |
| Chấm một tham chiếu dự án | `--all --solution --strict` |
| Chạy bộ đọc đám mây | `python3 cli.py samples/input.json` |
| Thay vào đó đọc AWS trực tiếp | `python3 cli.py <input> --mode aws` |
| Ghim SDK tùy chọn | `strands-agents==1.57.1` |

## Activity replay from an event log
type: annotated-code
lang: python
from: phases/15-autonomous-systems/12-durable-execution/code/main.py

```python
@activity("call_llm")                    # each LLM call is an activity
def call_llm(doc_count: int) -> str:
    return f"summary({doc_count}_docs)"
hit = log.lookup(name, args)             # done event with the same args
if hit:
    return hit["result"]                 # replay, no new execution
log.append({"name": name, "args": list(args), "status": "started"})
result = fn(*args)                       # runs only when not in the log
log.append({"name": name, "args": list(args),
            "status": "done", "result": result})
```

## Checkpoint per super-step
type: annotated-code
lang: python
from: phases/16-multi-agent-and-swarms/22-production-scaling-queues-checkpoints/code/main.py

```python
store = CheckpointStore(db_path)         # SQLite table checkpoints
store.write(thread_id, super_step, dict(state))  # one row per step
restored = store.latest(thread_id)       # ORDER BY super_step DESC
super_step, state = restored
super_step += 1                          # resume after the last step
run_agent_with_checkpoint(store, "t-1", crash_at=3, goal=5)
final = run_agent_with_checkpoint(store, "t-1", goal=5)  # worker 2
await asyncio.gather(*(sim_llm_call_async() for _ in range(n)))
```

## Scoped cloud reader contract
type: annotated-code
lang: python
from: projects/cloud-agent-with-aws-strands/API.md, projects/cloud-agent-with-aws-strands/solution/plan.py, projects/cloud-agent-with-aws-strands/solution/executor.py, projects/cloud-agent-with-aws-strands/solution/retry.py, projects/cloud-agent-with-aws-strands/solution/cli.py

```python
ALLOWED = {"inventory.list", "metrics.read", "logs.read"}
validate_plan(raw, scope)        # one to ten actions, read-only, in scope
execute(plan, provider, max_steps=5, max_chars=4000)
# over budget: state budget_exhausted
request_key(operation, resource) # sha256 of the JSON pair
cached_read(operation, resource, provider, cache, retries=2)
# cache hit: attempts 0. Only TimeoutError retries
run(payload, provider)           # adds receipts with cached, attempts
parse_model_plan(text, scope)    # the model plan goes to validate_plan
```

## Defaults
type: defaults
from: projects/durable-agent-jobs/API.md, projects/durable-agent-jobs/solution/main.go, projects/cloud-agent-with-aws-strands/solution/executor.py, projects/cloud-agent-with-aws-strands/solution/retry.py, projects/cloud-agent-with-aws-strands/solution/cli.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `--lease-ms` | 30000 | Lease nhận tính bằng mili giây |
| `--max-attempts` | 3 | Sau đó công việc chờ hòa giải thủ công |
| `--max-jobs` | 1 | Các công việc cho một lần gọi worker |
| `--delay-ms` | 0 | Phạm vi 0..60000 |
| `--now-ms` | -1 | -1 nghĩa là thời gian thực hiện tại |
| `max_steps` | 5 | Ngân sách bước. `max_chars` là 4000 |
| `retries` | 2 | Trong `cached_read`. CLI `run` truyền 1 |

## Troubleshooting
type: troubleshooting
from: phases/14-agent-engineering/29-production-runtimes/docs/en.md, phases/15-autonomous-systems/12-durable-execution/docs/en.md, phases/16-multi-agent-and-swarms/22-production-scaling-queues-checkpoints/docs/en.md, projects/durable-agent-jobs/README.md, projects/durable-agent-jobs/API.md, projects/durable-agent-jobs/solution/stage3.go

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Người dùng ngắt, các lần thử lại chồng chất | Yêu cầu-phản hồi cho một tác vụ 5 phút | Sử dụng một hàng đợi hoặc dạng bền vững |
| Các công việc thất bại biến mất | Các worker hàng đợi không có dead-letter | Thêm một DLQ và hiển thị kích thước DLQ |
| Các thất bại không nhìn thấy cho đến khi một người dùng báo cáo | Lần chạy nền không xuất trace | Xuất các span OpenTelemetry GenAI |
| Sự cố chạy lại các công cụ và tính tiền lại các lần gọi LLM | Vòng lặp `while True` ngây thơ | Ghi log mỗi lần gọi như một activity và phát lại |
| Hoàn thành trả về xung đột | Worker lỗi thời: phiên bản hoặc lease thay đổi | Lần nhận mới hoàn tất công việc |
| Công việc ở lại giới hạn số lần thử | Đã đạt `--max-attempts` | Hòa giải công việc nhìn thấy được một cách thủ công |
| Phát lại phân kỳ | Đồng hồ thời gian thực bên trong một quyết định workflow | Đăng ký nó như một tác dụng phụ |
| 10,000 lần gọi dùng 10GB stack | Một luồng cho mỗi lần gọi LLM | Sử dụng bất đồng bộ cho lớp I/O |

## Questions
type: qa
from: phases/15-autonomous-systems/12-durable-execution/docs/en.md, projects/durable-agent-jobs/README.md, projects/cloud-agent-with-aws-strands/README.md, phases/16-multi-agent-and-swarms/22-production-scaling-queues-checkpoints/docs/en.md

- **Backend checkpoint nào?** PostgreSQL tồn tại qua các lần triển khai. SQLite chỉ dành cho phát triển cục bộ. Redis là tạm thời trừ khi cấu hình AOF/snapshot.
- **Khi nào thực thi bền vững không phù hợp?** Các lần chạy ngắn hơn vài phút không có đầu vào con người, hoặc truy xuất chỉ đọc nghiêm ngặt.
- **Độ bền vững có sửa sự suy giảm 35 phút không?** Không. Thêm HITL mới khi vào lại và các công tắc ngắt ngân sách.
- **Biên nhận có đúng một lần không?** Không. Thực thi là ít nhất một lần. Biên nhận chỉ làm effect cục bộ này idempotent.
- **Tại sao hai lần đọc provider cho ba bước?** metrics.read lặp lại sử dụng cache cục bộ yêu cầu.
- **Khôi phục hiển thị gì?** `incident-summary` là completed v4, attempts 2, với `reused_effect: true`.

## Tips
type: tips
from: phases/16-multi-agent-and-swarms/22-production-scaling-queues-checkpoints/docs/en.md, projects/durable-agent-jobs/README.md, projects/durable-agent-jobs/API.md

- Bắt đầu với FastAPI + Postgres. Nâng cấp khi bạn đo thấy nó thất bại.
- Đặt một khóa khử trùng lặp trong mọi lần gọi có tác dụng phụ.
- Sử dụng mẫu outbox cho các khoản thanh toán và các lần gọi API bên ngoài.
- Sử dụng triển khai rainbow. Không bao giờ dừng các lần chạy agent đang thực hiện trong các lần triển khai.
- Sử dụng bất đồng bộ cho I/O. Chỉ sử dụng các luồng cho hậu xử lý phụ thuộc CPU.
- Giữ kho công việc trên một hệ thống file POSIX cục bộ. Không đặt nó trên NFS.
- Không chỉnh sửa các file lưu trữ trong khi các worker chạy.
