---
id: debate-and-roles
title: Debate, Roles and Review Panels
code: DR
subtitle: Chạy N agent trong R vòng, chia việc thành bộ lập kế hoạch, bộ thực thi, bên phê bình và bộ xác minh, đặt cổng đánh giá bằng quorum.
hue: 285
sources: phases/16-multi-agent-and-swarms/07-society-of-mind-debate, phases/16-multi-agent-and-swarms/08-role-specialization, phases/14-agent-engineering/25-multi-agent-debate, phases/19-capstone-projects/10-multi-agent-software-team, projects/multi-agent-code-review-panel
source_hash: 5dd0d12b5d9d7748
---

## Debate protocol
type: flow
from: phases/16-multi-agent-and-swarms/07-society-of-mind-debate/docs/en.md, phases/14-agent-engineering/25-multi-agent-debate/docs/en.md

1. **Mỗi agent trong N agent**: tạo câu trả lời ban đầu cho câu hỏi.
2. **Vòng r = 2..R**: mỗi agent đọc câu trả lời vòng r-1 của agent khác.
3. **Mỗi agent**: phê bình bên ngang hàng và đưa câu trả lời cập nhật.
4. **Mọi vòng**: chèn lại câu hỏi để dừng trôi chủ đề.
5. **Sau R vòng**: bỏ phiếu đa số các câu trả lời cuối.
6. **Chi phí**: N agent × R vòng = N·R lời gọi LLM với ngữ cảnh tăng.

## Debate topologies
type: comparison
from: phases/14-agent-engineering/25-multi-agent-debate/docs/en.md, phases/14-agent-engineering/25-multi-agent-debate/code/main.py

| Yếu tố | Lưới đầy đủ | Sao thưa |
|---|---|---|
| Ai đọc ai | Mỗi bên tranh luận đọc mọi bên ngang hàng | Các nhánh chỉ đọc hub |
| Runner | `full_mesh_round` | `sparse_star_round` |
| Thao tác mỗi vòng | `ops += len(peers)` mỗi bên tranh luận | Các nhánh chỉ đọc hub |
| N=5, R=3 | 60 thao tác phê bình | 12 thao tác phê bình |
| Đề xuất tại N=5, R=3 | 15 | 15 |
| Rủi ro chính | Sụp đổ hội tụ | Hub thất bại |
| Cách sửa rủi ro | Các vòng bất đồng bắt buộc | Luân phiên hoặc dùng nhiều hub |

## Four canonical roles
type: concepts
from: phases/16-multi-agent-and-swarms/08-role-specialization/docs/en.md

- **Bộ lập kế hoạch**: đọc mục tiêu. Đầu ra là kế hoạch hoặc đặc tả có cấu trúc.
- **Bộ thực thi**: đọc từng bước kế hoạch một. Đầu ra là artifact.
- **Bên phê bình**: đọc artifact so với kế hoạch. Đầu ra là chấp nhận/từ chối với lý do.
- **Bộ xác minh**: chạy kiểm tra xác định. Đầu ra là đạt/không đạt với bằng chứng.
- **Bên phê bình so với bộ xác minh**: bên phê bình chủ quan và dựa trên LLM. Bộ xác minh là mã. Chúng không cùng vai trò.
- **Khử ảo giác bằng giao tiếp**: bộ thực thi hỏi vai trò liên quan theo tên khi thiếu chi tiết.
- **Mẫu SOP**: `Code = SOP(Team)`. Mỗi vai trò có schema đầu vào/đầu ra nghiêm ngặt.

## Role pipeline in code
type: annotated-code
lang: python
from: phases/16-multi-agent-and-swarms/08-role-specialization/code/main.py

```python
spec = planner(user_wish)            # Spec with signature and 3 tests
art = executor(spec)                 # Artifact holds a code string
crep = critic(spec, art)             # checks def, return, task name
vrep = verifier(spec, art)           # runs the tests
exec(art.code, ns, ns)               # verifier sandbox namespace
fn = ns.get(spec.task_name)          # no callable gives a failure
got = fn(*args)                      # compare with expected
if crep.approved and vrep.passed:    # ship only when both pass
```

## Software team architecture
type: architecture
from: phases/19-capstone-projects/10-multi-agent-software-team/docs/en.md

```arch
node | issue | 1,1 | GitHub issue URL | | client
node | arch | 2,1 | Architect | plan with subtasks + interfaces | model
node | board | 3,1 | Task board | file / Redis | queue
node | coders | 4,1 | Coders A to D | worktree + Daytona each | process
node | merge | 4,2 | Merge coordinator | three-way merge | process
node | rev | 3,2 | Reviewer | approve or request changes | model
node | test | 2,2 | Tester | clean sandbox | process
node | pr | 1,2 | Open PR | | client
edge | issue | arch |
edge | arch | board | plan_request
edge | board | coders | subtask
edge | coders | merge | diff_ready
edge | merge | rev | review_needed
edge | rev | test | approved
edge | test | pr | test_passed
```

## Task board messages
type: command-table
from: phases/19-capstone-projects/10-multi-agent-software-team/code/main.py, phases/19-capstone-projects/10-multi-agent-software-team/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `plan_request` | Architect đăng kế hoạch với DAG tác vụ con |
| `subtask` | Architect gửi một tác vụ con và file của nó cho coder |
| `diff_ready` | Coder đăng bản vá đến `merge_coord` |
| `review_needed` | Điều phối viên gộp gửi diff đã gộp cho người đánh giá |
| `review_feedback` | Người đánh giá định tuyến yêu cầu thay đổi về coder |
| `approved` | Người đánh giá chuyển diff cho tester |
| `test_passed` | Tester bảo `pr_opener` mở PR |
| `test_failed` | Tester gửi stacktrace về coder |

## Review panel API
type: task-table
from: projects/multi-agent-code-review-panel/API.md, projects/multi-agent-code-review-panel/solution/main.ts, projects/multi-agent-code-review-panel/solution/cli.ts, projects/multi-agent-code-review-panel/README.md

| Tác vụ | Mã |
|---|---|
| Từ chối vị trí giả | `validateFinding(raw, files)` |
| Nhóm theo file, dòng, quy tắc | `aggregate(reviews, files, quorum = 2)` |
| Chạy bên đánh giá có giới hạn | `runPanel(reviewers, budget, timeoutMs = 1000)` |
| Chấm theo nhãn | `evaluate(predicted, expected)` |
| Khóa nhóm | `JSON.stringify([f.file, f.line, f.rule])` |
| Chạy demo | `node cli.ts --input samples/review.json` |
| Nhập báo cáo PR | `--pr-report /path/review.json` |

## Quorum and budget code
type: annotated-code
lang: typescript
from: projects/multi-agent-code-review-panel/solution/main.ts

```typescript
if (ids.has(review.reviewer)) throw new Error("duplicate reviewer");
if (seen.has(key)) continue;       // one vote per reviewer per group
status: g.supporters.length >= quorum ? "consensus" : "needs-review",
disagreement: new Set(g.severities).size > 1,
if (spent + r.cost > budget) {     // trace status "budget-skipped"
controller.abort();                // deadline hit, status "timeout"
precision: p.size ? hits / p.size : 0,  // zero predictions give 0
```

## Defaults and numbers
type: defaults
from: phases/16-multi-agent-and-swarms/07-society-of-mind-debate/docs/en.md, phases/16-multi-agent-and-swarms/08-role-specialization/docs/en.md, phases/14-agent-engineering/25-multi-agent-debate/docs/en.md, projects/multi-agent-code-review-panel/solution/cli.ts, phases/19-capstone-projects/10-multi-agent-software-team/code/ts/src/coordinator.ts

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Giới hạn vòng tranh luận | 3 | 3 vòng thu phần lớn lợi ích |
| Giới hạn agent tranh luận | 5 | Sau 5, phình ngữ cảnh và chi phí chi phối |
| Thiết lập gốc Du và cộng sự | N=3, R=2 | Chọn do chi phí |
| Vòng sửa đổi của bên phê bình | 2 | Rồi chuyển lên con người |
| `quorum` CLI | 2 | Số bên ủng hộ cần cho đồng thuận |
| `budget` CLI | 3 | Đơn vị chi phí bên đánh giá |
| `timeout` CLI | 1000 | Mili giây mỗi bên đánh giá |
| `maxTurns` | 12 | Giới hạn lượt điều phối viên |

## Failure modes
type: troubleshooting
from: phases/16-multi-agent-and-swarms/07-society-of-mind-debate/docs/en.md, phases/14-agent-engineering/25-multi-agent-debate/docs/en.md, phases/16-multi-agent-and-swarms/08-role-specialization/docs/en.md, phases/19-capstone-projects/10-multi-agent-software-team/docs/en.md

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| Mọi agent lặp theo bên lớn tiếng nhất | Xu nịnh dây chuyền | Một agent phải lập luận lập trường đối lập |
| Câu trả lời rời câu hỏi | Trôi chủ đề qua nhiều vòng | Chèn lại câu hỏi mọi vòng |
| Chi phí trên 10× một lời gọi CoT | Bùng nổ tính toán, N·R lời gọi | Giới hạn vòng ở 3 và agent ở 5 |
| Tất cả đồng ý cùng câu trả lời sai | Cùng prompt và mô hình cho tất cả | Dùng prompt và mô hình đa dạng |
| Một agent xấu làm hỏng tất cả | Hub xấu trong cấu trúc sao | Luân phiên hoặc dùng nhiều hub |
| Mã có vẻ hợp lý phát hành với lỗi | Pipeline toàn LLM, không bộ xác minh | Thêm kiểm tra đạt/không đạt dựa trên mã |
| Người đánh giá duyệt lỗi đã biết | Phê duyệt sai | Thăm dò bằng lỗi được chèn, tinh chỉnh xuống dưới 5% |

## Numbers to remember
type: concepts
from: phases/16-multi-agent-and-swarms/07-society-of-mind-debate/docs/en.md, phases/16-multi-agent-and-swarms/08-role-specialization/docs/en.md, phases/19-capstone-projects/10-multi-agent-software-team/docs/en.md

- **5 agent, 5 vòng**: 25 lời gọi với ngữ cảnh tăng.
- **NLSOM**: xã hội gồm 129 thành viên.
- **MAST**: 1642 thất bại được truy vết. 21.3% là khoảng trống xác minh.
- **Vòng lặp validation**: độ chính xác từ 10% lên 70%. Lợi ích 7× từ một vai trò.
- **Khuếch đại token**: lượt chạy agent đơn 40 lượt thành 160 lượt qua bốn vai trò.
- **Thang chấm**: 25 pass@1, 20 tăng tốc, 20 chất lượng đánh giá, 20 hiệu quả token, 15 phối hợp.

## Questions
type: qa
from: phases/16-multi-agent-and-swarms/07-society-of-mind-debate/docs/en.md, phases/14-agent-engineering/25-multi-agent-debate/docs/en.md, projects/multi-agent-code-review-panel/README.md, projects/multi-agent-code-review-panel/stages/02-agreement/docs/en.md

- **Tại sao tranh luận thay vì self-consistency?** Mẫu từ một mô hình dùng chung lỗi. Tranh luận khử tương quan chúng.
- **Agent hay vòng?** Mỗi cái riêng đều đi ngang. Cả hai cùng nhau cho bước nhảy lớn.
- **Khi nào tranh luận gây hại?** UX nhạy độ trễ, quy mô nhạy chi phí và tra cứu đơn giản.
- **Đồng thuận có phải sự thật không?** Không. Đồng thuận đo sự ủng hộ, không phải sự thật.
- **Năm báo cáo từ một người đánh giá?** Sự ủng hộ đếm id người đánh giá khác nhau, không đếm báo cáo.

## Ship checklist
type: tips
from: phases/16-multi-agent-and-swarms/07-society-of-mind-debate/docs/en.md, phases/16-multi-agent-and-swarms/08-role-specialization/docs/en.md, phases/19-capstone-projects/10-multi-agent-software-team/docs/en.md

- Dùng ít nhất hai mô hình cơ sở khác nhau trong pool tranh luận.
- Ghi log mọi vòng. Vòng ẩn không thể gỡ lỗi hoặc kiểm toán.
- Giữ ít nhất một bộ xác minh xác định. Không bao giờ toàn LLM.
- Chạy bên phê bình trước và bộ xác minh sau.
- Đóng băng kế hoạch khi coder bắt đầu. Lập lại kế hoạch là sự kiện riêng.
- Người đánh giá không thể duyệt thay đổi của chính mình.
