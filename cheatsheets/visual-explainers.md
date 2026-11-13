---
id: visual-explainers
title: Diagram, Chart and Infrastructure Explainers
code: DE
subtitle: Bốn dự án giải thích cục bộ. Chạy chúng, cung cấp dữ liệu cho chúng, đọc đầu ra của chúng và sửa lỗi của chúng.
hue: 262
sources: projects/chart-storyboard-builder, projects/diagram-reading-companion, projects/infrastructure-plan-explainer, projects/service-ownership-navigator
source_hash: 6fb01345df287c0d
---

## Four projects side by side
type: comparison
span: 3
from: projects/chart-storyboard-builder/README.md, projects/chart-storyboard-builder/solution/cli.py, projects/diagram-reading-companion/README.md, projects/diagram-reading-companion/solution/cli.ts, projects/infrastructure-plan-explainer/README.md, projects/infrastructure-plan-explainer/solution/cli.py, projects/service-ownership-navigator/README.md, projects/service-ownership-navigator/solution/cli.ts

| Yếu tố | Chart Storyboard Builder | Diagram Reading Companion | Infrastructure Plan Explainer | Service Ownership Navigator |
|---|---|---|---|---|
| Ngôn ngữ | Python 3.10+ | Node 22.18 hoặc mới hơn | Python 3.10+ | Node 22.18 hoặc mới hơn |
| Đầu vào | `csv`, `roles`, `periods`, `charts` | `svg`, `graph` | JSON kế hoạch Terraform | `catalog`, `path` |
| Đầu ra | `chart-N.svg`, `chart-specs.json`, `storyboard.html` | `graph.json`, `analysis.json`, `report.html` | `change-brief.md`, `resource-impact.json`, `review.html` | `handoff.json`, `catalog.json`, `report.html` |
| File rà soát | không có | đối số thứ ba, thứ tự đã rà soát | không có | không có |
| Không bao giờ làm | Suy ra ngày tháng hoặc quan hệ nhân quả | Đọc ý nghĩa từ hình học SVG | Áp dụng kế hoạch | Gửi thông báo |

## Run the reference
type: command-table
from: projects/chart-storyboard-builder/README.md, projects/infrastructure-plan-explainer/README.md, projects/diagram-reading-companion/README.md, projects/service-ownership-navigator/README.md, projects/diagram-reading-companion/solution/cli.ts

| Lệnh | Chức năng |
|---|---|
| `python3 cli.py samples/input.json --output demo-output` | Mẫu biểu đồ hoặc hạ tầng |
| `node cli.ts sample.json output` | Mẫu sơ đồ hoặc quyền sở hữu |
| `node cli.ts <input.json> <dir> <review.json>` | Sơ đồ với thứ tự bạn đã rà soát |
| `node cli.ts --help` | In dòng đối số |
| `python3 scripts/project_test.py <project> --all --solution --strict` | Chấm điểm bản tham chiếu |
| `python3 scripts/project_test.py <project> --init <dir>` | Tạo bản khởi đầu |

## Explain a real Terraform plan
type: annotated-code
lang: bash
from: projects/infrastructure-plan-explainer/README.md, projects/infrastructure-plan-explainer/solution/cli.py

```bash
terraform show -json saved.plan > input.json  # saved plan as JSON
python3 cli.py input.json --output review  # never applies the plan
# review/change-brief.md        addresses with local anchors
# review/resource-impact.json   graph.edges and resources
# review/review.html            changes, edges, unresolved
```

## Plan explainer pipeline
type: flow
from: projects/infrastructure-plan-explainer/API.md, projects/infrastructure-plan-explainer/solution/main.py

1. **load_plan**: chỉ chấp nhận phiên bản chính định dạng 1. Nó giữ các hành động cùng `before` và `after` đã che.
2. **load_plan**: hiển thị giá trị nhạy cảm là `[sensitive]` và giá trị được tính là `[unknown]`.
3. **classify**: ánh xạ mỗi chuỗi hành động chính xác sang một tên hành động.
4. **impact_graph**: liên kết các tham chiếu và `depends_on` bằng tiền tố địa chỉ dài nhất.
5. **impact_graph**: bỏ qua `var`, `local`, `path`, `count`, `each`, `terraform` và `self`.
6. **explain**: viết Markdown với một anchor cho mỗi địa chỉ và các phụ thuộc đã khai báo.

## Action sequences
type: command-table
from: projects/infrastructure-plan-explainer/solution/main.py, projects/infrastructure-plan-explainer/API.md

| Lệnh | Chức năng |
|---|---|
| `["create"]` | tạo |
| `["update"]` | cập nhật, tại chỗ |
| `["delete", "create"]` | thay thế |
| `["create", "delete"]` | thay thế |
| `["delete"]` | xóa |
| `["read"]`, `["no-op"]`, `["forget"]` | đọc, không thao tác, quên |
| danh sách khác bất kỳ | `unsupported action sequence` |

## Diagram companion
type: architecture
from: projects/diagram-reading-companion/solution/main.ts, projects/diagram-reading-companion/solution/cli.ts

```arch
node | in | 1,1 | sample.json | svg, graph | client
node | load | 2,1 | loadDiagram() | node ids must be SVG ids | process
node | an | 3,1 | analyzeGraph() | order, branches, cycles | process
node | rev | 3,2 | reviewGraph() | order, reviewed | process
node | graph | 2,2 | graph.json | reviewed manifest | store
node | html | 1,2 | report.html | keyboard walkthrough | store
edge | in | load | svg, graph
edge | load | an | graph
edge | an | rev | order
edge | rev | graph | save
edge | graph | html | render
```

## Chart rules
type: concepts
from: projects/chart-storyboard-builder/API.md, projects/chart-storyboard-builder/solution/main.py, projects/chart-storyboard-builder/README.md

- **roles**: `group`, `value` và `unit` đặt tên các cột CSV và một đơn vị hiển thị.
- **Bộ rút gọn**: `sum`, `mean` và `count`. Count dùng các giá trị không trống, đơn vị `records`.
- **Ngữ pháp**: `bar` cho các danh mục, `line` cho các kỳ có thứ tự.
- **Giá trị trống**: nó bị thiếu, không phải bằng không. Đường bị ngắt tại đó.
- **periods**: đặt thứ tự. Một kỳ vắng mặt được vẽ là null.
- **Trục**: luôn bao gồm giá trị không.
- **Chú thích**: cần một điểm được vẽ. Văn bản nhận giá trị và đơn vị chính xác.

## Ownership rules
type: concepts
from: projects/service-ownership-navigator/solution/main.ts, projects/service-ownership-navigator/README.md

- **Khớp cuối cùng thắng**: quy tắc khớp cuối cùng đặt các chủ sở hữu có hiệu lực.
- **Neo**: mẫu bắt đầu bằng `/` hoặc chứa `/` khớp từ gốc.
- **Ký tự đại diện**: `*` ở trong một phân đoạn, `**/` trải qua các thư mục, `?` là một ký tự.
- **Thư mục**: `/` ở cuối khớp thư mục và mọi thứ bên dưới nó.
- **Dịch vụ**: `root` dịch vụ dài nhất chứa đường dẫn.
- **Chủ sở hữu**: chỉ các tên `@user` hoặc `@org/team`.
- **Liên kết runbook**: liên kết cục bộ phải trỏ đến file runbook được cung cấp.

## Defaults and limits
type: defaults
from: projects/chart-storyboard-builder/solution/main.py, projects/chart-storyboard-builder/solution/cli.py, projects/diagram-reading-companion/solution/main.ts, projects/service-ownership-navigator/solution/main.ts, projects/diagram-reading-companion/solution/cli.ts, projects/infrastructure-plan-explainer/solution/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `reducer` | `sum` | Cho mỗi biểu đồ trong `charts` |
| `grammar` | `bar` | Hoặc `line` |
| `schema_version` | 1 | Đặc tả biểu đồ và bản tóm lược kế hoạch |
| Kích thước SVG | 500000 | Tối đa số ký tự |
| Nguồn quy tắc | `CODEOWNERS` | Tên trong các hàng dẫn chứng |
| Thư mục đầu ra | `output` | Đối số thứ hai của các CLI Node |
| Chiều rộng biểu đồ | 640 | Chiều rộng SVG tối thiểu tính bằng pixel |

## Error messages and fixes
type: troubleshooting
from: projects/infrastructure-plan-explainer/solution/main.py, projects/chart-storyboard-builder/solution/main.py, projects/diagram-reading-companion/solution/main.ts, projects/service-ownership-navigator/solution/main.ts

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `unsupported Terraform JSON format major` | Không phải file `terraform show -json` | Xuất kế hoạch đã lưu dưới dạng JSON |
| `periods omit data or duplicate a group` | Một nhóm dữ liệu không có trong `periods` | Liệt kê mỗi nhóm một lần |
| `annotation needs a unique plotted point` | Ghi chú trên nhóm trống hoặc không xác định | Chú thích một điểm có giá trị |
| `Node missing from SVG or duplicated` | id manifest không có `id` SVG | Thêm `id` vào phần tử SVG |
| `Unsupported SVG element` | Thẻ nằm ngoài tập con an toàn | Dùng hình dạng, văn bản, `g`, `title`, `desc` |
| `Review order must contain every node exactly once` | Thứ tự cũ hoặc không đầy đủ | Liệt kê mỗi id node một lần |
| `Earlier matching rules name different owners; last matching rule wins` | Quy tắc chồng lấp | Kiểm tra quy tắc cuối là đúng |
| `Missing local runbook link` | Runbook liên kết file chưa được cung cấp | Thêm file vào `runbooks` |

## Worked examples
type: qa
from: projects/chart-storyboard-builder/solution/samples/input.json, projects/chart-storyboard-builder/README.md, projects/infrastructure-plan-explainer/solution/samples/input.json, projects/infrastructure-plan-explainer/README.md, projects/service-ownership-navigator/solution/sample.json, projects/diagram-reading-companion/solution/sample.json

- **W1 vẽ gì với sum?** 18. Các hàng của nó chứa 8 và 10.
- **Điều gì xảy ra với W2 và W3?** W2 trống và W3 vắng mặt. Cả hai được vẽ là bị thiếu.
- **Tại sao cơ sở dữ liệu là thay thế?** Các hành động của nó là `delete` rồi `create`.
- **Bản tóm lược hiển thị gì cho mật khẩu?** `[sensitive]`, cả bên trong mảng.
- **Ai sở hữu `services/images/cache/store.ts`?** `@fictional/cache`, từ quy tắc cuối.
- **Sơ đồ phân nhánh ở đâu?** Tại `check`, đến `share` và `clarify`.

## Tips
type: tips
from: projects/infrastructure-plan-explainer/README.md, projects/infrastructure-plan-explainer/API.md, projects/diagram-reading-companion/README.md, projects/chart-storyboard-builder/API.md, projects/service-ownership-navigator/README.md

- Cạnh đồ thị là các phụ thuộc đã khai báo, không phải thứ tự thực thi của provider.
- Công cụ kế hoạch không dự đoán thời gian gián đoạn, chi phí hoặc thứ tự thực thi đầy đủ.
- Thứ tự đọc là một ứng viên để rà soát, không phải bằng chứng về phương pháp sư phạm.
- SVG biểu đồ mang `title` và `desc` và không có JavaScript.
- Định dạng quyền sở hữu là một tập con cục bộ, không phải định dạng CODEOWNERS đầy đủ.
