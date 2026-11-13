# Evidence: cheatsheets/product-discovery.md

Abbreviations: L47 = phases/14-agent-engineering/47-outcomes-before-output, L48 = phases/14-agent-engineering/48-discover-the-real-workflow, L49 = phases/14-agent-engineering/49-map-assumptions-and-risk, L50 = phases/14-agent-engineering/50-choose-the-smallest-testable-slice, L51 = phases/14-agent-engineering/51-write-specifications-that-preserve-judgment, L52 = phases/14-agent-engineering/52-design-success-metrics, L53 = phases/14-agent-engineering/53-prototype-pilot-or-production. d = docs/en.md, c = code/main.py.

## From request to stage (flow, 7 steps)
1. khung kết quả không đặt tên một giải pháp: L47/d:12, 105
2. workflow như các hành động có thứ tự với bằng chứng: L48/d:12, 19
3. chấm điểm các giả định, rủi ro đang mở cao nhất trước: L49/d:13-14, 81
4. lát cắt nhỏ nhất bao phủ bằng chứng cần thiết: L50/d:29, 102
5. các bất biến và các chế độ quyết định: L51/d:12-13
6. các ngưỡng trước khi quan sát các kết quả: L52/d:13, 74
7. prototype, pilot hoặc production: L53/d:12, 19-23

## Choose a stage (architecture, 6 nodes, 5 edges)
- Chưa biết, cần người dùng hoặc dữ liệu thực, không đến Prototype: L53/d:66-67, L53/c:26-27
- Hậu quả có giới hạn và vận hành sẵn sàng, không đến Pilot, có đến Production: L53/d:68-70
- consequence >= 4 hoặc không thể đảo ngược hoặc chưa sẵn sàng cho pilot: L53/c:28-29
- Prototype có thể loại bỏ, cô lập: L53/d:31-32
- Pilot đối tượng được nêu tên, rollback: L53/d:45, 48
- Production được chịu trách nhiệm liên tục: L53/d:23, 25

## Outcome frame (concepts, 7)
- Người dùng: L47/d:31
- Tình huống: L47/d:32
- Hành vi hiện tại: L47/d:33
- Kết quả mong muốn: L47/d:34
- Các ràng buộc: L47/d:35
- Các phi mục tiêu: L47/d:36
- Rò rỉ giải pháp, hình thức sản phẩm, giao diện, mô hình, framework, kiến trúc: L47/d:49

## Formulas from the labs (concepts, 7)
- risk = impact * uncertainty + irreversibility: L49/c:26, L49/d:49
- điểm lát cắt (outcome_value + uncertainty_reduced) / (effort + risk_penalty): L50/c:28
- risk_penalty consequence * 2 nếu không thể đảo ngược nếu không 0.5: L50/c:27
- đủ điều kiện khi required_proof <= set(item.proves): L50/c:32
- direct_evidence_ratio = direct / total: L48/c:40-45
- at-most value <= threshold: L52/c:52-53
- at-least value >= threshold: L52/c:54-55

## Assumptions and evidence (concepts, 7)
- Giá trị: L49/d:33
- Khả năng sử dụng: L49/d:34
- Tính khả thi: L49/d:35
- Khả năng tồn tại: L49/d:36
- An toàn: L49/d:37
- thang bằng chứng hành vi trực tiếp, artifact, hành vi được báo cáo, suy luận: L48/d:40-43
- chỉ hai bậc đầu tiên chứng minh hành vi hiện tại: L48/d:45

## Three decision modes (comparison, 5 rows)
- agent được phép: không lựa chọn, lựa chọn trong các giới hạn, chịu trách nhiệm và giải thích: L51/d:34-36
- sử dụng cho: L51/d:34-36
- bước tiếp theo: checkpoint con người, đề xuất trong các giới hạn, triển khai và chứng minh: L51/d:44-46
- lý do bắt buộc trừ khi được giao: L51/c:41-42
- các khóa đầu ra human_checkpoint, bounded_decisions, agent_may_decide: L51/c:52-58

## Prototype, pilot, production (comparison, 4 rows)
- các câu hỏi chính: L53/d:21-23
- sử dụng khi: L53/d:29, 41, L53/c:26-30
- các biện pháp kiểm soát: L53/c:35-46, SLO: L53/c:62
- thoát: cơ chế xứng đáng có một giai đoạn nữa L53/d:37, mở rộng, sửa đổi, hoặc dừng L53/d:50, lộ trình ngừng sử dụng L53/d:62

## Metric contract (annotated-code, 12 lines)
- MeasurementPlan goal, questions: L52/c:76-78
- median_identification_seconds at-most 120, mười lần phát lại sự cố, log phát lại, kết quả: L52/c:80
- correct_service_rate at-least 0.9: L52/c:81
- production_writes at-most 0, toàn bộ pilot, log kiểm toán, guardrail: L52/c:82
- loại guardrail bắt buộc: L52/c:41-42
- report(plan, values), trạng thái missing: L52/c:59, 68-69

## Lab functions (task-table, 8)
- python3 -m unittest discover code/tests -v: L47/d:85 và mỗi lab, L53/d:85
- decision(frame): L47/c:38-41
- audit(steps): L48/c:29
- prioritize(items): L49/c:29
- next_experiment(items): L49/c:34-36
- choose(items, required_proof): L50/c:31
- compile_contract(specification): L51/c:46
- plan(decision) giai đoạn và required_controls: L53/c:53-55

## Lab constants (defaults, 6)
- các chiều rủi ro range(1, 6): L49/c:24-25
- 0 <= item.confidence <= 1: L48/c:38-39
- order range(1, len(steps) + 1): L48/c:32-33
- VALID_MODES {"locked", "bounded", "delegated"}: L51/c:30, 39-40
- 1 <= decision.consequence <= 5: L53/c:24-25
- consequence >= 4 cho pilot: L53/c:28-29

## Validator messages (troubleshooting, 5)
- desired outcome names the proposed output: L47/c:33-34, L47/d:88
- non-goals are empty: L47/c:31-32, các phi mục tiêu cụ thể: L47/d:72
- no slice proves the required assumptions: L50/c:33-34, phần rủi ro bị bỏ qua: L50/d:15, 19
- constrained decision lacks rationale: L51/c:41-42
- guardrail metric is missing: L52/c:41-42, production_writes: L52/c:82

## Questions (qa, 5)
- ứng viên rẻ vẫn không đủ điều kiện: L50/d:85
- mọi kết quả tiếp tục xây dựng không phải một thí nghiệm: L50/d:74
- lớp thấp hơn không thể chứng minh tuyên bố cao hơn: L51/d:57, 63
- offline và pilot không thay thế nhau: L52/d:68
- production bắt đầu với trách nhiệm liên tục: L53/d:25

## Tips (tips, 4)
- các mức tối thiểu giả chỉ UI, chỉ hạ tầng, happy-path, demo, nền tảng: L50/d:58-62
- quy tắc dừng trước triển khai: L50/d:66
- đạt, thất bại, mơ hồ trước các kết quả: L52/d:74
- đánh dấu giai đoạn trong cấu hình, kiểm soát truy cập, telemetry, tài liệu: L53/d:75
