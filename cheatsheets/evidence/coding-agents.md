# Evidence: cheatsheets/coding-agents.md

Abbreviations: L09 = phases/15-autonomous-systems/09-coding-agent-landscape. C01 = phases/19-capstone-projects/01-terminal-native-coding-agent, C09 = .../09-code-migration-agent, C16 = .../16-github-issue-to-pr-agent, C29 = .../29-end-to-end-coding-task-demo. TCA = projects/tiny-coding-agent, RAS = projects/rust-agent-shell, PRR = projects/pr-review-reporter. d = docs/en.md, c = code/main.py.

## JSON tool calls vs CodeAct (comparison, 6 rows)
- một hành động là một payload JSON so với toàn bộ chương trình: L09/d:39-40, 106
- kiểm toán dễ, một hành động mỗi lượt so với bán kính ảnh hưởng: L09/d:39-40, L09/c:170-173
- kết hợp hạn chế so với lặp qua file, nối công cụ, bắt ngoại lệ: L09/d:35, 39-40
- bộ xác thực trên mỗi lời gọi so với sandbox được gia cố: L09/d:39-40
- bán kính ảnh hưởng đồ chơi 1 so với mọi file thất bại cùng lúc: L09/c:88-89, 114, 121-129
- dịch vụ được quản lý so với nền tảng mở: L09/d:42

## Three capstone agents (comparison, 7 rows)
- kích hoạt: agent run <repo> "<task>" C01/d:71. nhãn @agent fix this C16/d:13, 76. migrate ... --target java17 C09/d:91
- sandbox: E2B hoặc Daytona với git worktree C01/d:21. Daytona hoặc E2B mỗi tác vụ C16/d:19, 61. Daytona mỗi nhánh C09/d:35, 59
- giới hạn lượt: 50 lượt C01/d:83. 30 lượt agent C16/d:82. 20 lượt agent C09/d:21, 78
- giới hạn chi phí: $5 mỗi tác vụ C01/d:83. $20 mỗi PR, tối đa 5 PR mỗi repo mỗi ngày C16/d:23. $8 mỗi repo C09/d:21
- giới hạn khác: ngữ cảnh 200k C01/d:83. 30 phút thời gian thực C16/d:82. 30 phút mỗi repo C09/d:21
- cổng: kiểm thử đạt rồi git push C01/d:85, 97. CI đầy đủ trong sandbox cộng delta coverage C16/d:21, 84. kiểm thử đạt, coverage giảm hơn 2% thất bại C09/d:21, 80
- khi thất bại: Stop ghi bundle trace cuối C01/d:79. CI đỏ dừng, không PR C16/d:84. lớp thất bại cộng cách tái hiện C09/d:52

## Use X when (concepts, 6)
- Lời gọi công cụ JSON: bộ xác thực tường minh, dễ kiểm toán: L09/d:39
- CodeAct: một hành động là toàn bộ chương trình, sandbox được gia cố: L09/d:40
- agent terminal: CLI vào, pull request ra, trạng thái kế hoạch: C01/d:3, 19
- issue-to-PR: UX là nhãn GitHub, không vòng lặp tương tác, không terminal: C16/d:13
- di chuyển: sự thật nền là bộ kiểm thử: C09/d:13
- công thức bắt 70-80% lần di chuyển cơ học: C09/d:32, 72

## Numbers to know (concepts, 6)
- 4% lên 80.9% trong dưới ba năm: L09/d:3. 500 tác vụ được con người tuyển chọn: L09/d:22
- 43.2% trên SWE-agent v1, 59.8% trên Cline: L09/d:3, 14
- 161 trong 500 tác vụ cần 1-2 dòng: L09/d:3, 65
- SWE-bench Pro 10+ dòng, 23-59%: L09/d:16, 22
- vòng lặp bộ xác minh delta 10+ điểm: L09/d:60
- Live-SWE-agent 79.2% với Opus 4.5: C01/d:13, 144

## Terminal agent harness (01) (architecture, 9 nodes, 8 edges)
- CLI người dùng, agent run: C01/d:26, 71
- harness Bun + Ink TUI: C01/d:26, 55
- vòng lặp lập kế hoạch / hành động / quan sát, trạng thái kế hoạch TodoWrite: C01/d:19, 28
- mô hình qua OpenRouter: C01/d:29-30
- dispatcher công cụ MCP StreamableHTTP: C01/d:32
- sandbox E2B / Daytona, worktree cô lập: C01/d:41
- hook, tám sự kiện vòng đời: C01/d:44, 132
- OpenTelemetry -> Langfuse (span, token, $): C01/d:47
- PR qua app GitHub: C01/d:50

## Run the lessons (task-table, 7)
- code/main.py so sánh giàn khung đồ chơi: L09/d:88, L09/d:75-78
- python main.py: C01/c:10
- npm start demo cộng eval ngoại tuyến: C01/code/ts/README.md:28
- python main.py, mô phỏng 50 repo: C09/c:7, 9, 165
- python main.py, 20 issue trên 3 repo: C16/c:8, 216, 222, 225
- python3 code/main.py: C29/d:115
- python3 -m pytest code/tests/ -v: C29/d:116

## The three projects (comparison, 7 rows)
- xây dựng: TCA/project.json:6. RAS/project.json:7. PRR/README.md:3
- ngôn ngữ: Python 3.10+ TCA/README.md:11. Rust và adapter Python RAS/README.md:5, 11. Node 22.18+, Python 3 PRR/README.md:5
- đầu vào: proposals.json TCA/README.md:30. requests.jsonl RAS/README.md:30. diff, stdin hoặc --repo PRR/README.md:44
- đầu ra: repair-trace.json TCA/README.md:30. sự kiện với request_id RAS/solution/client.py:86. review.json, review.html, review.sarif PRR/README.md:21
- ngân sách: --max-steps mặc định 6 TCA/solution/cli.py:13. --limit mặc định 50 RAS/solution/client.py:94. một megabyte PRR/solution/cli.ts:41-42
- an toàn: giới hạn trong đường dẫn và một lệnh kiểm thử được phép TCA/project.json:55, 83, TCA/solution/main.py:57. không shell hệ điều hành, đọc 16 KiB RAS/README.md:5, 37. escape HTML và cổng trích dẫn chính xác PRR/project.json:75, 88
- trạng thái cuối: completed, failed, budget_exhausted TCA/project.json:98. ok, error, rejected RAS/solution/client.py:63. được chấp nhận hoặc từ chối PRR/solution/main.ts:76, 102-103

## Project commands (command-table, 8)
- project_test.py --init: TCA/README.md:14, RAS/README.md:14, PRR/README.md:12
- project_test.py --stage 1 --path: TCA/README.md:15, PRR/README.md:13
- project_test.py --all --solution --strict: TCA/README.md:40, PRR/README.md:31
- cli.py ... --copy-to ... --out: TCA/README.md:30
- client.py ... --limit 8 --out: RAS/README.md:30
- node cli.ts --diff samples/change.diff ... --sarif review.sarif: PRR/README.md:21, 33
- --repo /path --base REF --head REF: PRR/README.md:44
- --candidates recorded-findings.json: PRR/README.md:44

## Budgets in the code (defaults, 6)
- max_turns 50: C01/c:55
- max_tokens 200_000: C01/c:56
- max_dollars 5.00: C01/c:57
- TRUNCATE_BYTES 4096: C01/c:104
- BUDGET_TURNS 20: C09/c:70
- BUDGET_USD 8.0: C09/c:69
- step_budget 12: C29/c:692

## Gate chain and sandbox (29) (annotated-code, 6 lines)
- GateChain với WhitelistGate, RegexGate.from_strings, BudgetGate: C29/c:810-826
- self.chain.evaluate trả về tại lần từ chối đầu: C29/c:154-161, 723
- Sandbox(project_root=repo, timeout_seconds=10.0): C29/c:841
- denylist và jail đường dẫn: C29/c:191-193, 198-212

## Troubleshooting (8)
- ripgrep crash 8MB, giới hạn ở 4k token mỗi lời gọi: C01/d:15, 75
- rm -rf, bảo vệ PreToolUse, destructive_guard đặt blocked: C01/d:79, C01/c:164-169
- đuôi dễ 161 trong 500, tập con giống Pro của backlog: L09/d:65-67
- budget_exhausted với diff hiện tại sau 30 phút, $8, 20 lượt: C09/d:78
- coverage_regression khi coverage giảm hơn 2%: C09/d:80, C09/c:100-102
- policy_denied, can force_push False, bảo vệ nhánh, không trong danh sách bypass: C16/c:83-86, 179-181, C16/d:74
- patch must match exactly once: TCA/solution/main.py:27-28
- path escapes root: RAS/solution/main.rs:60-62

## Q&A (3)
- câu hỏi sai, đo trên phân phối tác vụ của bạn: L09/d:12
- CodeAct nén nhiều chỉnh sửa thành một hành động: L09/c:114, 169
- python -O loại assert: C16/c:173-174
