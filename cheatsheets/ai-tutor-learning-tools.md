---
id: ai-tutor-learning-tools
title: AI Tutors and Learning Tools
code: AL
subtitle: Theo dõi mức thành thạo, đặt mọi card trên nguồn, lập lộ trình và vật liệu, và gợi ý từ từ tập dữ liệu riêng của bạn.
hue: 280
sources: phases/19-capstone-projects/17-personal-ai-tutor, projects/source-grounded-study-coach, projects/community-learning-path-finder, projects/vocabulary-autocomplete-pad, projects/workshop-materials-planner
source_hash: a4fbfc69c50084ba
---

## What each project builds
type: comparison
span: 2
from: projects/source-grounded-study-coach/README.md, projects/community-learning-path-finder/README.md, projects/vocabulary-autocomplete-pad/README.md, projects/workshop-materials-planner/README.md, projects/vocabulary-autocomplete-pad/solution/cli.ts, projects/vocabulary-autocomplete-pad/solution/main.ts

| Yếu tố | Huấn luyện viên học tập | Bộ tìm lộ trình | Bảng tự động hoàn thành | Bộ lập kế hoạch vật liệu |
|---|---|---|---|---|
| Xây dựng | Trang luyện tập với ngày ôn | Lộ trình học khả thi | Bảng viết cục bộ | Danh sách đóng gói và thiếu hụt |
| Runtime | Node.js 22.18 | Python 3.10+ | Node 22.18 | Python 3.10+ |
| Đầu vào | JSON bộ thẻ và sự kiện lần thử | Tài nguyên, mục tiêu, ngân sách | Tập dữ liệu id và văn bản | Người tham gia, vật liệu, tồn kho |
| Đầu ra | index.html, progress.json | learning-map.html, path.json | report.html, vocabulary-model.json | packing-list.csv, shortages.json |
| Vòng lặp đánh giá | Tải JSON lần thử | `--decisions decisions.json` | Tải vocabulary-model.json | `--decisions decisions.json` |
| Giới hạn | Chỉ khớp câu trả lời chính xác | Tiến độ tự báo cáo | Một token tiếp theo, hai token ngữ cảnh | Một phiên đồng thời |

## Run and grade
type: command-table
span: 2
from: projects/source-grounded-study-coach/README.md, projects/community-learning-path-finder/README.md, projects/vocabulary-autocomplete-pad/README.md, projects/workshop-materials-planner/README.md, phases/19-capstone-projects/17-personal-ai-tutor/code/main.py, phases/19-capstone-projects/17-personal-ai-tutor/code/ts/README.md

| Lệnh | Chức năng |
|---|---|
| `python3 scripts/project_test.py <project> --init <workspace>` | Tạo workspace. Giai đoạn đầu thất bại |
| `python3 scripts/project_test.py <project> --stage 1 --path <workspace> --strict` | Chấm một giai đoạn |
| `python3 scripts/project_test.py <project> --all --solution --strict` | Kiểm tra lời giải tham chiếu |
| `node --experimental-strip-types main.ts --deck ./fixtures/deck.json --attempts ./fixtures/attempts.json --initial-date 2026-09-01 --date 2026-09-03 --out ./study-output` | Xây dựng trang luyện tập và lịch |
| `python3 cli.py samples/input.json --output demo-output` | Chạy bộ tìm lộ trình hoặc bộ lập kế hoạch vật liệu |
| `node cli.ts sample.json output` | Huấn luyện bảng và ghi output/report.html |
| `python main.py` | Chạy nghiên cứu hiệu quả gia sư mô phỏng |
| `npm run serve` | Ứng dụng web gia sư trên :8090 |

## One tutor turn
type: flow
from: phases/19-capstone-projects/17-personal-ai-tutor/code/main.py, phases/19-capstone-projects/17-personal-ai-tutor/docs/en.md

1. **next_concept**: đi qua DAG. Chọn khái niệm đầu dưới 0.85 mà mọi điều kiện tiên quyết đều đã thành thạo.
2. **Độ khó**: 0.3 cộng 0.1 cho mỗi điều kiện tiên quyết.
3. **Hành động cuối**: hỗ trợ từ điều kiện tiên quyết trừ 0.15. Gợi ý trừ 0.08.
4. **Người học trả lời**: đúng với sigmoid của kiến thức trừ độ khó.
5. **socratic_policy**: đúng và trên 0.8 cho `celebrate_and_advance`.
6. **socratic_policy**: đúng cho `reinforce_and_next_question`. Sai trên 0.5 cho `hint`.
7. **socratic_policy**: sai ở 0.5 trở xuống cho `scaffold_from_prereq`.
8. **bkt_update**: cập nhật mức thành thạo, rồi thêm bước học.

## BKT update
type: annotated-code
lang: python
from: phases/19-capstone-projects/17-personal-ai-tutor/code/main.py

```python
p = BKTParams()                          # p_init, p_learn, p_slip, p_guess
if correct:
    num = mastery * (1 - p.p_slip)
    denom = num + (1 - mastery) * p.p_guess
else:
    num = mastery * p.p_slip
    denom = num + (1 - mastery) * (1 - p.p_guess)
posterior = num / max(denom, 1e-6)
return posterior + (1 - posterior) * p.p_learn   # learn transition
```

## Study coach loop
type: architecture
from: projects/source-grounded-study-coach/solution/main.ts, projects/source-grounded-study-coach/README.md

```arch
node | deck | 1,1 | deck.json | sources and cards | store
node | att | 1,2 | attempts.json | dated answers | store
node | val | 2,1 | validateDeck | offsets hold the answer | process
node | prog | 2,2 | buildProgress | box and due per card | process
node | exp | 3,1 | exportPractice | writes the outputs | process
node | page | 4,1 | index.html | reveal and record | client
node | json | 3,2 | progress.json | due cards | store
edge | deck | val |
edge | val | exp |
edge | att | prog | replay
edge | prog | exp |
edge | exp | page |
edge | exp | json |
edge | page | att | download
```

## Project functions
type: task-table
from: projects/source-grounded-study-coach/solution/main.ts, projects/community-learning-path-finder/API.md, projects/vocabulary-autocomplete-pad/README.md, projects/workshop-materials-planner/API.md

| Tác vụ | Mã |
|---|---|
| Chấm một câu trả lời được gõ | `gradeAnswer(deck, cardId, response)` |
| Liệt kê card đến hạn | `dueCards(progress, date)` |
| Sắp thứ tự điều kiện tiên quyết | `path_for(index, target, completed=None)` |
| Xếp hạng lộ trình trong ngân sách | `rank_paths(index, goals, budget, completed=None)` |
| Gợi ý từ tiếp theo | `suggest(model: Model, prefix: string, history?: string[], limit?: number)` |
| Tải mô hình được lưu | `importModel(value: unknown)` |
| Điều chỉnh lượng vật liệu | `scale(model, participants=None)` |
| Tìm thiếu hụt | `shortages(model, participants=None)` |

## Rules in code
type: concepts
from: projects/source-grounded-study-coach/solution/main.ts, projects/community-learning-path-finder/API.md, projects/vocabulary-autocomplete-pad/solution/main.ts, projects/workshop-materials-planner/API.md

- **Khớp câu trả lời**: NFKC, viết thường, cắt khoảng trắng, bỏ dấu câu cuối. Rồi khớp chính xác.
- **Hộp**: đúng thêm 1 đến tối đa 5. Sai đặt lại về 0.
- **Khoảng thời gian**: `2 ** (state.box - 1)` ngày khi đúng. 1 ngày khi sai.
- **Xếp hạng lộ trình**: nhiều mục tiêu được bao phủ nhất, rồi ít phút nhất, rồi ID.
- **Điểm gợi ý**: `order * 1000000 + count`. Lịch sử dài hơn được ưu tiên.
- **Vật tư tiêu hao**: `quantity*participants`.
- **Thiết bị dùng chung**: `quantity*ceil(participants/share)`.
- **Tồn kho chưa biết**: tồn kho không thể chuyển đổi để thiếu hụt chưa biết.

## Defaults and numbers
type: defaults
from: phases/19-capstone-projects/17-personal-ai-tutor/code/main.py, projects/community-learning-path-finder/API.md, projects/vocabulary-autocomplete-pad/solution/main.ts, projects/workshop-materials-planner/solution/cli.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `p_init` | 0.2 | Kiến thức tiên nghiệm |
| `p_learn` | 0.12 | Tỷ lệ học mỗi lần luyện tập |
| `p_slip`, `p_guess` | 0.10 | Guess là 0.15 |
| `master_threshold` | 0.85 | Khái niệm đã thành thạo được bỏ qua |
| Kích thước catalog | 18 | Tối đa của bộ lập kế hoạch chính xác |
| Giới hạn `suggest` | 5 | Khoảng cho phép 0..50 |
| `compare` của bộ lập kế hoạch | [8, 12] | Số người tham gia để so sánh |
| `n_turns` nghiên cứu | 60 | 10 người học trong mỗi nhánh |

## Errors and fixes
type: troubleshooting
from: projects/source-grounded-study-coach/solution/main.ts, projects/community-learning-path-finder/solution/main.py, projects/vocabulary-autocomplete-pad/solution/main.ts, projects/workshop-materials-planner/solution/main.py

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| "Canonical answer must occur in the evidence quote" | Độ lệch bỏ sót câu trả lời | Sửa `start` và `end` theo đơn vị UTF-16 |
| "Conflicting duplicate attempt ID" | Cùng id, nội dung khác | Cho mỗi lần thử id mới |
| "Proposal lacks verbatim answer evidence" | Trích dẫn mô hình không có trong nguồn | Từ chối nó. Giữ nguyên bộ thẻ |
| "prerequisite cycle" | Tài nguyên cần nhau | Bỏ một cạnh điều kiện tiên quyết |
| "stale progress" | Đầu vào thay đổi sau xuất | Chạy lại, rồi sửa quyết định mới |
| "complete prerequisites first" | Tiến độ bỏ qua bước | Đánh dấu điều kiện tiên quyết hoàn thành trước |
| "inconsistent conversion cycle" | Hai đường đi đơn vị không đồng ý | Sửa các hệ số chuyển đổi |
| "Unsupported model schema" | `schemaVersion` không phải 1 | Tải mô hình có phiên bản schema 1 |

## Abbreviations
type: glossary
from: phases/19-capstone-projects/17-personal-ai-tutor/docs/en.md, phases/19-capstone-projects/17-personal-ai-tutor/code/ts/README.md

- **BKT**: Theo dõi kiến thức Bayes. Xác suất thành thạo mỗi khái niệm.
- **FSRS**: Free Spaced Repetition Scheduler. Tốt hơn SM-2.
- **DAG**: đồ thị khái niệm với các cạnh điều kiện tiên quyết.
- **COPPA**: luật US hạn chế dữ liệu từ trẻ dưới 13.
- **OER**: nội dung mở gắn với mỗi node chương trình học.

## Questions
type: qa
from: phases/19-capstone-projects/17-personal-ai-tutor/docs/en.md, projects/source-grounded-study-coach/README.md, projects/workshop-materials-planner/API.md

- **Gia sư làm gì khi được hỏi đáp án?** Nó hỏi câu hỏi dẫn dắt.
- **Điều gì chứng minh gia sư hoạt động?** Delta kiểm thử trước/sau với 10 người học trong hai tuần.
- **Huấn luyện viên học tập có chấm bài luận không?** Không. Nó dùng câu hỏi được biên soạn và khớp chính xác.
- **Model card có vào bộ thẻ không?** Không. Nó vào card-proposal.json để đánh giá.
- **Bộ lập kế hoạch có đoán thể tích keo không?** Không. Nó không bao giờ suy ra mật độ hoặc kích thước gói.

## Tips
type: tips
from: phases/19-capstone-projects/17-personal-ai-tutor/docs/en.md, projects/source-grounded-study-coach/README.md, projects/community-learning-path-finder/README.md

- Xây dựng đồ thị chương trình học gồm 50-150 node khái niệm.
- So sánh với mức cơ sở không thích ứng trên cùng nội dung.
- Tự động xóa bộ nhớ sau 1 năm. Xác định phạm vi theo ID người học.
- Truyền ngày ôn từ trang cho `--date`.
- Giữ bộ ví dụ thứ hai để đánh giá.
- Tải lại trang luyện tập trước khi tải xuống loại bỏ các lần thử mới.
