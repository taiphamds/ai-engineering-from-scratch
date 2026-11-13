# Evidence: cheatsheets/personal-organizer-agents.md

Abbreviations. BP = projects/bookmark-path-organizer. CF = projects/calendar-focus-planner. DF = projects/download-folder-sort-desk. FN = projects/field-notes-map-builder. CR = projects/catalog-record-linker.

## Front matter
- id, title, sources: cheatsheets/topics.yaml:1558-1566

## Node projects side by side (comparison)
- Xây dựng: BP/README.md:5, CF/README.md:5, FN/README.md:5
- Đầu vào: BP/solution/cli.ts:26-28, CF/solution/cli.ts:8,11, FN/solution/cli.ts:26-27
- Đầu ra: BP/solution/cli.ts:30,36,37. CF/solution/cli.ts:19-21. FN/solution/cli.ts:30-32
- File đánh giá: BP/README.md:16, BP/solution/cli.ts:11,29. CF/solution/cli.ts:11 (không có đối số đánh giá). FN/solution/cli.ts:11,28, FN/solution/main.ts:201 (tải xuống group-review.json)
- Không bao giờ làm: BP/README.md:48. CF/README.md:45. FN/README.md:48

## Python projects side by side (comparison)
- Xây dựng: DF/README.md:3, CR/README.md:3
- Đầu vào: DF/README.md:31, DF/solution/cli.py:13,19. CR/README.md:31, CR/solution/cli.py:12-14
- Đầu ra: DF/solution/cli.py:23-24,31. CR/solution/cli.py:22-23,31
- File đánh giá: DF/README.md:31, CR/README.md:31
- Không bao giờ làm: DF/README.md:37. CR/README.md:37

## Run the reference (command-table)
- node cli.ts sample.json output: BP/README.md:13, FN/README.md:13
- đánh giá làm đối số thứ ba: BP/README.md:16, BP/solution/cli.ts:13
- node cli.ts sample.ics tasks.json 2026-10-14 output 10: CF/README.md:13, đối số khoảng đệm CF/solution/cli.ts:8,11
- python3 cli.py samples/input.json --output demo-output: DF/README.md:27, CR/README.md:27
- --decisions decisions.json: DF/README.md:31, CR/README.md:31
- --all --solution --strict: BP/README.md:45, CF/README.md:42, DF/README.md:25, CR/README.md:25, FN/README.md:45

## Calendar planner steps (flow)
- cửa sổ 09:00 đến 17:00 UTC: CF/solution/cli.ts:13, CF/README.md:45
- UID, DTSTART, DTEND bắt buộc: CF/solution/main.ts:46. Bỏ qua CANCELLED, TRANSPARENT: CF/solution/main.ts:51
- khoảng đệm, gộp các phần chồng lấp, các khoảng trống: CF/solution/main.ts:75-93
- sắp xếp theo độ ưu tiên rồi id: CF/solution/main.ts:105
- khoảng trống sớm nhất đủ dài: CF/solution/main.ts:106-110
- lý do chưa được lên lịch: CF/solution/main.ts:107
- exportCalendar vào focus.ics: CF/solution/cli.ts:19, CF/README.md:5

## Download sort desk (architecture)
- input.json folder, occupied: DF/solution/samples/input.json:2-5, DF/solution/cli.py:13,19
- inventory() path, size, sha256: DF/solution/main.py:20-27
- categorize() các điểm số, bằng chứng: DF/solution/main.py:51-55
- plan_moves() destination, duplicate_groups: DF/solution/main.py:71-85
- review_plan() fingerprint, approved: DF/solution/main.py:94-121
- moves.json cho một trình quản lý file: DF/solution/cli.py:23, DF/API.md:39

## Scoring rules (concepts)
- tiêu đề 3, ghi chú 1: BP/solution/main.ts:107-109
- fragment được loại bỏ, truy vấn được giữ: BP/solution/main.ts:65,79, BP/README.md:48
- phần mở rộng 3, workshop/handout 1: DF/API.md:19
- -2, -3 không phân biệt hoa thường: DF/API.md:27
- 0.8 tiêu đề, 0.2 Jaccard người tạo: CR/API.md:19
- distanceMeters, 6371008.8: FN/solution/main.ts:58-74, trái đất hình cầu FN/README.md:48
- các thành phần liên thông: FN/solution/main.ts:86-97, FN/README.md:48

## Defaults and limits (defaults)
- khoảng đệm 10, phạm vi 0 đến 120: CF/solution/cli.ts:11, CF/solution/main.ts:74
- đầu ra focus-output: CF/solution/cli.ts:11
- tối đa 100 tác vụ, 5 đến 480 phút, độ ưu tiên 1 đến 5: CF/solution/main.ts:97,100
- threshold 0.25, hữu hạn trong [0,1]: CR/API.md:16,19
- lồng thư mục 32: BP/solution/main.ts:29
- bán kính 0..1000000: FN/solution/main.ts:80-85
- approved False: DF/solution/main.py:77
- schema_version 1: DF/solution/main.py:80, CR/solution/main.py:145 (cli.py:23 ghi cả hai)

## Error messages and fixes (troubleshooting)
- Expand recurrence and timezone values...: CF/solution/main.ts:60
- Event needs UID, DTSTART and DTEND, DURATION ngoài tập con: CF/solution/main.ts:46, CF/README.md:45
- stale approval...: DF/solution/main.py:97-98
- output must be outside the input folder: DF/solution/cli.py:15-16
- Progress order must contain every current id exactly once: BP/solution/main.ts:140-150. Đối số thứ ba tùy chọn: BP/solution/cli.ts:11,17-19
- one-to-one match violated: CR/solution/main.py:87-88

## Write a review file (task-table)
- Tách một nhóm bản đồ, keep-separate: FN/solution/main.ts:134,141
- Giữ một nhóm bản đồ, keep-group: FN/solution/main.ts:134
- Lưu thứ tự đọc, order và completed: BP/solution/main.ts:19-23
- Phê duyệt các lần di chuyển file, approved mảng các đường dẫn nguồn: DF/README.md:31
- Chấp nhận một cặp danh mục, match và values: CR/API.md:27
- Đặt phiên bản một đánh giá Node, schemaVersion 1: FN/solution/main.ts:124, BP/solution/main.ts:142

## Worked examples (qa)
- các sự kiện 09:30-10:15 và 10:00-11:00 chồng lấp: CF/solution/sample.ics:5-6,11-12. Đệm khoảng trống: CF/solution/main.ts:78. Bận 09:20-11:10 được tính trong bộ nhớ với schedule()
- deep 120 phút chưa được lên lịch: CF/solution/tasks.json:5, CF/solution/main.ts:107 (được tính trong bộ nhớ)
- các URL map-1 và map-2: BP/solution/sample.json:9,15, BP/solution/main.ts:61-66
- documents/handout.txt đã có, -2: DF/solution/samples/input.json:4, DF/API.md:27
- left:map-1 và right:r-7: CR/README.md:35

## Tips (tips)
- DTEND;VALUE=DATE không bao gồm điểm kết thúc, 20261015: CF/README.md:45
- kiểm tra lại định danh, không phải một giao dịch: DF/README.md:37
- ý nghĩa ready: CR/README.md:37
- thứ tự kinh độ/vĩ độ: FN/README.md:48
- cây thư mục JSON, không phải HTML trình duyệt: BP/README.md:48
- kiểm thử một đầu vào mới: CF/README.md:47
