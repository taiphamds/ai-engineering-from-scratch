# Evidence: cheatsheets/data-quality-workbenches.md

Abbreviations: L09 = phases/00-setup-and-tooling/09-data-management (d = docs/en.md, u = code/data_utils.py). CR = projects/csv-repair-workbench, CQ = projects/csv-sql-question-workbench, CG = projects/dataset-contract-gate, SA = projects/dataset-split-auditor, MR = projects/database-migration-rehearsal. s = solution.

## What each gate builds (comparison, 6 rows)
- Các bản dựng: CR/README.md:3, CG/README.md:3, SA/README.md:3, MR/README.md:3
- Đầu vào: CR/README.md:31, CG/README.md:21, SA/README.md:44, MR/README.md:31
- Đầu ra: CR/README.md:31, CG/README.md:38, SA/README.md:21, MR/README.md:31
- Tín hiệu đạt: CR/README.md:37 (các ô đang chờ), CG/API.md:41, SA/s/main.py:68 thông qua SA/README.md:38, MR/README.md:31
- Thoát cổng kiểm tra: CR/API.md:3, CG/API.md:41, SA/README.md:44, MR/API.md:3
- Giới hạn: CR/README.md:37, CG/README.md:42, SA/README.md:46, MR/API.md:19

## Run and grade (command-table, 8)
- --init, lần chạy đầu thất bại: CG/README.md:12, 16
- --all --solution --strict: CR/README.md:25, CG/README.md:27
- cli.py samples/input.json --output demo-output: CR/README.md:27, MR/README.md:27
- cli.py sample.csv --question "sum units by region": CQ/README.md:13
- cli.py samples/input.jsonl --contract samples/contract.json: CG/README.md:29
- cli.py samples/input.json --output split-audit.json --html split-audit.html: SA/README.md:33
- --train train.jsonl --test test.jsonl --check: SA/README.md:62
- python code/data_utils.py: L09/d:230-233

## Read-only CSV question (architecture, 6 nodes)
- sample.csv, UTF-8 dưới 2 MB: CQ/s/main.py:13-14
- load_csv có kiểu REAL hoặc TEXT: CQ/s/main.py:12, 50
- Ngữ pháp plan_question: CQ/s/main.py:55-77, CQ/README.md:45
- --model đề xuất SQL từ lược đồ và câu hỏi: CQ/s/cli.py:17, 49, CQ/README.md:45
- Bộ cấp quyền run_query, query_only, ngân sách tiến trình: CQ/s/main.py:80, 102, 107-124
- report.html cùng biên nhận .json với sourceSha256 và sql: CQ/s/cli.py:60-62, CQ/s/main.py:130-131

## Migration rehearsal (flow, 7)
1. kết nối chỉ đọc và sao lưu vào bộ nhớ: MR/API.md:11, MR/s/main.py:45-58
2. lược đồ, số hàng, các hàm băm SHA-256, các chuỗi: MR/API.md:11
3. chỉ di chuyển trên bản sao lưu trong bộ nhớ: MR/API.md:19
4. ATTACH, DETACH, PRAGMA, bảng ảo, các hàm tệp bị từ chối: MR/s/main.py:73-86, MR/API.md:19
5. di chuyển và hoàn tác trên một bản sao lưu dùng một lần: MR/API.md:27
6. khả năng đảo ngược cần không có lỗi và before == restored: MR/s/main.py:150-152
7. các bất biến và release_ready: MR/API.md:35, MR/s/main.py:216

## Split with a seed (annotated-code, 8 lines)
- load_dataset imdb train: L09/d:108
- train_test_split(test_size=0.2, seed=42): L09/d:110
- train_test_split(test_size=0.125, seed=42): L09/d:111
- train_ds, val_ds, test_ds: L09/d:113-115
- to_parquet, Parquet là định dạng lưu trữ tốt nhất: L09/d:83, 95
- streaming=True: L09/d:64

## Project functions (task-table, 8)
- profile(text): CR/API.md:8
- preview(table, recipe): CR/API.md:24
- repair(table, recipe, decisions=None): CR/API.md:32
- row_issues(row, contract): CG/API.md:18
- duplicate_rows(rows, contract): CG/API.md:28
- audit(train, test): SA/API.md:12
- split_groups(records, test_fraction=0.2, seed='course'): SA/API.md:13
- run_query(data, sql, max_rows=100, max_steps=100000): CQ/s/main.py:80

## Version large files (command-table, 5)
- git lfs track "*.safetensors": L09/d:162, 166
- dvc add data/training_set.parquet, các tệp .dvc: L09/d:173, 178
- dvc remote add -d myremote s3://my-bucket/dvc-store: L09/d:206
- dvc push: L09/d:207
- snapshot_download("sentence-transformers/all-MiniLM-L6-v2"): L09/d:135

## Defaults and limits (defaults, 8)
- --limit 100, max_rows 1..1000: CQ/s/cli.py:51, CQ/s/main.py:83
- max_steps 100000: CQ/s/main.py:80
- load_csv max_rows 10000, 2 MB, 50 cột: CQ/s/main.py:12-14, 22-23
- --seed course: SA/s/cli.py:38
- 100000 hàng: CG/s/main.py:125-126
- thời hạn hai giây: MR/README.md:37
- make_splits seed 42, 0.8 và 0.1: L09/u:80
- lưu trữ cục bộ dưới ~10 GB: L09/d:190

## Errors and fixes (troubleshooting, 8)
- hàng có độ dài không đồng đều: CR/s/main.py:18-19
- ngày tháng không rõ ràng khi a <= 12 và b <= 12 và a != b: CR/s/main.py:75-81, thay thế ISO CR/s/main.py:127
- đánh giá lỗi thời khi dấu vân tay không khớp: CR/s/main.py:109-111, 119-120
- Query rejected: CQ/s/main.py:107-114, 134-135
- Aggregate column must contain finite numeric values: CQ/s/main.py:72-73
- --check thoát với mã 1, việc loại bỏ hàng là một quyết định riêng: CG/README.md:32, 36
- usable false do rò rỉ, --split: SA/README.md:38, 44
- release_ready false nếu không hoàn tác chính xác, không bịa SQL hoàn tác: MR/API.md:27, 35

## Rules in code (concepts, 8)
- cắt khoảng trắng, bí danh, thứ tự ngày tháng: CR/API.md:19
- các trường thay đổi row, column, before, after: CR/API.md:27
- Boolean true không đạt integer và number: CG/API.md:23
- mọi thành viên trùng nhau, kể cả thành viên đầu tiên: CG/API.md:31
- chỉ đạt khi không có cách ly và không có vấn đề của tập dữ liệu: CG/API.md:41
- NFKC, casefold, split join, sha256: SA/s/main.py:9-10
- seed + hàm băm nhóm trên 2**256, dưới tỷ lệ là test: SA/s/main.py:49-56
- Parquet, Arrow, CSV và JSON: L09/d:95

## Questions (qa, 5)
- các bản sao chuẩn hóa chính xác, không phải các bản diễn đạt lại: SA/README.md:46
- nguồn không bao giờ được mở ở chế độ ghi: MR/API.md:11
- cơ chế cấp quyền SQLite vẫn kiểm soát việc thực thi: CQ/README.md:45
- các phân vùng là bằng chứng, không phải quyền loại bỏ: CG/API.md:43
- cùng seed cho cùng cách chia: L09/d:120

## Tips (tips, 5)
- --recipe recipe.json: CR/README.md:31
- csv.DictReader: CR/README.md:31
- chờ lệnh hoàn tất: CG/API.md:43
- giữ đầu vào bên cạnh đầu ra: SA/README.md:40
- .gitignore là đủ, DVC dành cho các thí nghiệm chính xác: L09/d:186
