---
id: orchestration-patterns
title: Orchestration Patterns Compared
code: OP
subtitle: Chọn supervisor, swarm, phân cấp, tranh luận hoặc một workflow đơn giản. Python stdlib từ các bài học.
hue: 285
sources: phases/14-agent-engineering/28-orchestration-patterns, phases/16-multi-agent-and-swarms/05-supervisor-orchestrator-pattern, phases/16-multi-agent-and-swarms/06-hierarchical-architecture, phases/16-multi-agent-and-swarms/09-parallel-swarm-networks, phases/14-agent-engineering/12-anthropic-workflow-patterns
source_hash: c3f552bc4f7bff2a
---

## Four topologies side by side
type: comparison
span: 2
from: phases/14-agent-engineering/28-orchestration-patterns/docs/en.md, phases/16-multi-agent-and-swarms/09-parallel-swarm-networks/docs/en.md, phases/16-multi-agent-and-swarms/06-hierarchical-architecture/docs/en.md

| Yếu tố | Supervisor-worker | Swarm | Phân cấp | Tranh luận |
|---|---|---|---|---|
| Ai định tuyến | Một LLM trung tâm | Không có router trung tâm | Các supervisor của supervisor | Các bên đề xuất song song |
| Các agent nói chuyện | Chỉ qua supervisor | Bàn giao trực tiếp | Chỉ các lá làm việc | Phê bình chéo |
| Trace demo | Sạch nhất | Ngắn nhất | Sâu nhất | Đắt nhất |
| Phù hợp | 2-4 chuyên gia | Độ trễ hơn độ rõ ràng suy luận | Các quần thể agent lớn | Độ chính xác hơn chi phí |
| Điểm yếu | Supervisor là nút thắt | Khó suy luận về | Lệch phân rã | Chi phí |
| Các framework | LangGraph `create_supervisor` | Cấu trúc liên kết swarm LangGraph | Các đồ thị con hoặc crew lồng nhau | Tùy chỉnh |

## Decision order
type: flow
from: phases/14-agent-engineering/28-orchestration-patterns/docs/en.md

1. **Đơn agent**: bắt đầu với các mẫu workflow từ Bài học 12.
2. **Supervisor-worker**: khi bạn có 2-4 chuyên gia.
3. **Swarm**: khi độ trễ quan trọng hơn độ rõ ràng suy luận.
4. **Phân cấp**: chỉ khi ngân sách ngữ cảnh supervisor thất bại.
5. **Tranh luận**: khi độ chính xác quan trọng hơn chi phí.

## Supervisor with parallel workers
type: architecture
from: phases/16-multi-agent-and-swarms/05-supervisor-orchestrator-pattern/docs/en.md, phases/16-multi-agent-and-swarms/05-supervisor-orchestrator-pattern/code/main.py

```arch
node | q | 1,2 | User query | | client
node | plan | 2,2 | Lead.plan | 3 sub-questions | model
node | w0 | 3,1 | Worker 0 | fresh context | process
node | w1 | 3,2 | Worker 1 | fresh context | process
node | w2 | 3,3 | Worker 2 | fresh context | process
node | syn | 4,2 | Lead synthesizes | summaries only | model
edge | q | plan |
edge | plan | w0 | sub_q
edge | plan | w1 | sub_q
edge | plan | w2 | sub_q
edge | w0 | syn | summary
edge | w1 | syn | summary
edge | w2 | syn | summary
```

## Use each pattern when
type: tips
from: phases/14-agent-engineering/12-anthropic-workflow-patterns/docs/en.md, phases/16-multi-agent-and-swarms/05-supervisor-orchestrator-pattern/docs/en.md, phases/16-multi-agent-and-swarms/09-parallel-swarm-networks/docs/en.md, phases/16-multi-agent-and-swarms/06-hierarchical-architecture/docs/en.md, phases/14-agent-engineering/28-orchestration-patterns/docs/en.md

- Sử dụng một workflow khi bạn có thể liệt kê các bước.
- Sử dụng một agent khi bước tiếp theo phụ thuộc vào những gì bước trước trả về.
- Sử dụng supervisor cho nghiên cứu: mỗi worker có cửa sổ 200k token riêng.
- Sử dụng swarm cho nhiều tác vụ độc lập với thời lượng thay đổi.
- Sử dụng phân cấp khi tác vụ có các nhóm phụ độc lập thực sự.
- Sử dụng tuần tự khi bước 2 cần đầu ra của bước 1.
- Sử dụng các đồ thị tĩnh khi kiểm toán và phát lại quan trọng hơn khả năng thích nghi.
- Sử dụng CrewAI Flow làm điểm khởi đầu production. Sử dụng Crew cho các vai trò tự chủ.

## Five workflow patterns in code
type: task-table
span: 2
from: phases/14-agent-engineering/12-anthropic-workflow-patterns/code/main.py, phases/14-agent-engineering/12-anthropic-workflow-patterns/docs/en.md

| Tác vụ | Mã |
|---|---|
| Nối chuỗi prompt: đầu ra N cấp cho lần gọi N+1 | `prompt_chain(input_text, llm, steps)` |
| Định tuyến: phân loại, rồi điều phối | `route(input_text, classifier, handlers)` |
| Song song hóa: N lần chạy, đa số thắng | `parallel_vote(prompt, llm, n=5)` |
| Orchestrator-workers: chọn các worker, tổng hợp | `orchestrator_workers(task, workers, synth)` |
| Evaluator-optimizer: lặp cho đến PASS | `evaluator_optimizer(task, proposer, evaluator, max_iter=5)` |
| Bộ xử lý dự phòng cho một nhãn không biết | `handlers.get(label) or handlers.get("default")` |
| Chạy tất cả năm bản demo | `python3 code/main.py` |

## Lead fans out to threads
type: annotated-code
lang: python
from: phases/16-multi-agent-and-swarms/05-supervisor-orchestrator-pattern/code/main.py

```python
sub_questions = self.plan(query)                  # 3 sub-questions
results: list[WorkerResult | None] = [None] * len(sub_questions)
threads: list[threading.Thread] = []
for i, sq in enumerate(sub_questions):
    w = Worker(worker_id=i, trace=self.trace)     # fresh worker per sub-question
    th = threading.Thread(target=w.run, args=(sq, results, i))
    threads.append(th)
    th.start()                                    # all workers run at once
for th in threads:
    th.join()                                     # wall time near max, not sum
synthesis = self.synthesize(query, [r for r in results if r is not None])
```

## Swarm workers pull from one queue
type: annotated-code
lang: python
from: phases/16-multi-agent-and-swarms/09-parallel-swarm-networks/code/main.py

```python
q: queue.Queue = queue.Queue()
for t in tasks:
    q.put(t)                          # no orchestrator assigns work
def worker(wid: int) -> None:
    while True:
        try:
            task = q.get_nowait()
        except queue.Empty:
            return                    # queue drained, worker exits
        fake_work(task)
        with lock:
            counts[wid] += 1          # fast workers pull more jobs
        q.task_done()
```

## Limits and budgets
type: defaults
from: phases/14-agent-engineering/28-orchestration-patterns/code/main.py, phases/14-agent-engineering/28-orchestration-patterns/docs/en.md, phases/14-agent-engineering/12-anthropic-workflow-patterns/code/main.py, phases/16-multi-agent-and-swarms/06-hierarchical-architecture/docs/en.md, phases/16-multi-agent-and-swarms/05-supervisor-orchestrator-pattern/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Các hop swarm | 3 | `while hops < 3` dừng việc bật từ A đến B đến A |
| `parallel_vote` `n` | 5 | Cùng prompt, bỏ phiếu đa số |
| `max_iter` | 5 | Evaluator-optimizer dừng sau 5 lần thử |
| Độ sâu cây | 2 | Ba cấp che giấu hầu hết các lỗi |
| Các vòng hòa giải | 2 | Sau đó người quản lý cao nhất phải chốt |
| Timeout worker | 2× thời gian chạy trung vị | Dừng, rồi khởi chạy lại hẹp hơn hoặc bỏ qua |
| Giới hạn token worker | 10× | Của đầu vào tổng hợp dự kiến |
| Các chuyên gia supervisor | 2-4 | Bước 2 của thứ tự quyết định |

## Numbers that matter
type: concepts
from: phases/16-multi-agent-and-swarms/05-supervisor-orchestrator-pattern/docs/en.md, phases/16-multi-agent-and-swarms/09-parallel-swarm-networks/code/main.py, phases/14-agent-engineering/12-anthropic-workflow-patterns/docs/en.md

- **Mức tăng nghiên cứu**: +90.2% so với Opus 4 đơn agent trên các đánh giá nghiên cứu nội bộ.
- **Tỷ phần token**: 80% phương sai BrowseComp chỉ đến từ sử dụng token.
- **Chi phí token**: đa agent là ~15× số token của đơn agent.
- **Điều chỉnh nỗ lực**: các truy vấn đơn giản sử dụng một agent và 3-10 lần gọi công cụ. Các truy vấn phức tạp sử dụng 10+ agent.
- **Thời gian thực**: ba worker 0.3 giây hoàn thành trong ~0.35 giây, không phải 0.9.
- **Demo swarm**: 8 tác vụ, 4 chậm (0.4s) và 4 nhanh (0.1s), 4 worker.
- **Kích thước mẫu**: mỗi mẫu workflow là ~10-15 dòng mã.

## Failures and fixes
type: troubleshooting
col: 3
from: phases/14-agent-engineering/28-orchestration-patterns/docs/en.md, phases/16-multi-agent-and-swarms/05-supervisor-orchestrator-pattern/docs/en.md, phases/16-multi-agent-and-swarms/06-hierarchical-architecture/docs/en.md, phases/16-multi-agent-and-swarms/09-parallel-swarm-networks/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Các câu trả lời chính xác cho câu hỏi sai | Trưởng nhóm ảo giác kế hoạch | Ghi log kế hoạch, diff nó với truy vấn |
| Tổng hợp bị ô nhiễm | Các worker khám phá quá mức | Đặt các ranh giới phạm vi rõ ràng |
| Người dùng không bao giờ thấy một xung đột | Trưởng nhóm âm thầm chọn một bên | Hỏi lại hoặc nêu bất đồng |
| Nhánh trả lời sai chủ đề | Người quản lý gán nhãn sai cho một nhánh | Thêm một worker canary với truy vấn gốc |
| Các người quản lý phụ lặp | Vòng lặp đồng thuận | Đặt một ngân sách hòa giải |
| Các tác vụ dài không bao giờ chạy | Đói hàng đợi | Hàng đợi ưu tiên với aging |
| Tác vụ chạy hai lần sau một sự cố | Worker gặp sự cố giữa lần chạy | Làm các worker idempotent, sử dụng một hàng đợi bền vững |

## Workflow or agent
type: comparison
from: phases/14-agent-engineering/12-anthropic-workflow-patterns/docs/en.md

| Yếu tố | Workflow | Agent |
|---|---|---|
| Ai sở hữu đồ thị | Các kỹ sư | Mô hình |
| Số bước | Có giới hạn | Có thể tăng ngoài kiểm soát |
| Gỡ lỗi | Dễ hơn | Các chế độ thất bại khó hơn |
| Kiểm toán | Các kiểm toán viên đọc đồ thị | Suy ra từ các quỹ đạo |
| Phù hợp | Các tác vụ có thể dự đoán | Nghiên cứu mở |

## Questions
type: qa
from: phases/14-agent-engineering/28-orchestration-patterns/docs/en.md, phases/16-multi-agent-and-swarms/05-supervisor-orchestrator-pattern/docs/en.md, phases/16-multi-agent-and-swarms/06-hierarchical-architecture/docs/en.md, phases/16-multi-agent-and-swarms/09-parallel-swarm-networks/docs/en.md

- **Tại sao giám sát qua các lần gọi công cụ?** Bạn quyết định chính xác mỗi chuyên gia nhìn thấy gì.
- **Tại sao supervisor thắng về nghiên cứu?** Ngữ cảnh mới cho mỗi agent phụ là cơ chế chính.
- **Tại sao triển khai rainbow?** Các agent chạy dài và có trạng thái. Blue-green không hoạt động.
- **Một lỗi phân cấp xuất hiện ở đâu?** Tại tổng hợp trên cùng, cách một cấp so với nơi một người có thể phát hiện nó.
- **Tại sao không dùng swarm cho một báo cáo?** Một swarm các nhà nghiên cứu cho các sự kiện độc lập, không phải một báo cáo mạch lạc.
- **Bạn gỡ lỗi một swarm như thế nào?** Cấp cho mọi tác vụ một trace ID. Ghi log bắt đầu và kết thúc với nó.
