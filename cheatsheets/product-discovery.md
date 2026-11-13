---
id: product-discovery
title: Outcomes, Workflows, Risks and Specs
code: OW
subtitle: Định khung kết quả, đặt workflow trên cơ sở bằng chứng, xếp hạng các giả định, chọn một lát cắt, viết đặc tả, đặt các chỉ số, chọn một giai đoạn.
hue: 330
sources: phases/14-agent-engineering/47-outcomes-before-output, phases/14-agent-engineering/48-discover-the-real-workflow, phases/14-agent-engineering/49-map-assumptions-and-risk, phases/14-agent-engineering/50-choose-the-smallest-testable-slice, phases/14-agent-engineering/51-write-specifications-that-preserve-judgment, phases/14-agent-engineering/52-design-success-metrics, phases/14-agent-engineering/53-prototype-pilot-or-production
source_hash: 9fddd57a6902430a
---

## From request to stage
type: flow
from: phases/14-agent-engineering/47-outcomes-before-output/docs/en.md, phases/14-agent-engineering/48-discover-the-real-workflow/docs/en.md, phases/14-agent-engineering/49-map-assumptions-and-risk/docs/en.md, phases/14-agent-engineering/50-choose-the-smallest-testable-slice/docs/en.md, phases/14-agent-engineering/51-write-specifications-that-preserve-judgment/docs/en.md, phases/14-agent-engineering/52-design-success-metrics/docs/en.md, phases/14-agent-engineering/53-prototype-pilot-or-production/docs/en.md

1. **Kết quả**: định khung kết quả mà không đặt tên một giải pháp.
2. **Workflow**: ghi lại các bước mọi người thực hiện, với bằng chứng.
3. **Các giả định**: chấm điểm các cược. Kiểm thử cái đang mở rủi ro nhất trước.
4. **Lát cắt**: chọn lát cắt nhỏ nhất bao phủ bằng chứng cần thiết.
5. **Đặc tả**: cố định các bất biến. Đánh dấu chế độ mỗi quyết định.
6. **Các chỉ số**: đặt các ngưỡng trước khi các kết quả tồn tại.
7. **Giai đoạn**: chọn prototype, pilot hoặc production.

## Choose a stage
type: architecture
from: phases/14-agent-engineering/53-prototype-pilot-or-production/docs/en.md, phases/14-agent-engineering/53-prototype-pilot-or-production/code/main.py

```arch
node | unk | 1,1 | Unknown | the learning question | client
node | real | 2,1 | Needs real users or data? | choose_stage |
node | proto | 3,1 | Prototype | discardable, isolated | process
node | ready | 2,2 | Consequence bounded, ops ready? | consequence below 4 |
node | pilot | 3,2 | Pilot | named audience, rollback | process
node | prod | 4,2 | Production | owned continuously | process
edge | unk | real |
edge | real | proto | no
edge | real | ready | yes
edge | ready | pilot | no
edge | ready | prod | yes
```

## Outcome frame
type: concepts
from: phases/14-agent-engineering/47-outcomes-before-output/docs/en.md, phases/14-agent-engineering/47-outcomes-before-output/code/main.py

- **Người dùng**: ai trực tiếp trải qua vấn đề?
- **Tình huống**: nó xảy ra khi nào và ở đâu?
- **Hành vi hiện tại**: điều gì xảy ra hôm nay, với các cách xử lý tạm?
- **Kết quả mong muốn**: trạng thái quan sát được nào cải thiện?
- **Các ràng buộc**: các giới hạn cố định về an toàn, chính sách, chi phí hoặc tương thích.
- **Các phi mục tiêu**: công việc lân cận hấp dẫn bị loại trừ.
- **Rò rỉ giải pháp**: một hình thức sản phẩm, mô hình hoặc framework trong kết quả.

## Formulas from the labs
type: concepts
from: phases/14-agent-engineering/48-discover-the-real-workflow/code/main.py, phases/14-agent-engineering/49-map-assumptions-and-risk/code/main.py, phases/14-agent-engineering/50-choose-the-smallest-testable-slice/code/main.py, phases/14-agent-engineering/52-design-success-metrics/code/main.py

- **Rủi ro**: $\mathrm{impact} \times \mathrm{uncertainty} + \mathrm{irreversibility}$
- **Điểm lát cắt**: $\frac{\mathrm{value} + \mathrm{uncertainty\ reduced}}{\mathrm{effort} + \mathrm{risk\ penalty}}$
- **Mức phạt rủi ro**: hậu quả nhân 2 nếu không thể đảo ngược, nếu không nhân 0.5.
- **Lát cắt đủ điều kiện**: bằng chứng cần thiết là một tập con của `proves`.
- **Tỷ lệ bằng chứng trực tiếp**: các mục trực tiếp trên tất cả các mục bằng chứng.
- **`at-most`**: đạt khi giá trị tại hoặc dưới ngưỡng.
- **`at-least`**: đạt khi giá trị tại hoặc trên ngưỡng.

## Assumptions and evidence
type: concepts
from: phases/14-agent-engineering/49-map-assumptions-and-risk/docs/en.md, phases/14-agent-engineering/48-discover-the-real-workflow/docs/en.md

- **Giá trị**: kết quả có đủ quan trọng không?
- **Khả năng sử dụng**: người dùng có thể hiểu và hành động theo nó không?
- **Tính khả thi**: hệ thống có thể tạo ra nó với dữ liệu và các ràng buộc không?
- **Khả năng tồn tại**: tổ chức có thể duy trì chi phí, quyền sở hữu và vận hành không?
- **An toàn**: nó có thể thất bại mà không có hậu quả không thể chấp nhận không?
- **Thang bằng chứng**: hành vi trực tiếp, artifact, hành vi được báo cáo, suy luận.
- **Bằng chứng về hành vi hiện tại**: chỉ hai bậc đầu tiên.

## Three decision modes
type: comparison
from: phases/14-agent-engineering/51-write-specifications-that-preserve-judgment/docs/en.md, phases/14-agent-engineering/51-write-specifications-that-preserve-judgment/code/main.py

| Yếu tố | Đã khóa | Có giới hạn | Được giao |
|---|---|---|---|
| Agent được phép | Không lựa chọn | Lựa chọn trong các giới hạn | Chịu trách nhiệm lựa chọn, giải thích nó |
| Sử dụng cho | An toàn, thẩm quyền, tương thích công khai | Các ngân sách tìm kiếm, số lần thử lại | Các tên, refactor có thể đảo ngược |
| Bước tiếp theo | Checkpoint con người | Agent đề xuất trong các giới hạn | Agent triển khai và chứng minh |
| Lý do | Bắt buộc | Bắt buộc | Tùy chọn |
| Khóa đầu ra | `human_checkpoint` | `bounded_decisions` | `agent_may_decide` |

## Prototype, pilot, production
type: comparison
span: 2
from: phases/14-agent-engineering/53-prototype-pilot-or-production/docs/en.md, phases/14-agent-engineering/53-prototype-pilot-or-production/code/main.py

| Yếu tố | Prototype | Pilot | Production |
|---|---|---|---|
| Câu hỏi | Cơ chế có thể tạo ra bằng chứng hay không? | Nó có hoạt động an toàn với một nhóm đối tượng thực có giới hạn không? | Chúng ta có thể chịu trách nhiệm về nó ở độ tin cậy đã hứa không? |
| Sử dụng khi | Không cần người dùng hoặc dữ liệu thực | Cần hành vi thực, hậu quả chưa sẵn sàng | Hậu quả có giới hạn, vận hành sẵn sàng |
| Các biện pháp kiểm soát | Các đầu vào tổng hợp hoặc ghi lại, có thể loại bỏ | Đối tượng giới hạn, rollback, người phụ trách, dấu vết kiểm toán | SLO, người phụ trách trực, đánh giá bảo mật, giám sát |
| Thoát | Cơ chế xứng đáng có một giai đoạn nữa | Mở rộng, sửa đổi hoặc dừng | Lộ trình ngừng sử dụng |

## Metric contract
type: annotated-code
lang: python
from: phases/14-agent-engineering/52-design-success-metrics/code/main.py, phases/14-agent-engineering/52-design-success-metrics/docs/en.md

```python
plan = MeasurementPlan(
    goal="Reduce time to identify the affected service without increasing unsafe actions",
    questions=["How quickly is the correct service identified?"],
    metrics=[
        Metric("median_identification_seconds", "at-most", 120,
               "ten incident replays", "replay log", "outcome"),
        Metric("correct_service_rate", "at-least", 0.9,
               "ten incident replays", "incident record", "outcome"),
        Metric("production_writes", "at-most", 0,
               "entire pilot", "audit log", "guardrail"),  # required kind
    ])
report(plan, values)          # missing value gives status missing
```

## Lab functions
type: task-table
col: 4
from: phases/14-agent-engineering/47-outcomes-before-output/code/main.py, phases/14-agent-engineering/48-discover-the-real-workflow/code/main.py, phases/14-agent-engineering/49-map-assumptions-and-risk/code/main.py, phases/14-agent-engineering/50-choose-the-smallest-testable-slice/code/main.py, phases/14-agent-engineering/51-write-specifications-that-preserve-judgment/code/main.py, phases/14-agent-engineering/53-prototype-pilot-or-production/docs/en.md, phases/14-agent-engineering/53-prototype-pilot-or-production/code/main.py

| Tác vụ | Mã |
|---|---|
| Chạy một lab và các kiểm thử của nó | `python3 -m unittest discover code/tests -v` |
| Trạng thái khung | `decision(frame)` |
| Kiểm toán bằng chứng workflow | `audit(steps)` |
| Xếp hạng các giả định | `prioritize(items)` |
| Rủi ro đang mở cao nhất | `next_experiment(items)` |
| Chọn một lát cắt đủ điều kiện | `choose(items, required_proof)` |
| Đặc tả thành hợp đồng | `compile_contract(specification)` |
| Giai đoạn và các biện pháp kiểm soát của nó | `plan(decision)` |

## Lab constants
type: defaults
from: phases/14-agent-engineering/48-discover-the-real-workflow/code/main.py, phases/14-agent-engineering/49-map-assumptions-and-risk/code/main.py, phases/14-agent-engineering/51-write-specifications-that-preserve-judgment/code/main.py, phases/14-agent-engineering/53-prototype-pilot-or-production/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Các chiều rủi ro | range(1, 6) | Tác động, bất định, tính không thể đảo ngược |
| `confidence` bằng chứng | 0 <= item.confidence <= 1 | Nếu không là một vấn đề |
| `order` workflow | range(1, len(steps) + 1) | Liên tiếp từ một |
| `VALID_MODES` | {"locked", "bounded", "delegated"} | Các chế độ khác không hợp lệ |
| `consequence` giai đoạn | 1 <= decision.consequence <= 5 | Nếu không là một lỗi |
| Pilot tại hậu quả | 4 | Hoặc không thể đảo ngược, hoặc chưa sẵn sàng |

## Validator messages
type: troubleshooting
span: 2
from: phases/14-agent-engineering/47-outcomes-before-output/code/main.py, phases/14-agent-engineering/50-choose-the-smallest-testable-slice/code/main.py, phases/14-agent-engineering/51-write-specifications-that-preserve-judgment/code/main.py, phases/14-agent-engineering/52-design-success-metrics/code/main.py

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `desired outcome names the proposed output` | Giải pháp rò rỉ vào kết quả | Thay vào đó nêu kết quả quan sát được |
| `non-goals are empty` | Không có ranh giới trên lát cắt | Thêm các phi mục tiêu cụ thể từ chối công việc |
| `no slice proves the required assumptions` | Các ứng viên bỏ qua phần rủi ro | Thiết kế một lát cắt bao phủ tập bằng chứng |
| `constrained decision lacks rationale` | Đã khóa hoặc có giới hạn mà không có lý do | Viết lý do cho giới hạn |
| `guardrail metric is missing` | Chỉ các chỉ số kết quả | Thêm một guardrail `production_writes` |

## Questions
type: qa
from: phases/14-agent-engineering/50-choose-the-smallest-testable-slice/docs/en.md, phases/14-agent-engineering/51-write-specifications-that-preserve-judgment/docs/en.md, phases/14-agent-engineering/52-design-success-metrics/docs/en.md, phases/14-agent-engineering/53-prototype-pilot-or-production/docs/en.md, phases/14-agent-engineering/48-discover-the-real-workflow/docs/en.md

- **Một lát cắt rẻ đạt điểm cao nhưng thiếu bằng chứng?** Nó vẫn không đủ điều kiện.
- **Mọi kết quả đều nói tiếp tục xây dựng?** Lát cắt không phải một thí nghiệm.
- **Một lớp thấp hơn có thể chứng minh một tuyên bố cao hơn không?** Không. Một unit test chỉ chứng minh một hợp đồng cục bộ.
- **Phát lại offline hay pilot?** Không cái nào thay thế cái kia.
- **Khi nào production bắt đầu?** Khi tổ chức chấp nhận trách nhiệm liên tục.

## Tips
type: tips
from: phases/14-agent-engineering/50-choose-the-smallest-testable-slice/docs/en.md, phases/14-agent-engineering/52-design-success-metrics/docs/en.md, phases/14-agent-engineering/53-prototype-pilot-or-production/docs/en.md, phases/14-agent-engineering/49-map-assumptions-and-risk/docs/en.md

- Tránh các mức tối thiểu giả: chỉ UI, chỉ hạ tầng, happy-path, demo, nền tảng.
- Viết một quy tắc dừng trước triển khai.
- Viết các đường đạt, thất bại và mơ hồ trước khi bạn thấy các kết quả.
- Đánh dấu giai đoạn trong cấu hình, kiểm soát truy cập, telemetry và tài liệu.
