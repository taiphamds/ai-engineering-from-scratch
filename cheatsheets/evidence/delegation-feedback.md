# Evidence: cheatsheets/delegation-feedback.md

Abbreviations: L44 = phases/14-agent-engineering/44-plan-from-evidence, L45 = phases/14-agent-engineering/45-delegate-with-isolation, L46 = phases/14-agent-engineering/46-turn-feedback-into-system, L54 = phases/14-agent-engineering/54-build-the-feedback-ratchet, WH = projects/workflow-hooks. d = docs/en.md, c = code/main.py.

## Plan, delegate, integrate (architecture, 7 nodes, 7 edges)
- Kế hoạch đã phê duyệt: L45/d:53. Các đợt từ các phụ thuộc: L44/d:89, L45/d:14
- Đơn vị công việc API, sở hữu các đường dẫn của nó: L45/d:53. Các đường dẫn độc quyền: L45/d:36
- Đơn vị công việc tài liệu, sở hữu các đường dẫn của nó: L45/d:54. Các đường dẫn độc quyền: L45/d:36
- Chứng minh và bàn giao cho đơn vị API: L45/d:55
- Chứng minh và bàn giao cho đơn vị tài liệu: L45/d:56
- Đánh giá tích hợp chỉ đọc: L45/d:57
- Cổng xác minh đầy đủ: L45/d:59. Cổng liên đơn vị: L45/d:69

## The ratchet loop (flow, 6 steps)
1. quan sát một tín hiệu cụ thể: L54/d:24
2. kết nối với kết quả, ràng buộc hoặc giả định: L54/d:25
3. lớp hệ thống sớm nhất sở hữu nguyên nhân: L54/d:26
4. thay đổi có giới hạn, một chủ sở hữu: L54/d:27, 58
5. xác minh khả năng tái diễn giảm: L54/d:28
6. đánh giá liệu biện pháp kiểm soát còn lại, giữ, sửa đổi hay loại bỏ: L54/d:29, 155

## Five commitments per work item (concepts, 7)
- Định danh: L44/d:31
- Thay đổi: L44/d:32
- Bằng chứng: L44/d:33
- Các phụ thuộc: L44/d:34
- Chứng minh: L44/d:35
- Đợt, các hạng mục sẵn sàng có các phụ thuộc hoàn tất: L44/c:56-60, L44/d:49
- Hợp đồng trước, triển khai và tài liệu chờ: L44/d:39, 49, 98

## Delegate or keep serial (comparison, 4 rows)
- Các tệp: các tệp và hợp đồng không giao nhau so với cùng các tệp: L45/d:22, 26
- Các quyết định: các ẩn số khác nhau so với cùng một quyết định chưa giải quyết: L45/d:21, 26
- Môi trường: các worktree hoặc sandbox riêng biệt: L45/d:45. Cùng một môi trường có thể thay đổi: L45/d:26
- Ví dụ thực hành: các đơn vị api và tài liệu với các đường dẫn không giao nhau: L45/c:74-75. Đơn vị tài liệu sở hữu app/ và kế hoạch bị chặn: L45/d:92

## Three isolation layers (concepts, 5)
- Hệ thống tệp: L45/d:45
- Quyền sở hữu: L45/d:46
- Trạng thái: L45/d:47
- hai worktree sạch có thể tạo ra các thiết kế xung đột: L45/d:49
- Người tích hợp đọc đầu ra chứng minh, thứ tự phụ thuộc, toàn bộ cổng kiểm tra: L45/d:67-69

## Route a signal to its layer (concepts, 8)
- kết quả sai, hồi quy, dương tính giả đến đánh giá hoặc kiểm thử: L46/d:29, L54/d:35
- thiếu ngữ cảnh, công việc trùng lặp, sự thật lỗi thời đến nguồn ngữ cảnh: L54/d:36
- hành động ngoài phạm vi hoặc không an toàn đến chính sách phạm vi hoặc quyền: L46/d:30, L54/d:37
- hết thời gian chờ, bão thử lại đến kiểm soát runtime: L54/d:38
- lặp lại lỗi thiết lập hoặc lệnh đến tự động hóa hoặc công cụ: L46/d:31
- lỗi định dạng đầu ra đến ví dụ chuẩn cộng trình xác thực: L46/d:32
- bất đồng sản phẩm đến bản ghi quyết định của con người, backlog đã được định hình: L46/d:34, L54/d:39
- độ ưu tiên = mức độ nghiêm trọng * tần suất, mức độ nghiêm trọng từ một đến năm: L54/c:48-51

## Lesson functions (task-table, 8)
- validate(items): L44/c:22
- execution_waves(items): L44/c:46
- plan_document(items) sẵn sàng hoặc bị chặn: L44/c:67-70
- paths_overlap(left, right) kiểm tra cha: L45/c:22-25
- delegation_plan(units): L45/c:57
- promote(correction): L46/c:62
- ratchet(corrections) được khóa bằng dấu vân tay: L46/c:85-92
- backlog(signals) sắp xếp theo độ ưu tiên: L54/c:77-79

## Workflow hooks CLI (command-table, 8)
- project_test.py --init: WH/README.md:14
- --stage --path: WH/README.md:15
- --all --solution --strict: WH/README.md:41
- cli.ts capture store corrections.jsonl: WH/README.md:30, WH/solution/cli.ts:24-48
- cli.ts inspect, approval_digest: WH/README.md:31, WH/solution/cli.ts:61-64
- approve với digest hiện tại chính xác: WH/solution/cli.ts:49-53, WH/stages/03-policy/docs/en.md:17
- emit additional_context: WH/solution/cli.ts:54-60
- retire loại khỏi các lần phát, bằng chứng được giữ: WH/solution/cli.ts:49-53, WH/stages/03-policy/docs/en.md:17

## Rule lifecycle in code (annotated-code, 9 lines)
- ingest: scope được chuẩn hóa, khoảng trắng của rule được gộp: WH/solution/main.ts:31-46
- consolidate nhóm theo scope và rule: WH/solution/main.ts:47-59
- các phiên duy nhất: WH/solution/main.ts:80, WH/stages/02-consolidate/docs/en.md:5
- chuyển trạng thái approve, minimumSessions = 2: WH/solution/main.ts:84-94
- quy tắc đã loại bỏ không thể được phê duyệt: WH/solution/main.ts:90-91
- hook chọn các quy tắc đã phê duyệt, phạm vi hoặc toàn cục: WH/solution/main.ts:96-108
- ruleDigest sha256 của phạm vi, văn bản, bằng chứng: WH/solution/cli.ts:6-15
- lưu tệp tạm rồi fs.rename: WH/solution/main.ts:115-123
- load ENOENT trả về []: WH/solution/main.ts:144

## Defaults and limits (defaults, 8)
- minimumSessions 2: WH/solution/main.ts:87
- c.rule.length 500, "too large": WH/solution/main.ts:37-38
- c.source.length 2000, "too large": WH/solution/main.ts:37-38
- kho version 1, "invalid store": WH/solution/main.ts:119, 131-132
- mode 0o600: WH/solution/main.ts:121
- recurrence < 1 bị bỏ qua: L46/c:88-89
- dấu vân tay hexdigest()[:12]: L46/c:72
- severity range(1, 6), tần suất dương: L54/c:48

## Errors and fixes (troubleshooting, 8)
- has no repository evidence: L44/c:31
- has no proof command: L44/c:33
- dependency cycle among: L44/c:59. Bất đồng sản phẩm ẩn: L44/d:113
- overlap at, conflicts: L45/c:28-35. đơn vị tài liệu sở hữu app/: L45/d:92
- insufficient independent sessions: WH/solution/main.ts:92-93
- exact current rule digest required: WH/solution/cli.ts:51, nguồn mới thay đổi digest: WH/stages/03-policy/docs/en.md:17
- credential-like content: WH/solution/main.ts:39-40, che thông tin trước khi nạp: WH/stages/01-corrections/docs/en.md:5
- conflicting correction id: WH/solution/main.ts:53-55, WH/stages/02-consolidate/docs/en.md:27

## Questions (qa, 5)
- bằng chứng phải có thể thay đổi kế hoạch: L44/d:53, 60
- người tích hợp viết lại có nghĩa là phân rã sai: L45/d:73
- việc gửi hook lặp lại không phải bằng chứng độc lập: WH/stages/02-consolidate/docs/en.md:5, 17
- chỉ đưa lên khi sự tái diễn hoặc hệ quả biện minh: L46/d:67
- con người sở hữu hành vi công khai, các agent sở hữu công việc có giới hạn: L45/d:77

## Tips (tips, 5)
- nguyên nhân so với triệu chứng, "Agent đã chỉnh sửa README": L46/d:71
- kiểm thử tập trung mạnh hơn một đoạn văn: L46/d:36
- chủ sở hữu, xác minh, điều kiện loại bỏ: L54/d:58-63
- việc loại bỏ cần bằng chứng, không phải tuổi: L54/d:76
- giữ nguyên chính xác chữ hoa/thường của API_KEY: WH/README.md:5
