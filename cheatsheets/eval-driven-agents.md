---
id: eval-driven-agents
title: Eval-Driven Agent Development
code: ED
subtitle: Chạy các trường hợp đánh giá, kiểm soát các lần gộp, đánh giá bằng một thang đánh giá, và kiểm soát các thay đổi prompt và báo cáo. Thư viện chuẩn Python.
hue: 140
sources: phases/14-agent-engineering/30-eval-driven-agent-development, phases/14-agent-engineering/38-verification-gates, phases/14-agent-engineering/39-reviewer-agent, projects/prompt-regression-tester, projects/report-judge
source_hash: 59650a4ecbe2d8fb
---

## Builder to sign-off
type: architecture
from: phases/14-agent-engineering/38-verification-gates/docs/en.md, phases/14-agent-engineering/39-reviewer-agent/docs/en.md

```arch
node | builder | 1,1 | Builder Agent | writes the diff | model
node | arts | 2,1 | Artifacts | diff, scope, rules, feedback | store
node | gate | 3,1 | Verification gate | deterministic, no LLM | process
node | report | 4,1 | verification_report.json | passed true or false | store
node | refuse | 4,2 | Refuse done | surface to human | client
node | rev | 3,2 | Reviewer Agent | read only, rubric | model
node | human | 2,2 | Human sign-off | reads review_report.json | client
edge | builder | arts |
edge | arts | gate |
edge | gate | report |
edge | report | refuse | no
edge | report | rev | yes
edge | rev | human |
```

## Three evaluation layers
type: comparison
from: phases/14-agent-engineering/30-eval-driven-agent-development/docs/en.md

| Yếu tố | Các benchmark tĩnh | Ngoại tuyến tùy chỉnh | Trực tuyến |
|---|---|---|---|
| Các ví dụ | SWE-bench Verified, GAIA, BFCL V4 | LLM làm giám khảo, thực thi, quỹ đạo | Phát lại phiên, cảnh báo guardrail |
| Dùng cho | So sánh giữa các mô hình | Hình dạng sản phẩm của bạn | Hành vi production |
| Đo lường | Năng lực rộng | Các bản vá đúng cho sản phẩm của bạn | Chi phí và độ trễ mỗi bước |
| Chú ý | Nhiễm bẩn, rò rỉ 32.67% | Các giám khảo cũng ảo giác | Gắn từng thất bại với một trường hợp mới |

## Evaluator-optimizer loop
type: flow
from: phases/14-agent-engineering/30-eval-driven-agent-development/code/main.py, phases/14-agent-engineering/30-eval-driven-agent-development/docs/en.md

1. **Người đề xuất**: `case.proposer(feedback)` đưa ra một ứng viên.
2. **Giám khảo**: `case.judge(candidate)` trả về ok và một lý do.
3. **Tinh chỉnh**: lý do trở thành phản hồi tiếp theo.
4. **Dừng**: sau `max_rounds` trường hợp thất bại.
5. **Cổng CI**: `ci_gate` chặn một hồi quy trên ngưỡng.

## Run the lessons and projects
type: command-table
span: 2
from: phases/14-agent-engineering/30-eval-driven-agent-development/docs/en.md, phases/14-agent-engineering/38-verification-gates/code/main.py, projects/prompt-regression-tester/README.md, projects/prompt-regression-tester/solution/cli.py, projects/report-judge/README.md, projects/report-judge/solution/cli.py

| Lệnh | Chức năng |
|---|---|
| `python3 code/main.py` | Chạy bản minh họa bài học. Các bài 38 và 39 ghi các báo cáo JSON |
| `VERIFY_DEMO_MODE=1 python3 code/main.py --strict` | Minh họa cổng với bí mật minh họa. Mọi cảnh báo trở thành một chặn |
| `python3 code/main.py --floor <value>` | Minh họa cổng với một ngưỡng sàn độ bao phủ khác |
| `python3 scripts/project_test.py <project> --init learning-artifacts/<project>` | Tạo một không gian làm việc của người học |
| `python3 scripts/project_test.py <project> --stage <n> --path learning-artifacts/<project>` | Kiểm thử một giai đoạn của không gian làm việc của bạn |
| `python3 scripts/project_test.py <project> --all --solution --strict` | Kiểm tra lời giải tham chiếu |
| `python3 <dir>/cli.py <cases> <baseline> <candidate> --out <json> --markdown <md>` | Diff prompt. Thêm `--allow-configuration-change` cho một thay đổi mô hình |
| `python3 <dir>/cli.py <claims> --out <json> --html <html>` | Kiểm toán báo cáo. Thêm `--research-payload` cho một payload báo cáo |

## Gate one task
type: annotated-code
lang: python
from: phases/14-agent-engineering/38-verification-gates/code/main.py

```python
art = Artifacts(task_id="T-001",
    acceptance_commands=accept,              # zero exit means done
    feedback=[{"command": accept[0], "exit_code": 0}],
    scope_report={"forbidden_writes": [], "off_scope_writes": []},
    rule_report=[{"slug": "done/tests-pass", "passed": True}],
    coverage_report={"current": 0.84, "previous": 0.85},
    head_commit="a1b2c3d")
report = verify(art, strict=False, coverage_floor=0.80)
report.passed                                # False on any block finding
record_override(task_id, finding_code, reason, user_id, head_commit)
verify_signature(entry)                      # HMAC check of the override
```

## Reviewer rubric
type: concepts
from: phases/14-agent-engineering/39-reviewer-agent/docs/en.md, phases/14-agent-engineering/39-reviewer-agent/code/main.py

- **Phù hợp vấn đề**: đã giải quyết tác vụ như đã nêu?
- **Kỷ luật phạm vi**: các chỉnh sửa trong hợp đồng?
- **Các giả định**: đã ghi lại?
- **Chất lượng xác minh**: nghiệm thu chứng minh mục tiêu?
- **Sẵn sàng bàn giao**: phiên tiếp theo có thể tiếp nhận?
- **Các điểm số**: mỗi mục từ 0 đến 2, tổng trên 10.
- **Phán quyết**: `pass` ở 7 trở lên, nếu không `soft_fail`.
- **`hard_fail`**: tổng dưới 5 hoặc có bất kỳ 0 nào.

## Defaults and numbers
type: defaults
from: phases/14-agent-engineering/30-eval-driven-agent-development/code/main.py, phases/14-agent-engineering/38-verification-gates/code/main.py, projects/prompt-regression-tester/solution/main.py, projects/report-judge/solution/support.py, projects/report-judge/solution/compare.py, projects/report-judge/solution/metrics.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `max_rounds` | 3 | Các vòng đánh giá-tối ưu hóa mỗi trường hợp |
| `regression_threshold` | 0.05 | `ci_gate` chặn trên mức đó |
| `COVERAGE_FLOOR_DEFAULT` | 0.80 | Dưới mức đó là một chặn |
| `COVERAGE_REGRESSION_DELTA` | 0.01 | Giảm lớn hơn so với lần gộp cuối thì chặn |
| `release_gate` `min_pass` | 1.0 | Tỷ phần đạt trong [0,1] |
| `release_gate` `max_regressions` | 0 | Ngân sách hồi quy nguyên |
| `judge_claim` `threshold` | 0.8 | Điểm chồng lấp để tính là được hỗ trợ |
| `compare` `samples` | 2000 | Các mẫu lấy lại bootstrap, `seed=7` |

## Prompt Regression Tester
type: task-table
from: projects/prompt-regression-tester/solution/main.py, projects/prompt-regression-tester/solution/cli.py, projects/prompt-regression-tester/stages/03-pair-revisions/docs/en.md

| Tác vụ | Mã |
|---|---|
| Các id duy nhất, các loại kiểm tra đã biết | `validate_cases(cases)` |
| Các loại kiểm tra | `contains`, `excludes`, `json` |
| Chấm điểm một phản hồi được ghi | `score_response(response, checks)` |
| Ghép cặp các phiên bản theo id trường hợp | `compare(cases, baseline, candidate)` |
| Các trạng thái cặp | `stable_pass`, `regressed`, `improved` |
| Phát hành hoặc chặn | `release_gate(report)` |
| Ràng buộc bản ghi với các trường hợp | `case_sha256 == case_digest(cases)` |
| Tải một lượt chạy ràng buộc nguồn gốc | `load_run(raw, cases)` |

## Report Judge
type: task-table
from: projects/report-judge/solution/claims.py, projects/report-judge/solution/support.py, projects/report-judge/solution/metrics.py, projects/report-judge/solution/compare.py

| Tác vụ | Mã |
|---|---|
| Một khẳng định mỗi câu | `parse_claims(text)` |
| Sự hỗ trợ từ vựng của một khẳng định | `support(claim, source)` |
| Đánh giá các trích dẫn so với bằng chứng | `judge_claim(claim, evidence)` |
| Các lý do cho một điểm không | `negation`, `number`, `uncited` |
| Precision, recall, độ bao phủ | `score_report(text, evidence)` |
| Các trọng số điểm | `precision` 0.5, `recall` 0.25 |
| Các trạng thái | `no_evidence`, `needs_review` |
| Bootstrap ghép cặp | `compare(baseline, candidate)` |

## Troubleshooting
type: troubleshooting
span: 2
from: phases/14-agent-engineering/30-eval-driven-agent-development/docs/en.md, phases/14-agent-engineering/38-verification-gates/code/main.py, phases/14-agent-engineering/38-verification-gates/docs/en.md, projects/prompt-regression-tester/solution/cli.py, projects/prompt-regression-tester/stages/02-score-recordings/docs/en.md, projects/report-judge/stages/02-support/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Các điểm đánh giá không thể đọc được | Không có đường cơ sở | Lưu một đường cơ sở tốt gần nhất đã biết |
| Giám khảo cho qua đầu ra sai | Giám khảo LLM không có cơ sở | Đặt cơ sở cho giám khảo trên các công cụ bên ngoài |
| Đánh giá đạt, production thất bại | Overfit vào các đánh giá | Luân phiên các trường hợp |
| Các cảnh báo giả trong CI | Các trường hợp chập chờn, không tất định | Ghim các seed, chụp trạng thái |
| `refused to start: VERIFY_OVERRIDE_SECRET is unset` | Không có bí mật ghi đè | Đặt biến môi trường, hoặc `VERIFY_DEMO_MODE=1` cho bản minh họa |
| `recording does not match cases` | Danh sách trường hợp thay đổi sau khi ghi | Tạo các bản ghi mới |
| `model/settings changed; explicitly allow this experiment` | Các cấu hình đường cơ sở và ứng viên khác nhau | Truyền `--allow-configuration-change` |
| `order_requires_review` trên một khẳng định đúng | Quy tắc từ vựng từ chối một cách diễn đạt lại | Một con người đánh giá khẳng định |

## Questions
type: qa
from: phases/14-agent-engineering/38-verification-gates/docs/en.md, phases/14-agent-engineering/39-reviewer-agent/docs/en.md, projects/prompt-regression-tester/stages/03-pair-revisions/docs/en.md, projects/prompt-regression-tester/stages/04-gate-releases/docs/en.md, projects/report-judge/stages/03-metrics/docs/en.md

- **Tại sao không có LLM trong cổng?** Cổng đưa ra cùng phán quyết cho cùng các artifact mỗi lần.
- **Ai ghi đè một chặn?** Chỉ một con người, với `override_reason` và `overridden_by`.
- **Tại sao một người đánh giá riêng biệt?** Tách biệt vai trò: prompt khác, đầu vào khác, không có quyền ghi.
- **Tại sao ghép cặp các trường hợp theo id?** Một giá trị trung bình có thể che giấu một hồi quy nghiêm trọng.
- **Tại sao recall là null?** Recall và độ bao phủ cần các nhãn. Không có các nhãn, chúng không khả dụng.

## Tips
type: tips
from: phases/14-agent-engineering/30-eval-driven-agent-development/docs/en.md, phases/14-agent-engineering/38-verification-gates/docs/en.md, phases/14-agent-engineering/39-reviewer-agent/docs/en.md

- Giữ các đánh giá cạnh mã. Chạy chúng trong CI trên mỗi PR.
- Ánh xạ mọi guardrail và mọi quy tắc học được đến một trường hợp đánh giá.
- Ghi một báo cáo mỗi tác vụ vào `outputs/verification/<task_id>.json`.
- Chỉ dùng `--strict` trên các nhánh phát hành. Nó không phải mặc định toàn cục.
- Chạy người đánh giá trên một tập hiệu chuẩn 10-20 tác vụ sau mỗi thay đổi prompt.
- Dưới 80% đồng thuận, sửa đổi thang đánh giá trước khi người đánh giá được phát hành.

## Gate finding codes
type: concepts
from: phases/14-agent-engineering/38-verification-gates/code/main.py

- **`acceptance.missing`**: chặn. Một lệnh chưa bao giờ chạy.
- **`acceptance.failed`**: chặn. Thoát khác không.
- **`feedback.null_exit`**: chặn. Không có mã thoát.
- **`scope.forbidden`**: chặn. **`scope.off_scope`**: cảnh báo.
- **`coverage.below_floor`**: chặn. **`coverage.missing`**: cảnh báo.
