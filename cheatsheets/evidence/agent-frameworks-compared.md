# Evidence: cheatsheets/agent-frameworks-compared.md

Abbreviations: L17 = phases/11-llm-engineering/17-agent-framework-tradeoffs, A14 = phases/14-agent-engineering/14-autogen-actor-model, A15 = phases/14-agent-engineering/15-crewai-role-based-crews, A16 = phases/14-agent-engineering/16-openai-agents-sdk, A17 = phases/14-agent-engineering/17-claude-agent-sdk, A18 = phases/14-agent-engineering/18-agno-and-mastra-runtimes, PM = projects/typed-workflow-agent-with-mastra, PA = projects/support-agent-with-google-adk, d = docs/en.md, c = code/main.py.

## Orchestration frameworks side by side (comparison)
- Trừu tượng cốt lõi StateGraph, Crew, cặp ConversableAgent, Agent: L17/d:26-29
- Mô hình tư duy máy trạng thái, nhóm chuyên gia, chat, agent có sẵn các thành phần cần thiết: L17/d:35-38
- Trạng thái: trạng thái có kiểu + checkpointer, chuỗi qua `context`, lịch sử chat, kho phiên `storage=`: L17/d:44-47
- Ai phân nhánh: cạnh có điều kiện, manager hoặc lúc xây dựng, agent qua chat, lời gọi công cụ tiếp theo: L17/d:53-56
- Token định tuyến: `llm.invoke`, manager phân cấp, `GroupChatManager`, đường đi agent đơn gọn nhẹ: L17/d:67
- Phù hợp nhất: L17/d:26-29 (cột thứ ba)
- Kém phù hợp nhất: L17/d:26-29 (cột thứ tư)

## Agent SDKs and runtimes side by side (comparison)
- Thành phần nguyên thủy: A16/d:25-29, A17/d:26, A14/d:39-41, A18/d:36
- Giao việc: `transfer_to_<agent_name>` A16/d:26, agent phụ có ngữ cảnh riêng A17/d:37, hộp thư A14/d:45, workflow A18/d:36
- Trạng thái: Session SQLite, Redis, tùy chỉnh A16/d:62, append/load/delete dây chuyền A17/d:45-48, trạng thái riêng A14/d:29, lưu trữ tổng hợp A18/d:38
- Tracing: bật mặc định A16/d:58, ngữ cảnh trace W3C A17/d:68, span mỗi thông điệp A14/d:59, Mastra Studio A18/d:41
- Dùng cho: ưu tiên OpenAI A16/d:93, ưu tiên Claude A17/d:104, cô lập lỗi và tính đồng thời A14/d:47-48, TypeScript Next.js Vercel A18/d:55

## Use X when (concepts)
- LangGraph trạng thái có kiểu, phê duyệt, tiếp tục, fanout `Send`: L17/d:96, 100
- Flow CrewAI gọi `Crew.kickoff()`: A15/d:58, 168
- AutoGen đối thoại đề xuất-phê bình: L17/d:98
- Agno nhiều agent tồn tại ngắn, FastAPI: A18/d:54
- Mastra TypeScript, Next.js hoặc Vercel, công cụ có kiểu Zod: A18/d:55
- Python thuần cho hai lời gọi LLM và một công cụ: L17/d:88

## Decision tree: recommend(p) (flow)
1. plain python, `total_llm_calls` <= 2 và không có cờ khác: L17/c:43-50
2. langgraph với `needs_resume`, `needs_human_interrupt`, `has_parallel_fanout`: L17/c:53-58
3. autogen với `has_dialogue` và không `has_typed_state`: L17/c:61-66
4. crewai với `has_roles` và không `has_typed_state`: L17/c:69-74
5. agno với `needs_session_memory`, không vai trò, không đối thoại: L17/c:77-82
6. langgraph với `has_typed_state`, và phương án dự phòng: L17/c:85-97

## Actor runtime (AutoGen v0.4 shape) (architecture, 5 nodes, 6 edges)
- `__user__` gửi start: A14/c:134-143
- Hàng đợi runtime, deque của Message: A14/c:35, 44-48
- ChecklistAgent gửi ba đánh giá: A14/c:108-114, 138-142
- ReviewerAgent gửi review_result: A14/c:81-96
- dead_letters giữ các thông điệp thất bại: A14/c:36, 67-72
- crash_me phát sinh lỗi: A14/c:97-98, 145-150

## SDK tasks in code (task-table)
- `python main.py --ask`: L17/c:9
- `transfer_to_<agent_name>`: A16/d:26
- `OPENAI_AGENTS_DISABLE_TRACING=1`: A16/d:58
- `add_trace_processor(processor)`: A16/d:58
- `Runner.run(agent, input, session=session)`: A16/d:62
- `output_pydantic=MyModel`: A15/d:96
- `list_subkeys(session_id)`: A17/d:49

## Suspend and resume in Mastra (annotated-code)
- createWorkflow ticket-triage với then classifyStep, planStep, executeStep, commit: PM/solution/optional-mastra/adapter.ts:116-124
- classify cho ý định đọc hoặc ghi: PM/solution/main.ts:45-50
- plan cho lookup hoặc update: PM/solution/main.ts:58-70
- tạm dừng khi chưa được duyệt, với ticketId và planHash: PM/solution/optional-mastra/adapter.ts:89-95
- digest = planHash(plan): PM/solution/optional-mastra/adapter.ts:80-81
- persistentWorkflow với file: URL: PM/solution/optional-mastra/cli.ts:28-31
- createRun với runId khi tiếp tục: PM/solution/optional-mastra/cli.ts:33-35
- run.resume bước execute với resumeData: PM/solution/optional-mastra/cli.ts:40-43
- các trường resumeData approved, ticketId, planHash: PM/solution/optional-mastra/adapter.ts:74-78

## Run the projects (command-table)
- `--stage 1 --path ... --strict`: PM/README.md:9, PA/README.md:9
- `--all --solution --optional --strict`, SKIP làm strict thất bại: PM/README.md:29, 32, PA/README.md:31, 35
- cli.ts từ đầu --ticket ... --out workflow-output, checkpoint khi cần phê duyệt: PM/README.md:12, 15
- optional-mastra/cli.ts ... --db ./runs.db --out pending-output, báo cáo runId: PM/README.md:37, 40
- python3 main.py --ticket fixtures/ticket.json --out support-output, index.html: PA/README.md:12, 15
- main.py --ticket YOUR_TICKET.json --adk --out support-adk-output: PA/README.md:40

## What the projects build and check (concepts)
- Mastra xây dựng workflow phê duyệt có kiểu, tạm dừng và tiếp tục, SQLite: PM/README.md:3
- Đầu ra Mastra workflow.json cộng approval.json với approved=false: PM/README.md:40
- Kiểm tra Mastra, một lời gọi công cụ khi khớp, không lời gọi khi hash sai: PM/project.json:120
- ADK xây dựng phản hồi đã che thông tin hoặc chuyển lên con người, agent ADK thực: PA/README.md:3
- Đầu ra ADK trang đánh giá HTML và support.json: PA/project.json:18
- Kiểm tra ADK đăng nhập hóa đơn gắn thanh toán với truy cập, chuyển lên: PA/project.json:64

## Defaults and limits (defaults)
- Runner max_hops 3: A16/c:69, 84
- Runtime max_messages 100, run_until_idle: A14/c:39, 53-55
- HierarchicalCrew max_steps 5: A15/c:96, 103
- Chế độ guardrail mặc định Parallel, độ trễ thấp hơn, lãng phí token khi bị kích hoạt: A16/d:51
- executePlan maxCalls 3, khoảng 1 đến 100: PM/solution/main.ts:96, 98-106
- executePlan maxAttempts 2, khoảng 1 đến 10: PM/solution/main.ts:97, 98-106

## Troubleshooting (troubleshooting)
- Lệch chuyển giao, thêm bộ đếm bước chuyển: A16/d:66
- Vượt guardrail, guardrail công cụ chỉ trên function tool: A16/d:67
- Chuyển giao mong manh, `output_pydantic` trên Task N: A15/d:133
- Thuế token manager-LLM, chuyển sang Sequential: A15/d:132
- Prompt phình do tiểu sử, dưới 200 từ: A15/d:131
- Sinh quá nhiều agent phụ, thay vào đó gom batch: A17/d:76
- Phình phiên, `list_sessions` + chính sách hết hạn: A17/d:78
- Ticket hoặc digest sai làm thất bại trước công cụ, giữ nguyên ticketId và planHash: PM/README.md:40, 46

## Questions (qa)
- Chuyển giao là công cụ, mô hình thấy `transfer_to_billing_agent`: A16/d:33-37
- `send(agent_b, msg)` xếp hàng và trả về, runtime bắt thất bại: A14/d:45, 47
- Route mô hình không thể ghi đè, phát sinh ValueError: PA/solution/adk_adapter.py:53-54
