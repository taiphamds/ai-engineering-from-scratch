---
id: delegation-feedback
title: Delegation, Isolation and Feedback Ratchets
code: DI
subtitle: Lập kế hoạch từ bằng chứng, chia công việc theo quyền sở hữu độc quyền, và đưa từng chỉnh sửa lên lớp sở hữu sớm nhất.
hue: 280
sources: phases/14-agent-engineering/44-plan-from-evidence, phases/14-agent-engineering/45-delegate-with-isolation, phases/14-agent-engineering/46-turn-feedback-into-system, phases/14-agent-engineering/54-build-the-feedback-ratchet, projects/workflow-hooks
source_hash: f0b703417fb900be
---

## Plan, delegate, integrate
type: architecture
from: phases/14-agent-engineering/44-plan-from-evidence/docs/en.md, phases/14-agent-engineering/45-delegate-with-isolation/docs/en.md

```arch
node | plan | 1,1 | Approved plan | waves from dependencies | store
node | api | 2,1 | API work unit | owns its paths | process
node | docs | 2,2 | Docs work unit | owns its paths | process
node | h1 | 3,1 | Proof and handoff | API unit | store
node | h2 | 3,2 | Proof and handoff | docs unit | store
node | rev | 4,1 | Integration review | read only | model
node | gate | 4,2 | Full verification gate | cross-unit | process
edge | plan | api |
edge | plan | docs |
edge | api | h1 |
edge | docs | h2 |
edge | h1 | rev |
edge | h2 | rev |
edge | rev | gate |
```

## The ratchet loop
type: flow
from: phases/14-agent-engineering/54-build-the-feedback-ratchet/docs/en.md

1. **Quan sát**: ghi lại một tín hiệu cụ thể.
2. **Kết nối**: liên kết nó với một kết quả, ràng buộc hoặc giả định.
3. **Định vị**: tìm lớp hệ thống sớm nhất sở hữu nguyên nhân.
4. **Thay đổi**: tạo một thay đổi có giới hạn với một chủ sở hữu.
5. **Xác minh**: chứng minh rằng khả năng tái diễn giảm đi.
6. **Đánh giá**: quyết định giữ, sửa đổi hay loại bỏ biện pháp kiểm soát.

## Five commitments per work item
type: concepts
from: phases/14-agent-engineering/44-plan-from-evidence/docs/en.md, phases/14-agent-engineering/44-plan-from-evidence/code/main.py

- **Định danh**: tham chiếu ổn định cho các phụ thuộc và bàn giao.
- **Thay đổi**: thay đổi hành vi hoặc hợp đồng nhỏ nhất.
- **Bằng chứng**: các sự thật trong kho mã biện minh cho thay đổi.
- **Các phụ thuộc**: công việc phải đúng trước tiên.
- **Chứng minh**: phép kiểm tra chính xác đóng hạng mục.
- **Đợt**: các hạng mục có các phụ thuộc đều hoàn tất. Chúng chạy cùng nhau.
- **Hợp đồng trước**: triển khai và tài liệu chờ hợp đồng.

## Delegate or keep serial
type: comparison
from: phases/14-agent-engineering/45-delegate-with-isolation/docs/en.md

| Yếu tố | Ủy nhiệm | Giữ tuần tự |
|---|---|---|
| Các tệp | Các tệp và hợp đồng không giao nhau | Cùng các tệp |
| Các quyết định | Các ẩn số khác nhau | Cùng một quyết định chưa giải quyết |
| Môi trường | Các worktree hoặc sandbox riêng biệt | Cùng một môi trường có thể thay đổi |
| Ví dụ thực hành | Các đơn vị API và tài liệu, các đường dẫn không giao nhau | Đơn vị tài liệu sở hữu app/, kế hoạch bị chặn |

## Three isolation layers
type: concepts
from: phases/14-agent-engineering/45-delegate-with-isolation/docs/en.md

- **Hệ thống tệp**: các worktree hoặc sandbox riêng biệt ngăn các chỉnh sửa chung ngoài ý muốn.
- **Quyền sở hữu**: các hợp đồng ngăn hai người thực hiện chỉnh sửa cùng một đường dẫn.
- **Trạng thái**: các nhật ký và đầu ra riêng biệt giữ bằng chứng của từng người thực hiện.
- **Giới hạn**: hai worktree sạch vẫn có thể tạo ra các thiết kế xung đột.
- **Người tích hợp**: đọc đầu ra chứng minh, gộp theo thứ tự phụ thuộc, chạy toàn bộ cổng kiểm tra.

## Route a signal to its layer
type: concepts
from: phases/14-agent-engineering/46-turn-feedback-into-system/docs/en.md, phases/14-agent-engineering/54-build-the-feedback-ratchet/docs/en.md, phases/14-agent-engineering/54-build-the-feedback-ratchet/code/main.py

- **Kết quả sai, hồi quy, dương tính giả**: đánh giá hoặc kiểm thử.
- **Thiếu ngữ cảnh, công việc trùng lặp, sự thật lỗi thời**: nguồn ngữ cảnh.
- **Hành động ngoài phạm vi hoặc không an toàn**: chính sách phạm vi hoặc quyền.
- **Hết thời gian chờ, bão thử lại**: kiểm soát runtime.
- **Lặp lại lỗi thiết lập hoặc lệnh**: tự động hóa hoặc công cụ.
- **Lỗi định dạng đầu ra**: ví dụ chuẩn cộng trình xác thực.
- **Bất đồng sản phẩm**: bản ghi quyết định của con người hoặc backlog đã được định hình.
- **Độ ưu tiên**: mức độ nghiêm trọng nhân tần suất. Mức độ nghiêm trọng từ một đến năm.

## Lesson functions
type: task-table
from: phases/14-agent-engineering/44-plan-from-evidence/code/main.py, phases/14-agent-engineering/45-delegate-with-isolation/code/main.py, phases/14-agent-engineering/46-turn-feedback-into-system/code/main.py, phases/14-agent-engineering/54-build-the-feedback-ratchet/code/main.py

| Tác vụ | Mã |
|---|---|
| Kiểm tra các biên nhận kế hoạch | `validate(items)` |
| Tính các đợt kế hoạch | `execution_waves(items)` |
| Trạng thái kế hoạch sẵn sàng hoặc bị chặn | `plan_document(items)` |
| Phát hiện chồng lấn đường dẫn cha | `paths_overlap(left, right)` |
| Trạng thái ủy nhiệm | `delegation_plan(units)` |
| Chỉnh sửa thành biện pháp kiểm soát | `promote(correction)` |
| Khử trùng lặp bằng dấu vân tay | `ratchet(corrections)` |
| Các tín hiệu thành các hành động được sắp xếp | `backlog(signals)` |

## Workflow hooks CLI
type: command-table
span: 2
from: projects/workflow-hooks/README.md, projects/workflow-hooks/solution/cli.ts, projects/workflow-hooks/stages/03-policy/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `python3 scripts/project_test.py workflow-hooks --init learning-artifacts/workflow-hooks` | Tạo không gian làm việc của người học |
| `python3 scripts/project_test.py workflow-hooks --stage <n> --path learning-artifacts/workflow-hooks` | Kiểm thử một giai đoạn |
| `python3 scripts/project_test.py workflow-hooks --all --solution --strict` | Kiểm tra lời giải tham chiếu |
| `node <dir>/cli.ts capture <store> <corrections.jsonl>` | Nạp các chỉnh sửa và lưu kho |
| `node <dir>/cli.ts inspect <store>` | Liệt kê các quy tắc với `approval_digest` |
| `node <dir>/cli.ts approve <store> <digest>` | Phê duyệt quy tắc với digest hiện tại chính xác |
| `node <dir>/cli.ts emit <store> <scope>` | In `additional_context` cho các quy tắc đã phê duyệt trong phạm vi |
| `node <dir>/cli.ts retire <store> <digest>` | Loại quy tắc khỏi các lần phát. Bằng chứng vẫn còn |

## Rule lifecycle in code
type: annotated-code
lang: typescript
from: projects/workflow-hooks/solution/main.ts, projects/workflow-hooks/solution/cli.ts

```typescript
const c = ingest(raw);                       // scope lowercased, rule case kept
const rules = consolidate(corrections);      // group by scope and rule text
rule.sessions.length                         // unique sessions, not events
transition(rule, "approve");                 // needs minimumSessions = 2
transition(rule, "retire");                  // retired cannot be approved
hook(rules, "orchard");                      // approved, scope or global
ruleDigest(rule);                            // sha256 of scope, text, evidence
await save("rules.json", rules);             // temp file, then fs.rename
await load("rules.json");                    // ENOENT gives an empty list
```

## Defaults and limits
type: defaults
from: projects/workflow-hooks/solution/main.ts, phases/14-agent-engineering/46-turn-feedback-into-system/code/main.py, phases/14-agent-engineering/54-build-the-feedback-ratchet/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `minimumSessions` | 2 | Các phiên độc lập để phê duyệt |
| `c.rule.length` | 500 | Quy tắc lớn hơn là "too large" |
| `c.source.length` | 2000 | Nguồn lớn hơn là "too large" |
| Kho `version` | 1 | Các phiên bản khác đưa ra "invalid store" |
| Tệp tạm `mode` | 0o600 | Quyền chỉ dành cho chủ sở hữu |
| Ngưỡng sàn `recurrence` | 1 | Dưới ngưỡng đó chỉnh sửa bị bỏ qua |
| Dấu vân tay biện pháp kiểm soát | 12 | Các ký tự thập lục phân của sha256 |
| Tín hiệu `severity` | range(1, 6) | Tần suất phải dương |

## Errors and fixes
type: troubleshooting
span: 2
from: phases/14-agent-engineering/44-plan-from-evidence/code/main.py, phases/14-agent-engineering/45-delegate-with-isolation/code/main.py, phases/14-agent-engineering/45-delegate-with-isolation/docs/en.md, projects/workflow-hooks/solution/main.ts, projects/workflow-hooks/solution/cli.ts

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `has no repository evidence` | Một hạng mục công việc không có biên nhận | Thêm một đường dẫn tệp và dòng |
| `has no proof command` | Chứng minh trống | Nêu phép kiểm tra chính xác đóng nó |
| `dependency cycle among` | Các hạng mục chờ lẫn nhau | Tìm bất đồng sản phẩm ẩn |
| `overlap at` trong `conflicts` | Đơn vị tài liệu sở hữu `app/`, một đường dẫn cha | Cấp cho mỗi đơn vị các đường dẫn độc quyền |
| `insufficient independent sessions` | Một phiên, nhiều sự kiện | Chờ một phiên thứ hai |
| `exact current rule digest required` | Digest cũ sau bằng chứng mới | Chạy inspect, phê duyệt digest mới |
| `credential-like content` | Quy tắc hoặc nguồn chứa hình dạng khóa | Che thông tin trước khi nạp |
| `conflicting correction id` | Cùng id, nội dung khác | Không bao giờ dùng lại một id cho nội dung mới |

## Questions
type: qa
from: phases/14-agent-engineering/44-plan-from-evidence/docs/en.md, phases/14-agent-engineering/45-delegate-with-isolation/docs/en.md, phases/14-agent-engineering/46-turn-feedback-into-system/docs/en.md, projects/workflow-hooks/stages/02-consolidate/docs/en.md

- **Khi nào bằng chứng là thật?** Khi nó có thể thay đổi kế hoạch.
- **Người tích hợp viết lại phần lớn một kết quả?** Việc phân rã đã sai.
- **Tại sao đếm các phiên, không phải các sự kiện?** Việc gửi hook lặp lại không phải bằng chứng độc lập.
- **Đưa mọi chỉnh sửa lên?** Không. Chỉ khi sự tái diễn hoặc hệ quả biện minh cho điều đó.
- **Ai sở hữu các thay đổi hành vi công khai?** Con người. Các agent sở hữu công việc có giới hạn.

## Tips
type: tips
from: phases/14-agent-engineering/46-turn-feedback-into-system/docs/en.md, phases/14-agent-engineering/54-build-the-feedback-ratchet/docs/en.md, projects/workflow-hooks/README.md

- Sửa nguyên nhân, không phải triệu chứng. "Agent đã chỉnh sửa README" là một triệu chứng.
- Một kiểm thử tập trung mạnh hơn một đoạn văn yêu cầu agent ghi nhớ.
- Cấp cho mỗi biện pháp kiểm soát một chủ sở hữu, một phép xác minh và một điều kiện loại bỏ.
- Chỉ loại bỏ một biện pháp kiểm soát khi có bằng chứng. Không xóa nó vì cảm thấy nó đã cũ.
- Giữ nguyên chính xác chữ hoa/thường của API_KEY trong một quy tắc.
