---
id: agent-state-graphs
title: Agent State Machines and Durable Graphs
code: AM
subtitle: Trạng thái, node, cạnh, reducer, checkpoint, ngắt và phục hồi job có lease. LangGraph và hàng đợi job Go.
hue: 165
sources: phases/11-llm-engineering/16-langgraph-state-machines, phases/14-agent-engineering/13-langgraph-stateful-graphs, projects/durable-agent-jobs
source_hash: 9903f6332bc1bd69
---

## The parts of a state graph
type: concepts
from: phases/11-llm-engineering/16-langgraph-state-machines/docs/en.md, phases/14-agent-engineering/13-langgraph-stateful-graphs/docs/en.md

- **Trạng thái**: dict có kiểu chảy qua đồ thị. Mỗi node nhận trạng thái đầy đủ.
- **Node**: hàm `state -> partial_state`. Một bước rời rạc.
- **Cạnh**: cạnh tĩnh đi đến một node. Cạnh có điều kiện gọi hàm router.
- **Reducer**: `(old, new) -> merged` mỗi trường. Mặc định là ghi đè.
- **Thread**: chuỗi `thread_id` xác định phạm vi mọi checkpoint của một phiên.
- **Checkpoint**: trạng thái đầy đủ sau một node, khóa theo `(thread_id, checkpoint_id)`.
- **Send**: node trả về `Send(node_name, state)` để chạy các node song song.
- **Đồ thị con**: đồ thị đã biên dịch được dùng làm một node trong đồ thị khác.

## The four-node ReAct graph
type: annotated-code
lang: python
from: phases/11-llm-engineering/16-langgraph-state-machines/code/main.py, phases/11-llm-engineering/16-langgraph-state-machines/docs/en.md

```python
class State(TypedDict):
    messages: Annotated[list[AnyMessage], add_messages]  # append, not overwrite
def should_continue(state: State) -> str:
    last = state["messages"][-1]
    return "tools" if getattr(last, "tool_calls", None) else END
graph = StateGraph(State)
graph.add_node("agent", agent_node)  # calls the LLM
graph.add_node("tools", ToolNode(TOOLS))  # runs tool_calls
graph.set_entry_point("agent")
graph.add_conditional_edges("agent", should_continue, {"tools": "tools", END: END})
graph.add_edge("tools", "agent")  # static edge back
app = graph.compile(checkpointer=MemorySaver(),
                    interrupt_before=["tools"])  # pause before side effects
```

## ReAct loop with a checkpointer
type: architecture
from: phases/11-llm-engineering/16-langgraph-state-machines/docs/en.md

```arch
node | user | 1,1 | User | thread_id | client
node | agent | 2,1 | agent | calls the LLM | model
node | tools | 3,1 | tools | ToolNode | process
node | end | 2,2 | END | no tool_calls |
node | ckpt | 3,2 | Checkpointer | state after each node | store
edge | user | agent | messages
edge | agent | tools | tool_calls
edge | tools | agent | tool results
edge | agent | end | done
edge | tools | ckpt | save
```

## Graph tasks
type: task-table
from: phases/11-llm-engineering/16-langgraph-state-machines/docs/en.md, phases/11-llm-engineering/16-langgraph-state-machines/code/main.py

| Tác vụ | Mã |
|---|---|
| Đặt thread | `{"configurable": {"thread_id": "<id>"}}` |
| Stream delta | `app.stream(<state>, config, stream_mode="updates")` |
| Đọc trạng thái đã tạm dừng | `app.get_state(config)` |
| Phê duyệt và tiếp tục | `app.invoke(Command(resume=True), config)` |
| Từ chối với thông điệp | `app.update_state(config, {"messages": [...]})` |
| Liệt kê checkpoint | `list(app.get_state_history(config))` |
| Phát lại từ checkpoint | `app.stream(None, <old_config>)` |
| Kho Postgres | `PostgresSaver.from_conn_string(<url>)` |

## Stream modes
type: comparison
from: phases/11-llm-engineering/16-langgraph-state-machines/docs/en.md

| Yếu tố | `updates` | `messages` | `values` |
|---|---|---|---|
| Yield | Delta trạng thái | Token LLM | Snapshot đầy đủ |
| Hình dạng | `{node_name: state_delta}` | Token trong các node mô hình | Toàn bộ trạng thái |
| Dùng cho | UI | Streaming token | Eval |

## Pause, approve, resume
type: flow
from: phases/11-llm-engineering/16-langgraph-state-machines/docs/en.md, phases/11-llm-engineering/16-langgraph-state-machines/code/main.py

1. **Biên dịch**: đặt `interrupt_before=["tools"]` và checkpointer.
2. **Chạy**: đồ thị dừng trước `tools`. Trạng thái được lưu bền vững.
3. **API**: trả lời người dùng bằng "đang chờ phê duyệt".
4. **Người đánh giá**: đọc `tool_calls` đang chờ từ `app.get_state(config)`.
5. **Phê duyệt**: gửi `Command(resume=True)` trên cùng `thread_id`.
6. **Từ chối**: ghi thông điệp từ chối bằng `app.update_state`, rồi tiếp tục.

## Stdlib graph: pause and resume
type: flow
from: phases/14-agent-engineering/13-langgraph-stateful-graphs/code/main.py, phases/14-agent-engineering/13-langgraph-stateful-graphs/docs/en.md

1. **classify**: đặt `route` thành refund, bug hoặc sales.
2. **Router**: `add_conditional_edges` chọn node nhánh từ `route`.
3. **Nhánh**: ghi `ticket` như `BUG-...`.
4. **human_gate**: không `human_approval`, nên nó đặt `_pause_reason`.
5. **Runner**: lưu trạng thái, rồi phát sinh `PausedAtNode`.
6. **Con người**: `load_latest(session)`, đặt `human_approval` thành True.
7. **Tiếp tục**: `runner.run(..., resume_from="send", state_override=...)`.

## Durable job states
type: architecture
from: projects/durable-agent-jobs/solution/stage1.go, projects/durable-agent-jobs/solution/stage2.go, projects/durable-agent-jobs/solution/stage3.go

```arch
node | new | 1,1 | NewJob | version 0 |
node | q | 2,1 | queued | waits for a claim | queue
node | r | 3,1 | running | LeaseUntil = now + ttl | process
node | c | 4,1 | completed | LeaseUntil 0 | store
node | lim | 2,2 | ErrLimit | Attempts at cap |
edge | new | q |
edge | q | r | ClaimJob
edge | r | c | Finish
edge | r | q | Reclaim
edge | q | lim | cap
```

## Run the job queue
type: command-table
from: projects/durable-agent-jobs/README.md, projects/durable-agent-jobs/API.md

| Lệnh | Chức năng |
|---|---|
| `go build -o /tmp/durable-jobs .` | Build worker tham chiếu |
| `enqueue --store "$STORE" --input samples/jobs.json` | Thêm bản ghi id/text |
| `worker --store "$STORE" --max-jobs 100` | Nhận và chạy job |
| `status --store "$STORE"` | Hiển thị job, tác động và phạm vi |
| `worker ... --crash-after effect` | Thoát 86 sau bằng chứng ghi nhận |
| `worker ... --now-ms 111 --lease-ms 10` | Phục hồi quyền nhận đã hết hạn |
| `--crash-after claim` | Crash trước khi có bất kỳ đầu ra nào |
| `go run . demo` | Chuỗi crash tác động tự động |

## Worker defaults
type: defaults
from: projects/durable-agent-jobs/API.md, projects/durable-agent-jobs/solution/main.go, projects/durable-agent-jobs/solution/stage4.go, projects/durable-agent-jobs/README.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `--lease-ms` | 30000 | Lease quyền nhận tính bằng mili giây |
| `--max-attempts` | 3 | Job vẫn hiển thị ở giới hạn |
| `--max-jobs` | 1 | Job mỗi lời gọi worker |
| `--delay-ms` | 0 | Khoảng 0..60000 |
| `--now-ms` | -1 | Nghĩa là thời gian thực hiện tại |
| `--store` | jobs-data | Thư mục cục bộ |
| Kích thước snapshot | 4 MiB | `ErrLimit` khi vượt |

## Troubleshooting
type: troubleshooting
from: phases/11-llm-engineering/16-langgraph-state-machines/docs/en.md, phases/14-agent-engineering/13-langgraph-stateful-graphs/docs/en.md, projects/durable-agent-jobs/README.md, projects/durable-agent-jobs/API.md, projects/durable-agent-jobs/solution/stage3.go

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| Mất nửa lượt | Không có reducer `add_messages` | `Annotated[list, add_messages]` |
| Không tiếp tục hoặc du hành thời gian | Không checkpointer | `MemorySaver` trong kiểm thử, kho thực trong prod |
| Tác hại trước phê duyệt | Ngắt sau tác động phụ | Ngắt trước node tác động phụ |
| Mất trạng thái công cụ khi tiếp tục | Checkpoint quá nhỏ | Tuần tự hóa trạng thái đầy đủ |
| Tiếp tục cho kết quả mới | Node không xác định | Ghi lại seed, đồng hồ và phản hồi API |
| Worker cũ hoàn thành thất bại | Phiên bản hoặc lease thay đổi | Đúng dự kiến. `Finish` chặn worker cũ |
| Enqueue `conflict` | Văn bản thay đổi dưới ID cũ | Dùng định danh mới |
| Mã thoát 86 | Đã đặt `--crash-after` | Đúng dự kiến. Chạy worker lại |

## Q&A
type: qa
from: phases/11-llm-engineering/16-langgraph-state-machines/docs/en.md, phases/14-agent-engineering/13-langgraph-stateful-graphs/docs/en.md, projects/durable-agent-jobs/README.md, projects/durable-agent-jobs/solution/stage2.go, projects/durable-agent-jobs/solution/stage3.go

- **`None` làm đầu vào làm gì?** Nó phát lại từ checkpoint đã cho.
- **Tại sao completed v4 sau một lần crash?** Claim, reclaim, claim và finish mỗi cái thêm 1.
- **Thực thi có đúng một lần không?** Không. Nó ít nhất một lần.
- **Tại sao không có bằng chứng ghi nhận trùng?** Bằng chứng ghi nhận bất biến cục bộ làm tác động idempotent.
- **Khi nào `Reclaim` kích hoạt?** Trên job đang chạy với `now` tại hoặc sau `LeaseUntil`.
- **Ba cấu trúc liên kết nào?** Supervisor, swarm và phân cấp.

## Tips
type: tips
from: phases/11-llm-engineering/16-langgraph-state-machines/docs/en.md, phases/14-agent-engineering/13-langgraph-stateful-graphs/docs/en.md, projects/durable-agent-jobs/README.md

- Đặt tên node trước. Mỗi quyết định hoặc tác động phụ là một node.
- Đưa trường tác vụ như `plan` và `budget` ra khỏi `messages`.
- Ưu tiên chuỗi tuyến tính với nhánh thỉnh thoảng.
- Đặt phê duyệt trên cạnh đi vào node có tác động phụ.
- Không đặt kho job trên NFS.
- Dùng kho mới cho mỗi kiểm thử crash có thể lặp lại.
