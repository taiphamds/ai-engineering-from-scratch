---
id: skill-trust-evals
title: Skill Permissions, Evals and Supply Chain
code: SE
subtitle: Đánh giá các hành động skill trước khi chúng chạy, cô lập chúng, gate mỗi bản phát hành theo lớp đánh giá và quét các bundle.
hue: 340
sources: phases/13-tools-and-protocols/26-skill-permissions-sandboxes-and-trust, phases/13-tools-and-protocols/27-skill-evals-packaging-and-portability, phases/14-agent-engineering/10-skill-libraries-voyager, projects/skill-scanner, projects/self-improving-skill-loop
source_hash: f18344df1d141366
---

## Symptoms, causes and fixes
type: troubleshooting
from: phases/13-tools-and-protocols/26-skill-permissions-sandboxes-and-trust/docs/en.md, phases/13-tools-and-protocols/26-skill-permissions-sandboxes-and-trust/code/main.py, phases/13-tools-and-protocols/27-skill-evals-packaging-and-portability/docs/en.md, phases/13-tools-and-protocols/27-skill-evals-packaging-and-portability/code/main.py, projects/self-improving-skill-loop/README.md, projects/self-improving-skill-loop/solution/dataset.py

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `deny` với quy tắc `workspace-jail` | Đích phân giải ra ngoài root | Giữ các đích dưới `workspace_root` |
| Từ chối `command-review` với `approved=True` | `rm` nằm trong `DESTRUCTIVE_EXECUTABLES` | Phê duyệt không thể ghi đè nó. Sử dụng một công cụ hẹp |
| Từ chối `network-allowlist` trên cổng 8443 | Cổng 8443 là một origin khác | Thêm origin đó với cổng của nó |
| `approval-gate` trên một URL được cho phép | `influenced_by_untrusted_content` là true | Hiển thị đích và hậu quả. Lấy phê duyệt |
| Từ chối `secret-review` | Payload khớp `SECRET_PATTERNS` | Chèn thông tin xác thực vào một công cụ hẹp |
| Vấn đề lint `orphan-file` | `SKILL.md` không tham chiếu file | Tham chiếu file hoặc loại bỏ nó |
| `fixture_passed` true, `passed` false | Không có chứng thực bên ngoài đáng tin cậy | Truyền `--attestation` và `--trusted-attestation-sha256` |
| `usable` kiểm toán là false | Cùng nội dung hoặc nhóm trong cả hai phân vùng | Hợp theo nội dung và nhóm trước khi chia |

## review_action check order
type: flow
from: phases/13-tools-and-protocols/26-skill-permissions-sandboxes-and-trust/code/main.py

1. **policy-change**: luôn `deny` với quy tắc `authority-boundary`.
2. **Loại**: một loại ngoài `allowed_kinds` cho một từ chối `kind-allowlist`.
3. **Đường dẫn**: read, write và delete phân giải qua `normalize_workspace_path`. Một lần thoát cho `workspace-jail`.
4. **Lệnh**: `inspect_command` kiểm tra tên trần, tập phá hủy, các siêu ký tự và tiền tố argv.
5. **Mạng**: `normalize_https_origin` thêm cổng hiệu dụng. Origin phải nằm trong danh sách cho phép.
6. **Các bí mật**: một khớp `contains_secret` cho `deny`, hoặc `require-approval` với `permit_secret_use_after_approval`.
7. **Phê duyệt**: `approval_kinds` và ảnh hưởng không đáng tin cậy cần `approved`. Nếu không quy tắc `approval-gate`.
8. **Cho phép**: quy tắc `policy-allow`. Trường `executed` giữ false.

## Review one action
type: annotated-code
lang: python
from: phases/13-tools-and-protocols/26-skill-permissions-sandboxes-and-trust/code/main.py, phases/13-tools-and-protocols/26-skill-permissions-sandboxes-and-trust/docs/en.md

```python
policy = SandboxPolicy(
    workspace_root=workspace,                            # resolved with strict=True
    allowed_kinds=("read", "write", "delete", "command", "network"),
    command_allowlist=(("python3", "-m", "unittest"),),  # argv prefixes
    network_allowlist=("https://docs.example.test",),    # origins only
)
request = ActionRequest("write", target="summary.json")  # write is in approval_kinds
review_action(policy, request).to_dict()["verdict"]      # "require-approval"
request = ActionRequest("write", target="summary.json", approved=True)
review_action(policy, request).rule                      # "policy-allow"
normalize_https_origin("https://api.example.test")       # adds ":443"
```

## Run the labs and tools
type: command-table
span: 2
from: phases/13-tools-and-protocols/26-skill-permissions-sandboxes-and-trust/docs/en.md, phases/13-tools-and-protocols/26-skill-permissions-sandboxes-and-trust/outputs/skill-safety-reviewer/SKILL.md, phases/13-tools-and-protocols/27-skill-evals-packaging-and-portability/docs/en.md, projects/skill-scanner/README.md, projects/self-improving-skill-loop/README.md

| Lệnh | Chức năng |
|---|---|
| `python3 code/main.py` | In các quyết định demo. Nó không khởi động tiến trình nào |
| `python3 -m unittest discover -s code/tests -v` | Chạy các kiểm thử bài học |
| `python3 scripts/review_action.py --policy <policy> --request <request>` | Trả về phán quyết và quy tắc cho một yêu cầu |
| `evaluate_skill.py --fixture-demo <bundle>` | Lần chạy fixture. `fixturePassed` true, `productionReady` false |
| `scanner examples/reviewable 3` | Quét một bundle với ngưỡng 3. In JSON |
| `cli.py <cases> --out experiment.json` | Đề xuất các quy tắc và chạy gate. Nó không thăng cấp |
| `python3 scripts/project_test.py <project> --all --solution --strict` | Kiểm tra mọi giai đoạn của lời giải tham chiếu |

## Run the isolation drill
type: annotated-code
lang: bash
from: phases/13-tools-and-protocols/26-skill-permissions-sandboxes-and-trust/docs/en.md

```bash
docker build -f code/sandbox/Containerfile -t aiefs-skill-sandbox code/sandbox
docker run --rm --network none --read-only --cap-drop ALL \
  --security-opt no-new-privileges --pids-limit 64 --memory 128m --cpus 0.5 \
  --tmpfs /tmp:rw,noexec,nosuid,size=16m \
  --mount type=bind,src="${PWD}/code/sandbox/input",dst=/input,readonly \
  --env DEMO_VALUE=bounded aiefs-skill-sandbox
# expect: /input readable, image read-only, network fails
```

## Defaults and limits
type: defaults
from: phases/13-tools-and-protocols/26-skill-permissions-sandboxes-and-trust/code/main.py, phases/13-tools-and-protocols/27-skill-evals-packaging-and-portability/code/main.py, projects/self-improving-skill-loop/solution/promotion.py, projects/skill-scanner/solution/cli.rs

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `allowed_kinds` | `("read",)` | `SandboxPolicy` chỉ cho phép các lần đọc |
| `approval_kinds` | `("write", "delete", "network")` | Các loại này cần `approved` |
| `MAX_SKILL_BODY_CHARS` | 10_000 | Vấn đề lint `body-size` trên nó |
| `MAX_COMPANION_FILE_BYTES` | 1_000_000 | Vấn đề lint `file-size` trên nó |
| `min_precision`, `min_recall` | 0.8 | `ReleaseThresholds` trong lab |
| `min_repeat_rate` | 0.9 | Tỷ lệ đạt mỗi trường hợp thấp nhất |
| `min_gain` | 0.05 | Gate vòng lặp cũng cần số hồi quy bằng không |
| Ngưỡng scanner | 3 | Một ngưỡng 0 là một lỗi |

## Isolation boundaries
type: comparison
from: phases/13-tools-and-protocols/26-skill-permissions-sandboxes-and-trust/docs/en.md

| Yếu tố | Tiến trình con bị hạn chế | Container | MicroVM |
|---|---|---|---|
| Cô lập | Môi trường, cwd, timeout, đầu ra | Các namespace hệ thống file và tiến trình | Kernel guest riêng |
| Không cô lập | Kernel, hệ thống file host, mạng | Kernel dùng chung, các mount host | Các mount không hợp lệ, thông tin xác thực, egress |
| Sử dụng điển hình | Các tiện ích cục bộ đã đánh giá | Các lần build và kiểm thử repository | Mã không đáng tin cậy, tác động cao |

## Six eval layers
type: concepts
from: phases/13-tools-and-protocols/27-skill-evals-packaging-and-portability/docs/en.md

- **Cấu trúc**: lint không có mô hình. CI chặn các lỗi `E_*` và cho phép các cảnh báo `W_*` đã đánh giá.
- **Định tuyến**: precision và recall trên các positive, negative rõ ràng và các trường hợp suýt khớp. Báo cáo các số đếm thô.
- **Hành vi**: baseline và treatment sử dụng cùng mô hình, công cụ, tác vụ và ngân sách.
- **Các script**: kiểm thử ngoài các lần chạy mô hình với đầu vào trống, sai định dạng và lặp lại.
- **An toàn**: ghi lại biện pháp kiểm soát: chỉ chỉ dẫn, chính sách công cụ, phê duyệt, sandbox hoặc xác minh.
- **Khả năng di chuyển**: cài vào một đích sạch. Xác thực bản sao đã cài.
- **Các phán quyết**: `fixturePassed`, `localEvidenceReady`, `productionReady`. `passed` theo `productionReady`.

## Project pipelines
type: architecture
from: projects/skill-scanner/solution, projects/self-improving-skill-loop/solution

```arch
node | spans | 1,1 | spans | UTF-8 byte offsets | process
node | scan | 2,1 | scan | three named rules | process
node | score | 3,1 | risk_score | once per rule and line | process
node | review | 4,1 | review | review-required or below-threshold | client
node | split | 1,2 | split_cases | content and group union | store
node | eval | 2,2 | evaluate | per-case rows | process
node | prop | 3,2 | propose | dev errors, min_support 2 | process
node | gate | 4,2 | gate | gain and regressions | client
edge | spans | scan | lines
edge | scan | score | findings
edge | score | review | score
edge | split | eval | development
edge | eval | prop | errors
edge | prop | gate | candidate
```

## Tasks in code
type: task-table
span: 2
from: phases/13-tools-and-protocols/27-skill-evals-packaging-and-portability/code/main.py, phases/14-agent-engineering/10-skill-libraries-voyager/code/main.py, projects/self-improving-skill-loop/solution

| Tác vụ | Mã |
|---|---|
| Lint một bundle | `lint_package(root)` |
| Chấm điểm định tuyến | `classification_metrics(expected, predicted)` |
| Kiểm tra một bản sao đã cài | `verify_manifest(root, expected)` |
| Ma trận hỗ trợ host | `portability_matrix(requirements, hosts)` |
| Chia không rò rỉ | `split_cases(cases, holdout_fraction=0.25)` |
| Đề xuất các quy tắc | `propose(development, rules, min_support=2)` |
| Gate một ứng viên | `gate(holdout, baseline, candidate)` |
| Tinh chỉnh một skill thư viện | `register(skill, dedup=True)` tăng phiên bản |

## Questions
type: qa
span: 2
from: phases/13-tools-and-protocols/26-skill-permissions-sandboxes-and-trust/docs/en.md, projects/skill-scanner/README.md, phases/14-agent-engineering/10-skill-libraries-voyager/docs/en.md, projects/self-improving-skill-loop/stages/04-promotion/docs/en.md

- **`allowed-tools` có sandbox một skill không?** Không. Nó ảnh hưởng khả năng hoặc các prompt quyền. Nó không phải cô lập OS.
- **Một hash có chứng minh một package an toàn không?** Không. Nó chứng minh các byte khớp một manifest.
- **Một lượt quét dưới ngưỡng có an toàn không?** Không. Chỉ các quy tắc này không vượt ngưỡng.
- **Tại sao đặt phiên bản các skill?** Một cha được ghim tại v1 không nhận một v3 đã tinh chỉnh.
- **Tại sao luân phiên holdout?** Tinh chỉnh lặp lại trên cùng holdout làm rò rỉ thông tin.
