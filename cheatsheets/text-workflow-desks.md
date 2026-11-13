---
id: text-workflow-desks
title: Text Workflow Desks
code: TW
subtitle: Triage email, trích xuất các hành động, viết lại văn xuôi, nhóm phản hồi và viết changelog. Mọi đầu ra chờ đánh giá.
hue: 200
sources: projects/inbox-triage-desk, projects/meeting-notes-to-actions, projects/plain-language-rewrite-desk, projects/feedback-theme-board, projects/changelog-writer-from-git
source_hash: 9a0e9b97988adf97
---

## What each desk builds
type: concepts
from: projects/inbox-triage-desk/README.md, projects/meeting-notes-to-actions/README.md, projects/plain-language-rewrite-desk/README.md, projects/feedback-theme-board/README.md, projects/changelog-writer-from-git/README.md

- **Bàn triage hộp thư đến**: thư mục .eml vào. index.html, triage.json và các bản nháp .eml chưa gửi ra.
- **Ghi chú cuộc họp thành hành động**: notes.txt vào. actions.json, actions.html và approved.csv ra.
- **Bàn viết lại ngôn ngữ đơn giản**: JSON văn xuôi vào. Markdown được chấp nhận và revision-decisions.json ra.
- **Bảng chủ đề phản hồi**: phản hồi JSONL và các chủ đề vào. Bảng bằng chứng và các bản nháp issue ra.
- **Bộ viết changelog từ Git**: một khoảng Git vào. release.md và một biên nhận release.json ra.
- **Các runtime**: Python 3.10 cho hộp thư đến và cuộc họp. Node 22.18 cho viết lại. Go 1.22 cho changelog.

## Run each desk
type: command-table
span: 2
from: projects/inbox-triage-desk/README.md, projects/meeting-notes-to-actions/README.md, projects/plain-language-rewrite-desk/README.md, projects/feedback-theme-board/README.md, projects/changelog-writer-from-git/README.md

| Lệnh | Chức năng |
|---|---|
| `python3 scripts/project_test.py <project> --init <workspace>` | Tạo một workspace. Giai đoạn đầu tiên thất bại |
| `python3 scripts/project_test.py <project> --all --solution --strict` | Kiểm tra lời giải tham chiếu |
| `python3 main.py --input ./fixtures --out ./inbox-output` | Xây dựng bàn đánh giá hộp thư đến |
| `python3 cli.py samples/notes.txt --today 2026-09-29 --output actions.json --html actions.html --csv approved.csv` | Đề xuất các hành động. Chỉ xuất các hàng đã phê duyệt |
| `node cli.ts sample.json output` | So sánh các bản viết lại. Ghi output/report.html |
| `node cli.ts sample.jsonl themes.json output` | Nhóm phản hồi thành các chủ đề |
| `go run .` | Ghi một changelog từ một fixture hai commit |

## Inbox desk pipeline
type: architecture
from: projects/inbox-triage-desk/solution/main.py, projects/inbox-triage-desk/README.md

```arch
node | eml | 1,1 | .eml folder | at most 1 MB each | store
node | parse | 2,1 | parse_message | plain body, Message-ID | process
node | group | 3,1 | group_threads | References and In-Reply-To | process
node | tri | 4,1 | triage | phrase rules plus evidence | process
node | draft | 4,2 | build_draft | X-Unsent reply | process
node | desk | 3,2 | index.html | sorted by priority | client
node | json | 2,2 | triage.json | threads and entries | store
edge | eml | parse |
edge | parse | group |
edge | group | tri |
edge | tri | draft |
edge | draft | desk |
edge | desk | json |
```

## Meeting review loop
type: flow
from: projects/meeting-notes-to-actions/solution, projects/meeting-notes-to-actions/API.md, projects/meeting-notes-to-actions/README.md

1. **parse_notes**: đọc các dòng `ACTION owner | due | task` với các số dòng.
2. **proposals**: thêm các dòng `NAME will TASK by YYYY-MM-DD` làm các đề xuất.
3. **validate_action**: owner hoặc due "?" thêm `needs_owner` hoặc `needs_date`.
4. **deduplicate**: casefold owner, due và task. Gộp các dòng nguồn của chúng.
5. **inbox**: cấp cho mỗi hành động một id 16 ký tự hex từ SHA-256.
6. **Người đánh giá**: chọn pending, approved hoặc rejected. Tải xuống decisions.json.
7. **Chạy lại**: `--decisions decisions.json` chỉ xuất các hành động hoàn chỉnh đã phê duyệt.

## Changelog from a Git range
type: annotated-code
lang: bash
from: projects/changelog-writer-from-git/README.md, projects/changelog-writer-from-git/solution/main.go, projects/changelog-writer-from-git/solution/integration.go

```bash
cd projects/changelog-writer-from-git/solution
go run . --repo <path> --from <rev> --to HEAD    # immutable range
go run . --input <file>                          # NUL-delimited export
git log --format=%H%x00%s%x00%b%x00 FROM..TO     # the export format
go run . --output release.md --receipt release.json  # reusable files
```

## Project functions
type: task-table
from: projects/inbox-triage-desk/solution/main.py, projects/meeting-notes-to-actions/API.md, projects/plain-language-rewrite-desk/README.md, projects/feedback-theme-board/solution/main.ts, projects/changelog-writer-from-git/solution

| Tác vụ | Mã |
|---|---|
| Phân loại một thông điệp | `triage(message, rules)` |
| Viết một phản hồi chưa gửi | `build_draft(message: dict, decision: dict)` |
| Xuất bản checklist | `publish(actions, today)` |
| Đo một đoạn văn | `measures(text:string)` |
| Xuất văn bản được chấp nhận | `exportRevisions(comparisons,value?)` |
| Khớp một đoạn cụm từ | `findEvidence(row: Feedback, phrase: string)` |
| Xây dựng bảng chủ đề | `buildBoard(rows: Feedback[], themes: Theme[])` |
| Render ghi chú phát hành | `Release(label string, commits []Commit, max int)` |

## Baseline and model option
type: comparison
from: projects/inbox-triage-desk/README.md, projects/meeting-notes-to-actions/API.md, projects/plain-language-rewrite-desk/README.md, projects/feedback-theme-board/README.md, projects/feedback-theme-board/solution/cli.ts

| Yếu tố | Hộp thư đến | Cuộc họp | Viết lại | Phản hồi |
|---|---|---|---|---|
| Baseline | Các quy tắc cụm từ rõ ràng | Các dòng ACTION | Các phép thay thế cụm từ | Các cụm từ |
| Tùy chọn mô hình | `--provider-url` | Không có | Các đề xuất được ghi lại | `--suggest` |
| Đầu ra mô hình | model-proposals.json | Không có | Đề xuất tác giả | themes.proposed.json |
| Gate đánh giá | Mọi bản nháp cần đánh giá | Quyết định rõ ràng | Tác giả chấp nhận | Đánh giá trước sử dụng |
| Không bao giờ làm | Gửi các phản hồi | Đăng các tác vụ | Chứng minh ý nghĩa | Đăng lên một tracker |

## Defaults and limits
type: defaults
from: projects/changelog-writer-from-git/solution/main.go, projects/inbox-triage-desk/solution/main.py, projects/feedback-theme-board/solution/main.ts, projects/feedback-theme-board/solution/cli.ts, projects/plain-language-rewrite-desk/solution/main.ts

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Cờ label | v0.2.0 | Tiêu đề phát hành |
| Cờ to | HEAD | Revision cuối được bao gồm |
| Các commit mỗi bản phát hành | 1000 | Nhiều hơn cho budget exceeded |
| Hộp thư đến `--model` | local-model | Chỉ provider tùy chọn |
| Kích thước thông điệp | 1 MB | Mỗi file .eml |
| Đầu vào phản hồi | 2 MB | Tối đa 10000 bản ghi |
| Đầu vào chủ đề mô hình | 50 | Các bản ghi phản hồi cho `--suggest` |
| Từ dài | 8 | Nhiều chữ cái hơn được tính là dài |

## Errors and fixes
type: troubleshooting
from: projects/inbox-triage-desk/solution/main.py, projects/inbox-triage-desk/README.md, projects/meeting-notes-to-actions/solution/cli.py, projects/meeting-notes-to-actions/API.md, projects/plain-language-rewrite-desk/solution/main.ts, projects/feedback-theme-board/solution/main.ts, projects/changelog-writer-from-git/solution, projects/changelog-writer-from-git/README.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| "Conflicting duplicate Message-ID" | Hai file chia sẻ một id | Giữ một bản sao thông điệp |
| Danh mục không chắc chắn | Các quy tắc xung đột hoặc không cái nào khớp | Chỉnh sửa các cụm từ trong `--rules` |
| Trạng thái body `no-plain-body` | Thông điệp chỉ HTML | Đánh giá nó thủ công |
| "unknown or stale action ids" | Các dòng nguồn thay đổi | Sinh lại hộp thư đến. Đánh giá lại |
| "cannot approve missing owner or due date" | Owner hoặc due là "?" | Điền nó trong các ghi chú |
| "Resolve factual issues before accepting" | Các số hoặc thuật ngữ được bảo vệ thay đổi | Sửa đề xuất trước |
| "Provide 1 to 30 themes" | Danh sách chủ đề trống hoặc dài | Giữ 1 đến 30 chủ đề |
| "changelog: budget exceeded" | Khoảng có trên 1000 commit | Thu hẹp `--from` và `--to` |

## Rules in code
type: concepts
from: projects/inbox-triage-desk/solution/main.py, projects/plain-language-rewrite-desk/solution/main.ts, projects/feedback-theme-board/solution/main.ts, projects/changelog-writer-from-git/solution

- **Độ ưu tiên triage**: action 0, uncertain 1, information 2.
- **Các cụm từ hành động**: please, can you, could you, confirm.
- **Các bản viết lại**: "in order to" thành "to", "utilize" thành "use", "prior to" thành "before".
- **Các bản trùng lặp**: cùng nguồn và văn bản chữ thường NFKC tính một lần.
- **Thứ tự chủ đề**: nhiều nguồn riêng biệt nhất trước, rồi id.
- **Các nhóm**: Breaking changes, Features, Fixes, Other.
- **Breaking**: một footer `BREAKING CHANGE:` hoặc `!` sau kiểu.
- **Revert**: "This reverts commit" với một id 40 ký tự hex.

## Questions
type: qa
from: projects/inbox-triage-desk/README.md, projects/meeting-notes-to-actions/API.md, projects/plain-language-rewrite-desk/README.md, projects/feedback-theme-board/README.md, projects/changelog-writer-from-git/README.md

- **Bàn hộp thư đến có gửi thư không?** Không. Nó không bao giờ kết nối đến một hộp thư.
- **Điều gì giữ chưa được phân công trong các ghi chú?** Các đề xuất ngoài hai ngữ pháp.
- **Các kiểm tra viết lại có chứng minh các sự kiện không?** Không. Chúng là các biện pháp bảo vệ từ vựng. Tác giả đánh giá ý nghĩa.
- **Các số đếm nguồn có đo nhu cầu không?** Không. Các nhãn không phải những người đã xác minh hoặc quy mô thị trường.
- **Changelog hỗ trợ hash nào?** Các ID commit SHA-1. SHA-256 cần một phần mở rộng.

## Tips
type: tips
from: projects/inbox-triage-desk/README.md, projects/meeting-notes-to-actions/README.md, projects/feedback-theme-board/README.md, projects/changelog-writer-from-git/README.md

- Viết ra kết quả dự kiến trước khi bạn chạy bản xuất của riêng mình.
- Giữ đầu vào cạnh đầu ra để những người khác có thể tái tạo nó.
- Đọc biên nhận JSON và kiểm thử một đầu vào mới trước khi bạn tích hợp.
- Các provider từ xa cần HTTPS. HTTP chỉ hoạt động cho loopback.
- Đọc integration.go sau các giai đoạn cốt lõi.
