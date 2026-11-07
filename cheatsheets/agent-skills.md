---
id: agent-skills
title: Agent Skills: Discovery, Invocation, Routing
code: AR
subtitle: Viết, cài, khám phá, gọi và định tuyến gói SKILL.md. Bộ xác thực, catalog, các dự án router và installer.
hue: 130
sources: phases/13-tools-and-protocols/22-skills-and-agent-sdks, phases/13-tools-and-protocols/24-skill-discovery-and-progressive-disclosure, phases/13-tools-and-protocols/25-skill-invocation-and-routing, projects/skill-router, projects/skill-installer, projects/skill-validator
source_hash: 42ff5f76dc9ee9e5
---

## Skill lifecycle
type: flow
from: phases/13-tools-and-protocols/22-skills-and-agent-sdks/docs/en.md

1. **Khám phá**: tìm các gói trong vị trí được cấu hình.
2. **Xác thực**: từ chối gói sai định dạng hoặc không an toàn trước catalog.
3. **Lập catalog**: chỉ công khai `name` và `description`.
4. **Lựa chọn**: quyết định skill có liên quan đến yêu cầu không.
5. **Kích hoạt**: tải phần thân vào ngữ cảnh mô hình thấy được.
6. **Tiết lộ**: chỉ đọc tham chiếu hoặc asset khi một nhánh cần chúng.
7. **Thực thi**: dùng công cụ host theo quy tắc quyền và cô lập của host.
8. **Xác minh**: kiểm tra artifact độc lập với tuyên bố của mô hình.

## Install, invoke, remove
type: command-table
span: 2
from: phases/13-tools-and-protocols/22-skills-and-agent-sdks/docs/en.md, phases/13-tools-and-protocols/25-skill-invocation-and-routing/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `npx skills add rohitg00/ai-engineering-from-scratch --skill skill-contract-reviewer --full-depth` | Cài bundle lồng nhau với tham chiếu, script và asset |
| `/skill-contract-reviewer <request>` | Gọi tường minh trong host có cú pháp `/skill-name` |
| `/skills` | Chọn skill theo tên trong giao diện Codex |
| `python3 <SKILL_ROOT>/scripts/check_skill.py <TARGET_ROOT>/my-first-skill` | Chạy bộ xác thực kèm gói. Hiển thị argv, cwd và mã thoát |
| `npx skills remove skill-contract-reviewer` | Gỡ bundle. Dùng cùng host và phạm vi |
| `python3 scripts/install_skills.py /tmp/aiefs-skills --phase 13 --type skill` | Sao chép bundle Phase 13 và ghi `manifest.json` |
| `python3 -m unittest discover -s code/tests -v` | Chạy bộ kiểm thử bài học |

## Project runs and grading
type: task-table
span: 2
from: projects/skill-router/README.md, projects/skill-installer/README.md, projects/skill-installer/solution/cli.ts, projects/skill-validator/README.md

| Tác vụ | Mã |
|---|---|
| Tạo workspace người học | `python3 scripts/project_test.py skill-router --init learning-artifacts/skill-router` |
| Chấm một giai đoạn | `python3 scripts/project_test.py skill-router --stage 1 --path learning-artifacts/skill-router` |
| Định tuyến yêu cầu mẫu | `node learning-artifacts/skill-router/cli.ts projects/skill-router/examples/skills projects/skill-router/examples/request.json` |
| Chạy thử cài đặt | `node learning-artifacts/skill-installer/cli.ts inspect projects/skill-installer/examples/orchard-release.json codex` |
| Cài đặt thực | `cli.ts install bundle.json agent root expected-source-digest` |
| Build bộ xác thực | `rustc --edition=2021 learning-artifacts/skill-validator/cli.rs -o learning-artifacts/skill-validator/validator` |
| Xác thực và tải trong 2000 ký tự | `validator projects/skill-validator/examples/orchard-release 2000 --activate references/restore.md` |
| Kiểm tra lời giải tham chiếu | `python3 scripts/project_test.py skill-validator --all --solution --strict` |

## Validate, catalog, disclose, route (lessons)
type: annotated-code
lang: python
from: phases/13-tools-and-protocols/22-skills-and-agent-sdks/docs/en.md, phases/13-tools-and-protocols/24-skill-discovery-and-progressive-disclosure/code/main.py, phases/13-tools-and-protocols/25-skill-invocation-and-routing/code/main.py

```python
report = validate_skill_text(text, directory_name, allowed_runtime_extensions=())
select_primitives(task)                          # code, skill, hook, subagent, tool
candidates = (*discover_scope(Scope("project", project_root)),
              *discover_scope(Scope("user", user_root)))  # immediate children only
catalog = build_catalog(candidates, precedence=("project", "user"),
                        budget=CatalogBudget(max_entries=10, max_catalog_chars=2_000))
body = load_skill_body(selected, candidates)     # level 2
reference = load_reference(selected, "references/format.md")  # level 3
validate_reference(skill_directory, reference)   # blocks traversal and escape
route_request(skills, request, adapter)          # eligibility before ranking
build_invocation_matrix(policy)                  # human by model view
```

## Router and installer (projects)
type: annotated-code
lang: ts
from: projects/skill-router/solution/main.ts, projects/skill-router/solution/cli.ts, projects/skill-installer/solution/main.ts

```ts
const skills = await loadCatalog(root);            // SKILL.md plus routing.json
rank(skills, query, files);                        // keyword 2, path 3
plan(skills, selected, allowed);                   // dependencies first
route(skills, query, files, allowed, margin = 1);  // ready, no-match, ambiguous, blocked
safePath(name);                                    // rejects .., absolute, C:, backslash
const files = translate(bundle, agent);            // new quoted header, same body
const expected = digest(bundle.files);             // SHA-256 of sorted pairs
await install(root, bundle, agent, expectedDigest);  // staged rename with backup
```

## Human and model invocation
type: comparison
from: phases/13-tools-and-protocols/25-skill-invocation-and-routing/docs/en.md

| Yếu tố | Dùng chung | Chỉ con người | Chỉ mô hình | Vô hiệu hóa |
|---|---|---|---|---|
| Con người có thể gọi | Có | Có | Không | Không |
| Mô hình có thể gọi | Có | Không | Có | Không |
| Một trường host | Mặc định | `disable-model-invocation: true` | `user-invocable: false` | Chưa định nghĩa |
| Ví dụ | Lập kế hoạch kiểm thử | Chuẩn bị xuất bản | Hướng dẫn phong cách nội bộ | Gói đã ngừng dùng |

## Limits and defaults
type: defaults
from: phases/13-tools-and-protocols/22-skills-and-agent-sdks/code/main.py, phases/13-tools-and-protocols/24-skill-discovery-and-progressive-disclosure/code/main.py, phases/13-tools-and-protocols/25-skill-invocation-and-routing/code/main.py, projects/skill-router/solution/main.ts, projects/skill-installer/solution/main.ts

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Độ dài `name` | 64 | Các từ viết thường nối bằng dấu gạch nối |
| Độ dài `description` | 1024 | Nói làm gì và khi nào |
| Độ dài `compatibility` | 500 | Trường lõi tùy chọn |
| `max_description_chars` | 240 | `CatalogBudget` mỗi mục |
| `max_catalog_chars` | 8_000 | Tổng `CatalogBudget` |
| `max_chars` | 12_000 | Tải phần thân và tham chiếu |
| `model_threshold` | 0.2 | Sàn lựa chọn ngầm định |
| `margin` của router | 1 | Khoảng cách điểm nhỏ hơn là mơ hồ |

## Failures and fixes
type: troubleshooting
from: projects/skill-router/solution/main.ts, projects/skill-installer/solution/main.ts, projects/skill-installer/solution/cli.ts, projects/skill-validator/solution/stage1.rs, projects/skill-installer/stages/04-upgrades/docs/en.md, phases/13-tools-and-protocols/22-skills-and-agent-sdks/docs/en.md, phases/13-tools-and-protocols/24-skill-discovery-and-progressive-disclosure/docs/en.md

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| `no-match` | Không từ khóa hoặc đường dẫn nào được điểm | Thêm `keywords` hoặc `paths` trong routing.json |
| `ambiguous` | Hai điểm cao nhất khác nhau ít hơn `margin` | Làm ranh giới kích hoạt khác biệt |
| `blocked` với `permission denied` | Skill hoặc dependency cần nhiều quyền hơn | Cho phép nó hoặc chọn route khác |
| `unsupported YAML syntax` | Tag, alias, giá trị nhiều dòng hoặc flow | Dùng scalar thuần hoặc có nháy kép |
| `integrity mismatch` | Digest bundle khác digest kỳ vọng | Chạy `inspect`, so sánh `source_digest` |
| `modified installation` | File được theo dõi thay đổi từ khi cài | Chuyển chỉnh sửa vào bundle nguồn |
| Skill không khả dụng sau cài đặt | Host chưa quét lại catalog | Bắt đầu phiên mới hoặc quét lại, rồi thử lại |
| Mô hình không bao giờ chọn skill | Mô tả mơ hồ hoặc ngân sách cắt nó | Kiểm tra log khám phá và kích thước catalog |

## Writing rules
type: tips
from: phases/13-tools-and-protocols/24-skill-discovery-and-progressive-disclosure/docs/en.md, phases/13-tools-and-protocols/25-skill-invocation-and-routing/docs/en.md, phases/13-tools-and-protocols/22-skills-and-agent-sdks/docs/en.md

- `name` phải khớp thư mục cha.
- Mô tả: một mệnh đề cho khả năng, một cho ranh giới kích hoạt.
- Thêm ranh giới phủ định khi hai skill dùng chung từ. Kiểm thử các trường hợp gần khớp.
- Lọc theo điều kiện đủ trước. Rồi xếp hạng. Không chọn khi không điểm nào đủ mạnh.
- Không nội suy đối số thô vào lệnh shell.
- Nêu tên skill dependency và phương án dự phòng. Dừng khi nó không khả dụng.

## Questions
type: qa
from: phases/13-tools-and-protocols/22-skills-and-agent-sdks/docs/en.md, phases/13-tools-and-protocols/25-skill-invocation-and-routing/docs/en.md, projects/skill-router/README.md, projects/skill-installer/README.md

- **Skill hay hook?** Hook khi mọi sự kiện phải chạy. Skill cho phán đoán của mô hình.
- **Skill hay công cụ MCP?** Công cụ cho khả năng bên ngoài có kiểu. Skill cho quy trình.
- **Tên tường minh có bỏ qua chính sách không?** Không. Nó vẫn đi qua mọi cổng.
- **Router có chạy skill không?** Không. Nó chỉ phát kế hoạch và giải thích.
- **Cài đặt thành công có chứng minh kích hoạt không?** Không. Agent phải khám phá nó.
