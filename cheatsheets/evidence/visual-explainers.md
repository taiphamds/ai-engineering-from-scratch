# Evidence: cheatsheets/visual-explainers.md

Abbreviations. CS = projects/chart-storyboard-builder. DR = projects/diagram-reading-companion. IP = projects/infrastructure-plan-explainer. SO = projects/service-ownership-navigator.

## Front matter
- id, title, sources: cheatsheets/topics.yaml:1568-1575

## Four projects side by side (comparison)
- Ngôn ngữ: CS/README.md:5, DR/README.md:9, IP/README.md:5, SO/README.md:9
- Đầu vào: CS/README.md:31, DR/solution/cli.ts:25, IP/README.md:31, SO/solution/cli.ts:20-21
- Đầu ra: CS/solution/cli.py:32-33,39. DR/solution/cli.ts:28-30. IP/solution/cli.py:14-15,23. SO/solution/cli.ts:22-24
- File rà soát: CS/solution/cli.py:6-9 (không có cờ rà soát). DR/solution/cli.ts:10,16-18,27. IP/solution/cli.py:6-9. SO/solution/cli.ts:11-13,20-21 (đọc, không được dùng)
- Không bao giờ làm: CS/README.md:37. DR/README.md:48. IP/README.md:37. SO/README.md:48

## Run the reference (command-table)
- python3 cli.py samples/input.json --output demo-output: CS/README.md:27, IP/README.md:27
- node cli.ts sample.json output: DR/README.md:13, SO/README.md:13
- rà soát làm đối số thứ ba: DR/solution/cli.ts:10,12
- --help: DR/README.md:16
- --all --solution --strict: CS/README.md:25, DR/README.md:45
- --init: CS/README.md:10, DR/README.md:21

## Explain a real Terraform plan (annotated-code)
- terraform show -json saved.plan > input.json; python3 cli.py input.json --output review: IP/README.md:31
- không bao giờ áp dụng: IP/README.md:37
- change-brief.md, resource-impact.json, review.html: IP/solution/cli.py:14-23, IP/README.md:31
- anchor cục bộ: IP/API.md:35. graph.edges: IP/README.md:31

## Plan explainer pipeline (flow)
- phiên bản chính định dạng 1: IP/solution/main.py:42-44
- giữ hành động, before/after đã che: IP/API.md:11, IP/solution/main.py:63-69
- [sensitive], [unknown]: IP/solution/main.py:4-8, IP/README.md:35
- phân loại chuỗi chính xác: IP/solution/main.py:107-122
- tiền tố địa chỉ dài nhất, depends_on: IP/API.md:27, IP/solution/main.py:95,160-162
- các tiền tố bị bỏ qua var, local, path, count, each, terraform, self: IP/solution/main.py:137-146
- anchor Markdown và phụ thuộc đã khai báo: IP/solution/main.py:186,191,204-208

## Action sequences (command-table)
- tạo: IP/solution/main.py:110
- cập nhật: IP/solution/main.py:111
- delete rồi create là thay thế: IP/solution/main.py:113
- create rồi delete là thay thế: IP/solution/main.py:114
- xóa: IP/solution/main.py:112
- đọc, không thao tác, quên: IP/solution/main.py:115-117, IP/API.md:19
- cập nhật tại chỗ: IP/README.md:3
- unsupported action sequence: IP/solution/main.py:122

## Diagram companion (architecture)
- sample.json svg, graph: DR/solution/sample.json:2-3, DR/solution/cli.ts:25
- id node loadDiagram phải là id SVG: DR/solution/main.ts:104-107
- analyzeGraph thứ tự, nhánh, chu trình: DR/solution/main.ts:5-10,164-171
- reviewGraph order, reviewed: DR/solution/main.ts:173-216
- graph.json: DR/solution/cli.ts:28
- hướng dẫn từng bước bằng bàn phím report.html: DR/solution/cli.ts:30, DR/README.md:3

## Chart rules (concepts)
- roles group, value, unit: CS/API.md:11
- bộ rút gọn sum, mean, count, đơn vị records: CS/API.md:19, CS/solution/main.py:42,55-56,76
- bar và line: CS/solution/main.py:42, CS/README.md:37
- trống là bị thiếu, đường ngắt: CS/README.md:35, CS/API.md:35
- thứ tự periods, vắng mặt là null: CS/API.md:19
- trục bao gồm giá trị không: CS/API.md:19, CS/solution/main.py:70-71
- chú thích cần điểm được vẽ, nối thêm giá trị và đơn vị: CS/API.md:27, CS/solution/main.py:101

## Ownership rules (concepts)
- quy tắc khớp cuối cùng thắng: SO/solution/main.ts:143,175
- neo tại / đầu hoặc / bên trong: SO/solution/main.ts:116,133
- *, **/, ?: SO/solution/main.ts:122-129
- / cuối thư mục: SO/solution/main.ts:117,133
- root dịch vụ dài nhất: SO/solution/main.ts:139-141
- @user hoặc @org/team: SO/solution/main.ts:46-49
- liên kết runbook cục bộ phải tồn tại: SO/solution/main.ts:228-230

## Defaults and limits (defaults)
- reducer sum: CS/solution/cli.py:25, CS/solution/main.py:40
- grammar bar: CS/solution/cli.py:27, CS/solution/main.py:40
- schema_version 1: CS/solution/main.py:73, IP/solution/main.py:211
- SVG 500000 ký tự: DR/solution/main.ts:16-17
- nguồn quy tắc CODEOWNERS: SO/solution/main.ts:54
- thư mục đầu ra output: DR/solution/cli.ts:10
- chiều rộng biểu đồ 640: CS/solution/main.py:121

## Error messages and fixes (troubleshooting)
- unsupported Terraform JSON format major: IP/solution/main.py:44
- periods omit data or duplicate a group: CS/solution/main.py:48-49
- annotation needs a unique plotted point: CS/solution/main.py:91-97
- Node missing from SVG or duplicated: DR/solution/main.ts:106-107
- Unsupported SVG element, các thẻ được phép: DR/solution/main.ts:18-32,68
- Review order must contain every node exactly once: DR/solution/main.ts:186-194
- Earlier matching rules name different owners...: SO/solution/main.ts:168-176
- Missing local runbook link: SO/solution/main.ts:230

## Worked examples (qa)
- W1 các hàng 8 và 10, tổng 18: CS/solution/samples/input.json:2,17, CS/README.md:35
- W2 trống, W3 vắng mặt: CS/solution/samples/input.json:2,8-13, CS/API.md:19
- cơ sở dữ liệu delete rồi create: IP/solution/samples/input.json:6-11
- mật khẩu [sensitive], mảng: IP/README.md:35
- services/images/cache/store.ts, @fictional/cache quy tắc cuối: SO/solution/sample.json:27,33
- check phân nhánh đến share và clarify: DR/solution/sample.json:32-41

## Tips (tips)
- phụ thuộc đã khai báo, không phải thứ tự thực thi: IP/API.md:35
- không dự đoán gián đoạn, chi phí, thứ tự thực thi: IP/README.md:37
- thứ tự đọc là một ứng viên: DR/README.md:48
- SVG title, desc, không JavaScript: CS/API.md:35
- tập con cục bộ, không phải CODEOWNERS đầy đủ: SO/README.md:48
