---
id: coding-agents
title: Coding Agents: Landscape and Capstones
code: CL
subtitle: Chọn giàn khung, đặt ngân sách và cổng, chạy agent capstone và ba dự án agent lập trình.
hue: 25
sources: phases/15-autonomous-systems/09-coding-agent-landscape, phases/19-capstone-projects/01-terminal-native-coding-agent, phases/19-capstone-projects/09-code-migration-agent, phases/19-capstone-projects/16-github-issue-to-pr-agent, phases/19-capstone-projects/29-end-to-end-coding-task-demo, projects/tiny-coding-agent, projects/rust-agent-shell, projects/pr-review-reporter
source_hash: 409e63299e9dca9c
---

## JSON tool calls vs CodeAct
type: comparison
from: phases/15-autonomous-systems/09-coding-agent-landscape/docs/en.md, phases/15-autonomous-systems/09-coding-agent-landscape/code/main.py

| Yếu tố | Lời gọi công cụ JSON | CodeAct |
|---|---|---|
| Một hành động là | Một payload JSON có cấu trúc | Toàn bộ chương trình Python |
| Kiểm toán | Dễ, một hành động mỗi lượt | Khó hơn, bán kính ảnh hưởng rộng |
| Kết hợp | Hạn chế | Lặp, nối công cụ, bắt lỗi |
| An toàn | Bộ xác thực trên mọi lời gọi | Cần sandbox được gia cố |
| Bán kính ảnh hưởng đồ chơi | 1 file mỗi hành động | Mọi file thất bại cùng lúc |
| Chi phối trong | Dịch vụ được quản lý | Nền tảng mở |

## Three capstone agents
type: comparison
span: 2
from: phases/19-capstone-projects/01-terminal-native-coding-agent/docs/en.md, phases/19-capstone-projects/16-github-issue-to-pr-agent/docs/en.md, phases/19-capstone-projects/09-code-migration-agent/docs/en.md

| Yếu tố | Agent terminal (01) | Issue-to-PR (16) | Di chuyển (09) |
|---|---|---|---|
| Kích hoạt | `agent run <repo> "<task>"` | Nhãn issue `@agent fix this` | `migrate <repo> --target java17` |
| Sandbox | E2B hoặc Daytona, git worktree | Daytona hoặc E2B mỗi tác vụ | Daytona mỗi nhánh |
| Giới hạn lượt | 50 lượt | 30 lượt agent | 20 lượt agent |
| Giới hạn chi phí | $5 mỗi tác vụ | $20 mỗi PR, 5 PR mỗi repo mỗi ngày | $8 mỗi repo |
| Giới hạn khác | Ngữ cảnh 200k | 30 phút thời gian thực | 30 phút mỗi repo |
| Cổng trước PR | Kiểm thử đạt | CI đầy đủ trong sandbox, delta coverage | Kiểm thử đạt, coverage không giảm 2% |
| Khi thất bại | Hook `Stop` ghi bundle trace | CI đỏ: dừng, không PR | Lớp thất bại cộng cách tái hiện |

## Use X when
type: concepts
from: phases/15-autonomous-systems/09-coding-agent-landscape/docs/en.md, phases/19-capstone-projects/01-terminal-native-coding-agent/docs/en.md, phases/19-capstone-projects/16-github-issue-to-pr-agent/docs/en.md, phases/19-capstone-projects/09-code-migration-agent/docs/en.md

- **Dùng lời gọi công cụ JSON khi**: mỗi hành động cần bộ xác thực tường minh và kiểm toán dễ.
- **Dùng CodeAct khi**: một hành động phải nối công cụ trên nhiều file. Gia cố sandbox trước.
- **Dùng agent terminal khi**: công việc là CLI vào, pull request ra, với kế hoạch sống.
- **Dùng issue-to-PR khi**: UX là nhãn GitHub. Không vòng lặp tương tác, không terminal.
- **Dùng agent di chuyển khi**: bộ kiểm thử là sự thật nền qua nhiều repo.
- **Dùng công thức xác định trước**: chúng bắt 70 đến 80% cách sửa di chuyển cơ học.

## Numbers to know
type: concepts
from: phases/15-autonomous-systems/09-coding-agent-landscape/docs/en.md, phases/19-capstone-projects/01-terminal-native-coding-agent/docs/en.md

- **SWE-bench Verified**: 4% lên 80.9% trong dưới ba năm. 500 tác vụ được con người tuyển chọn.
- **Delta giàn khung**: Claude Sonnet 4.5 đạt 43.2% trên SWE-agent v1 và 59.8% trên Cline.
- **Đuôi dễ**: 161 trong 500 tác vụ Verified chỉ cần thay đổi 1 hoặc 2 dòng.
- **SWE-bench Pro**: thay đổi 10+ dòng. Hệ thống tiên phong đạt 23 đến 59%.
- **Vòng lặp bộ xác minh**: delta 10+ điểm trên SWE-bench.
- **Live-SWE-agent**: 79.2% trên SWE-bench Verified với Opus 4.5.

## Terminal agent harness (01)
type: architecture
from: phases/19-capstone-projects/01-terminal-native-coding-agent/docs/en.md

```arch
node | cli | 1,1 | User CLI | agent run | client
node | harness | 2,1 | Harness | Bun + Ink TUI | process
node | loop | 3,1 | Plan, act, observe | TodoWrite plan state | process
node | model | 4,1 | Model | via OpenRouter | model
node | tools | 3,2 | Tool dispatcher | MCP StreamableHTTP | process
node | box | 2,2 | Sandbox | E2B or Daytona, worktree | process
node | hooks | 1,2 | Hooks | 8 lifecycle events | queue
node | otel | 1,3 | OpenTelemetry | Langfuse: spans, tokens, $ | store
node | pr | 2,3 | PR | via GitHub app | client
edge | cli | harness |
edge | harness | loop |
edge | loop | model | calls
edge | loop | tools | tool calls
edge | tools | box | run
edge | box | hooks |
edge | hooks | otel |
edge | otel | pr |
```

## Run the lessons
type: task-table
span: 2
from: phases/15-autonomous-systems/09-coding-agent-landscape/docs/en.md, phases/19-capstone-projects/01-terminal-native-coding-agent/code, phases/19-capstone-projects/09-code-migration-agent/code/main.py, phases/19-capstone-projects/16-github-issue-to-pr-agent/code/main.py, phases/19-capstone-projects/29-end-to-end-coding-task-demo/docs/en.md

| Tác vụ | Mã |
|---|---|
| So sánh giàn khung đồ chơi (L09) | `code/main.py` |
| Vòng lặp lập kế hoạch, hành động, quan sát (01) | `python main.py` |
| Demo harness TS cộng eval ngoại tuyến | `npm start` |
| Mô phỏng 50 lần di chuyển (09) | `python main.py` |
| Điều phối 20 issue trên 3 repo (16) | `python main.py` |
| Sửa fixture fizz (29) | `python3 code/main.py` |
| Kiểm thử demo đầu cuối | `python3 -m pytest code/tests/ -v` |

## The three projects
type: comparison
span: 2
col: 1
from: projects/tiny-coding-agent, projects/rust-agent-shell, projects/pr-review-reporter

| Yếu tố | tiny-coding-agent | rust-agent-shell | pr-review-reporter |
|---|---|---|---|
| Xây dựng | Vòng lặp sửa có giới hạn với bản vá chính xác | Vòng lặp hành động stdin/stdout Rust | Báo cáo đánh giá bản vá có neo |
| Ngôn ngữ | Python 3.10+ | Rust cộng adapter Python | TypeScript trên Node 22.18+, Python |
| Đầu vào | Workspace cộng `proposals.json` | Workspace cộng `requests.jsonl` | Unified diff, stdin hoặc `--repo` |
| Đầu ra | `repair-trace.json` | Sự kiện JSONL mỗi id yêu cầu | `review.json`, `review.html`, SARIF |
| Ngân sách | `--max-steps` mặc định 6 | `--limit` mặc định 50 | Diff tối đa một megabyte |
| An toàn | Giới hạn trong đường dẫn, một lệnh kiểm thử | Không shell hệ điều hành, đọc 16 KiB | Escape HTML, cổng trích dẫn chính xác |
| Trạng thái cuối | `completed`, `failed`, `budget_exhausted` | `ok`, `error`, `rejected` | Phát hiện được chấp nhận hoặc từ chối |

## Project commands
type: command-table
span: 2
col: 3
from: projects/tiny-coding-agent/README.md, projects/rust-agent-shell/README.md, projects/pr-review-reporter/README.md

| Lệnh | Chức năng |
|---|---|
| `project_test.py <project> --init learning-artifacts/<project>` | Tạo workspace người học |
| `project_test.py <project> --stage 1 --path <workspace>` | Chấm một giai đoạn |
| `project_test.py <project> --all --solution --strict` | Kiểm tra tham chiếu |
| `cli.py <workspace> <proposals> --copy-to <dir> --out <trace>` | Sửa bản sao dùng rồi bỏ |
| `client.py <workspace> <requests> --limit 8 --out <file>` | Shell Rust qua adapter |
| `node cli.ts --diff samples/change.diff --sarif review.sarif` | Ghi JSON, HTML và SARIF |
| `--repo /path --base REF --head REF` | Chế độ Git diff chỉ đọc |
| `--candidates recorded-findings.json` | Xác thực phát hiện của người đánh giá khác |

## Budgets in the code
type: defaults
col: 1
from: phases/19-capstone-projects/01-terminal-native-coding-agent/code/main.py, phases/19-capstone-projects/09-code-migration-agent/code/main.py, phases/19-capstone-projects/29-end-to-end-coding-task-demo/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `max_turns` | 50 | `Budget` Capstone 01 |
| `max_tokens` | 200_000 | Trần ngữ cảnh Capstone 01 |
| `max_dollars` | 5.00 | Capstone 01, mỗi tác vụ |
| `TRUNCATE_BYTES` | 4096 | Giới hạn đầu ra công cụ trong 01 |
| `BUDGET_TURNS` | 20 | Di chuyển, với `BUDGET_USD` 8.0 |
| `step_budget` | 12 | `AgentRun` L29 |

## Gate chain and sandbox (29)
type: annotated-code
col: 1
lang: python
from: phases/19-capstone-projects/29-end-to-end-coding-task-demo/code/main.py

```python
chain = GateChain(gates=(
    WhitelistGate(allowed=frozenset({"read_file", "write_file", "run_tests"})),  # allow-set
    RegexGate.from_strings(items=(r"\brm\s+-rf\b", r"\bsudo\b", r"^/etc/")),  # refused patterns
    BudgetGate(max_tokens=budget),  # observation budget
))
outcome = self.chain.evaluate(call, ctx)  # stops at the first deny
sandbox = Sandbox(project_root=repo, timeout_seconds=10.0)  # denylist plus path jail
```

## Troubleshooting
type: troubleshooting
col: 3
from: phases/15-autonomous-systems/09-coding-agent-landscape/docs/en.md, phases/19-capstone-projects/01-terminal-native-coding-agent/docs/en.md, phases/19-capstone-projects/01-terminal-native-coding-agent/code/main.py, phases/19-capstone-projects/09-code-migration-agent/docs/en.md, phases/19-capstone-projects/16-github-issue-to-pr-agent/docs/en.md, phases/19-capstone-projects/16-github-issue-to-pr-agent/code/main.py, projects/tiny-coding-agent/solution/main.py, projects/rust-agent-shell/solution/main.rs

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| Vòng lặp crash trên 8MB kết quả khớp ripgrep | Đầu ra công cụ không cắt | Giới hạn mỗi lời gọi ở 4k token |
| `rm -rf` đến sandbox | Không bảo vệ `PreToolUse` | `destructive_guard` đặt `blocked` |
| Điểm Verified cao, kết quả thực yếu | Đuôi dễ, 161 trong 500 tác vụ | Chấm tập con giống Pro của backlog |
| `budget_exhausted` | Đã dùng 30 phút, $8 hoặc 20 lượt | Lưu hồ sơ repo với diff hiện tại |
| `coverage_regression` | Coverage giảm hơn 2% | Lưu dưới lớp đó, không PR |
| `policy_denied` | `can("force_push")` trả về False | Bảo vệ nhánh, app không trong danh sách bypass |
| `patch must match exactly once` | Văn bản cũ thiếu hoặc không duy nhất | Dùng một chuỗi cũ chính xác duy nhất |
| `path escapes root` | Đường dẫn rời gốc chuẩn tắc | Truyền đường dẫn tương đối trong gốc |

## Q&A
type: qa
span: 2
col: 3
from: phases/15-autonomous-systems/09-coding-agent-landscape/docs/en.md, phases/15-autonomous-systems/09-coding-agent-landscape/code/main.py, phases/19-capstone-projects/16-github-issue-to-pr-agent/code/main.py

- **Agent lập trình nào tốt nhất?** Câu hỏi sai. Đo độ tin cậy trên phân phối tác vụ riêng của bạn.
- **Tại sao CodeAct đồ chơi cần ít lượt hơn?** Một đoạn mã viết lại mọi file thất bại cùng lúc.
- **Tại sao không `assert` cho cổng an toàn?** `python -O` loại assert.
