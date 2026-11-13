---
id: multi-agent
title: Multi-Agent Systems
code: MA
subtitle: Agent, bàn giao, trạng thái dùng chung và bộ điều phối. Chọn một mẫu, bỏ phiếu, checkpoint và sửa các lỗi đã biết.
hue: 290
sources: phases/16-multi-agent-and-swarms/01-why-multi-agent, phases/16-multi-agent-and-swarms/04-primitive-model, phases/16-multi-agent-and-swarms/05-supervisor-orchestrator-pattern, phases/16-multi-agent-and-swarms/06-hierarchical-architecture, phases/16-multi-agent-and-swarms/10-group-chat-speaker-selection, phases/16-multi-agent-and-swarms/11-handoffs-and-routines, phases/16-multi-agent-and-swarms/13-shared-memory-blackboard, phases/16-multi-agent-and-swarms/14-consensus-and-bft, phases/16-multi-agent-and-swarms/15-voting-debate-topology, phases/16-multi-agent-and-swarms/22-production-scaling-queues-checkpoints, phases/16-multi-agent-and-swarms/23-failure-modes-mast-groupthink, phases/16-multi-agent-and-swarms/24-evaluation-coordination-benchmarks
source_hash: a1efdb13bbf6ade7
---

## Four primitives
type: architecture
from: phases/16-multi-agent-and-swarms/04-primitive-model/docs/en.md, phases/16-multi-agent-and-swarms/04-primitive-model/code/main.py, phases/16-multi-agent-and-swarms/13-shared-memory-blackboard/docs/en.md, phases/16-multi-agent-and-swarms/22-production-scaling-queues-checkpoints/docs/en.md, phases/16-multi-agent-and-swarms/22-production-scaling-queues-checkpoints/code/main.py

```arch
node | orch | 2,1 | Orchestrator | static, handoff, selector
node | ckpt | 4,1 | CheckpointStore | thread_id, super_step
node | a | 1,2 | Agent: researcher | prompt + tools
node | b | 2,2 | Agent: writer | stateless
node | c | 3,2 | Agent: reviewer | stateless
node | pool | 2,3 | SharedState | message pool
node | bb | 1,3 | Blackboard | topic pub/sub
node | ver | 3,3 | Verifier | read only
edge | orch | b | runs
edge | orch | ckpt | each step
edge | a | b | handoff
edge | b | c | handoff
edge | b | pool | append
edge | a | bb | publish
edge | pool | ver | read
```

## Coordinate agents
type: task-table
from: phases/16-multi-agent-and-swarms/04-primitive-model/code/main.py, phases/16-multi-agent-and-swarms/05-supervisor-orchestrator-pattern/code/main.py, phases/16-multi-agent-and-swarms/10-group-chat-speaker-selection/code/main.py, phases/16-multi-agent-and-swarms/11-handoffs-and-routines/code/main.py, phases/16-multi-agent-and-swarms/13-shared-memory-blackboard/code/main.py

| Tác vụ | Mã |
|---|---|
| Chia sẻ một pool thông điệp | `state = SharedState()` rồi `state.append(<msg>)` |
| Chạy một thứ tự cố định | `StaticOrchestrator(<order>).run(team, state)` |
| Để agent chọn tiếp theo | `HandoffOrchestrator("<start>").run(team, state)` |
| Để một bộ chọn chọn tiếp theo | `LLMSelectorOrchestrator("<start>", round_robin_selector)` |
| Bàn giao với một công cụ | `def transfer_to_refunds() -> "Agent": return refund_agent` |
| Chạy một trò chuyện nhóm | `run_groupchat(AGENTS, <selector>, max_rounds=8, label="<label>")` |
| Phân tán các worker | `threading.Thread(target=w.run, args=(sq, results, i))` |
| Xuất bản vào một chủ đề | `bb.publish("<writer>", "<topic>", "<content>", "<prompt>")` |

## Vote, persist and protect
type: task-table
from: phases/16-multi-agent-and-swarms/14-consensus-and-bft/code/main.py, phases/16-multi-agent-and-swarms/22-production-scaling-queues-checkpoints/code/main.py, phases/16-multi-agent-and-swarms/23-failure-modes-mast-groupthink/code/main.py

| Tác vụ | Mã |
|---|---|
| Đếm các phiếu | `plurality(votes)` |
| Gán trọng số các phiếu theo độ tin cậy | `cp_wbft(votes, threshold=0.5)` |
| Lựa chọn không có người lãnh đạo | `decentllms(votes)` |
| Lưu một checkpoint | `store.write(thread_id, super_step, dict(state))` |
| Tiếp tục sau một sự cố | `store.latest(thread_id)` |
| Cấp cho một agent một hàng đợi | `AgentQueue("<agent_id>").enqueue(<msg>)` |
| Dừng một cơn bão thử lại | `if not breaker.allow(): ...` rồi `breaker.record(ok)` |

## One supervisor run
type: flow
from: phases/16-multi-agent-and-swarms/05-supervisor-orchestrator-pattern/code/main.py, phases/16-multi-agent-and-swarms/05-supervisor-orchestrator-pattern/docs/en.md

1. **Trưởng nhóm**: `plan(query)` tách truy vấn thành các câu hỏi phụ.
2. **Trưởng nhóm**: Khởi chạy một luồng `Worker` cho mỗi câu hỏi phụ.
3. **Worker**: Bắt đầu từ một ngữ cảnh mới với một câu hỏi hẹp.
4. **Worker**: Ghi một `WorkerResult` với tóm tắt và `tokens_spent`.
5. **Trưởng nhóm**: Join tất cả các luồng. Thời gian thực xấp xỉ worker chậm nhất.
6. **Trưởng nhóm**: `synthesize(query, results)` gộp các câu trả lời.
7. **Trưởng nhóm**: Báo cáo `wall_clock_seconds`, `total_tokens` và `worker_count`.

## Handoff loop (Swarm style)
type: annotated-code
lang: python
from: phases/16-multi-agent-and-swarms/11-handoffs-and-routines/code/main.py

```python
def run_swarm(start_agent: Agent, user_messages: list[str]) -> list[Msg]:
    history: list[Msg] = []
    active = start_agent                      # who holds the chat
    for user in user_messages:
        history.append(Msg(role="user", content=user))
        out = scripted_router(active, user)   # stands in for an LLM
        if isinstance(out, Agent):            # a tool returned an agent
            history.append(
                Msg(role="assistant", content=f"(handoff to {out.name})", sender=active.name)
            )
            active = out                      # switch the active agent
            out = scripted_router(active, user)
        history.append(Msg(role="assistant", content=str(out), sender=active.name))
    return history                            # nothing persists
```

## Confidence-weighted vote
type: annotated-code
lang: python
from: phases/16-multi-agent-and-swarms/14-consensus-and-bft/code/main.py

```python
def cp_wbft(votes: list[Vote], threshold: float = 0.5):
    weights: dict[str, float] = {}
    rep: dict[str, str] = {}
    for v in votes:
        key = v.canonical()                   # cluster equal answers
        weights[key] = weights.get(key, 0.0) + v.confidence
        rep.setdefault(key, v.answer)
    total = sum(weights.values()) or 1.0
    winner_key = max(weights, key=weights.get)
    if weights[winner_key] / total < threshold:
        return None, weights                  # too weak: retry or escalate
    return rep[winner_key], weights
```

## Pick a pattern
type: concepts
from: phases/16-multi-agent-and-swarms/01-why-multi-agent/docs/en.md, phases/16-multi-agent-and-swarms/05-supervisor-orchestrator-pattern/docs/en.md, phases/16-multi-agent-and-swarms/06-hierarchical-architecture/docs/en.md, phases/16-multi-agent-and-swarms/10-group-chat-speaker-selection/docs/en.md, phases/16-multi-agent-and-swarms/11-handoffs-and-routines/docs/en.md, phases/16-multi-agent-and-swarms/13-shared-memory-blackboard/docs/en.md

- **Pipeline**: Mỗi agent biến đổi và chuyển tiếp. Một giai đoạn thất bại chặn phần còn lại.
- **Fan-out / fan-in**: Tách thành các agent song song, rồi gộp. Cho các tác vụ phụ độc lập.
- **Supervisor**: Trưởng nhóm lập kế hoạch, giao việc và tổng hợp. Không phù hợp cho các tác vụ tuần tự.
- **Phân cấp**: Các supervisor trên các supervisor. Chỉ các lá làm việc.
- **Trò chuyện nhóm**: Các bên ngang hàng chia sẻ một pool. Một bộ chọn chọn người nói tiếp theo.
- **Bàn giao**: Agent đang hoạt động gọi một công cụ trả về agent tiếp theo.
- **Blackboard**: Pub/sub chủ đề. Thắng với nhiều agent trong các lần chạy dài.
- **Đơn agent**: Dưới 20 lần gọi công cụ và 100k token, giữ đơn agent.

## Defaults in the code
type: defaults
from: phases/16-multi-agent-and-swarms/04-primitive-model/code/main.py, phases/16-multi-agent-and-swarms/10-group-chat-speaker-selection/code/main.py, phases/16-multi-agent-and-swarms/14-consensus-and-bft/code/main.py, phases/16-multi-agent-and-swarms/15-voting-debate-topology/code/main.py, phases/16-multi-agent-and-swarms/23-failure-modes-mast-groupthink/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `max_steps` | 10 | Mỗi `run` của bộ điều phối |
| `max_rounds` | 8 | Giới hạn bản demo trò chuyện nhóm |
| `TERMINATE` | TERMINATE | Token kết thúc một trò chuyện nhóm |
| `threshold` | 0.5 | Tỷ phần chấp nhận `cp_wbft` |
| `rounds` | 2 | Các vòng tranh luận cấu trúc liên kết đồ thị |
| `failure_threshold` | 0.5 | Breaker mở trên tỷ lệ lỗi này |
| `window_size` | 20 | Các kết quả breaker trong cửa sổ |
| `open_cooldown_s` | 0.5 | Số giây trước khi nửa mở |

## Troubleshooting
type: troubleshooting
from: phases/16-multi-agent-and-swarms/05-supervisor-orchestrator-pattern/docs/en.md, phases/16-multi-agent-and-swarms/06-hierarchical-architecture/docs/en.md, phases/16-multi-agent-and-swarms/10-group-chat-speaker-selection/docs/en.md, phases/16-multi-agent-and-swarms/11-handoffs-and-routines/docs/en.md, phases/16-multi-agent-and-swarms/13-shared-memory-blackboard/docs/en.md, phases/16-multi-agent-and-swarms/14-consensus-and-bft/docs/en.md, phases/16-multi-agent-and-swarms/23-failure-modes-mast-groupthink/docs/en.md, phases/16-multi-agent-and-swarms/15-voting-debate-topology/docs/en.md, phases/16-multi-agent-and-swarms/04-primitive-model/code/main.py

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Một agent nói mỗi lượt | Người nói chiếm ưu thế trong bộ chọn | Thêm cân bằng người nói vào bộ chọn |
| Ngữ cảnh tăng mỗi lượt | Mọi agent đọc mọi thông điệp | Cấp cho các agent các phép chiếu |
| Hai agent bàn giao qua lại | Vòng lặp bàn giao | Giới hạn `max_steps` trên bộ điều phối |
| Một con số sai lan sang tất cả | Đầu độc bộ nhớ trong trạng thái dùng chung | Nguồn gốc, chỉ nối thêm, bộ xác minh chỉ đọc |
| Đa số cùng sai | Đồng nhất, cùng mô hình nền | Kết hợp các mô hình nền |
| Các worker nghiên cứu sai mục tiêu | Phân chia của người quản lý lệch khỏi mục tiêu | Thêm một worker câu hỏi canary |
| Các worker bất đồng, một bên thắng | Xung đột tổng hợp âm thầm | Hỏi lại hoặc báo cáo bất đồng |
| Tải phía sau tăng 10x | Cơn bão thử lại | Circuit breaker, số lần thử lại có giới hạn |

## Glossary
type: glossary
from: phases/16-multi-agent-and-swarms/14-consensus-and-bft/docs/en.md, phases/16-multi-agent-and-swarms/23-failure-modes-mast-groupthink/docs/en.md, phases/16-multi-agent-and-swarms/24-evaluation-coordination-benchmarks/docs/en.md, phases/16-multi-agent-and-swarms/22-production-scaling-queues-checkpoints/docs/en.md

- **BFT**: Khả năng chịu lỗi Byzantine. Chịu được `f < n/3` nút lỗi.
- **CP-WBFT**: Confidence-Probed Weighted BFT. Các phiếu được gán trọng số theo độ tin cậy.
- **MAST**: Phân loại thất bại. Đặc tả, phối hợp, xác minh.
- **MARBLE**: MultiAgentBench. Các cấu trúc liên kết sao, chuỗi, cây và đồ thị.
- **Super-step**: Đơn vị công việc giữa hai checkpoint.
- **Mẫu outbox**: Ghi ý định tác dụng phụ trước. Một bộ thực thi riêng chạy nó.

## Q&A
type: qa
from: phases/16-multi-agent-and-swarms/05-supervisor-orchestrator-pattern/docs/en.md, phases/16-multi-agent-and-swarms/13-shared-memory-blackboard/docs/en.md, phases/16-multi-agent-and-swarms/14-consensus-and-bft/docs/en.md, phases/16-multi-agent-and-swarms/15-voting-debate-topology/docs/en.md, phases/16-multi-agent-and-swarms/23-failure-modes-mast-groupthink/docs/en.md

- **Đa agent tốn bao nhiêu?** Khoảng 15 lần số token của một agent đơn.
- **Tại sao bộ xác minh không được ghi?** Khi đó một pool bị đầu độc không thể đầu độc nó.
- **Ngưỡng nào cho 5 đến 7 người bỏ phiếu?** 0.5 đến 0.67. Dưới mức đó, chuyển cấp.
- **Thêm agent hay các mô hình khác?** Các mô hình khác. Ba mô hình đánh bại năm bản sao của một mô hình.
- **Thất bại phổ biến nhất?** Các vấn đề đặc tả, 41.77% thất bại MAST.

## Tips
type: tips
from: phases/16-multi-agent-and-swarms/04-primitive-model/docs/en.md, phases/16-multi-agent-and-swarms/06-hierarchical-architecture/docs/en.md, phases/16-multi-agent-and-swarms/14-consensus-and-bft/docs/en.md, phases/16-multi-agent-and-swarms/15-voting-debate-topology/docs/en.md, phases/16-multi-agent-and-swarms/22-production-scaling-queues-checkpoints/docs/en.md

- Trạng thái dùng chung là phần có trạng thái duy nhất. Tìm lỗi ở đó trước.
- Giữ các hệ phân cấp ở độ sâu 2 hoặc thấp hơn.
- Giới hạn các vòng tranh luận ở 2 hoặc 3.
- Qua khoảng 4 agent trong một đồ thị, chi phí phối hợp tăng.
- Sử dụng I/O bất đồng bộ cho các lần gọi LLM. Mỗi luồng tốn khoảng 1MB.
- Đặt một khóa khử trùng lặp trong mọi lần gọi có tác dụng phụ.
