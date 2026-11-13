# Evidence: cheatsheets/text-workflow-desks.md

Abbreviations: IT = projects/inbox-triage-desk, MN = projects/meeting-notes-to-actions, PL = projects/plain-language-rewrite-desk, FB = projects/feedback-theme-board, CW = projects/changelog-writer-from-git. s = solution.

## What each desk builds (concepts, 6)
- Hộp thư đến: .eml vào, bàn HTML, triage.json, các bản nháp .eml chưa gửi: IT/README.md:5
- Cuộc họp: notes.txt thành actions.json, actions.html, approved.csv: MN/README.md:33
- Viết lại: Markdown được chấp nhận, so sánh HTML, revision-decisions.json: PL/README.md:5, đầu vào sample.json PL/README.md:13
- Phản hồi: bảng bằng chứng, tóm tắt JSON, các bản nháp Markdown: FB/README.md:3-5, FB/README.md:13
- Changelog: khoảng Git, release.md và release.json: CW/README.md:3, 33
- Các runtime Python 3.10, Node 22.18, Go 1.22: IT/README.md:9, MN/README.md:5, PL/README.md:9, CW/README.md:9

## Run each desk (command-table, 7)
- --init, giai đoạn đầu tiên thất bại: IT/README.md:18, 23, PL/README.md:21, 26
- --all --solution --strict: IT/README.md:20, MN/README.md:31
- python3 main.py --input ./fixtures --out ./inbox-output: IT/README.md:29
- cli.py samples/notes.txt --today 2026-09-29 ...: MN/README.md:33, ba đề xuất và số được phê duyệt bằng không MN/README.md:38
- node cli.ts sample.json output, output/report.html: PL/README.md:13, 16
- node cli.ts sample.jsonl themes.json output: FB/README.md:13
- go run ., fixture hai commit: CW/README.md:30, 33

## Inbox desk pipeline (architecture, 7 nodes)
- thư mục .eml, giới hạn 1 MB: IT/s/main.py:17, 22-23
- parse_message body thuần văn bản và Message-ID: IT/s/main.py:21, 28-41
- group_threads theo References và In-Reply-To: IT/s/main.py:42-45, 56-82
- triage các quy tắc cụm từ với bằng chứng: IT/s/main.py:86-135
- build_draft với X-Unsent: IT/s/main.py:138, 168
- index.html được sắp xếp theo độ ưu tiên: IT/s/main.py:289-290, 311
- triage.json các luồng và mục: IT/s/main.py:292-298

## Meeting review loop (flow, 7)
1. các dòng ACTION với các số dòng: MN/s/main.py:10-18
2. các đề xuất NAME will TASK by YYYY-MM-DD: MN/s/cli.py:14-31, MN/API.md:7
3. "?" gắn cờ needs_owner và needs_date: MN/s/main.py:42-45
4. khử trùng lặp casefold, gộp các dòng: MN/s/main.py:57-61
5. id sha256 hexdigest()[:16]: MN/s/cli.py:40-45
6. pending, approved hoặc rejected, decisions.json: MN/API.md:5, MN/README.md:38
7. --decisions chỉ xuất các hành động hoàn chỉnh đã phê duyệt: MN/README.md:38

## Changelog from a Git range (annotated-code, 5 lines)
- cd solution: CW/README.md:29
- --repo PATH --from REV --to REV: CW/README.md:33, mặc định to HEAD CW/s/main.go:15
- --input FILE, phân cách bằng NUL: CW/README.md:33, CW/s/main.go:16
- git log --format=%H%x00%s%x00%b%x00 FROM..TO: CW/README.md:33
- --output release.md --receipt release.json: CW/README.md:33

## Project functions (task-table, 8)
- triage(message, rules): IT/s/main.py:86
- build_draft(message: dict, decision: dict): IT/s/main.py:138
- publish(actions, today): MN/API.md:15
- measures(text:string): PL/README.md:37
- exportRevisions(comparisons,value?): PL/README.md:38
- findEvidence(row: Feedback, phrase: string): FB/s/main.ts:39
- buildBoard(rows: Feedback[], themes: Theme[]): FB/s/main.ts:51
- Release(label string, commits []Commit, max int): CW/s/stage4.go:9

## Baseline and model option (comparison, 5 rows)
- Baseline: IT/README.md:47, MN/API.md:7, PL/README.md:48, FB/README.md:45
- Tùy chọn mô hình: IT/README.md:49, PL/README.md:48, FB/s/cli.ts:41, 47
- Đầu ra mô hình: IT/README.md:49, PL/README.md:48, FB/s/cli.ts:49
- Gate đánh giá: IT/README.md:49, MN/README.md:3, PL/README.md:48, FB/README.md:45
- Không bao giờ làm: IT/README.md:47, MN/API.md:7, PL/README.md:48, FB/README.md:45

## Defaults and limits (defaults, 8)
- label v0.2.0: CW/s/main.go:17
- to HEAD: CW/s/main.go:15
- 1000 commit, budget exceeded: CW/s/main.go:42, CW/s/stage4.go:13-14, CW/s/types.go:6
- --model local-model: IT/s/main.py:327
- 1 MB mỗi thông điệp: IT/s/main.py:17, 23
- 2 MB và 10000 bản ghi: FB/s/main.ts:10, 20
- 50 bản ghi cho --suggest: FB/s/cli.ts:10
- longWords x.length > 8: PL/s/main.ts:99

## Errors and fixes (troubleshooting, 8)
- Conflicting duplicate Message-ID: IT/s/main.py:59-61
- uncertain khi các quy tắc xung đột hoặc không khớp, --rules: IT/s/main.py:116-126, 325
- no-plain-body, chỉ HTML để đánh giá thủ công: IT/s/main.py:52, IT/README.md:5
- unknown or stale action ids, sinh lại: MN/s/cli.py:47-49, MN/API.md:5
- cannot approve missing owner or due date: MN/s/cli.py:54-55
- Resolve factual issues before accepting: PL/s/main.ts:167-168, các kiểm tra issue PL/s/main.ts:119-130
- Provide 1 to 30 themes: FB/s/main.ts:26
- changelog: tiền tố và budget exceeded: CW/s/main.go:57, CW/s/types.go:6, các cờ khoảng CW/README.md:33

## Rules in code (concepts, 8)
- độ ưu tiên action 0, uncertain 1, information 2: IT/s/main.py:130
- các cụm từ hành động: IT/s/main.py:91
- các bản viết lại in order to, utilize, prior to: PL/s/main.ts:66-69
- khóa trùng lặp source cộng văn bản NFKC chữ thường: FB/s/main.ts:58-59
- thứ tự chủ đề distinctSources rồi id: FB/s/main.ts:72
- các nhóm Breaking changes, Features, Fixes, Other: CW/s/stage4.go:22, CW/s/stage3.go:12-19
- BREAKING CHANGE: footer hoặc !: CW/s/integration.go:52, CW/s/stage2.go:9, 21
- This reverts commit với 40 ký tự hex: CW/s/integration.go:63

## Questions (qa, 5)
- không bao giờ kết nối đến hộp thư hoặc gửi các phản hồi: IT/README.md:47
- các đề xuất không cấu trúc giữ chưa được phân công: MN/API.md:7
- các biện pháp bảo vệ từ vựng, tác giả đánh giá ý nghĩa: PL/README.md:48
- các nhãn không phải những người đã xác minh hoặc quy mô thị trường: FB/README.md:45
- SHA-1 được hỗ trợ, SHA-256 cần phần mở rộng: CW/README.md:33

## Tips (tips, 5)
- viết ra kết quả dự kiến: IT/README.md:55
- giữ đầu vào cạnh đầu ra: MN/README.md:40
- đọc biên nhận JSON và kiểm thử một đầu vào mới: FB/README.md:47
- HTTPS cho từ xa, HTTP cho loopback: IT/README.md:49
- đọc integration.go sau các giai đoạn cốt lõi: CW/README.md:35
