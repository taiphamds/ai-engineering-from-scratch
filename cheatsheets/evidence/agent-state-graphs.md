# Evidence: cheatsheets/agent-state-graphs.md

Abbreviations: L16 = phases/11-llm-engineering/16-langgraph-state-machines, L13 = phases/14-agent-engineering/13-langgraph-stateful-graphs, P = projects/durable-agent-jobs. d = docs/en.md, c = code/main.py, s = solution/.

## The parts of a state graph (concepts, 8)
- State dict có kiểu, mọi node nhận trạng thái đầy đủ: L16/d:24
- Node `state -> partial_state`, bước rời rạc: L16/d:25
- Cạnh tĩnh và có điều kiện với hàm router: L16/d:26
- Reducer `(old, new) -> merged`, mặc định ghi đè: L16/d:192, L16/d:42
- Thread `thread_id` xác định phạm vi checkpoint: L16/d:193
- Checkpoint khóa theo `(thread_id, checkpoint_id)`: L16/d:28, L16/d:194
- Send(node_name, state) song song: L16/d:57
- Subgraph đồ thị đã biên dịch làm node: L16/d:61, L13/d:115

## The four-node ReAct graph (annotated-code, 14 lines)
- State với add_messages: L16/c:41-42. nối thêm không ghi đè: L16/d:102
- should_continue: L16/c:86-88
- StateGraph, add_node agent/tools, ToolNode(TOOLS): L16/c:90-94
- set_entry_point, add_conditional_edges, add_edge: L16/c:95-97
- compile với MemorySaver và interrupt_before=["tools"]: L16/c:99-102. tạm dừng trước tác động phụ: L16/c:8-9

## ReAct loop with a checkpointer (architecture, 5 nodes, 5 edges)
- người dùng gọi với thread_id: L16/d:28
- agent gọi LLM: L16/d:48
- tools chạy tool_calls qua ToolNode: L16/d:49, L16/d:90
- END khi không có tool_calls, cạnh tĩnh quay lại từ tools: L16/d:50-51
- checkpointer ghi trạng thái sau mỗi lần chuyển node: L16/d:32

## Graph tasks (task-table, 8)
- configurable thread_id: L16/d:107
- app.stream stream_mode="updates": L16/d:108-111
- app.get_state(config): L16/c:130
- app.invoke(Command(resume=True), config): L16/d:132
- app.update_state(config, {"messages": ...}): L16/d:134
- list(app.get_state_history(config)): L16/d:142
- app.stream(None, target): L16/d:148, 152
- PostgresSaver.from_conn_string: L16/d:157-159

## Stream modes (comparison, 3 rows)
- Yield: delta, token, snapshot đầy đủ: L16/d:36
- Hình dạng: `{node_name: state_delta}`: L16/d:116
- Dùng cho: UI, streaming token, eval: L16/d:177

## Pause, approve, resume (flow, 6)
1. interrupt_before=["tools"] với checkpointer: L16/d:123-126
2. dừng trước node, trạng thái được lưu bền vững: L16/d:34, 137
3. "đang chờ phê duyệt": L16/d:34
4. tool_calls đang chờ từ app.get_state: L16/c:129-134
5. Command(resume=True), cùng thread_id: L16/d:34, 132
6. từ chối bằng thông điệp từ chối update_state: L16/d:133-134

## Stdlib graph: pause and resume (flow, 7)
1. _classify đặt route refund/bug/sales: L13/c:123-133
2. router add_conditional_edges trên route: L13/c:173-177
3. ticket BUG-...: L13/c:141-143
4. human_gate đặt _pause_reason khi không có human_approval: L13/c:151-154
5. Runner lưu rồi phát sinh PausedAtNode: L13/c:115-118
6. load_latest, human_approval True: L13/c:213-216
7. runner.run resume_from="send", state_override: L13/c:220-225

## Durable job states (architecture, 5 nodes, 5 edges)
- NewJob queued, phiên bản không: P/s/stage1.go:5-9
- ClaimJob queued sang running, LeaseUntil = now + ttl: P/s/stage2.go:6, 15-18
- ErrLimit ở giới hạn lần thử: P/s/stage2.go:12-13
- Finish running sang completed, LeaseUntil 0: P/s/stage3.go:3-9
- Reclaim running sang queued: P/s/stage3.go:12-18

## Run the job queue (command-table, 8)
- go build -o /tmp/durable-jobs .: P/README.md:31
- enqueue --store "$STORE" --input samples/jobs.json: P/README.md:33. id/text: P/API.md:7
- worker --max-jobs 100: P/README.md:34
- status: P/README.md:35. job, tác động và phạm vi: P/API.md:9
- --crash-after effect thoát 86: P/README.md:45, 51
- --now-ms 111 --lease-ms 10 phục hồi: P/README.md:47
- --crash-after claim trước đầu ra: P/README.md:51
- go run . demo: P/README.md:51

## Worker defaults (defaults, 7)
- --lease-ms 30000: P/API.md:14, P/s/main.go:68
- --max-attempts 3, job vẫn hiển thị ở giới hạn: P/s/main.go:69, P/README.md:72
- --max-jobs 1: P/s/main.go:70
- --delay-ms 0, khoảng 0..60000: P/s/main.go:71, P/API.md:14
- --now-ms -1 nghĩa là thời gian thực: P/s/main.go:67
- --store jobs-data: P/s/main.go:65
- snapshot 4 MiB, ErrLimit: P/README.md:72, P/s/stage4.go:35-36

## Troubleshooting (troubleshooting, 8)
- mất nửa lượt khi không có add_messages: L16/d:42
- không checkpointer nghĩa là không tiếp tục/du hành thời gian, MemorySaver cho kiểm thử: L16/d:175
- ngắt trước tác động phụ: L16/d:176, 179
- checkpoint quá nhỏ: L13/d:62
- node không xác định: L13/d:63
- hoàn thành cũ bị chặn: P/s/stage3.go:4-5, P/README.md:53
- payload thay đổi dưới ID hiện có gây xung đột, định danh mới: P/README.md:38, P/API.md:12
- tiêm crash thoát 86 theo thiết kế: P/API.md:3, P/README.md:51

## Q&A (qa, 6)
- None phát lại từ checkpoint: L16/d:152
- completed v4 sau crash: P/README.md:51. phiên bản tăng: P/s/stage2.go:15, P/s/stage3.go:9, 18
- ít nhất một lần: P/README.md:72
- bằng chứng ghi nhận bất biến idempotent: P/README.md:72
- Reclaim khi running và now >= LeaseUntil: P/s/stage3.go:12-13
- supervisor, swarm, phân cấp: L13/d:56-58

## Tips (tips, 6)
- đặt tên node: L16/d:172
- đưa plan và budget ra ngoài: L16/d:173
- ưu tiên chuỗi tuyến tính: L13/d:64
- phê duyệt trên cạnh đi vào node có tác động phụ: L16/d:176
- không NFS: P/README.md:70
- kho mới cho crash có thể lặp lại: P/README.md:40
