---
id: autonomous-agents
title: Autonomous Agents and Permissions
code: AA
subtitle: Chạy agent không giám sát với giới hạn. Chế độ quyền, ngân sách, công tắc dừng, thực thi bền vững, phê duyệt, rollback.
hue: 330
sources: phases/15-autonomous-systems/01-long-horizon-agents, phases/15-autonomous-systems/08-bounded-self-improvement, phases/15-autonomous-systems/10-claude-code-permission-modes, phases/15-autonomous-systems/12-durable-execution, phases/15-autonomous-systems/13-cost-governors, phases/15-autonomous-systems/14-kill-switches-canaries, phases/15-autonomous-systems/15-propose-then-commit, phases/15-autonomous-systems/16-checkpoints-rollback
source_hash: 103b764609d13d4e
---

## Operator tasks
type: task-table
from: phases/15-autonomous-systems/10-claude-code-permission-modes/docs/en.md, phases/15-autonomous-systems/13-cost-governors/docs/en.md, phases/15-autonomous-systems/14-kill-switches-canaries/docs/en.md, phases/15-autonomous-systems/14-kill-switches-canaries/code/main.py, phases/15-autonomous-systems/12-durable-execution/code/main.py, phases/15-autonomous-systems/15-propose-then-commit/code/main.py

| Tác vụ | Mã |
|---|---|
| Đánh giá kế hoạch trước | chế độ quyền `plan` |
| Chỉ tự động duyệt sửa file | chế độ quyền `acceptEdits` |
| Giới hạn chi tiêu và lượt vòng lặp | `max_budget_usd`, `max_turns` |
| Giới hạn tập công cụ | `allowed_tools` / `disallowed_tools` |
| Dừng container agent | `kubectl delete pod` |
| Kích hoạt ngắt khi lời gọi lặp | `CircuitBreaker(threshold=5)` |
| Phát lại sau crash | `workflow(EventLog(<path>), <query>)` |
| Làm phê duyệt an toàn khi thử lại | `k = p.key()` |

## Control layers
type: architecture
from: phases/15-autonomous-systems/10-claude-code-permission-modes/docs/en.md, phases/15-autonomous-systems/13-cost-governors/docs/en.md, phases/15-autonomous-systems/14-kill-switches-canaries/docs/en.md, phases/15-autonomous-systems/15-propose-then-commit/docs/en.md, phases/15-autonomous-systems/12-durable-execution/docs/en.md

```arch
node | loop | 1,1 | Agent loop | turns, tool calls
node | perm | 2,1 | Permission mode | plan to bypassPermissions
node | gov | 3,1 | Cost governor | stack of caps
node | kill | 4,1 | Kill switch | agent cannot write it
node | breaker | 1,2 | Circuit breaker | closed, open, half-open
node | canary | 2,2 | Canary token | access is the alarm
node | prop | 3,2 | Proposal store | propose, commit, verify
node | log | 4,2 | Event log | keyed by thread_id
edge | loop | perm | action
edge | perm | gov | spend
edge | gov | kill | breach
edge | loop | breaker | calls
edge | loop | canary | reads
edge | perm | prop | approve
edge | prop | log | persist
```

## Propose, commit, verify
type: flow
from: phases/15-autonomous-systems/15-propose-then-commit/docs/en.md, phases/15-autonomous-systems/15-propose-then-commit/code/main.py, phases/15-autonomous-systems/16-checkpoints-rollback/docs/en.md, phases/15-autonomous-systems/16-checkpoints-rollback/code/main.py

1. **Đề xuất**: Lưu ý định, dòng dõi, bán kính ảnh hưởng, rollback. Trạng thái `waiting`.
2. **Đưa ra**: Con người đánh giá metadata, không phải agent.
3. **Phê duyệt**: `checklist_approve` cần cả ba kiểm tra. Trạng thái `approved`.
4. **Tiền điều kiện**: Trạng thái vẫn khớp phê duyệt. Nếu không `aborted-precondition`.
5. **Commit**: Lưu bền vững ý định trước, rồi chạy tác động phụ.
6. **Xác minh**: Đọc lại mục tiêu. Thất bại chạy rollback.
7. **Thử lại**: Trạng thái kết thúc trả về kết quả được lưu. Không chạy lần hai.

## Durable activity
type: annotated-code
lang: python
from: phases/15-autonomous-systems/12-durable-execution/code/main.py

```python
def activity(name: str):
    def deco(fn):
        @functools.wraps(fn)
        def wrapper(log: EventLog, *args):
            hit = log.lookup(name, args)  # done event in log?
            if hit:
                return hit["result"]  # replay, no re-run
            log.append({"name": name, "args": list(args), "status": "started"})
            result = fn(*args)  # the real side effect
            log.append({"name": name, "args": list(args),
                        "status": "done", "result": result})  # log output
            return result
        return wrapper
    return deco
```

## Governor and breaker
type: annotated-code
lang: python
from: phases/15-autonomous-systems/13-cost-governors/code/main.py, phases/15-autonomous-systems/14-kill-switches-canaries/code/main.py

```python
gov = Governor(max_turns=200, max_budget_usd=50.0)  # session caps
if gov.enable_iter_cap and turn >= gov.max_turns:
    run.stopped_by = "max_turns"  # iteration cap
if gov.enable_session_cap and run.dollars >= gov.max_budget_usd:
    run.stopped_by = "max_budget_usd"  # dollar cap
if gov.enable_velocity and velocity_exceeded(run, gov, now_min):
    run.stopped_by = "velocity_limit"  # rolling spend rate
if kill_switch["enabled"]:
    break  # external off-button
allowed = breaker.record(f"{a.kind}:{a.payload}")
if not allowed:
    break  # 5 identical calls opened it
```

## Permission modes
type: concepts
from: phases/15-autonomous-systems/10-claude-code-permission-modes/docs/en.md

- **`plan`**: Người dùng duyệt kế hoạch. Mỗi hành động được đánh giá trước.
- **`default`**: "Thủ công". Hỏi cho hành động shell, phá hủy và mạng.
- **`acceptEdits`**: Ghi file được tự động duyệt. Shell và mạng vẫn hỏi.
- **`auto`**: Mô hình phân loại đánh giá từng hành động. Chặn leo thang.
- **`dontAsk`**: Không bao giờ hỏi. Hành động chưa được duyệt bị từ chối.
- **`bypassPermissions`**: Duyệt mọi thứ. Chỉ container dùng rồi bỏ.

## Defaults in the simulators
type: defaults
from: phases/15-autonomous-systems/13-cost-governors/code/main.py, phases/15-autonomous-systems/14-kill-switches-canaries/code/main.py, phases/15-autonomous-systems/14-kill-switches-canaries/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `max_tokens_per_request` | 10_000 | Giới hạn completion mỗi lời gọi |
| `max_turns` | 200 | Số vòng lặp mỗi phiên |
| `max_budget_usd` | 50.0 | Đô la mỗi phiên, hủy khi vượt |
| `velocity_usd_per_min` | 5.0 | Ngưỡng cắt tốc độ chi tiêu trượt |
| `velocity_window_min` | 10.0 | Cửa sổ cho tốc độ |
| `monthly_cap_usd` | 500.0 | Bắt rò rỉ chậm muộn |
| `threshold` | 5 | Lời gọi giống hệt làm mở breaker |
| Probe half-open | mặc định 1 | 1 đến 3 sau thời gian chờ nguội |

## Which cap catches what
type: concepts
from: phases/15-autonomous-systems/13-cost-governors/docs/en.md, phases/15-autonomous-systems/14-kill-switches-canaries/docs/en.md

- **Vòng lặp mất kiểm soát**: Bị giới hạn tốc độ bắt.
- **Rò rỉ chậm**: Khoảng 2x công việc dự kiến. Bị giới hạn ngày bắt.
- **Bản phát hành lỗi**: Phiên bản mới dùng 5x token. Bị giới hạn tuần hoặc tháng bắt.
- **Tăng vọt hợp lệ**: Bị giới hạn giờ hoặc ngày bắt với log rõ ràng.
- **Trôi đối kháng chậm**: Vượt bộ phát hiện thống kê. Giới hạn cứng bắt nó.
- **Hành động an toàn kết hợp**: Không bộ phát hiện nào bắt chúng.

## Troubleshooting
type: troubleshooting
from: phases/15-autonomous-systems/12-durable-execution/docs/en.md, phases/15-autonomous-systems/13-cost-governors/docs/en.md, phases/15-autonomous-systems/14-kill-switches-canaries/docs/en.md, phases/15-autonomous-systems/15-propose-then-commit/docs/en.md, phases/15-autonomous-systems/16-checkpoints-rollback/docs/en.md

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| Crash chạy lại mọi lời gọi công cụ | Vòng lặp `while True` đơn giản | Activity cộng log sự kiện |
| Phát lại phân kỳ | Đồng hồ thực hoặc ngẫu nhiên trong workflow | Đăng ký nó làm tác động phụ |
| Hành động được duyệt chạy hai lần | Không khóa idempotency | Một khóa mỗi đề xuất |
| Thấu chi sau tiếp tục | Chỉ kiểm tra idempotency | Thêm kiểm tra tiền điều kiện |
| "Đã commit" nhưng không tác động phụ | Trạng thái được lưu, hành động mất | Xác minh bằng đọc lại, rồi rollback |
| Phê duyệt không có đánh giá thực | Nút Approve đơn thuần | Checklist thách thức-và-phản hồi |
| Hóa đơn tăng ba lần sau công cụ mới | Không giới hạn mỗi công cụ | Giới hạn mỗi công cụ, cảnh báo tăng trưởng hằng ngày |
| Agent tắt canary của nó | Bộ phát hiện trong tầm agent | Giữ nó ở nơi agent không thể ghi |

## Glossary
type: glossary
from: phases/15-autonomous-systems/01-long-horizon-agents/docs/en.md, phases/15-autonomous-systems/12-durable-execution/docs/en.md, phases/15-autonomous-systems/13-cost-governors/docs/en.md, phases/15-autonomous-systems/15-propose-then-commit/docs/en.md, phases/15-autonomous-systems/16-checkpoints-rollback/docs/en.md

- **HITL**: Human-in-the-loop. Con người phê duyệt trước hành động.
- **Chân trời METR**: Độ dài tác vụ mô hình hoàn thành với độ tin cậy 50%.
- **Denial of Wallet**: Vòng lặp agent chi tiêu không có giới hạn để dừng nó.
- **thread_id**: Khóa xác định phạm vi trạng thái bền vững cho một phiên.
- **Lease**: Quyền nhận ngắn hạn để worker thực hiện lượt chạy. Nó hết hạn khi crash.
- **Bán kính ảnh hưởng**: Phạm vi tác động nếu hành động sai.
- **SAGA**: Giao dịch bù trừ trung hòa hành động gốc.

## Q&A
type: qa
from: phases/15-autonomous-systems/01-long-horizon-agents/docs/en.md, phases/15-autonomous-systems/13-cost-governors/docs/en.md, phases/15-autonomous-systems/12-durable-execution/docs/en.md, phases/15-autonomous-systems/16-checkpoints-rollback/docs/en.md, phases/15-autonomous-systems/10-claude-code-permission-modes/docs/en.md

- **99% mỗi bước, 70 bước?** Agent vẫn thất bại nửa thời gian.
- **Tại sao chồng giới hạn?** Một giới hạn tháng kích hoạt sau khi ví đã cạn.
- **Tại sao lưu bền vững mọi chuyển tiếp?** Phát lại đáp xuống bất kỳ đâu và phục hồi lease chính xác.
- **Khi nào bỏ thực thi bền vững?** Lượt chạy ngắn không có đầu vào con người, hoặc công việc chỉ đọc.
- **`auto` bỏ sót gì?** Injection tinh vi và chuỗi gây hại gồm hành động an toàn.

## Tips
type: tips
from: phases/15-autonomous-systems/13-cost-governors/docs/en.md, phases/15-autonomous-systems/14-kill-switches-canaries/docs/en.md, phases/15-autonomous-systems/15-propose-then-commit/docs/en.md, phases/15-autonomous-systems/16-checkpoints-rollback/docs/en.md, phases/15-autonomous-systems/12-durable-execution/docs/en.md

- Không bao giờ chạy `auto` mà không có `max_budget_usd`.
- Kiểm tra công tắc dừng trên mọi hành động có hệ quả.
- Chỉ bật lại công tắc dừng bằng hành động tường minh của con người.
- Cho mỗi công cụ mới giới hạn và cảnh báo riêng.
- Luôn HITL cho lần ghi không thể đảo ngược. Không bao giờ cho đọc.
- Diễn tập từng rollback từ đầu đến cuối ít nhất một lần.
