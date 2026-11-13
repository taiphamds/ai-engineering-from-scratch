---
id: personal-organizer-agents
title: Personal Organizer Agents
code: PO
subtitle: Năm dự án tổ chức cục bộ. Mỗi dự án xây dựng gì, cách chạy nó, các đầu vào, đầu ra, file đánh giá và kiểm tra của nó.
hue: 152
sources: projects/bookmark-path-organizer, projects/calendar-focus-planner, projects/download-folder-sort-desk, projects/field-notes-map-builder, projects/catalog-record-linker
source_hash: 4017cd6c40080599
---

## Node projects side by side
type: comparison
span: 2
from: projects/bookmark-path-organizer/README.md, projects/bookmark-path-organizer/solution/cli.ts, projects/calendar-focus-planner/README.md, projects/calendar-focus-planner/solution/cli.ts, projects/field-notes-map-builder/README.md, projects/field-notes-map-builder/solution/cli.ts

| Yếu tố | Bookmark Path Organizer | Calendar Focus Planner | Field Notes Map Builder |
|---|---|---|---|
| Xây dựng | Trang lộ trình đọc | Kế hoạch tập trung và các đề xuất ICS | GeoJSON và một bản đồ sơ đồ |
| Đầu vào | Cây `bookmarks`, `topics` | `sample.ics`, `tasks.json`, một ngày | `observations`, `radiusMeters` |
| Đầu ra | `bookmarks.json`, `progress.json`, `report.html` | `focus.ics`, `plan.json`, `plan.html` | `observations.geojson`, `groups.json`, `report.html` |
| File đánh giá | đối số thứ ba `progress.json` | không có | đối số thứ ba `group-review.json` |
| Không bao giờ làm | Fetch các liên kết | Thay đổi lịch tài khoản | Tải xuống ảnh hoặc các ô bản đồ |

## Python projects side by side
type: comparison
from: projects/download-folder-sort-desk/README.md, projects/download-folder-sort-desk/solution/cli.py, projects/catalog-record-linker/README.md, projects/catalog-record-linker/solution/cli.py

| Yếu tố | Download Folder Sort Desk | Catalog Record Linker |
|---|---|---|
| Xây dựng | Kế hoạch lưu xếp file và các nhóm trùng lặp | Bảng đối chiếu và danh mục đã gộp |
| Đầu vào | `folder`, `occupied` | `left_csv`, `right_csv`, `threshold` |
| Đầu ra | `moves.json`, `duplicates.json`, `review.html` | `crosswalk.csv`, `merged-catalog.json`, `review.html` |
| File đánh giá | `--decisions decisions.json` | `--decisions decisions.json` |
| Không bao giờ làm | Di chuyển một file | Gộp chỉ dựa trên độ tương đồng |

## Run the reference
type: command-table
span: 2
from: projects/bookmark-path-organizer/README.md, projects/calendar-focus-planner/README.md, projects/calendar-focus-planner/solution/cli.ts, projects/download-folder-sort-desk/README.md, projects/catalog-record-linker/README.md, projects/field-notes-map-builder/README.md

| Lệnh | Chức năng |
|---|---|
| `node cli.ts sample.json output` | Bộ tổ chức bookmark hoặc bản đồ ghi chú thực địa |
| `node cli.ts <input.json> <dir> <review.json>` | Chạy lại với bản đánh giá bạn đã tải xuống |
| `node cli.ts sample.ics tasks.json 2026-10-14 output 10` | Kế hoạch lịch với khoảng đệm 10 phút |
| `python3 cli.py samples/input.json --output demo-output` | Bàn sắp xếp tải xuống hoặc bộ liên kết danh mục |
| `python3 cli.py <input.json> --output <dir> --decisions decisions.json` | Áp dụng các phê duyệt của bạn |
| `python3 scripts/project_test.py <project> --all --solution --strict` | Chấm tham chiếu |

## Calendar planner steps
type: flow
from: projects/calendar-focus-planner/solution/main.ts, projects/calendar-focus-planner/solution/cli.ts, projects/calendar-focus-planner/README.md

1. **CLI**: đặt cửa sổ từ 09:00 đến 17:00 UTC vào ngày được cho.
2. **parseCalendar**: cần `UID`, `DTSTART` và `DTEND`. Nó bỏ qua các sự kiện đã hủy và trong suốt.
3. **availableSlots**: thêm khoảng đệm quanh các sự kiện, gộp các phần chồng lấp, rồi liệt kê các khoảng trống.
4. **schedule**: sắp xếp các tác vụ theo độ ưu tiên, rồi theo id.
5. **schedule**: đặt mỗi tác vụ vào khoảng trống sớm nhất đủ dài.
6. **schedule**: liệt kê một tác vụ không vừa khoảng trống nào là chưa được lên lịch với một lý do.
7. **exportCalendar**: ghi các đề xuất vào `focus.ics` để nhập thủ công.

## Download sort desk
type: architecture
from: projects/download-folder-sort-desk/solution/main.py, projects/download-folder-sort-desk/solution/cli.py, projects/download-folder-sort-desk/API.md

```arch
node | in | 1,1 | input.json | folder, occupied | client
node | inv | 2,1 | inventory() | path, size, sha256 | process
node | cat | 3,1 | categorize() | scores, evidence | process
node | plan | 3,2 | plan_moves() | destination, duplicate_groups | process
node | rev | 2,2 | review_plan() | fingerprint, approved | process
node | out | 1,2 | moves.json | for a file manager | store
edge | in | inv | folder
edge | inv | cat | records
edge | cat | plan | category
edge | plan | rev | plan
edge | rev | out | approved moves
```

## Scoring rules
type: concepts
from: projects/bookmark-path-organizer/solution/main.ts, projects/download-folder-sort-desk/API.md, projects/catalog-record-linker/API.md, projects/field-notes-map-builder/solution/main.ts, projects/field-notes-map-builder/README.md

- **Điểm chủ đề bookmark**: một từ khóa trong tiêu đề cộng 3. Một từ khóa trong ghi chú cộng 1.
- **Các bookmark trùng lặp**: cùng URL sau khi fragment được loại bỏ. Các chuỗi truy vấn vẫn có ý nghĩa.
- **Danh mục file**: một phần mở rộng đã biết cộng 3. Các từ workshop và handout cộng 1 vào tài liệu.
- **Các xung đột file**: một đích đã có được thêm `-2`, `-3` trước hậu tố, không phân biệt hoa thường.
- **Điểm cặp danh mục**: Jaccard tiêu đề nhân 0.8 cộng Jaccard người tạo nhân 0.2.
- **Các quan sát lân cận**: `distanceMeters()` sử dụng một trái đất hình cầu bán kính 6371008.8 m.
- **Các nhóm bản đồ**: các cặp trong bán kính tham gia một thành phần liên thông.

## Defaults and limits
type: defaults
from: projects/calendar-focus-planner/solution/cli.ts, projects/calendar-focus-planner/solution/main.ts, projects/catalog-record-linker/API.md, projects/bookmark-path-organizer/solution/main.ts, projects/field-notes-map-builder/solution/main.ts, projects/download-folder-sort-desk/solution/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Số phút đệm lịch | 10 | Phạm vi cho phép 0 đến 120 |
| Thư mục đầu ra lịch | `focus-output` | Đối số CLI thứ tư |
| Tối đa tác vụ | 100 | Số phút 5 đến 480, độ ưu tiên 1 đến 5 |
| `threshold` | 0.25 | Hữu hạn, từ 0 đến 1 |
| Lồng thư mục | 32 | Các cây bookmark sâu hơn thất bại |
| Bán kính | 0..1000000 | Mét |
| `approved` | `False` | Mọi lần di chuyển được lập kế hoạch bắt đầu chưa phê duyệt |
| `schema_version` | 1 | Trong `moves.json` và `merged-catalog.json` |

## Error messages and fixes
type: troubleshooting
from: projects/calendar-focus-planner/solution/main.ts, projects/calendar-focus-planner/README.md, projects/download-folder-sort-desk/solution/main.py, projects/download-folder-sort-desk/solution/cli.py, projects/bookmark-path-organizer/solution/main.ts, projects/catalog-record-linker/solution/main.py, projects/field-notes-map-builder/solution/main.ts

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `Expand recurrence and timezone values to UTC before importing` | `RRULE` hoặc `TZID` trong ICS | Mở rộng các sự kiện trong bộ xuất trước |
| `Event needs UID, DTSTART and DTEND` | Kết thúc ngầm định hoặc `DURATION` | Ghi một `DTEND` rõ ràng |
| `stale approval: source content or destination plan changed` | Các file hoặc kế hoạch thay đổi sau đánh giá | Sử dụng `decisions.json` mới |
| `output must be outside the input folder` | Đầu ra bên trong thư mục được quét | Chọn một đường dẫn đầu ra khác |
| `Progress order must contain every current id exactly once` | Các bookmark thay đổi sau lần tải xuống | Chạy không có đối số thứ ba |
| `one-to-one match violated` | Một bản ghi được chấp nhận hai lần | Chỉ chấp nhận mỗi bản ghi trong một cặp |

## Write a review file
type: task-table
from: projects/field-notes-map-builder/solution/main.ts, projects/bookmark-path-organizer/solution/main.ts, projects/download-folder-sort-desk/README.md, projects/catalog-record-linker/API.md

| Tác vụ | Mã |
|---|---|
| Tách một nhóm bản đồ | `"decisions": {"<id>": "keep-separate"}` |
| Giữ một nhóm bản đồ | `"decisions": {"<id>": "keep-group"}` |
| Lưu thứ tự đọc | `"order": [...], "completed": [...]` |
| Phê duyệt các lần di chuyển file | `"approved": ["<path>"]` |
| Chấp nhận một cặp danh mục | `"match": true, "values": {}` |
| Đặt phiên bản một đánh giá Node | `"schemaVersion": 1` |

## Worked examples
type: qa
from: projects/calendar-focus-planner/solution/sample.ics, projects/calendar-focus-planner/solution/tasks.json, projects/calendar-focus-planner/solution/main.ts, projects/bookmark-path-organizer/solution/sample.json, projects/download-folder-sort-desk/README.md, projects/download-folder-sort-desk/solution/samples/input.json, projects/catalog-record-linker/README.md

- **Tại sao mẫu bận từ 09:20 đến 11:10?** Hai sự kiện chồng lấp và khoảng đệm 10 phút mở rộng chúng.
- **Tác vụ nào không vừa?** `deep` cần 120 phút. Không khoảng trống nào dài như vậy.
- **Tại sao `map-1` và `map-2` nhóm lại?** Cả hai URL cho cùng tài liệu sau chuẩn hóa.
- **`handout.txt` đi đâu?** `documents/handout.txt` đã có, nên nó nhận `-2`.
- **`left:map-1` và `right:r-7` có được gộp không?** Chỉ sau khi bạn chấp nhận cặp. Không bản ghi nào bị loại bỏ.

## Tips
type: tips
from: projects/calendar-focus-planner/README.md, projects/download-folder-sort-desk/README.md, projects/catalog-record-linker/README.md, projects/field-notes-map-builder/README.md, projects/bookmark-path-organizer/README.md

- Một `DTEND;VALUE=DATE` cả ngày không bao gồm điểm kết thúc. Ngày 14 tháng Mười kết thúc vào `20261015`.
- Một trình quản lý file phải kiểm tra lại định danh ngay trước một lần di chuyển. Kế hoạch không phải một giao dịch.
- `ready` nghĩa là các lần gộp được chấp nhận không có xung đột mở. Nó không có nghĩa là mọi cặp đã được đọc.
- GeoJSON sử dụng thứ tự kinh độ rồi vĩ độ.
- Bộ nhập bookmark đọc cây thư mục JSON, không phải HTML trình duyệt.
- Kiểm thử ít nhất một đầu vào mới của riêng bạn trước khi bạn tích hợp một công cụ.
