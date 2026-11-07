# Evidence: cheatsheets/eval-driven-agents.md

Abbreviations: L30 = phases/14-agent-engineering/30-eval-driven-agent-development, L38 = phases/14-agent-engineering/38-verification-gates, L39 = phases/14-agent-engineering/39-reviewer-agent, PRT = projects/prompt-regression-tester, RJ = projects/report-judge. d = docs/en.md, c = code/main.py.

## Builder to sign-off (architecture, 7 nodes, 6 edges)
- Agent xây dựng ghi diff: L39/d:19, 27
- Các artifact diff, scope, rules, feedback: L38/d:31-34
- Cổng xác minh, tất định, không có giám khảo LLM: L38/d:31, 55-57
- verification_report.json, passed true hoặc false: L38/d:35-36
- Từ chối done, đưa ra cho con người (cạnh no): L38/d:38
- Agent đánh giá trên cạnh yes: L38/d:37, quyền truy cập chỉ đọc: L39/d:3, thang đánh giá: L39/d:29
- Con người phê duyệt đọc review_report.json: L39/d:30-31

## Three evaluation layers (comparison, 4 rows)
- Các ví dụ: SWE-bench Verified, GAIA, BFCL V4: L30/d:25. LLM làm giám khảo, thực thi, quỹ đạo: L30/d:28-30. Phát lại phiên, cảnh báo guardrail: L30/d:33-34
- Dùng cho: so sánh giữa các mô hình: L30/d:25. Hình dạng sản phẩm: L30/d:27. Production: L30/d:32
- Đo lường: năng lực rộng và các bản vá đúng cho sản phẩm của bạn: L30/d:19. Chi phí / độ trễ mỗi bước: L30/d:35
- Chú ý: nhiễm bẩn, rò rỉ 32.67%: L30/d:25. Các giám khảo cũng ảo giác: L30/d:85. Gắn mọi thất bại production với một trường hợp mới: L30/d:116

## Evaluator-optimizer loop (flow, 5 steps)
1. case.proposer(feedback): L30/c:37
2. case.judge(candidate) trả về ok, reason: L30/c:38, 19
3. reason trở thành feedback: L30/c:41, tinh chỉnh đến khi đạt: L30/d:43
4. thất bại sau max_rounds: L30/c:42-43
5. ci_gate chặn khi regression > regression_threshold: L30/c:46-54

## Run the lessons and projects (command-table, 8 rows)
- python3 code/main.py: L30/d:105, L38/d:83, L39/d:76. Các bài 38 và 39 ghi các báo cáo JSON: L38/c:238-243, L39/c:128-135
- VERIFY_DEMO_MODE=1 và --strict: L38/c:33, 40, 202
- --floor: L38/c:203
- project_test.py --init learning-artifacts/<project>: PRT/README.md:14, RJ/README.md:14
- --stage <n> --path: PRT/README.md:15, RJ/README.md:15
- --all --solution --strict: PRT/README.md:40, RJ/README.md:40
- cli.py cases baseline candidate --out --markdown: PRT/README.md:30. --allow-configuration-change: PRT/solution/cli.py:66
- cli.py claims --out --html: RJ/README.md:30. --research-payload: RJ/solution/cli.py:96

## Gate one task (annotated-code, 11 lines)
- Các trường artifact T-001, danh sách accept, feedback, scope_report, rule_report, coverage_report, head_commit: L38/c:206-216
- lệnh nghiệm thu thoát với mã không nghĩa là hoàn tất: L38/d:131
- verify(art, strict=..., coverage_floor=...): L38/c:143-147, 237. Ngưỡng sàn mặc định 0.80: L38/c:26
- passed là False khi có bất kỳ phát hiện chặn nào: L38/c:158-161, L38/d:53
- record_override(task_id, finding_code, reason, user_id, head_commit): L38/c:174-176
- verify_signature(entry) với HMAC: L38/c:194-197, 171

## Reviewer rubric (concepts, 8)
- Phù hợp vấn đề: L39/d:40
- Kỷ luật phạm vi: L39/d:41
- Các giả định: L39/d:42
- Chất lượng xác minh: L39/d:43
- Sẵn sàng bàn giao: L39/d:44
- Các điểm từ 0 đến 2, tổng trên 10: L39/d:36, 46
- pass ở 7 trở lên, nếu không soft_fail: L39/c:97-100
- hard_fail dưới 5 hoặc bất kỳ chiều nào 0: L39/c:94-96, L39/d:123

## Defaults and numbers (defaults, 8)
- max_rounds 3: L30/c:20
- regression_threshold 0.05: L30/c:47, 52
- COVERAGE_FLOOR_DEFAULT 0.80: L38/c:26, 128-130
- COVERAGE_REGRESSION_DELTA 0.01: L38/c:27, 132-136
- release_gate min_pass 1.0, khoảng [0,1]: PRT/solution/main.py:84, 90
- release_gate max_regressions 0, số nguyên: PRT/solution/main.py:84, 91-92
- judge_claim threshold 0.8: RJ/solution/support.py:38, 49
- compare samples 2000, seed=7: RJ/solution/compare.py:11

## Prompt Regression Tester (task-table, 8)
- validate_cases(cases), id duy nhất: PRT/solution/main.py:5-14
- các loại kiểm tra contains, excludes, json: PRT/solution/main.py:23
- score_response(response, checks): PRT/solution/main.py:34
- compare(cases, baseline, candidate): PRT/solution/main.py:61
- các trạng thái stable_pass, regressed, improved: PRT/solution/main.py:68-74, PRT/stages/03-pair-revisions/docs/en.md:5
- release_gate(report) phát hành hoặc chặn: PRT/solution/main.py:84, 99
- case_sha256 so với case_digest(cases): PRT/solution/cli.py:8, 15
- load_run(raw, cases): PRT/solution/cli.py:14

## Report Judge (task-table, 8)
- parse_claims(text), một khẳng định mỗi câu: RJ/solution/claims.py:11, 16
- support(claim, source): RJ/solution/support.py:11
- judge_claim(claim, evidence): RJ/solution/support.py:38
- các lý do negation, number, uncited: RJ/solution/support.py:19, 23, 42
- score_report(text, evidence) precision, recall, độ bao phủ: RJ/solution/metrics.py:7, 31-33
- các trọng số precision 0.5, recall 0.25: RJ/solution/metrics.py:23
- các trạng thái no_evidence, needs_review: RJ/solution/metrics.py:36-38
- compare(baseline, candidate) bootstrap ghép cặp: RJ/solution/compare.py:11-21

## Troubleshooting (troubleshooting, 8)
- Không có đường cơ sở, lưu các đường cơ sở: L30/d:84
- Giám khảo LLM không có cơ sở, đặt cơ sở trên các công cụ bên ngoài: L30/d:85
- Overfit vào các đánh giá, luân phiên các trường hợp: L30/d:86
- Các đánh giá chập chờn, ghim các seed, chụp trạng thái: L30/d:87
- refused to start, VERIFY_OVERRIDE_SECRET chưa được đặt, VERIFY_DEMO_MODE=1: L38/c:32-33, 47-49
- recording does not match cases: PRT/solution/cli.py:15-16, các bản ghi mới khi các tác vụ được kiểm thử thay đổi: PRT/README.md:50
- model/settings changed; explicitly allow this experiment: PRT/solution/cli.py:40-42, cờ: PRT/solution/cli.py:66
- order_requires_review từ chối các cách diễn đạt lại, con người đánh giá: RJ/stages/02-support/docs/en.md:24, 30, 35

## Questions (qa, 5)
- cổng là tất định, cùng phán quyết mỗi lần: L38/d:57
- chỉ ghi đè bởi một con người với override_reason và overridden_by: L38/d:65
- tách biệt vai trò: prompt khác, đầu vào khác, không có quyền ghi: L39/d:50
- ghép cặp các trường hợp, một giá trị trung bình có thể che giấu một hồi quy: PRT/stages/03-pair-revisions/docs/en.md:5
- recall và độ bao phủ cần các nhãn, nếu không thì không khả dụng: RJ/stages/03-metrics/docs/en.md:24

## Tips (tips, 6)
- các đánh giá cạnh mã, CI trên mỗi PR: L30/d:49-50
- mọi guardrail và quy tắc học được ánh xạ đến một trường hợp: L30/d:52-53
- một báo cáo tại outputs/verification/<task_id>.json: L38/d:61
- --strict tùy chọn theo nhánh, không phải mặc định toàn cục: L38/d:100
- tập hiệu chuẩn 10-20 tác vụ trên mỗi thay đổi prompt: L39/d:91
- dưới 80% đồng thuận sửa đổi thang đánh giá: L39/d:91

## Gate finding codes (concepts, 5)
- acceptance.missing chặn: L38/c:87
- acceptance.failed chặn: L38/c:93-94
- feedback.null_exit chặn: L38/c:91
- scope.forbidden chặn, scope.off_scope cảnh báo: L38/c:102, 105
- coverage.below_floor chặn: L38/c:129. coverage.missing cảnh báo: L38/c:123
