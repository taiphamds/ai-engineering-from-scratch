---
id: decision-briefing-tools
title: Decision, Change and Tutorial Tools
code: DT
subtitle: Bốn công cụ bằng chứng. Chấm điểm các lựa chọn, tóm lược các thay đổi của trang, kiểm tra các hướng dẫn API và so sánh các lượt chạy mô hình cục bộ.
hue: 205
sources: projects/decision-tradeoff-explorer, projects/web-change-brief, projects/api-tutorial-runner, projects/local-model-eval-harness
source_hash: 966cc7216fdac29d
---

## Four projects side by side
type: comparison
span: 3
from: projects/decision-tradeoff-explorer/README.md, projects/decision-tradeoff-explorer/solution/cli.ts, projects/web-change-brief/README.md, projects/web-change-brief/solution/main.go, projects/api-tutorial-runner/README.md, projects/api-tutorial-runner/solution/cli.ts, projects/local-model-eval-harness/README.md, projects/local-model-eval-harness/solution/cli.py

| Yếu tố | Decision Tradeoff Explorer | Web Change Brief | API Tutorial Runner | Local Model Eval Harness |
|---|---|---|---|---|
| Ngôn ngữ | Node 22.18+ | Go 1.22 hoặc mới hơn | Node 22.18 hoặc mới hơn | Python 3.10+ |
| Đầu vào | `criteria`, `options` | hai ảnh chụp HTML, hoặc đường cơ sở và URL | `tutorial`, `fixture` hoặc `endpoint` | `manifest`, `source`, `labels`, `records` |
| Đầu ra | `criteria.csv`, `decision-record.json`, `index.html` | `index.html`, `changes.json`, `baseline.json` | `requests.json`, `results.json`, `junit.xml`, `report.html` | `scorecard.json`, `reliability.html` |
| Cổng kiểm tra | Lựa chọn được chọn phải đủ điều kiện | `--accept` thay thế đường cơ sở | `--allow-network` cho các endpoint thực | `--min-accuracy` thoát với mã 2 |
| Không bao giờ làm | Quyết định thay người dùng | Chạy JavaScript hoặc tìm nạp các tài nguyên được liên kết | Kiểm thử tải | Tải xuống hoặc khởi động một mô hình |

## Run the reference
type: command-table
span: 2
from: projects/decision-tradeoff-explorer/README.md, projects/web-change-brief/README.md, projects/api-tutorial-runner/README.md, projects/local-model-eval-harness/README.md

| Lệnh | Chức năng |
|---|---|
| `node --experimental-strip-types cli.ts fixtures/exhibition.json /tmp/decision-board` | Ghi bảng quyết định |
| `python3 -m http.server 8123 --directory /tmp/decision-board` | Phục vụ nó trên localhost:8123. Dừng nó sau khi sử dụng |
| `go run . --before fixtures/before.html --after fixtures/after.html --url <url> --out ./web-change-output` | So sánh hai ảnh chụp đã lưu |
| `go run . --fetch <url> --baseline ./web-change-output/baseline.json --out ./next-report` | Tìm nạp một trang trực tiếp so với đường cơ sở |
| `node cli.ts sample.json output` | Chạy hướng dẫn trên một fixture loopback |
| `python3 cli.py samples/input.json --output scorecard.json --html reliability.html` | Chấm điểm bản ghi mẫu |
| `python3 scripts/project_test.py <project> --all --solution --strict` | Chấm điểm bản tham chiếu |

## Decision scoring rules
type: concepts
from: projects/decision-tradeoff-explorer/solution/main.ts, projects/decision-tradeoff-explorer/README.md

- **Lợi ích**: `(v - c.min) / (c.max - c.min)`.
- **Chi phí**: `(c.max - v) / (c.max - c.min)`.
- **Điểm số**: tổng của giá trị chuẩn hóa nhân trọng số, chia cho tổng trọng số.
- **Giá trị thiếu**: lựa chọn không đủ điều kiện, kể cả khi trọng số đó bằng 0.
- **Giới hạn**: một giới hạn cứng. Chi phí trên giới hạn hoặc lợi ích dưới giới hạn đều không đạt.
- **Hòa**: sắp xếp theo id lựa chọn.
- **Bị trội**: một lựa chọn khác tốt bằng trên tất cả tiêu chí và tốt hơn trên một tiêu chí.
- **Độ nhạy**: quét một trọng số từ 0 đến 1 trong `steps`.

## Web change brief
type: architecture
from: projects/web-change-brief/solution/main.go, projects/web-change-brief/README.md

```arch
node | in | 1,1 | before.html, after.html | or --fetch one URL | client
node | ex | 2,1 | ExtractBlocks() | readable text blocks | process
node | snap | 3,1 | NewSnapshot() | canonical URL, hash | process
node | cmp | 3,2 | Compare() | added, removed, unchanged | process
node | exp | 2,2 | ExportBrief() | index.html, changes.json | store
node | base | 1,2 | SaveSnapshot() | baseline.json | store
edge | in | ex | HTML
edge | ex | snap | blocks
edge | snap | cmp | two snapshots
edge | cmp | exp | brief
edge | exp | base | after
```

## A tutorial request block
type: annotated-code
lang: text
from: projects/api-tutorial-runner/solution/sample.json, projects/api-tutorial-runner/solution/main.ts

```text
# The tutorial holds JSON inside a request fence
{"id": "create-loan", "method": "POST", "path": "/loans",
 "status": 201,  # expected status, 100..599
 "capture": {"loanId": {"path": "id", "type": "number"}}}  # typed capture
{"id": "read-loan", "method": "GET",
 "path": "/loans/{{loanId}}",  # only declared variables
 "status": 200,
 "assert": {"bookName": "Neighborhood Trees"}}  # stale field, fails
```

## API tutorial runner steps
type: flow
from: projects/api-tutorial-runner/solution/main.ts, projects/api-tutorial-runner/solution/cli.ts

1. **extractRequests**: đọc từng khối request có hàng rào. Nó cho phép tối đa 20 bước.
2. **CLI**: khởi động một máy chủ loopback từ `fixture` khi không có `endpoint`.
3. **runTutorial**: điền `{{name}}` từ các giá trị thu thập trước đó. Một tên chưa khai báo gây thất bại.
4. **runTutorial**: gửi yêu cầu không chuyển hướng, với thời gian chờ và giới hạn byte.
5. **runTutorial**: kiểm tra trạng thái và từng đường dẫn `assert`, rồi lưu các giá trị thu thập.
6. **runTutorial**: sau một lần thất bại, nó bỏ qua các bước tiếp theo và không gửi gì.
7. **exportResults**: ghi JUnit, HTML và `corrections.json` cho mỗi lần thất bại.

## Record and compare a local model
type: annotated-code
lang: bash
from: projects/local-model-eval-harness/README.md, projects/local-model-eval-harness/solution/record.py, projects/local-model-eval-harness/solution/cli.py

```bash
python3 record.py samples/cases.json \  # loopback HTTP endpoint only
  --endpoint http://127.0.0.1:11434/v1/chat/completions \
  --model <model> --revision <rev> --hardware <hw> \
  --output measured.json  # manifest, source, labels, records
python3 cli.py measured.json --baseline samples/input.json \
  --output compared.json  # rejects different dataset labels
python3 cli.py <recording> --min-accuracy <n>  # exit 2 below the gate
```

## Scorecard fields
type: concepts
from: projects/local-model-eval-harness/solution/main.py, projects/local-model-eval-harness/solution/cli.py, projects/local-model-eval-harness/README.md

- **accuracy**: câu trả lời chính xác sau khi chuyển chữ hoa/thường và dọn khoảng trắng, trên tất cả nhãn.
- **coverage**: số dự đoán chia cho số nhãn.
- **ece**: khoảng cách độ tin cậy theo mỗi bin, có trọng số theo số lượng trong bin.
- **p50_ms, p95_ms**: các phân vị độ trễ theo hạng gần nhất.
- **dataset_sha256**: hàm băm của các nhãn. Một đường cơ sở phải khớp với nó.
- **manifest**: cần `model`, `model_revision`, `prompt_revision`, `hardware` và `confidence_method`.

## Defaults and limits
type: defaults
from: projects/web-change-brief/solution/main.go, projects/api-tutorial-runner/solution/main.ts, projects/local-model-eval-harness/solution/main.py, projects/local-model-eval-harness/solution/cli.py, projects/decision-tradeoff-explorer/solution/main.ts

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `--out` | `web-change-output` | Thư mục báo cáo tóm lược web |
| `MaxHTMLBytes` | `2_000_000` | 2 MB mỗi trang |
| `timeoutMs` | 1500 | Mỗi yêu cầu, 1 đến 30000 |
| `maxBytes` | 65536 | Giới hạn byte phản hồi |
| Các bước yêu cầu | 20 | Tối đa mỗi hướng dẫn |
| `bins` | 5 | Các bin hiệu chuẩn |
| `--min-accuracy` | 0 | Mã thoát 2 khi thấp hơn nó |
| Độ nhạy `steps` | 10 | 1 đến 100 |

## Error messages and fixes
type: troubleshooting
from: projects/decision-tradeoff-explorer/solution/main.ts, projects/web-change-brief/solution/main.go, projects/web-change-brief/README.md, projects/api-tutorial-runner/solution/main.ts, projects/api-tutorial-runner/README.md, projects/local-model-eval-harness/solution/cli.py

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `chosen option must be eligible` | Lựa chọn có một giá trị thiếu hoặc vi phạm một giới hạn | Chọn một lựa chọn đã chấm điểm |
| `value outside declared range` | Giá trị không nằm trong `min` và `max` | Sửa giá trị hoặc khoảng |
| `Snapshots must refer to the same canonical URL` | Hai URL khác nhau | So sánh các ảnh chụp của một trang |
| `Live fetch requires --baseline JSON` | `--fetch` không có đường cơ sở | Chạy chế độ tệp đã lưu trước |
| `Baseline checksum mismatch` | Tệp đường cơ sở đã bị chỉnh sửa | Tạo một đường cơ sở mới |
| `Network endpoint requires explicit allowNetwork` | Endpoint không phải loopback | Thêm `--allow-network` |
| `Earlier step failed; no request sent` | Một bước trước đó thất bại | Sửa bước thất bại đầu tiên |
| `cannot compare different datasets` | Các nhãn khác với đường cơ sở | Ghi lại cùng các trường hợp |

## Worked examples
type: qa
from: projects/decision-tradeoff-explorer/solution/fixtures/exhibition.json, projects/decision-tradeoff-explorer/solution/main.ts, projects/api-tutorial-runner/README.md, projects/api-tutorial-runner/solution/sample.json, projects/local-model-eval-harness/README.md

- **Lựa chọn nào thắng trong mẫu triển lãm?** `pods` với 0.68. `open` có 0.67.
- **Tại sao `archive` không được xếp hạng?** Giá trị `flow` của nó là null, nên nó không đủ điều kiện.
- **Khi nào `open` thắng?** Trong lượt quét `access`, ở trọng số 0.6 hoặc cao hơn.
- **Tại sao `read-loan` thất bại?** Nó xác nhận trường lỗi thời `bookName`.
- **Mẫu đánh giá đạt điểm bao nhiêu?** Độ chính xác 2/3, độ bao phủ đầy đủ, p95 là 200 ms.

## Tips
type: tips
from: projects/web-change-brief/README.md, projects/decision-tradeoff-explorer/README.md, projects/local-model-eval-harness/README.md, projects/api-tutorial-runner/README.md

- Sử dụng một chính sách lọc cho cả hai ảnh chụp. Các cụm từ lọc có thể che giấu các thay đổi.
- Đường cơ sở giữ nguyên trừ khi bạn truyền `--accept`.
- Trọng số là các ưu tiên, không phải xác suất.
- Độ tin cậy được báo cáo là tự báo cáo của mô hình. ECE thay đổi theo các bin và số lượng mẫu.
- Lệnh hướng dẫn thành công sau khi nó ghi bằng chứng. Đọc các biên nhận.
