---
id: agent-harness
title: Agent Harness Engineering
code: AH
subtitle: Mã bao quanh mô hình. Hợp đồng vòng lặp, hook, ngân sách, công cụ, cổng, sandbox, trace và file workbench.
hue: 248
sources: phases/14-agent-engineering/01-the-agent-loop, phases/14-agent-engineering/31-agent-workbench-why-models-fail, phases/14-agent-engineering/32-minimal-agent-workbench, phases/14-agent-engineering/33-instructions-as-executable-constraints, phases/14-agent-engineering/36-scope-contracts, phases/14-agent-engineering/37-runtime-feedback-loops, phases/14-agent-engineering/38-verification-gates, phases/14-agent-engineering/40-multi-session-handoff, phases/14-agent-engineering/42-agent-workbench-capstone, phases/15-autonomous-systems/10-claude-code-permission-modes, phases/19-capstone-projects/20-agent-harness-loop-contract, phases/19-capstone-projects/21-tool-registry-schema-validation, phases/19-capstone-projects/23-function-call-dispatcher, phases/19-capstone-projects/25-verification-gates-observation-budget, phases/19-capstone-projects/26-sandbox-runner-denylist, phases/19-capstone-projects/27-eval-harness-fixture-tasks, phases/19-capstone-projects/28-observability-otel-traces, phases/19-capstone-projects/29-end-to-end-coding-task-demo
source_hash: 47bbeb6e730c72a6
---

## Harness architecture
type: architecture
from: phases/19-capstone-projects/20-agent-harness-loop-contract/docs/en.md, phases/19-capstone-projects/20-agent-harness-loop-contract/code/main.py, phases/19-capstone-projects/23-function-call-dispatcher/docs/en.md, phases/19-capstone-projects/25-verification-gates-observation-budget/docs/en.md, phases/19-capstone-projects/26-sandbox-runner-denylist/docs/en.md, phases/19-capstone-projects/28-observability-otel-traces/docs/en.md

```arch
node | caller | 1,1 | Caller | run, resume | client
node | loop | 2,1 | HarnessLoop | 6 states | process
node | hooks | 3,1 | HookRegistry | 10 topics | queue
node | budget | 4,1 | Budget | turns, tool_calls | store
node | policy | 1,2 | Planner | plan steps | model
node | gates | 2,2 | GateChain | first deny wins | process
node | tools | 3,2 | Dispatcher + Sandbox | registry, retry, jail | process
node | trace | 4,2 | Events + spans | traces.jsonl | store
edge | caller | loop | run
edge | loop | hooks | fire
edge | hooks | budget |
edge | loop | policy | plan
edge | loop | gates | tool call
edge | gates | tools | ALLOW
edge | tools | trace | span
```

## One step of the loop
type: flow
from: phases/19-capstone-projects/20-agent-harness-loop-contract/code/main.py, phases/19-capstone-projects/20-agent-harness-loop-contract/docs/en.md

1. **IDLE**: `run(goal)` phát `session.start`. Đây là lối vào hợp lệ duy nhất.
2. **PLANNING**: Bộ lập kế hoạch phác thảo các bước. Vòng lặp phát `plan.draft` và `plan.commit`.
3. **Kiểm tra ngân sách**: Mỗi bước gọi `_check_budget()`. Chạm giới hạn tạm dừng về IDLE.
4. **EXECUTING**: Vòng lặp kích hoạt `before_step`. Bước không có công cụ đi đến REFLECTING.
5. **Bước công cụ**: Vòng lặp phát `tool.call` và trả về `PullRequest` cho bên gọi.
6. **AWAITING_TOOL**: Bên gọi chạy công cụ và gọi `resume(payload)`.
7. **REFLECTING**: Bước tiếp theo, hoặc DONE với `goal_met` sau bước cuối.

## Core loop: HarnessLoop._step
type: annotated-code
lang: python
from: phases/19-capstone-projects/20-agent-harness-loop-contract/code/main.py

```python
def _step(self) -> PullRequest | SessionResult:
    budget_hit = self._check_budget()        # on every step
    if budget_hit is not None:
        return budget_hit                    # pause, back to IDLE
    if self.state == State.REFLECTING:
        self._cursor += 1                    # turns += 1 also
        if self._cursor >= len(self._plan):
            return self._complete("goal_met")
    step = self._plan[self._cursor]
    if step.requires_tool:
        self.hooks.fire("before_tool_call", {"step": step})
        self.budget.tool_calls += 1          # count before yield
        self._transition(State.AWAITING_TOOL)
        return PullRequest(reason="tool_call", ...)  # pull point
```

## Drive the loop
type: task-table
from: phases/19-capstone-projects/20-agent-harness-loop-contract/code/main.py

| Tác vụ | Mã |
|---|---|
| Bắt đầu phiên | `out = loop.run("<goal>")` |
| Đăng ký hook | `loop.hooks.on("<topic>", <fn>)` |
| Chặn lời gọi công cụ | `raise HookAbort("<reason>")` |
| Trả về kết quả công cụ | `loop.resume({"result": <value>})` |
| Tiếp tục sau tạm dừng ngân sách | `loop.resume()` |
| Đặt ngân sách | `Budget(max_turns=<n>, max_tool_calls=<n>)` |

## Tools, gates and traces
type: task-table
from: phases/19-capstone-projects/21-tool-registry-schema-validation/code/main.py, phases/19-capstone-projects/23-function-call-dispatcher/code/main.py, phases/19-capstone-projects/25-verification-gates-observation-budget/code/main.py, phases/19-capstone-projects/26-sandbox-runner-denylist/code/main.py, phases/19-capstone-projects/28-observability-otel-traces/code/main.py

| Tác vụ | Mã |
|---|---|
| Đăng ký công cụ | `registry.register(<name>, <schema>, <fn>)` |
| Thay công cụ | `registry.register(..., override=True)` |
| Điều phối lời gọi | `await disp.dispatch("<name>", <args>)` |
| Gộp các lời gọi trùng | `disp.dispatch(..., idempotency_key="<key>")` |
| Đặt cổng cho lời gọi | `chain.evaluate(<call>, <ctx>)` |
| Chạy trong sandbox | `sandbox.run([<exe>, "<arg>"])` |
| Tạo span cho lời gọi công cụ | `builder.span("gen_ai.tool.execution")` |

## Gate chain, then sandbox
type: annotated-code
lang: python
from: phases/19-capstone-projects/25-verification-gates-observation-budget/code/main.py, phases/19-capstone-projects/26-sandbox-runner-denylist/code/main.py

```python
chain = GateChain(gates=(
    WhitelistGate(allowed=frozenset({"read_file"})),  # allow-set
    RegexGate.from_strings(patterns=(r"\bsudo\b",)),  # argv pattern
    RecencyGate(window=3),                  # stale observation
    BudgetGate(max_tokens=200),             # ledger total
))
outcome = chain.evaluate(call, ctx)         # stops at first deny
if not outcome.allow:
    refused += 1                            # see outcome.deny_reason
ledger.record(obs)                          # BudgetGate reads it
config = SandboxConfig(project_root=root)
result = Sandbox(config=config).run(["rm", "-rf", "."])
result.denied                               # True: rm on denylist
```

## Workbench scripts
type: command-table
from: phases/14-agent-engineering/42-agent-workbench-capstone/outputs/agent-workbench-pack/bin/install.sh, phases/14-agent-engineering/42-agent-workbench-capstone/outputs/agent-workbench-pack/scripts/init_agent.py, phases/14-agent-engineering/42-agent-workbench-capstone/outputs/agent-workbench-pack/scripts/run_with_feedback.py, phases/14-agent-engineering/42-agent-workbench-capstone/outputs/agent-workbench-pack/scripts/verify_agent.py, phases/14-agent-engineering/42-agent-workbench-capstone/outputs/agent-workbench-pack/scripts/generate_handoff.py, phases/14-agent-engineering/42-agent-workbench-capstone/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `bin/install.sh` | Sao chép gói vào repo. |
| `bin/install.sh --force` | Ghi đè `AGENTS.md` hiện có. |
| `python3 scripts/init_agent.py` | Thăm dò runtime, dependency, môi trường, tuổi trạng thái. |
| `python3 scripts/run_with_feedback.py <cmd>` | Ghi một bản ghi vào `feedback_record.jsonl`. |
| `python3 scripts/verify_agent.py <task_id>` | Phán quyết cổng. Thoát 1 khi bị chặn. |
| `python3 scripts/generate_handoff.py <task_id>` | Ghi `handoff.json` và `handoff.md`. |

## The seven workbench surfaces
type: concepts
from: phases/14-agent-engineering/31-agent-workbench-why-models-fail/docs/en.md

- **Chỉ dẫn**: Quy tắc khởi động, hành động bị cấm, định nghĩa hoàn thành.
- **Trạng thái**: Tác vụ hiện tại, file đã chạm, trở ngại, hành động tiếp theo.
- **Phạm vi**: File được phép, file bị cấm, tiêu chí chấp nhận.
- **Phản hồi**: Đầu ra lệnh thực được thu vào vòng lặp.
- **Xác minh**: Kiểm thử, lint, chạy smoke, kiểm tra phạm vi.
- **Đánh giá**: Lượt thứ hai với vai trò khác.
- **Chuyển giao**: Điều gì thay đổi, tại sao, còn gì.

## Defaults
type: defaults
from: phases/19-capstone-projects/20-agent-harness-loop-contract/code/main.py, phases/19-capstone-projects/21-tool-registry-schema-validation/code/main.py, phases/19-capstone-projects/23-function-call-dispatcher/code/main.py, phases/19-capstone-projects/26-sandbox-runner-denylist/code/main.py, phases/19-capstone-projects/29-end-to-end-coding-task-demo/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `max_turns` | 8 | Ngân sách. Số lượt trước tạm dừng |
| `max_tool_calls` | 16 | Ngân sách. Lời gọi công cụ mỗi phiên |
| `max_wall_seconds` | 30.0 | Ngân sách. Số giây thời gian thực |
| `timeout_ms` | 30_000 | Mỗi công cụ. Ghi đè mỗi lời gọi được ưu tiên |
| `max_attempts` | 3 | Dispatcher. Chỉ timeout và lỗi tạm thời |
| `concurrency` | 8 | Semaphore fan-out của dispatcher |
| `DEFAULT_MAX_OUTPUT_BYTES` | 64 * 1024 | Giới hạn sandbox mỗi stream |
| `observation_budget` | 4000 | Token. Lượt chạy đầu cuối, bài học 29 |

## Troubleshooting
type: troubleshooting
from: phases/19-capstone-projects/20-agent-harness-loop-contract/code/main.py, phases/19-capstone-projects/21-tool-registry-schema-validation/code/main.py, phases/19-capstone-projects/23-function-call-dispatcher/docs/en.md, phases/19-capstone-projects/26-sandbox-runner-denylist/code/main.py, phases/14-agent-engineering/42-agent-workbench-capstone/outputs/agent-workbench-pack/scripts/verify_agent.py

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| `illegal transition` | Cạnh không có trong bản đồ hợp lệ | Chỉ đổi trạng thái trong `_transition` |
| `requires a payload` | `resume()` tại điểm yêu cầu công cụ | Truyền kết quả hoặc lỗi |
| `budget_exceeded:turns` | Đã chạm giới hạn ngân sách | Kiểm tra, rồi `resume()` |
| `kind="schema"` không bao giờ thử lại | Lỗi schema là xác định | Sửa đối số |
| Một lần ghi chạy hai lần | Thử lại chạy đua với lời gọi đang thực hiện | Truyền `idempotency_key` |
| Chặn `feedback.null_exit` | Không thu được mã thoát | Chạy lại. Không tiến tiếp |

## Glossary
type: glossary
from: phases/14-agent-engineering/01-the-agent-loop/docs/en.md, phases/14-agent-engineering/01-the-agent-loop/outputs/skill-agent-loop.md, phases/19-capstone-projects/23-function-call-dispatcher/code/main.py, phases/19-capstone-projects/27-eval-harness-fixture-tasks/docs/en.md, phases/19-capstone-projects/28-observability-otel-traces/docs/en.md, phases/15-autonomous-systems/10-claude-code-permission-modes/code/main.py

- **ReAct**: Reason + Act. Suy nghĩ, Hành động, Quan sát trong một stream.
- **OTel**: OpenTelemetry. Các quy ước GenAI cố định khóa `gen_ai.*`.
- **JSON-RPC**: Mã lỗi -32601, -32602, -32603.
- **pass@k**: `1 - (1 - p)^k` trên k mẫu.
- **HITL**: Con người trong vòng lặp. Hành động có độ tin cậy thấp đi đến đây.

## Questions and answers
type: qa
from: phases/19-capstone-projects/20-agent-harness-loop-contract/docs/en.md, phases/19-capstone-projects/23-function-call-dispatcher/docs/en.md, phases/19-capstone-projects/25-verification-gates-observation-budget/docs/en.md, phases/19-capstone-projects/26-sandbox-runner-denylist/docs/en.md, phases/14-agent-engineering/38-verification-gates/docs/en.md

- **Tại sao ngân sách là yield?** Bên gọi quyết định mở rộng và tiếp tục, hoặc đóng.
- **Tại sao không thử lại khi timeout không idempotent?** Lần ghi có thể đã commit. Thử lại nhân đôi nó.
- **Tại sao cổng rẻ trước?** Từ chối dừng chuỗi trước các kiểm tra đắt.
- **Tại sao không có LLM judge trong cổng?** Cùng artifact phải cho cùng phán quyết.

## Tips
type: tips
from: phases/19-capstone-projects/20-agent-harness-loop-contract/docs/en.md, phases/19-capstone-projects/23-function-call-dispatcher/docs/en.md, phases/14-agent-engineering/01-the-agent-loop/docs/en.md, phases/14-agent-engineering/33-instructions-as-executable-constraints/docs/en.md, phases/14-agent-engineering/36-scope-contracts/docs/en.md

- Chỉ đổi trạng thái trong một hàm. Khi đó các bất biến nằm ở một nơi.
- Suy ra khóa trong bộ lập kế hoạch: `f"{step_id}:{tool_name}:{hash(args)}"`.
- Trả về lỗi công cụ dưới dạng chuỗi quan sát, không phải crash.
- Hook biến đổi hoặc hủy. Sự kiện chỉ ghi lại.
- Giữ `AGENTS.md` dưới 50 dòng. Tải tài liệu chủ đề theo nhu cầu.
- Đặt `forbidden_files` trong mọi hợp đồng phạm vi.
