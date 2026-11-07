# Evidence: cheatsheets/agent-planning.md

Abbreviations: L11 = phases/14-agent-engineering/11-planning-htn-and-evolutionary, L12 = phases/14-agent-engineering/12-anthropic-workflow-patterns, C24 = phases/19-capstone-projects/24-plan-execute-control-flow, L44 = phases/14-agent-engineering/44-plan-from-evidence. d = docs/en.md, c = code/main.py.

## Pick a planner (comparison, 5 rows)
- Ai quyết định: kỹ sư nắm đồ thị L12/d:25, lớp ký hiệu nắm tính đúng đắn L11/d:51, bộ đánh giá chọn L11/d:136, mô hình nắm đồ thị L12/d:26
- Bảo đảm: số bước có giới hạn L12/d:49, tính đúng đắn chứng minh được L11/d:78, kế hoạch tốt nhất L11/d:22, không bảo đảm hình thức L11/d:80
- Cần: liệt kê các bước L12/d:48, schema toán tử L11/d:86, fitness kiểm tra được bằng máy L11/d:79, LLM trong vòng lặp L11/d:80
- Phù hợp: dự đoán được và bị ràng buộc tuân thủ L12/d:48-50, lập lịch và bị ràng buộc chính sách L11/d:78, 82, tối ưu trình biên dịch L11/d:79, nghiên cứu mở L12/d:54
- Vai trò LLM: các đường đi mã định trước L12/d:25, phân rã dự phòng LLM L11/d:45-49, tập hợp đề xuất đột biến L11/d:62, mô hình chỉ đạo công cụ riêng L12/d:26

## Five workflow patterns in code (task-table, 7)
- prompt_chain(input_text, llm, steps): L12/c:33, đầu ra N sang N+1 L12/d:109
- route(input_text, classifier, handlers): L12/c:45
- parallel_vote(prompt, llm, n=5), đa số qua most_common: L12/c:54-58
- orchestrator_workers(task, workers, synth): L12/c:68
- evaluator_optimizer(..., max_iter=5), lặp đến PASS: L12/c:77-89
- handlers.get("default") và "chuyển lên con người": L12/c:48, 120
- python3 code/main.py: L12/d:79

## Plan-execute executor (flow, 8 steps)
1. planner(goal, history, None), plan.commit: C24/c:126-127
2. step.start và step.end: C24/c:148, 151
3. history.append, cursor += 1: C24/c:152-153
4. step.error và last_error: C24/c:157-161
5. replans_used >= self.max_replans trả về replan_budget: C24/c:163-168
6. planner(goal, history, last_error), plan.draft: C24/c:172-173
7. plan.diff, cursor = 0, plan.commit: C24/c:182-185
8. session.complete goal_met: C24/c:187-189

## Evidence plan waves (architecture, 4 nodes, 4 edges)
- hợp đồng, đánh giá hợp đồng: L44/c:79
- triển khai, chứng minh unittest, phụ thuộc hợp đồng: L44/c:80
- tài liệu, chứng minh check_links.py, phụ thuộc hợp đồng: L44/c:81
- tích hợp, cổng chấp nhận, phụ thuộc cả hai: L44/c:82
- ba đợt và thứ tự: L44/d:98, L44/d:41-49

## Run a replanning agent (annotated-code, 10 lines)
- PlanExecuteAgent, make_deterministic_planner(fail_step_id=2, recovery="route_around"), max_steps=12, max_replans=5: C24/c:258-262
- chữ ký executor và ToolFailure: C24/c:78, 81, 248
- agent.run("ship the report"): C24/c:263
- trạng thái completed, lý do goal_met: C24/c:189
- danh sách revisions của PlanDiff: C24/c:60
- to_dict revision, removed, added, revised: C24/c:39-45
- Step(2, "transform", {"mode": "v2"}, "computed via fallback"): C24/c:222

## HTN planner with LLM fallback (annotated-code, 7 lines)
- Operator("open_editor", ...): L11/c:109
- Method("ship_change_m1", ...): L11/c:116-117
- HTNPlanner(operators=operators, methods=methods, llm=llm): L11/c:125
- planner.plan trả về danh sách hoặc None: L11/c:64-86, 129
- cached_methods: L11/c:62, 74-83
- 0 lời gọi LLM mới khi cache hit: L11/c:140-144

## Planning terms (concepts, 7)
- Toán tử: L11/d:34
- Phương thức: L11/d:33
- ChatHTN: L11/d:135
- Hàm fitness: L11/d:137
- LLM tăng cường: L12/d:108
- expected_outcome không được thực thi: C24/d:47
- Lập lại kế hoạch biến script thành agent: C24/d:33

## Defaults (defaults, 6)
- max_steps 12: C24/c:106, C24/d:91
- max_replans 5: C24/c:107, C24/d:93
- max_depth 12: L11/c:65-67
- max_iter 5: L12/c:79
- n 5: L12/c:54
- generations 12, 3 tốt nhất trong 6: L11/c:169, 174, 180, 186

## Failures and fixes (troubleshooting, 8)
- replan_budget, cùng kế hoạch hỏng, last_error định tuyến tránh: C24/c:163-168, C24/d:93, 101
- step_budget, lập lại kế hoạch thêm bước: C24/c:140-145, C24/d:91, dùng lại lịch sử C24/d:129
- no_plan, bộ lập kế hoạch trả về []: C24/c:174-179, C24/d:103
- dependency cycle among:: L44/c:59, bất đồng ẩn L44/d:113
- has no repository evidence: L44/c:30-31, bằng chứng repository L44/d:104
- has no proof command: L44/c:32-33, một chứng minh hoàn thành rõ ràng L44/d:105
- tính đúng đắn HTN sụp đổ khi thiếu schema: L11/d:86
- fitness văn xuôi không hội tụ, hỏi LLM liệu mã có tốt hơn, xác định và nhanh: L11/d:72, 87

## Commands (command-table, 3)
- python3 code/main.py: L44/d:94, C24/c:8, L11/d:104
- python3 -m unittest discover code/tests -v: L44/d:95
- outputs/evidence-plan.json, trạng thái ready hoặc blocked: L44/d:89, L44/c:70

## Questions (qa, 4)
- Workflow hay agent: L12/d:48, 54
- Giới hạn lập lại kế hoạch: C24/d:93
- ChatHTN đúng đắn: L11/d:51, 86
- Các đợt chạy cùng nhau, tích hợp chờ: L44/d:49, 98

## Tips (tips, 5)
- Lời gọi API trực tiếp trước: L12/d:3. ReAct hoặc ReWOO trước: L11/d:88
- Hợp đồng trước: L44/d:39
- Năm cam kết: L44/d:29-35
- Diff kế hoạch hiển thị, không viết lại âm thầm: C24/d:87
- Lưu kế hoạch cạnh công việc: L44/d:72
