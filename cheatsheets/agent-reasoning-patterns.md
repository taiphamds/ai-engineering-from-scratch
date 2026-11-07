---
id: agent-reasoning-patterns
title: ReAct, ReWOO, Reflexion and Tree of Thoughts
code: RR
subtitle: Chọn, xây dựng và dừng vòng lặp suy luận agent. ReAct, ReWOO, Reflexion, ToT, LATS, Self-Refine, CRITIC và CoT.
hue: 280
sources: phases/14-agent-engineering/01-the-agent-loop, phases/14-agent-engineering/02-rewoo-plan-and-execute, phases/14-agent-engineering/03-reflexion-verbal-rl, phases/14-agent-engineering/04-tree-of-thoughts-lats, phases/14-agent-engineering/05-self-refine-and-critic, phases/11-llm-engineering/02-few-shot-cot
source_hash: f39d998186f057e3
---

## Four patterns side by side
type: comparison
span: 2
from: phases/14-agent-engineering/01-the-agent-loop/docs/en.md, phases/14-agent-engineering/02-rewoo-plan-and-execute/docs/en.md, phases/14-agent-engineering/03-reflexion-verbal-rl/docs/en.md, phases/14-agent-engineering/04-tree-of-thoughts-lats/docs/en.md, phases/11-llm-engineering/02-few-shot-cot/docs/en.md

| Yếu tố | ReAct | ReWOO | Reflexion | ToT / LATS |
|---|---|---|---|---|
| Vai trò | Suy nghĩ, Hành động, Quan sát | Bộ lập kế hoạch, Worker, Bộ giải | Actor, Bộ đánh giá, Bộ tự phản tư | Chính sách, hàm giá trị, tìm kiếm |
| Lời gọi LLM | Một cho mỗi bước | Một kế hoạch, một lần giải | Một lượt chạy cho mỗi lần thử | Một cho mỗi node |
| Quan sát | Trong mọi bước | Không trong bộ lập kế hoạch | Dưới dạng phản tư trong lần thử tiếp theo | Trộn vào hàm giá trị |
| Chi phí token | Tăng theo độ sâu | Ít hơn khoảng 5x trên HotpotQA | Tăng theo buffer | 100-1000x CoT |
| Kết quả bài báo | ALFWorld +34 điểm | HotpotQA +4 độ chính xác | Đánh bại ReAct trên ALFWorld | Game of 24: 4% lên 74% |
| Thất bại chính | Bùng nổ độ dài vòng lặp | Kế hoạch tĩnh | Mục nát bộ nhớ | Bộ đánh giá nhiễu |

## Use each pattern when
type: concepts
from: phases/14-agent-engineering/02-rewoo-plan-and-execute/docs/en.md, phases/14-agent-engineering/03-reflexion-verbal-rl/docs/en.md, phases/14-agent-engineering/04-tree-of-thoughts-lats/docs/en.md, phases/14-agent-engineering/05-self-refine-and-critic/docs/en.md

- **ReAct**: tác vụ ngắn, môi trường chưa biết, xử lý ngoại lệ phản ứng.
- **ReWOO**: tác vụ có cấu trúc với công cụ đã biết và bằng chứng song song.
- **Plan-and-Execute**: như ReWOO, với lập lại kế hoạch sau thực thi một phần.
- **Plan-and-Act**: chân trời dài (>30 bước), dùng web, di động hoặc máy tính.
- **Reflexion**: tín hiệu thất bại rõ ràng và lớp tác vụ lặp lại.
- **ToT / LATS**: hàm giá trị rẻ, đáng tin cậy. Tính đúng đắn quan trọng hơn thời gian thực.
- **Self-Refine**: không có bộ xác minh bên ngoài. Một mô hình sinh và phê bình.
- **CRITIC**: có bộ xác minh bên ngoài: tìm kiếm, mã, máy tính, kiểm thử.

## ReAct loop: AgentLoop.run
type: flow
from: phases/14-agent-engineering/01-the-agent-loop/code/main.py, phases/14-agent-engineering/01-the-agent-loop/docs/en.md

1. **Người dùng**: thông điệp đi vào lịch sử dưới dạng lượt `user`.
2. **LLM**: `respond(history)` trả về suy nghĩ và hành động, hoặc `finish`.
3. **ToolRegistry**: `dispatch(call)` chạy công cụ theo tên.
4. **Bộ định dạng**: công cụ sai hoặc đối số sai trả về chuỗi `error:`, không phải crash.
5. **Vòng lặp**: lượt hành động và quan sát của nó đi vào lịch sử. Đến bước 2.
6. **Dừng**: `finish`, không lời gọi công cụ, số lượt tối đa, token tối đa hoặc guardrail kích hoạt.
7. **Ngân sách**: sau `max_turns`, vòng lặp trả về "hết ngân sách".

## ReWOO: plan, fetch, solve
type: architecture
from: phases/14-agent-engineering/02-rewoo-plan-and-execute/code/main.py, phases/14-agent-engineering/02-rewoo-plan-and-execute/docs/en.md

```arch
node | q | 1,2 | Question | user_question | client
node | plan | 2,2 | Planner | plan DAG, no observations | model
node | e1 | 3,1 | Worker E1 | search capital | process
node | e2 | 3,2 | Worker E2 | population of #E1 | process
node | e3 | 3,3 | Worker E3 | round_million #E2 | process
node | solve | 4,2 | Solver | question, plan, evidence | model
edge | q | plan |
edge | plan | e1 | topological
edge | e1 | e2 | #E1
edge | e2 | e3 | #E2
edge | e3 | solve | evidence
```

## Reflexion trial
type: flow
from: phases/14-agent-engineering/03-reflexion-verbal-rl/code/main.py, phases/14-agent-engineering/03-reflexion-verbal-rl/docs/en.md

1. **Actor**: `actor.act(memory)` trả về quỹ đạo ứng viên.
2. **Bộ đánh giá**: `binary_evaluator(attempt, TARGET)` trả về thành công và delta.
3. **Bộ tự phản tư**: viết một dòng, ví dụ "chọn giá trị lớn hơn".
4. **EpisodicMemory**: `memory.add` lưu nó. Mục cũ nhất bị bỏ khi vượt `max_len`.
5. **Lần thử tiếp theo**: bắt đầu mới nhưng thấy các phản tư. Thành công kết thúc lượt chạy.

## LATS: one MCTS iteration
type: flow
from: phases/14-agent-engineering/04-tree-of-thoughts-lats/docs/en.md, phases/14-agent-engineering/04-tree-of-thoughts-lats/code/main.py

1. **Chọn**: đi từ gốc đến lá theo `Q(s, a) + c * sqrt(ln N(s) / N(s, a))`.
2. **Mở rộng**: sinh K con bằng chính sách.
3. **Mô phỏng**: rollout từ một con. Chấm điểm lá bằng hàm giá trị.
4. **Truyền ngược**: cộng 1 vào `visits` và phần thưởng vào `value_sum` trên đường đi.

## Tasks in code
type: task-table
from: phases/14-agent-engineering/01-the-agent-loop/code/main.py, phases/14-agent-engineering/02-rewoo-plan-and-execute/code/main.py, phases/14-agent-engineering/03-reflexion-verbal-rl/code/main.py, phases/14-agent-engineering/04-tree-of-thoughts-lats/code/main.py, phases/14-agent-engineering/05-self-refine-and-critic/code/main.py

| Tác vụ | Mã |
|---|---|
| Đăng ký công cụ | `tools.register("calculator", calculator)` |
| Sắp thứ tự DAG kế hoạch | `topological(plan)` |
| Điền tham chiếu #E | `resolve_references(value, evidence)` |
| Reflexion với bộ nhớ | `run_reflexion(max_trials=4, use_memory=True)` |
| ToT theo chiều rộng trước | `tot_bfs(root_tot)` |
| Tìm kiếm LATS | `mcts(root_lats, iterations=80, rng=rng)` |
| Vòng lặp CRITIC | `run_loop("world facts", use_critic=True)` |

## CoT escalation pipeline
type: annotated-code
lang: python
from: phases/11-llm-engineering/02-few-shot-cot/code/advanced_prompting.py, phases/11-llm-engineering/02-few-shot-cot/docs/en.md

```python
single_answer, _ = few_shot_cot_solve(question, examples, client, model)  # temperature 0.0
sc_answer, confidence, reasonings, votes = self_consistency_solve(
    question, examples, client, model, n_samples=5
)                                                   # temperature 0.7, majority vote
if confidence >= 0.8 and single_answer == sc_answer:
    return sc_answer                                # 4 of 5 samples agree
tot_answer, tot_reasoning = tree_of_thought_solve(
    question, client, model, breadth=3, depth=2
)                                                   # escalate hard problems
```

## Prompt reasoning ladder (GPT-5, GSM8K)
type: comparison
from: phases/11-llm-engineering/02-few-shot-cot/docs/en.md

| Yếu tố | Zero-Shot CoT | Few-Shot CoT | Self-Consistency (N=5) | Tree-of-Thought |
|---|---|---|---|---|
| Lời gọi API | 1 | 1 | 5 | 10-40+ |
| Chi phí token bổ sung | 50-200 token | 300-600 token | Chi phí token 5x | Chi phí token 10-40x |
| Độ chính xác | 97% | 98% | 98.5% | 74% trên Game of 24 |
| Tốt nhất cho | Tăng suy luận nhanh | Độ chính xác tối đa một lời gọi | Suy luận hệ trọng | Bài toán tìm kiếm/lập kế hoạch |

## Defaults in the lesson code
type: defaults
from: phases/14-agent-engineering/01-the-agent-loop/code/main.py, phases/14-agent-engineering/03-reflexion-verbal-rl/code/main.py, phases/14-agent-engineering/04-tree-of-thoughts-lats/code/main.py, phases/14-agent-engineering/05-self-refine-and-critic/code/main.py, phases/11-llm-engineering/02-few-shot-cot/code/advanced_prompting.py, phases/11-llm-engineering/02-few-shot-cot/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `max_turns` | 12 | Ngân sách lượt AgentLoop. Demo đặt 10 |
| `max_len` | 6 | Kích thước EpisodicMemory |
| `max_iters` | 4 | Giới hạn vòng lặp refine trong `run_loop` |
| `c` trong `uct` | 1.4 | Trọng số khám phá |
| `max_expansions_per_level` | 8 | Chiều rộng biên ToT BFS |
| `max_depth` | 3 | Độ sâu ToT BFS |
| `n_samples` | 5 | Phiếu self-consistency |
| `temperature` | 0.7 | Các đường đi lấy mẫu. Ở 0.0, mọi mẫu khớp |

## Troubleshooting
type: troubleshooting
from: phases/14-agent-engineering/01-the-agent-loop/docs/en.md, phases/14-agent-engineering/02-rewoo-plan-and-execute/code/main.py, phases/14-agent-engineering/03-reflexion-verbal-rl/docs/en.md, phases/14-agent-engineering/04-tree-of-thoughts-lats/docs/en.md, phases/14-agent-engineering/05-self-refine-and-critic/docs/en.md

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| Agent ảo giác thành công trên lỗi 400 | Lỗi không được đưa trở lại | Biến mỗi lỗi thành chuỗi quan sát |
| Trang web ra lệnh cho agent | Ranh giới tin cậy sụp đổ | Chỉ chỉ dẫn trực tiếp của người dùng được tính là quyền cho phép |
| "cyclic plan or unresolved reference" | Bước tham chiếu node thiếu | Sửa tham chiếu #E trong kế hoạch |
| Chạy lại chậm hơn, lời khuyên cũ | Mục nát bộ nhớ | Nén hoặc TTL trên phản tư |
| Phản tư không hữu ích | Thất bại bên ngoài, mạng ngừng hoạt động | Không lưu các lượt chạy chập chờn đơn lẻ |
| Phê bình luôn nói có vẻ tốt | Vòng lặp phê duyệt máy móc | Dùng prompt có cấu trúc khác nhau |
| Tìm kiếm tìm câu trả lời sai đạt điểm tốt | Bộ đánh giá nhiễu | Chỉ dùng tìm kiếm với hàm giá trị đáng tin cậy |

## Questions
type: qa
from: phases/14-agent-engineering/02-rewoo-plan-and-execute/docs/en.md, phases/14-agent-engineering/04-tree-of-thoughts-lats/docs/en.md, phases/14-agent-engineering/05-self-refine-and-critic/docs/en.md, phases/11-llm-engineering/02-few-shot-cot/docs/en.md

- **Tại sao ReWOO dùng ít token hơn?** Prompt ReAct mang mọi bước trước. Worker ReWOO chỉ nhận lời gọi công cụ.
- **Tại sao mô hình 7B có thể lập kế hoạch?** Bộ lập kế hoạch không thấy quan sát. Nó học từ kế hoạch giáo viên 175B.
- **LATS thêm gì vào ToT?** MCTS. LLM là chính sách, hàm giá trị và bộ tự phản tư.
- **Tại sao Self-Refine giữ lịch sử?** Refine thấy đầu ra và phê bình trước. Không có lịch sử, chất lượng giảm mạnh.
- **Tại sao CRITIC thay vì Self-Refine?** Ảo giác thường trông thuyết phục với mô hình tạo ra nó.
- **Thêm CoT vào mô hình suy luận?** Không. o-series và DeepSeek-R1 chạy CoT bên trong.

## Tips
type: tips
from: phases/14-agent-engineering/02-rewoo-plan-and-execute/docs/en.md, phases/14-agent-engineering/04-tree-of-thoughts-lats/outputs/skill-search-policy.md, phases/14-agent-engineering/05-self-refine-and-critic/docs/en.md

- Bắt đầu bằng mẫu đơn giản nhất. Một lời gọi công cụ cộng tóm tắt không cần ReWOO.
- Dừng vòng lặp refine khi bộ xác minh đạt. Đồng thời giới hạn nó bằng `max_iterations`.
- Giữ hệ số phân nhánh K ở 3-5. K=10 làm chi phí bùng nổ.
