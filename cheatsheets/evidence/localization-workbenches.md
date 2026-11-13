# Evidence: cheatsheets/localization-workbenches.md

Abbreviations. L = phases/05-nlp-foundations-to-advanced/18-multilingual-nlp. SD = projects/subtitle-localization-desk. UI = projects/ui-string-localization-workbench. GH = projects/glossary-hovercard-publisher.

## Front matter
- id, title, sources: cheatsheets/topics.yaml:1549-1556

## Three projects side by side (comparison)
- Xây dựng: SD/project.json:23, UI/README.md:5, GH/README.md:5
- Ngôn ngữ: SD/README.md:5, UI/README.md:9, GH/README.md:9
- Các khóa đầu vào: SD/README.md:31, SD/solution/cli.py:13,18. UI/solution/cli.ts:25-26,33. GH/solution/cli.ts:20-21
- Các đầu ra: SD/solution/cli.py:22,26,53. UI/solution/cli.ts:28-32. GH/solution/cli.ts:22-24
- Tệp đánh giá: SD/README.md:31. UI/solution/cli.ts:10,16-18,30. GH/solution/cli.ts:20-21 (đánh giá được đọc ở 11-13 nhưng không được truyền tiếp)
- Cổng cứng: SD/README.md:31. UI/solution/main.ts:126-134. GH/README.md:48

## Run the reference (command-table)
- python3 cli.py samples/input.json --output demo-output: SD/README.md:27
- đầu vào của bạn: SD/README.md:28
- node cli.ts sample.json output: UI/README.md:13, GH/README.md:13
- đánh giá làm đối số thứ ba: UI/solution/cli.ts:10,12
- --help: UI/README.md:16, UI/solution/cli.ts:11-12

## Build and grade your version (task-table)
- --init: SD/README.md:10, UI/README.md:21, GH/README.md:21
- --stage 1 --path --strict: SD/README.md:11, UI/README.md:22
- --all --path --strict: SD/README.md:17, UI/README.md:23
- --report completion.json: UI/README.md:23, GH/README.md:23
- --all --solution --strict: SD/README.md:25, UI/README.md:45, GH/README.md:45

## Subtitle desk pipeline (flow)
- parse_vtt, cue-N, các dấu thời gian được bảo toàn: SD/API.md:11, SD/solution/main.py:27-28
- propose, dài nhất trước: SD/API.md:19, SD/solution/main.py:86-91
- inspect, budget=floor(duration*cps): SD/API.md:27, SD/solution/main.py:111-113
- fingerprint SHA-256 của các đề xuất và cps: SD/solution/main.py:137-139, SD/API.md:35
- chỉnh sửa decisions.json, chạy lại với --decisions: SD/README.md:31
- reviewed.vtt chỉ khi tất cả được phê duyệt: SD/solution/cli.py:25-28, SD/README.md:31

## Subtitle input (annotated-code)
- vtt với cue map 00:00.000 --> 00:03.000: SD/solution/samples/input.json:2
- "map": "Abre el map.": SD/solution/samples/input.json:4. Thay thế bảng thuật ngữ: SD/solution/main.py:86-91
- cue label 00:12.000 --> 00:14.000 (2 giây), cps 12, floor(2*12)=24: SD/solution/samples/input.json:2,8,15, SD/solution/main.py:113
- bảng thuật ngữ map/marker: SD/solution/samples/input.json:11-14
- cps tùy chọn, mặc định 17: SD/README.md:31, SD/API.md:24

## UI string workbench flow (architecture)
- sample.json messages, proposals: UI/solution/sample.json:3,22
- readCatalog các khóa, placeholder: UI/solution/main.ts:21-43
- proposeTranslations các vấn đề, needsContext: UI/solution/main.ts:45-78
- reviewTranslations approve, reject, pending: UI/solution/main.ts:89-146
- locale.json catalog: UI/solution/cli.ts:28
- unresolved-strings.json: UI/solution/cli.ts:29

## Glossary publisher rules (concepts)
- Mẫu id thuật ngữ và tính duy nhất: GH/solution/main.ts:23-24
- cụm từ lặp lại, khóa chữ thường: GH/solution/main.ts:30-33
- dài nhất trước, ranh giới từ: GH/solution/main.ts:43-57
- pre, code, a được bỏ qua: GH/solution/main.ts:143-146
- các thuộc tính được phép, href chỉ trên a: GH/solution/main.ts:128-132
- quy tắc href: GH/solution/main.ts:133-134
- nút với aria-expanded, role="note": GH/solution/main.ts:157

## Error messages and fixes (troubleshooting)
- stale review: SD/solution/main.py:141-142. các quyết định từ review.html: SD/solution/cli.py:53-59
- resolve glossary or acknowledge...: SD/solution/main.py:169-173
- STYLE and REGION...: SD/solution/main.py:25-26. NOTE bị bỏ qua: SD/solution/main.py:23-24
- Placeholder multiset changed: UI/solution/main.ts:72-73
- Stale or invalid translation decision: UI/solution/main.ts:119-124
- Resolve translation issues or context before approving: UI/solution/main.ts:127-134
- Ambiguous repeated phrase: GH/solution/main.ts:32
- Unsupported HTML element: GH/solution/main.ts:107

## Defaults and limits (defaults)
- cps 17, dương và hữu hạn: SD/solution/main.py:103,107-108, SD/solution/cli.py:18
- schema_version 1: SD/solution/main.py:202
- approved False: SD/solution/main.py:149, SD/solution/cli.py:57
- override_budget False: SD/solution/main.py:178
- Đề xuất 2000 ký tự: UI/solution/main.ts:68-69
- schemaVersion 1: UI/solution/main.ts:101
- Thư mục đầu ra output: UI/solution/cli.ts:10
- Mã thoát 2: UI/solution/cli.ts:53-55

## Pick a multilingual model (task-table)
- XLM-R-base: L/docs/en.md:154
- joeddav/xlm-roberta-large-xnli: L/docs/en.md:155
- facebook/nllb-200-distilled-600M: L/docs/en.md:157
- XLM-V hoặc fine-tuning ngôn ngữ liên quan: L/docs/en.md:159
- num_train_epochs=5: L/docs/en.md:130,139
- learning_rate=2e-5: L/docs/en.md:131,139
- byte_fallback=True: L/docs/en.md:173

## Source language choice (qa)
- độ tương tự thắng kích thước corpus: L/docs/en.md:48
- Marathi, Hindi trên tiếng Anh: L/code/main.py:23-26,50
- 100 đến 500, 95 đến 98 phần trăm: L/docs/en.md:28
- sụp đổ căn chỉnh: L/docs/en.md:139
- fertility từ 3 đến 5 lần: L/docs/en.md:167

## Tips (tips)
- độ chính xác theo ngôn ngữ: L/docs/en.md:143
- xác minh fertility: L/docs/en.md:173
- cần đánh giá: SD/README.md:37, UI/README.md:48
- các placeholder đơn giản, không phải ICU: UI/README.md:48
- các cụm từ không bao giờ vượt qua các phần tử hoặc thực thể: GH/README.md:48
- HTML cục bộ, không có dịch vụ bên thứ ba: UI/README.md:40, GH/README.md:40
