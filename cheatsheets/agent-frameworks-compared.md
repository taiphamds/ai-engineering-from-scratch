---
id: agent-frameworks-compared
title: Agent Frameworks Compared
code: AC
subtitle: Chọn LangGraph, CrewAI, AutoGen, Agno, Mastra, SDK agent hoặc Python thuần theo dạng bài toán, trạng thái và chi phí định tuyến.
hue: 280
sources: phases/11-llm-engineering/17-agent-framework-tradeoffs, phases/14-agent-engineering/14-autogen-actor-model, phases/14-agent-engineering/15-crewai-role-based-crews, phases/14-agent-engineering/16-openai-agents-sdk, phases/14-agent-engineering/17-claude-agent-sdk, phases/14-agent-engineering/18-agno-and-mastra-runtimes, projects/typed-workflow-agent-with-mastra, projects/support-agent-with-google-adk
source_hash: e7088d4e33659396
---

## Orchestration frameworks side by side
type: comparison
span: 2
from: phases/11-llm-engineering/17-agent-framework-tradeoffs/docs/en.md

| Yếu tố | LangGraph | CrewAI | AutoGen | Agno |
|---|---|---|---|---|
| Trừu tượng cốt lõi | `StateGraph` | `Crew` | cặp `ConversableAgent` | `Agent` |
| Mô hình tư duy | Máy trạng thái | Nhóm chuyên gia | Chat | Agent có sẵn các thành phần cần thiết |
| Trạng thái | Trạng thái có kiểu, checkpointer | Chuỗi qua `context` | Lịch sử chat | Kho phiên qua `storage=` |
| Ai phân nhánh | Bạn, với cạnh có điều kiện | Manager, hoặc bạn lúc xây dựng | Các agent, qua chat | Lời gọi công cụ tiếp theo |
| Token định tuyến | Chỉ nơi bạn viết `llm.invoke` | Manager phân cấp tiêu token | `GroupChatManager` tiêu token | Đường đi agent đơn gọn nhẹ |
| Phù hợp nhất | Trạng thái có kiểu, ngắt bởi con người | Kế hoạch ngắn theo vai trò | Đối thoại đề xuất-phê bình | Agent đơn, phiên, bộ nhớ |
| Kém phù hợp nhất | Cấu trúc liên kết chưa biết | Phân nhánh phức tạp | DAG đã biết, trạng thái bền vững | Đồ thị phân nhánh sâu |

## Agent SDKs and runtimes side by side
type: comparison
span: 2
from: phases/14-agent-engineering/14-autogen-actor-model/docs/en.md, phases/14-agent-engineering/16-openai-agents-sdk/docs/en.md, phases/14-agent-engineering/17-claude-agent-sdk/docs/en.md, phases/14-agent-engineering/18-agno-and-mastra-runtimes/docs/en.md

| Yếu tố | OpenAI Agents SDK | Claude Agent SDK | AutoGen v0.4 | Mastra |
|---|---|---|---|---|
| Thành phần nguyên thủy | Agent, Handoff, Guardrail, Session, Tracing | Tools, MCP, hook, agent phụ, kho phiên | Core, AgentChat, Extensions | Agents, Tools, Workflows |
| Giao việc | Công cụ tên `transfer_to_<agent_name>` | Agent phụ có ngữ cảnh riêng | Thông điệp đến hộp thư actor | Các bước workflow |
| Trạng thái | `Session` trong SQLite, Redis, tùy chỉnh | `append`, `load`, `delete` với xóa dây chuyền | Trạng thái actor riêng | Lưu trữ tổng hợp |
| Tracing | Bật mặc định | Ngữ cảnh trace W3C vào CLI | Một span cho mỗi thông điệp | Mastra Studio |
| Dùng cho | Sản phẩm ưu tiên OpenAI | Sản phẩm ưu tiên Claude | Đồng thời actor, cô lập lỗi | TypeScript, Next.js hoặc Vercel |

## Use X when
type: concepts
from: phases/11-llm-engineering/17-agent-framework-tradeoffs/docs/en.md, phases/14-agent-engineering/15-crewai-role-based-crews/docs/en.md, phases/14-agent-engineering/18-agno-and-mastra-runtimes/docs/en.md

- **LangGraph**: trạng thái có kiểu, phê duyệt, tiếp tục, fanout `Send`.
- **CrewAI**: Flow gọi `Crew.kickoff()` trong một bước.
- **AutoGen**: đối thoại đề xuất-phê bình.
- **Agno**: nhiều agent Python tồn tại ngắn, FastAPI.
- **Mastra**: TypeScript, Next.js hoặc Vercel, công cụ có kiểu Zod.
- **Python thuần**: hai lời gọi LLM và một công cụ.

## Decision tree: recommend(p)
type: flow
from: phases/11-llm-engineering/17-agent-framework-tradeoffs/code/main.py

1. **plain python**: `total_llm_calls` 2 trở xuống. Không vai trò, đối thoại, tiếp tục, fan-out hoặc ngắt bởi con người.
2. **langgraph**: `needs_resume`, `needs_human_interrupt` hoặc `has_parallel_fanout`.
3. **autogen**: `has_dialogue` không có `has_typed_state`.
4. **crewai**: `has_roles` không có `has_typed_state`.
5. **agno**: `needs_session_memory`, không vai trò, không đối thoại.
6. **langgraph**: `has_typed_state`, và phương án dự phòng.

## Actor runtime (AutoGen v0.4 shape)
type: architecture
from: phases/14-agent-engineering/14-autogen-actor-model/code/main.py, phases/14-agent-engineering/14-autogen-actor-model/docs/en.md

```arch
node | user | 1,1 | __user__ | sends start | client
node | queue | 2,1 | Runtime queue | Message deque | queue
node | check | 3,1 | ChecklistAgent | sends three reviews | process
node | dlq | 1,2 | dead_letters | failed messages | store
node | rev | 3,2 | ReviewerAgent | sends review_result | process
edge | user | queue | send
edge | queue | check | start
edge | check | queue | review
edge | queue | rev | review
edge | rev | queue | review_result
edge | rev | dlq | crash_me raises
```

## SDK tasks in code
type: task-table
from: phases/11-llm-engineering/17-agent-framework-tradeoffs/code/main.py, phases/14-agent-engineering/15-crewai-role-based-crews/docs/en.md, phases/14-agent-engineering/16-openai-agents-sdk/docs/en.md, phases/14-agent-engineering/17-claude-agent-sdk/docs/en.md

| Tác vụ | Mã |
|---|---|
| Hỏi bộ đề xuất | `python main.py --ask` |
| Chuyển giao cho agent | `transfer_to_<agent_name>` |
| Tắt tracing | `OPENAI_AGENTS_DISABLE_TRACING=1` |
| Phân phối span đến backend của bạn | `add_trace_processor(processor)` |
| Chạy với lịch sử được lưu | `Runner.run(agent, input, session=session)` |
| Buộc đầu ra tác vụ có kiểu | `output_pydantic=MyModel` |
| Liệt kê các phiên agent phụ | `list_subkeys(session_id)` |

## Suspend and resume in Mastra
type: annotated-code
lang: typescript
from: projects/typed-workflow-agent-with-mastra/solution/optional-mastra/adapter.ts, projects/typed-workflow-agent-with-mastra/solution/optional-mastra/cli.ts

```typescript
const workflow = createWorkflow({ id: "ticket-triage", inputSchema: ticketSchema, outputSchema: resultSchema })
  .then(classifyStep)                    // intent read or write
  .then(planStep)                        // lookup or update action
  .then(executeStep)                     // suspends before an update
  .commit();
if (!resumeData?.approved)
  return suspend({ ticketId: plan.ticket.id, planHash: digest });  // digest = planHash(plan)
const { workflow, storage } = await persistentWorkflow(tool, "file:" + resolve(args["--db"]));
const run = await workflow.createRun({ runId: args["--resume"] });  // fresh process, same file
result = await run.resume({ step: "execute", resumeData });  // approved, ticketId, planHash
```

## Run the projects
type: command-table
span: 2
from: projects/typed-workflow-agent-with-mastra/README.md, projects/support-agent-with-google-adk/README.md

| Lệnh | Chức năng |
|---|---|
| `python3 scripts/project_test.py <project> --stage 1 --path <dir> --strict` | Chấm một giai đoạn |
| `python3 scripts/project_test.py <project> --all --solution --optional --strict` | Chạy kiểm thử SDK thực. SKIP làm thất bại |
| `node --experimental-strip-types cli.ts --ticket fixtures/ticket.json --out workflow-output` | Workflow từ đầu. Ghi checkpoint khi cần phê duyệt |
| `node --experimental-strip-types optional-mastra/cli.ts --ticket fixtures/ticket.json --db ./runs.db --out pending-output` | Lượt chạy Mastra bền vững. Báo cáo runId |
| `python3 main.py --ticket fixtures/ticket.json --out support-output` | Đánh giá hỗ trợ ngoại tuyến trong index.html |
| `main.py --ticket YOUR_TICKET.json --adk --out support-adk-output` | Cùng ticket qua các agent ADK thực |

## What the projects build and check
type: concepts
from: projects/typed-workflow-agent-with-mastra/README.md, projects/typed-workflow-agent-with-mastra/project.json, projects/typed-workflow-agent-with-mastra/solution/main.ts, projects/support-agent-with-google-adk/README.md, projects/support-agent-with-google-adk/project.json, projects/support-agent-with-google-adk/solution/intake.py

- **Mastra xây dựng**: workflow phê duyệt có kiểu. Nó tạm dừng trước cập nhật và tiếp tục từ SQLite.
- **Đầu ra Mastra**: `workflow.json`, cộng `approval.json` với approved=false.
- **Kiểm tra Mastra**: phê duyệt khớp cho một lời gọi công cụ. Hash sai cho không lời gọi.
- **ADK xây dựng**: phản hồi hỗ trợ đã che thông tin hoặc chuyển lên con người, rồi cùng các quy tắc trong các agent ADK thực.
- **Đầu ra ADK**: trang đánh giá HTML và `support.json`.
- **Kiểm tra ADK**: đăng nhập hóa đơn gắn thanh toán với truy cập, nên nó chuyển lên.

## Defaults and limits
type: defaults
from: phases/14-agent-engineering/14-autogen-actor-model/code/main.py, phases/14-agent-engineering/15-crewai-role-based-crews/code/main.py, phases/14-agent-engineering/16-openai-agents-sdk/code/main.py, phases/14-agent-engineering/16-openai-agents-sdk/docs/en.md, projects/typed-workflow-agent-with-mastra/solution/main.ts

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Runner `max_hops` | 3 | Bộ đếm bước chuyển chống lệch chuyển giao |
| Runtime `max_messages` | 100 | Thông điệp cho mỗi `run_until_idle` |
| HierarchicalCrew `max_steps` | 5 | Các vòng manager trước dừng |
| Chế độ guardrail | Song song | Độ trễ đuôi thấp hơn, lãng phí token khi bị kích hoạt |
| `executePlan` `maxCalls` | 3 | Khoảng cho phép 1 đến 100 |
| `executePlan` `maxAttempts` | 2 | Khoảng cho phép 1 đến 10 |

## Troubleshooting
type: troubleshooting
from: phases/14-agent-engineering/15-crewai-role-based-crews/docs/en.md, phases/14-agent-engineering/16-openai-agents-sdk/docs/en.md, phases/14-agent-engineering/17-claude-agent-sdk/docs/en.md, phases/14-agent-engineering/18-agno-and-mastra-runtimes/docs/en.md, projects/typed-workflow-agent-with-mastra/README.md

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| A chuyển giao cho B, B chuyển lại A | Lệch chuyển giao | Thêm bộ đếm bước chuyển |
| Công cụ tích hợp bỏ qua kiểm tra | Guardrail công cụ chỉ kích hoạt trên function tool | Thêm chính sách riêng |
| Tác vụ N+1 tùy hứng trên văn bản tự do | Chuyển giao mong manh | Đặt `output_pydantic` trên Task N |
| Crew tốn quá nhiều token | Thuế token manager-LLM | Chuyển sang Sequential |
| Ngữ cảnh mất trước lời gọi công cụ đầu | Tiểu sử dài | Giữ tiểu sử dưới 200 từ |
| Chi phí phụ chi phối tác vụ nhỏ | Sinh quá nhiều agent phụ | Gom các tác vụ thành batch |
| Phiên tăng không giới hạn | Phình phiên | Dùng `list_sessions` và chính sách hết hạn |
| Tiếp tục thất bại trước công cụ | Ticket hoặc digest sai trong phê duyệt | Giữ nguyên ticketId và planHash |

## Questions
type: qa
from: phases/14-agent-engineering/14-autogen-actor-model/docs/en.md, phases/14-agent-engineering/16-openai-agents-sdk/docs/en.md, phases/14-agent-engineering/18-agno-and-mastra-runtimes/docs/en.md, phases/11-llm-engineering/17-agent-framework-tradeoffs/docs/en.md, projects/support-agent-with-google-adk/solution/adk_adapter.py

- **Tại sao chuyển giao là công cụ?** Mô hình gọi `transfer_to_billing_agent`. Runtime chuyển agent.
- **Tại sao actor cô lập lỗi?** `send(agent_b, msg)` chỉ xếp hàng. Runtime bắt các lần crash của handler.
- **Mô hình có thể đổi route ADK không?** Không. Nó phát sinh `ValueError`.
