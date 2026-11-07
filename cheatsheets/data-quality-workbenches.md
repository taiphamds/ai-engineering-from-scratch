---
id: data-quality-workbenches
title: Data Quality and Dataset Gates
code: DQ
subtitle: Tải và chia dữ liệu với seed, sửa ô CSV, đặt cổng hàng theo hợp đồng, kiểm toán rò rỉ và diễn tập di chuyển.
hue: 30
sources: phases/00-setup-and-tooling/09-data-management, projects/csv-repair-workbench, projects/csv-sql-question-workbench, projects/dataset-contract-gate, projects/dataset-split-auditor, projects/database-migration-rehearsal
source_hash: 6c2b1ac3adce3387
---

## What each gate builds
type: comparison
span: 2
from: projects/csv-repair-workbench/README.md, projects/csv-repair-workbench/API.md, projects/dataset-contract-gate/README.md, projects/dataset-contract-gate/API.md, projects/dataset-split-auditor/README.md, projects/database-migration-rehearsal/README.md, projects/database-migration-rehearsal/API.md

| Yếu tố | Sửa CSV | Cổng hợp đồng | Bộ kiểm toán phần chia | Diễn tập di chuyển |
|---|---|---|---|---|
| Xây dựng | Bảng đã làm sạch và công thức | Hàng được chấp nhận và cách ly | Báo cáo rò rỉ mỗi bản ghi | Bằng chứng diễn tập |
| Đầu vào | văn bản csv, alias, date_columns | JSONL cộng contract.json | {train,test} hoặc {records} | Cơ sở dữ liệu, migration, rollback, bất biến |
| Đầu ra | cleaned.csv, recipe.json | accepted.jsonl, quarantine.jsonl | split-audit.json | rehearsal.json, schema-diff.json |
| Tín hiệu đạt | Không ô đang chờ | `passed` là true | `usable` là true | `release_ready` là true |
| Mã thoát cổng | Khác không khi thất bại | thoát 1 quy tắc, thoát 2 đầu vào | thoát 2 khi không dùng được | Khác không khi thất bại |
| Giới hạn | Chỉ ngày dạng dấu gạch chéo và ISO | Không sự thật ngữ nghĩa | Bản sao chính xác, không diễn đạt lại | Chính sách SQLite, không cô lập hệ điều hành |

## Run and grade
type: command-table
span: 2
from: projects/csv-repair-workbench/README.md, projects/csv-sql-question-workbench/README.md, projects/dataset-contract-gate/README.md, projects/dataset-split-auditor/README.md, projects/database-migration-rehearsal/README.md, phases/00-setup-and-tooling/09-data-management/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `python3 scripts/project_test.py <project> --init <workspace>` | Tạo workspace. Lượt chạy đầu thất bại |
| `python3 scripts/project_test.py <project> --all --solution --strict` | Kiểm tra lời giải tham chiếu |
| `python3 cli.py samples/input.json --output demo-output` | Chạy sửa CSV hoặc diễn tập di chuyển |
| `python3 cli.py sample.csv --question "sum units by region" --output output/report.html` | Trả lời câu hỏi CSV với bằng chứng |
| `python3 cli.py samples/input.jsonl --contract samples/contract.json --output demo-output` | Chia hàng thành chấp nhận và cách ly |
| `python3 cli.py samples/input.json --output split-audit.json --html split-audit.html` | Kiểm toán phần chia huấn luyện và kiểm thử |
| `python3 cli.py --train train.jsonl --test test.jsonl --check --output split-audit.json` | Kiểm toán phân vùng JSONL trong CI |
| `python code/data_utils.py` | Tải, chuyển đổi, chia và tạo fingerprint tập dữ liệu |

## Read-only CSV question
type: architecture
from: projects/csv-sql-question-workbench/solution/main.py, projects/csv-sql-question-workbench/solution/cli.py, projects/csv-sql-question-workbench/README.md

```arch
node | csv | 1,1 | sample.csv | UTF-8, under 2 MB | store
node | load | 2,1 | load_csv | REAL or TEXT per column | process
node | plan | 3,1 | plan_question | small question grammar | process
node | model | 3,2 | --model | proposes SQL from schema | model
node | run | 4,1 | run_query | authorizer, query_only, budget | process
node | out | 4,2 | report.html | plus .json receipt | client
edge | csv | load |
edge | load | plan | question
edge | load | model | schema
edge | plan | run | SQL
edge | model | run | SQL
edge | run | out | sha256 and SQL
```

## Migration rehearsal
type: flow
from: projects/database-migration-rehearsal/API.md, projects/database-migration-rehearsal/solution/main.py, projects/database-migration-rehearsal/README.md

1. **snapshot**: mở nguồn chỉ đọc và sao lưu nó vào bộ nhớ.
2. **snapshot**: ghi schema, số hàng, SHA-256 nội dung hàng và sequence.
3. **rehearse**: chỉ áp dụng migration vào bản sao trong bộ nhớ.
4. **rehearse**: từ chối ATTACH, DETACH, PRAGMA, bảng ảo và hàm file.
5. **test_rollback**: chạy migration và rollback trên một bản sao lưu dùng rồi bỏ.
6. **reversible**: không lỗi và snapshot được khôi phục bằng trước.
7. **receipt**: kiểm tra từng bất biến. `release_ready` cần tất cả chúng và rollback.

## Split with a seed
type: annotated-code
lang: python
from: phases/00-setup-and-tooling/09-data-management/docs/en.md

```python
dataset = load_dataset("stanfordnlp/imdb", split="train")
split = dataset.train_test_split(test_size=0.2, seed=42)
train_val = split["train"].train_test_split(test_size=0.125, seed=42)
train_ds = train_val["train"]                # 70 percent of all rows
val_ds = train_val["test"]                   # 10 percent
test_ds = split["test"]                      # 20 percent
dataset.to_parquet("imdb_train.parquet")     # best storage format
load_dataset("wikimedia/wikipedia", "20231101.en", split="train", streaming=True)
```

## Project functions
type: task-table
from: projects/csv-repair-workbench/API.md, projects/dataset-contract-gate/API.md, projects/dataset-split-auditor/API.md, projects/database-migration-rehearsal/API.md, projects/csv-sql-question-workbench/solution/main.py

| Tác vụ | Mã |
|---|---|
| Lập hồ sơ cột CSV | `profile(text)` |
| Xem trước thay đổi ô | `preview(table, recipe)` |
| Áp dụng sửa đã đánh giá | `repair(table, recipe, decisions=None)` |
| Kiểm tra một bản ghi | `row_issues(row, contract)` |
| Tìm nhóm trùng | `duplicate_rows(rows, contract)` |
| Kiểm toán hai phân vùng | `audit(train, test)` |
| Chia theo hash nhóm | `split_groups(records, test_fraction=0.2, seed='course')` |
| Chạy lần đọc có giới hạn | `run_query(data, sql, max_rows=100, max_steps=100000)` |

## Version large files
type: command-table
from: phases/00-setup-and-tooling/09-data-management/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `git lfs track "*.safetensors"` | Lưu file ngoài git với con trỏ |
| `dvc add data/training_set.parquet` | Tạo file con trỏ `.dvc` nhỏ |
| `dvc remote add -d myremote s3://my-bucket/dvc-store` | Đặt remote DVC |
| `dvc push` | Tải dữ liệu được theo dõi lên remote |
| `snapshot_download("sentence-transformers/all-MiniLM-L6-v2")` | Cache toàn bộ repo mô hình |

## Defaults and limits
type: defaults
from: projects/csv-sql-question-workbench/solution/main.py, projects/csv-sql-question-workbench/solution/cli.py, projects/dataset-split-auditor/solution/cli.py, projects/dataset-contract-gate/solution/main.py, projects/database-migration-rehearsal/README.md, phases/00-setup-and-tooling/09-data-management/docs/en.md, phases/00-setup-and-tooling/09-data-management/code/data_utils.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `--limit` | 100 | Hàng kết quả, tối đa 1000 |
| `max_steps` | 100000 | Ngân sách chỉ lệnh SQLite |
| Hàng `load_csv` | 10000 | Dưới 2 MB, tối đa 50 cột |
| `--seed` | course | Seed hash nhóm cho `--split` |
| Hàng hợp đồng | 100000 | Giới hạn đầu vào API |
| Hạn chót SQL | hai giây | Giới hạn câu lệnh, không bản sao lưu |
| Seed `make_splits` | 42 | Train 0.8, validation 0.1 |
| Lưu trữ cục bộ | 10 GB | Dùng lưu trữ đám mây khi vượt |

## Errors and fixes
type: troubleshooting
from: projects/csv-repair-workbench/solution/main.py, projects/csv-sql-question-workbench/solution/main.py, projects/dataset-contract-gate/README.md, projects/dataset-split-auditor/README.md, projects/database-migration-rehearsal/API.md

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| "ragged row" | Hàng có số ô sai | Sửa hàng nguồn |
| "ambiguous date" đang chờ | Cả hai phần đều là 12 trở xuống và khác nhau | Cho ngày ISO trong decisions |
| "stale review" | Bảng hoặc công thức đổi sau đánh giá | Đánh giá lại bản xem trước mới |
| "Query rejected: " | SQL rời ranh giới đọc | Viết một SELECT trên `data` |
| "Aggregate column must contain finite numeric values" | Cột là TEXT | Tổng hợp cột REAL |
| `--check` hợp đồng thoát 1 | Hàng ở trong cách ly | Đọc review.html. Quyết định về hàng riêng |
| `usable` phần chia là false | Rò rỉ nội dung hoặc nhóm | Chia theo nhóm bằng `--split` |
| `release_ready` là false | Rollback không chính xác | Viết SQL rollback khôi phục các hàng |

## Rules in code
type: concepts
from: projects/csv-repair-workbench/API.md, projects/dataset-contract-gate/API.md, projects/dataset-split-auditor/solution/main.py, phases/00-setup-and-tooling/09-data-management/docs/en.md

- **Thứ tự công thức**: cắt khoảng trắng, rồi alias, rồi ngày cho mỗi cột.
- **Thay đổi**: mỗi thay đổi nêu hàng, cột, trước và sau.
- **Không ép kiểu**: Boolean true không đạt trường integer và number.
- **Trùng lặp**: mọi hàng va chạm được báo cáo, cả hàng đầu.
- **Cổng**: tập dữ liệu đạt khi không hàng cách ly và không vấn đề tập dữ liệu.
- **Fingerprint**: NFKC, casefold và gộp dấu cách, rồi SHA-256.
- **Chia nhóm**: SHA-256 của seed và nhóm trên `2**256`, dưới tỷ lệ là test.
- **Định dạng**: Parquet để lưu trữ, Arrow trong bộ nhớ, CSV và JSON để trao đổi.

## Questions
type: qa
from: projects/dataset-split-auditor/README.md, projects/database-migration-rehearsal/API.md, projects/dataset-contract-gate/API.md, projects/csv-sql-question-workbench/README.md, phases/00-setup-and-tooling/09-data-management/docs/en.md

- **Chuẩn hóa có bắt diễn đạt lại không?** Không. Nó chỉ tìm bản sao chuẩn hóa chính xác.
- **Diễn tập có thay đổi cơ sở dữ liệu nguồn không?** Không. Nguồn không bao giờ được mở để ghi.
- **Mô hình có chạy SQL tự do không?** Không. Phân quyền SQLite vẫn kiểm soát thực thi.
- **Tôi có thể bỏ ngay hàng cách ly không?** Không. Phân vùng là bằng chứng, không phải quyền loại bỏ.
- **Tại sao đặt seed?** Cùng seed tạo cùng phần chia mọi lần.

## Tips
type: tips
from: projects/csv-repair-workbench/README.md, projects/dataset-contract-gate/API.md, projects/dataset-split-auditor/README.md, phases/00-setup-and-tooling/09-data-management/docs/en.md

- Phát lại công thức trên bảng khác với `--recipe recipe.json`.
- Đọc cleaned.csv bằng `csv.DictReader` với vai trò bên tiêu thụ phía sau.
- Chờ lệnh cổng hoàn thành trước khi tải đầu ra của nó.
- Giữ đầu vào cạnh đầu ra để người khác tái lập được.
- Giữ trọng số mô hình ngoài git bằng `.gitignore`. Dùng DVC để tái lập lượt chạy.
