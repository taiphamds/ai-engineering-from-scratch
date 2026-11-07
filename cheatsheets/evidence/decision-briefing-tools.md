# Evidence: cheatsheets/decision-briefing-tools.md

Abbreviations. DT = projects/decision-tradeoff-explorer. WB = projects/web-change-brief. AT = projects/api-tutorial-runner. LE = projects/local-model-eval-harness.

## Front matter
- id, title, sources: cheatsheets/topics.yaml:1577-1584

## Four projects side by side (comparison)
- Ngôn ngữ: DT/README.md:30, WB/README.md:9, AT/README.md:9, LE/README.md:5
- Đầu vào: DT/solution/main.ts:16, WB/README.md:5, AT/solution/cli.ts:15,22-25, LE/README.md:44
- Đầu ra: DT/solution/cli.ts:8,10,13. WB/solution/main.go:326,334,401. AT/solution/cli.ts:64,72-74. LE/README.md:33
- Cổng kiểm tra: DT/solution/main.ts:194-198. WB/solution/main.go:349,404-405, WB/README.md:49. AT/README.md:48. LE/solution/cli.py:59,123-124
- Không bao giờ làm: DT/README.md:34. WB/README.md:47. AT/README.md:48. LE/README.md:46

## Run the reference (command-table)
- node --experimental-strip-types cli.ts fixtures/exhibition.json /tmp/decision-board: DT/README.md:26
- python3 -m http.server 8123, dừng sau đó: DT/README.md:27,30
- go run . --before ... --after ... --url ... --out ./web-change-output: WB/README.md:29
- go run . --fetch ... --baseline ./web-change-output/baseline.json --out ./next-report: WB/README.md:49
- node cli.ts sample.json output, fixture loopback: AT/README.md:13,48
- python3 cli.py samples/input.json --output scorecard.json --html reliability.html: LE/README.md:33
- --all --solution --strict: DT/README.md:17, WB/README.md:20, AT/README.md:45, LE/README.md:31

## Decision scoring rules (concepts)
- Lợi ích: DT/solution/main.ts:86
- Chi phí: DT/solution/main.ts:87
- tổng có trọng số trên tổng: DT/solution/main.ts:100-103,124
- giá trị thiếu không đủ điều kiện ngay cả khi trọng số bằng không: DT/solution/main.ts:118-121,134, DT/README.md:32
- giới hạn cứng, chi phí ở trên hoặc lợi ích ở dưới: DT/solution/main.ts:125-129, DT/README.md:32
- hòa theo id: DT/solution/main.ts:141, DT/README.md:32
- bị trội: DT/solution/main.ts:144-158
- quét độ nhạy từ 0 đến 1 trong steps: DT/solution/main.ts:160-176

## Web change brief (architecture)
- before.html, after.html hoặc --fetch: WB/solution/main.go:343-346
- các khối đọc được của ExtractBlocks: WB/solution/main.go:47-149
- URL chuẩn của NewSnapshot, hàm băm: WB/solution/main.go:164-178
- Compare thêm, xóa, không đổi: WB/solution/main.go:180-215
- ExportBrief index.html, changes.json: WB/solution/main.go:318-340
- SaveSnapshot baseline.json: WB/solution/main.go:401

## A tutorial request block (annotated-code)
- create-loan POST /loans, trạng thái 201, thu thập loanId kiểu number: AT/solution/sample.json:2
- trạng thái 100..599: AT/solution/main.ts:62-67
- thu thập có kiểu: AT/solution/main.ts:70-79
- read-loan GET /loans/{{loanId}}, xác nhận bookName: AT/solution/sample.json:2
- chỉ các biến đã khai báo: AT/solution/main.ts:205-211

## API tutorial runner steps (flow)
- khối request có hàng rào, 20 bước: AT/solution/main.ts:41,102
- máy chủ loopback từ fixture: AT/solution/cli.ts:22-49
- điền {{name}}, chưa khai báo gây thất bại: AT/solution/main.ts:205-211
- không chuyển hướng, thời gian chờ, giới hạn byte: AT/solution/main.ts:228-251
- trạng thái và assert, rồi các giá trị thu thập: AT/solution/main.ts:262-279
- bỏ qua sau khi thất bại: AT/solution/main.ts:186-194
- JUnit, HTML, các chỉnh sửa: AT/solution/main.ts:299-312, AT/solution/cli.ts:73-78

## Record and compare a local model (annotated-code)
- record.py samples/cases.json --endpoint ... --model --revision --hardware --output measured.json: LE/README.md:51
- chỉ HTTP loopback: LE/solution/record.py:17-24
- manifest, source, labels, records: LE/README.md:44, LE/solution/record.py:66-77
- cli.py measured.json --baseline samples/input.json --output compared.json: LE/README.md:52. Từ chối các nhãn khác nhau: LE/README.md:55
- --min-accuracy, thoát với mã 2: LE/solution/cli.py:59,123-124, LE/README.md:44

## Scorecard fields (concepts)
- accuracy, chuyển chữ hoa/thường và khoảng trắng: LE/solution/main.py:26-29,38-42
- coverage: LE/solution/main.py:43
- ece có trọng số theo số lượng: LE/solution/main.py:69-72
- p50_ms, p95_ms hạng gần nhất: LE/solution/main.py:77-80,90-91
- dataset_sha256 hàm băm nhãn, đường cơ sở phải khớp: LE/solution/cli.py:26-31,37-38
- các trường bắt buộc của manifest: LE/solution/cli.py:13-24

## Defaults and limits (defaults)
- --out web-change-output: WB/solution/main.go:348
- MaxHTMLBytes 2_000_000, 2 MB: WB/solution/main.go:24,49
- timeoutMs 1500, 1 đến 30000: AT/solution/main.ts:170,172-175
- maxBytes 65536: AT/solution/main.ts:171
- 20 bước: AT/solution/main.ts:102
- bins 5: LE/solution/main.py:47
- --min-accuracy 0, thoát với mã 2: LE/solution/cli.py:59,123-124
- độ nhạy steps 10, 1 đến 100: DT/solution/main.ts:160-165

## Error messages and fixes (troubleshooting)
- chosen option must be eligible: DT/solution/main.ts:194-198
- value outside declared range: DT/solution/main.ts:76-77
- Snapshots must refer to the same canonical URL: WB/solution/main.go:181-182
- Live fetch requires --baseline JSON: WB/solution/main.go:359-360, --fetch WB/README.md:49
- Baseline checksum mismatch: WB/solution/main.go:312-313
- Network endpoint requires explicit allowNetwork, --allow-network: AT/solution/main.ts:168-169, AT/README.md:48
- Earlier step failed; no request sent: AT/solution/main.ts:191
- cannot compare different datasets: LE/solution/cli.py:37-38

## Worked examples (qa)
- pods 0.68, open 0.67: DT/solution/fixtures/exhibition.json:2-27 (các tiêu chí), 31-37 (open), 45-51 (pods), DT/solution/main.ts:84-142 (được tính trong bộ nhớ bằng score())
- archive flow null: DT/solution/fixtures/exhibition.json:59,64, DT/solution/main.ts:118-121
- open thắng ở trọng số access 0.6 hoặc cao hơn: DT/solution/main.ts:160-184 (được tính trong bộ nhớ bằng sensitivity())
- read-loan bookName lỗi thời: AT/solution/sample.json:2, AT/README.md:16
- độ chính xác 2/3, độ bao phủ đầy đủ, p95 200 ms: LE/README.md:38

## Tips (tips)
- một chính sách lọc cho cả hai ảnh chụp: WB/README.md:47
- đường cơ sở giữ nguyên trừ khi --accept: WB/README.md:49
- trọng số là các ưu tiên: DT/solution/main.ts:215
- độ tin cậy tự báo cáo, ECE thay đổi: LE/README.md:46
- lệnh thành công sau khi ghi bằng chứng: AT/README.md:16
