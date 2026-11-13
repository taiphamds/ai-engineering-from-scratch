# Evidence: cheatsheets/orchestration-patterns.md

Abbreviations: L28 = phases/14-agent-engineering/28-orchestration-patterns, L12 = phases/14-agent-engineering/12-anthropic-workflow-patterns, L05 = phases/16-multi-agent-and-swarms/05-supervisor-orchestrator-pattern, L06 = phases/16-multi-agent-and-swarms/06-hierarchical-architecture, L09 = phases/16-multi-agent-and-swarms/09-parallel-swarm-networks. d = docs/en.md, c = code/main.py.

## Four topologies side by side (comparison)
- Ai định tuyến: LLM định tuyến trung tâm L28/d:25, không có router trung tâm L28/d:36, các supervisor quản lý các supervisor phụ L28/d:44, các bên đề xuất song song L28/d:52
- Các agent nói chuyện: tất cả định tuyến qua supervisor L28/d:27, bàn giao trực tiếp L28/d:35, chỉ các lá làm việc L06/d:34, phê bình chéo L28/d:52
- Trace demo: sạch nhất, ngắn nhất, sâu nhất, đắt nhất L28/d:103
- Phù hợp: 2-4 chuyên gia L28/d:71, độ trễ hơn độ rõ ràng suy luận L28/d:72, các quần thể agent lớn L28/d:46, độ chính xác hơn chi phí L28/d:74
- Điểm yếu: nút thắt supervisor L09/d:12, khó suy luận về hơn L28/d:38, lệch phân rã L06/d:119, chi phí L28/d:74
- Các framework: `create_supervisor` L28/d:29, cấu trúc liên kết swarm L28/d:40, các đồ thị con hoặc crew lồng nhau L28/d:45, tùy chỉnh cho tranh luận L28/d:110

## Decision order (flow)
1. Đơn agent cộng các mẫu workflow: L28/d:70
2. Supervisor-worker với 2-4 chuyên gia: L28/d:71
3. Swarm khi độ trễ quan trọng hơn: L28/d:72
4. Phân cấp khi ngân sách ngữ cảnh thất bại: L28/d:73
5. Tranh luận khi độ chính xác quan trọng hơn chi phí: L28/d:74

## Supervisor with parallel workers (architecture)
- Truy vấn người dùng đi đến Lead.run(query): L05/d:85, L05/c:87
- Lead.plan(query) tách thành 3 câu hỏi phụ: L05/d:83, L05/c:74-80
- Worker 0 với ngữ cảnh mới: L05/d:34, 44, L05/c:95-98
- Worker 1 với ngữ cảnh mới: L05/d:34, 44, L05/c:95-98
- Worker 2 với ngữ cảnh mới: L05/d:34, 44, L05/c:95-98
- Trưởng nhóm chỉ tổng hợp từ các tóm tắt worker: L05/d:14, 38, L05/c:82-85, 104
- Các cạnh sub_q và summary: L05/c:54, 57-61, 84

## Use each pattern when (tips)
- Workflow khi các bước có thể liệt kê: L12/d:48
- Agent khi bước tiếp theo phụ thuộc bước trước: L12/d:54
- Supervisor, cửa sổ 200k token riêng: L05/d:14
- Swarm cho nhiều tác vụ độc lập, thời lượng thay đổi: L09/d:38-39
- Phân cấp cho các nhóm phụ độc lập: L06/d:51
- Tuần tự khi bước 2 cần bước 1: L05/d:69
- Các đồ thị tĩnh cho kiểm toán/phát lại: L05/d:71
- CrewAI Flow khởi đầu production, Crew các vai trò tự chủ: L28/d:59-60

## Five workflow patterns in code (task-table)
- `prompt_chain(input_text, llm, steps)`, đầu ra N đến N+1: L12/c:33-34, L12/d:109
- `route(input_text, classifier, handlers)`: L12/c:45-46
- `parallel_vote(prompt, llm, n=5)`: L12/c:54, đa số L12/d:40
- `orchestrator_workers(task, workers, synth)`: L12/c:68-69, 160
- `evaluator_optimizer(task, proposer, evaluator, max_iter=5)`: L12/c:77-79, PASS L12/c:85
- `handlers.get(label) or handlers.get("default")`: L12/c:48
- `python3 code/main.py`: L12/d:79

## Lead fans out to threads (annotated-code)
- plan, results, danh sách threads: L05/c:89, 92-93
- Worker và Thread mỗi câu hỏi phụ, start: L05/c:94-98
- vòng lặp join: L05/c:100-101, thời gian thực tối đa không phải tổng L05/d:46
- lần gọi synthesize: L05/c:104

## Swarm workers pull from one queue (annotated-code)
- tạo hàng đợi và put: L09/c:62-64
- vòng lặp worker, get_nowait, queue.Empty trả về: L09/c:68-73
- fake_work, khóa, số đếm, task_done: L09/c:74-77, các worker nhanh lấy các công việc tiếp theo L09/d:39

## Limits and budgets (defaults)
- Các hop swarm 3, `while hops < 3`: L28/c:51, bật qua lại L28/d:79, 119
- `parallel_vote` n 5: L12/c:54
- `max_iter` 5: L12/c:79
- Độ sâu cây 2: L06/d:100
- Các vòng hòa giải 2: L06/d:101
- Timeout worker 2× thời gian chạy trung vị: L05/d:104
- Giới hạn token worker 10× đầu vào tổng hợp dự kiến: L05/d:105
- Các chuyên gia supervisor 2-4: L28/d:71

## Numbers that matter (concepts)
- +90.2% so với Opus 4 đơn agent: L05/d:3
- 80% phương sai BrowseComp từ sử dụng token: L05/d:3, 16
- ~15× số token: L05/d:55
- 3-10 lần gọi công cụ, 10+ agent: L05/d:52
- Các worker 0.3 giây trong ~0.35 giây, không phải 0.9: L05/d:93
- 8 tác vụ, 4 chậm (0.4s), 4 nhanh (0.1s), 4 worker: L09/c:92, 97, 107, 111
- ~10-15 dòng mỗi mẫu: L12/d:82

## Failures and fixes (troubleshooting)
- Trưởng nhóm ảo giác kế hoạch, ghi log và diff phân rã: L05/d:63, L06/d:103
- Các worker khám phá quá mức, các ranh giới phạm vi: L05/d:64
- Chọn âm thầm, hỏi lại hoặc ghi nhận bất đồng: L05/d:65
- Người quản lý gán nhãn sai nhánh, worker canary: L06/d:45, 82, 109
- Các vòng lặp đồng thuận, ngân sách hòa giải: L06/d:47, 101
- Đói, hàng đợi ưu tiên với aging: L09/d:60, 63
- Sự cố giữa lần chạy, các worker idempotent, hàng đợi bền vững: L09/d:102-103

## Workflow or agent (comparison)
- Các kỹ sư sở hữu đồ thị, mô hình sở hữu đồ thị: L12/d:25-26
- Số bước có giới hạn, các agent có thể tăng ngoài kiểm soát: L12/d:49
- Dễ gỡ lỗi hơn, các chế độ thất bại khó hơn: L12/d:28
- Các kiểm toán viên đọc đồ thị, không suy ra từ các quỹ đạo: L12/d:50
- Các tác vụ có thể dự đoán, nghiên cứu mở: L12/d:48, 54

## Questions (qa)
- Giám sát qua lần gọi công cụ, quyết định mỗi chuyên gia thấy gì: L28/d:31
- Ngữ cảnh mới mỗi agent phụ là cơ chế chính: L05/d:16
- Triển khai rainbow, chạy dài có trạng thái, blue-green thất bại: L05/d:54
- Lỗi xuất hiện tại tổng hợp trên cùng, cách một cấp: L06/d:45
- Swarm cho các sự kiện độc lập, không phải một báo cáo mạch lạc: L09/d:45
- Trace ID mỗi tác vụ, ghi log bắt đầu/kết thúc: L09/d:104
