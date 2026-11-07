---
id: agent-planning
title: Agent Planning: Workflows, HTN, Plan-Execute
code: AW
subtitle: Chọn workflow, bộ lập kế hoạch HTN hoặc tiến hóa, hoặc bộ thực thi lập lại kế hoạch. Python stdlib từ các bài học.
hue: 32
sources: phases/14-agent-engineering/11-planning-htn-and-evolutionary, phases/14-agent-engineering/12-anthropic-workflow-patterns, phases/19-capstone-projects/24-plan-execute-control-flow, phases/14-agent-engineering/44-plan-from-evidence
source_hash: 28f779dbd6acbd70
---

## Pick a planner
type: comparison
from: phases/14-agent-engineering/11-planning-htn-and-evolutionary/docs/en.md, phases/14-agent-engineering/12-anthropic-workflow-patterns/docs/en.md

| Yếu tố | Workflow | HTN + ChatHTN | AlphaEvolve | ReAct / ReWOO |
|---|---|---|---|---|
| Ai quyết định | Kỹ sư | Lớp ký hiệu | Bộ đánh giá chọn | Mô hình |
| Bảo đảm | Số bước có giới hạn | Tính đúng đắn chứng minh được | Kế hoạch tốt nhất theo fitness | Không bảo đảm hình thức |
| Cần | Các bước bạn có thể liệt kê | Schema toán tử | Fitness có thể kiểm tra bằng máy | LLM trong vòng lặp |
| Phù hợp | Dự đoán được, bị ràng buộc tuân thủ | Lập lịch, bị ràng buộc chính sách | Tối ưu trình biên dịch | Nghiên cứu mở |
| Vai trò LLM | Các lời gọi trên đường đi mã cố định | Phân rã dự phòng | Đề xuất đột biến | Chọn từng bước |

## Five workflow patterns in code
type: task-table
from: phases/14-agent-engineering/12-anthropic-workflow-patterns/code/main.py, phases/14-agent-engineering/12-anthropic-workflow-patterns/docs/en.md
span: 2

| Tác vụ | Mã |
|---|---|
| Nối chuỗi prompt: đầu ra N là đầu vào N+1 | `prompt_chain(input_text, llm, steps)` |
| Định tuyến: phân loại, rồi điều phối | `route(input_text, classifier, handlers)` |
| Song song hóa: N lượt chạy, bỏ phiếu đa số | `parallel_vote(prompt, llm, n=5)` |
| Orchestrator-workers: chọn chuyên gia | `orchestrator_workers(task, workers, synth)` |
| Evaluator-optimizer: lặp đến PASS | `evaluator_optimizer(task, proposer, evaluator, max_iter=5)` |
| Nhãn route không xác định | `handlers.get("default")` cho "chuyển lên con người" |
| Chạy cả năm demo | `python3 code/main.py` |

## Plan-execute executor
type: flow
from: phases/19-capstone-projects/24-plan-execute-control-flow/docs/en.md, phases/19-capstone-projects/24-plan-execute-control-flow/code/main.py

1. **Bộ lập kế hoạch**: `planner(goal, history, None)` trả về kế hoạch đầu tiên. Sự kiện `plan.commit`.
2. **Bộ thực thi**: chạy `plan[cursor]` qua dispatcher. Các sự kiện `step.start` và `step.end`.
3. **Bộ thực thi**: khi thành công, nối vào lịch sử và chuyển con trỏ sang bước tiếp theo.
4. **Bộ thực thi**: khi có ngoại lệ, lưu `step.error` và đặt `last_error`.
5. **Kiểm tra ngân sách**: `replans_used >= self.max_replans` trả về thất bại với `replan_budget`.
6. **Bộ lập kế hoạch**: `planner(goal, history, last_error)` cho kế hoạch mới. Sự kiện `plan.draft`.
7. **Bộ thực thi**: phát `plan.diff`, commit kế hoạch mới và đặt `cursor = 0`.
8. **Bộ thực thi**: bước cuối thành công. Sự kiện `session.complete` với `goal_met`.

## Evidence plan waves
type: architecture
from: phases/14-agent-engineering/44-plan-from-evidence/docs/en.md, phases/14-agent-engineering/44-plan-from-evidence/code/main.py

```arch
node | contract | 1,1 | contract | wave 1, review contract | process
node | impl | 2,1 | implementation | wave 2, unittest | process
node | docs | 2,2 | docs | wave 2, check_links.py | process
node | integ | 3,1 | integration | wave 3, acceptance gate | process
edge | contract | impl | depends_on
edge | contract | docs | depends_on
edge | impl | integ |
edge | docs | integ |
```

## Run a replanning agent
type: annotated-code
lang: python
from: phases/19-capstone-projects/24-plan-execute-control-flow/code/main.py

```python
agent = PlanExecuteAgent(
    planner=make_deterministic_planner(fail_step_id=2, recovery="route_around"),
    executor=executor,              # (tool_name, args) -> result, raises ToolFailure
    max_steps=12, max_replans=5,    # both budgets are hard
)
res = agent.run("ship the report")
res.status, res.reason              # "completed" and "goal_met"
res.revisions                       # list of PlanDiff
r.to_dict()                         # revision, removed, added, revised
Step(2, "transform", {"mode": "v2"}, "computed via fallback")
```

## HTN planner with LLM fallback
type: annotated-code
lang: python
from: phases/14-agent-engineering/11-planning-htn-and-evolutionary/code/main.py

```python
op = Operator("open_editor", ("logged_in",), ("editor_open",))
m = Method("ship_change_m1", "ship_change", ("logged_in",),
           ("open_editor", "write_tests", "run_tests", "open_pr"))
planner = HTNPlanner(operators=operators, methods=methods, llm=llm)
plan = planner.plan("ship_change", {"logged_in"})  # list of operators or None
planner.cached_methods      # LLM decompositions kept for the next call
planner.llm.calls           # 0 new calls on a cache hit
```

## Planning terms
type: concepts
from: phases/14-agent-engineering/11-planning-htn-and-evolutionary/docs/en.md, phases/14-agent-engineering/12-anthropic-workflow-patterns/docs/en.md, phases/19-capstone-projects/24-plan-execute-control-flow/docs/en.md

- **Toán tử**: hành động nguyên thủy với tiền điều kiện và tác động.
- **Phương thức**: cách chia tác vụ phức hợp thành các tác vụ con, với tiền điều kiện.
- **ChatHTN**: bộ lập kế hoạch ký hiệu hỏi LLM khi không có phương thức khớp.
- **Hàm fitness**: điểm số xác định, có thể kiểm tra bằng máy trên các đầu ra.
- **LLM tăng cường**: LLM cộng tìm kiếm, công cụ và bộ nhớ. Đơn vị nguyên tử.
- **expected_outcome**: điều kiện thành công của bộ lập kế hoạch. Bộ thực thi không thực thi nó.
- **Lập lại kế hoạch**: chuyển lỗi cho bộ lập kế hoạch. Điều này biến script thành agent.

## Defaults
type: defaults
from: phases/19-capstone-projects/24-plan-execute-control-flow/code/main.py, phases/19-capstone-projects/24-plan-execute-control-flow/docs/en.md, phases/14-agent-engineering/11-planning-htn-and-evolutionary/code/main.py, phases/14-agent-engineering/12-anthropic-workflow-patterns/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `max_steps` | `12` | Tất cả lần thực thi bước, kể cả lập lại kế hoạch |
| `max_replans` | `5` | Lời gọi bộ lập kế hoạch sau kế hoạch đầu |
| `max_depth` | `12` | Giới hạn đệ quy HTN, rồi None |
| `max_iter` | `5` | Các vòng evaluator-optimizer |
| `n` | `5` | Bên bỏ phiếu trong `parallel_vote` |
| `generations` | `12` | Demo tiến hóa, giữ 3 tốt nhất trong 6 |

## Failures and fixes
type: troubleshooting
from: phases/19-capstone-projects/24-plan-execute-control-flow/code/main.py, phases/19-capstone-projects/24-plan-execute-control-flow/docs/en.md, phases/14-agent-engineering/44-plan-from-evidence/code/main.py, phases/14-agent-engineering/11-planning-htn-and-evolutionary/docs/en.md

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| `failed`, lý do `replan_budget` | Bộ lập kế hoạch trả về cùng kế hoạch hỏng | Đưa `last_error` vào và định tuyến tránh nó |
| `failed`, lý do `step_budget` | Lập lại kế hoạch thêm bước vượt `max_steps` | Kế hoạch ngắn hơn hoặc dùng lại lịch sử |
| `failed`, lý do `no_plan` | Bộ lập kế hoạch trả về `[]` | Thêm kế hoạch phục hồi cho lỗi đó |
| `dependency cycle among:` | Các mục chờ nhau | Giải quyết bất đồng phía sau nó |
| `has no repository evidence` | Mục có `evidence` rỗng | Trích dẫn dữ kiện repository |
| `has no proof command` | `proof` rỗng | Đưa một phép kiểm tra chính xác |
| Tính đúng đắn HTN sụp đổ | Không có schema tiền điều kiện/tác động | Xác thực đầu ra LLM theo các toán tử |
| Tiến hóa không hội tụ | Hỏi LLM liệu mã có tốt hơn | Dùng bộ đánh giá xác định, nhanh |

## Commands
type: command-table
from: phases/14-agent-engineering/44-plan-from-evidence/docs/en.md, phases/19-capstone-projects/24-plan-execute-control-flow/code/main.py, phases/14-agent-engineering/11-planning-htn-and-evolutionary/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `python3 code/main.py` | Chạy demo bài học và in trace |
| `python3 -m unittest discover code/tests -v` | Chạy kiểm thử kế hoạch bằng chứng |
| `outputs/evidence-plan.json` | Được bài học 44 ghi, trạng thái ready hoặc blocked |

## Questions
type: qa
from: phases/14-agent-engineering/12-anthropic-workflow-patterns/docs/en.md, phases/14-agent-engineering/11-planning-htn-and-evolutionary/docs/en.md, phases/19-capstone-projects/24-plan-execute-control-flow/docs/en.md, phases/14-agent-engineering/44-plan-from-evidence/docs/en.md

- **Workflow hay agent?** Workflow khi bạn có thể liệt kê các bước. Agent khi bước tiếp theo phụ thuộc kết quả cuối.
- **Tại sao giới hạn lập lại kế hoạch và bước?** Lập lại kế hoạch có giới hạn thất bại nhanh hơn với lý do rõ hơn.
- **Tại sao ChatHTN đúng đắn?** Đầu ra LLM chỉ đi vào dưới dạng các phân rã ứng viên. Schema từ chối các phân rã không hợp lệ.
- **Những bước nào chạy cùng nhau?** Các bước trong cùng một đợt. Tích hợp chờ cả hai nhánh.

## Tips
type: tips
from: phases/14-agent-engineering/11-planning-htn-and-evolutionary/docs/en.md, phases/14-agent-engineering/12-anthropic-workflow-patterns/docs/en.md, phases/19-capstone-projects/24-plan-execute-control-flow/docs/en.md, phases/14-agent-engineering/44-plan-from-evidence/docs/en.md

- Bắt đầu với lời gọi API trực tiếp. Dùng ReAct hoặc ReWOO trước HTN.
- Định nghĩa hợp đồng trước các triển khai của nó.
- Cho mỗi hạng mục công việc một id, thay đổi, bằng chứng, dependency và chứng minh.
- Phát diff kế hoạch ở mỗi lần sửa đổi. Không viết lại kế hoạch âm thầm.
- Lưu kế hoạch cạnh công việc, không phải trong các ô đánh dấu chat.
