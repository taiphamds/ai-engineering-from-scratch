---
id: sandbox-policy
title: Sandbox Policy Ladder
code: SB
subtitle: Chọn profile cô lập ít tốn kém nhất, từ chối các lần gọi không hợp lệ trong một runner, và đặt chính sách mạng, bí mật và an toàn sbx.
hue: 352
sources: phases/19-capstone-projects/26-sandbox-runner-denylist, projects/sandbox-ladder, manuals/docker-sandboxes-101
source_hash: b7be4aa7c12832ae
---

## The profile ladder
type: comparison
span: 2
from: projects/sandbox-ladder/solution/stage2.rs, projects/sandbox-ladder/solution/stage4.rs

| Yếu tố | process-fixture | filesystem-fixture | container-fixture | microvm-fixture |
|---|---|---|---|---|
| Chi phí | 1 | 2 | 3 | 5 |
| Kiểm soát hệ thống file | không | có | có | có |
| Từ chối mạng | không | không | có | có |
| Kernel riêng | không | không | không | có |
| Còn lại | `shared-host-kernel`, `network-not-denied` | `shared-host-kernel`, `network-not-denied` | `shared-host-kernel` | không có |

## Run it
type: command-table
span: 2
from: projects/sandbox-ladder/README.md, projects/sandbox-ladder/solution/cli.py, phases/19-capstone-projects/26-sandbox-runner-denylist/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `python3 projects/sandbox-ladder/solution/cli.py untrusted=true,secrets=true,network=true,host_kernel=false --budget 3` | Mô phỏng chính sách, đầu ra JSON |
| `... --docker-image <image>` | Thêm một bản xem trước `docker run` |
| `... --docker-image <image> --execute` | Chạy hai phép thăm dò trên một image cục bộ |
| `python3 scripts/project_test.py sandbox-ladder --stage 1 --path learning-artifacts/sandbox-ladder` | Chấm giai đoạn 1 phiên bản của bạn |
| `python3 scripts/project_test.py sandbox-ladder --all --solution --strict` | Chấm tham chiếu |
| `python3 code/main.py` | Demo bài học, bộ cho phép và từ chối |
| `python3 -m pytest code/tests/ -v` | Các kiểm thử bài học |

## Planner steps
type: flow
from: projects/sandbox-ladder/solution/stage1.rs, projects/sandbox-ladder/solution/stage2.rs, projects/sandbox-ladder/solution/stage3.rs, projects/sandbox-ladder/solution/stage4.rs, projects/sandbox-ladder/solution/cli.py, projects/sandbox-ladder/README.md

1. **needs**: phân tích các cặp `key=true` và `key=false`. Một khóa lặp lại hoặc chưa biết thất bại.
2. **satisfies**: untrusted hoặc secrets cần filesystem. `network=true` cần từ chối mạng.
3. **satisfies**: `host_kernel=true` cần một kernel riêng.
4. **select**: giữ các profile với chi phí tối đa bằng ngân sách, rồi lấy chi phí thấp nhất.
5. **plan**: in profile và mỗi rủi ro còn lại nó để lại.
6. **cli.py**: bọc nó thành JSON `schema_version: 1` với `runtime_verified` false.

## Planner output for the sample
type: annotated-code
lang: text
from: projects/sandbox-ladder/solution/stage4.rs, projects/sandbox-ladder/solution/cli.py

```text
profile=container-fixture mode=policy-simulation os_isolation=false
residual=shared-host-kernel  # no separate kernel
verify=runtime-configuration-and-escape-tests  # always printed
# JSON wrapper keys from cli.py
"mode": "policy_simulation", "runtime_verified": false
```

## The Docker probe command
type: annotated-code
lang: bash
from: projects/sandbox-ladder/solution/cli.py, projects/sandbox-ladder/README.md

```bash
docker run --rm --pull=never \  # local image only
  --network none --read-only \  # no route, read-only root
  --cap-drop ALL --security-opt no-new-privileges \
  --pids-limit 32 --memory 64m --cpus 0.5 \
  --user 65534:65534 <image> sh -c '<probes>'  # root_write, default_route
```

## Lesson runner checks
type: architecture
from: phases/19-capstone-projects/26-sandbox-runner-denylist/code/main.py, phases/19-capstone-projects/26-sandbox-runner-denylist/docs/en.md

```arch
node | call | 1,1 | Sandbox.run() | argv, shell=False | client
node | deny | 2,1 | _check_executable_denylist | basename on denylist | process
node | interp | 3,1 | _check_argv_interpreter | -c, -e, --eval | process
node | meta | 4,1 | _check_shell_metachars | shell metachars, shell off | process
node | jail | 4,2 | _check_path_jail | realpath under root | process
node | proc | 3,2 | subprocess.run | env allowlist, timeout | process
node | res | 2,2 | SandboxResult | denied, timed_out, truncated | store
edge | call | deny |
edge | deny | interp |
edge | interp | meta |
edge | meta | jail |
edge | jail | proc | all pass
edge | proc | res | capture
```

## Lesson defaults
type: defaults
from: phases/19-capstone-projects/26-sandbox-runner-denylist/code/main.py, projects/sandbox-ladder/solution/cli.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `max_output_bytes` | `64 * 1024` | Sau đó dấu cắt ngắn |
| `timeout_seconds` | 30.0 | Demo sử dụng 2.0 |
| `DENIED_EXIT_CODE` | -100 | Bất kỳ lần từ chối nào |
| `TIMED_OUT_EXIT_CODE` | -101 | Timeout thời gian thực |
| `env_allowlist` | `("PATH", "HOME", "LANG", "LC_ALL", "TERM")` | Tất cả các biến khác bị loại bỏ |
| `shell` | `False` | Các siêu ký tự bị từ chối khi tắt |
| `--budget` | 3 | Trần chi phí bộ lập kế hoạch |

## sbx network policy tasks
type: task-table
span: 2
from: manuals/docker-sandboxes-101/sections/3-3-sbx-policy-init-allow-deny-and-check-network.md, manuals/docker-sandboxes-101/sections/3-4-sbx-policy-log-and-the-proxy.md, manuals/docker-sandboxes-101/sections/7-2-org-policies-profiles-and-the-audit-log.md

| Tác vụ | Mã |
|---|---|
| Đặt preset toàn cục một lần | `sbx policy init balanced` |
| Liệt kê các quy tắc với các id của chúng | `sbx policy ls --wide --json` |
| Cho phép một host cho một sandbox | `sbx policy allow network --sandbox <name> example.com` |
| Từ chối một host khi tạo | `--deny-network <host>` trên `create` hoặc `run` |
| Dự đoán một quyết định | `sbx policy check network --sandbox <name> <host:port> --json` |
| Đọc proxy đã quyết định gì | `sbx policy log` với `--json` |
| Loại bỏ một quy tắc cho phép | `sbx policy rm network --sandbox <name> --id <uuid> --force` |
| Tìm các quy tắc tổ chức | `sbx policy ls --source org` |

## How sbx decides
type: concepts
from: manuals/docker-sandboxes-101/sections/3-3-sbx-policy-init-allow-deny-and-check-network.md, manuals/docker-sandboxes-101/sections/3-4-sbx-policy-log-and-the-proxy.md, manuals/docker-sandboxes-101/sections/3-5-sbx-secret-set-import-and-set-custom.md, manuals/docker-sandboxes-101/sections/7-2-org-policies-profiles-and-the-audit-log.md, manuals/docker-sandboxes-101/sections/3-1-sbx-diagnose-and-the-microvm-boundary.md

- **Từ chối thắng**: một từ chối thắng một cho phép cho cùng hostname hoặc CIDR.
- **deny_kind**: `implicit` nghĩa là không có quy tắc khớp. `explicit` nêu tên quy tắc.
- **check network**: chỉ host và cổng, mặc định cổng 443. Nó thoát 1 khi từ chối.
- **forward-bypass**: một tunnel không kiểm tra và không chèn thông tin xác thực.
- **Các bí mật**: agent thấy `proxy-managed` hoặc `sbx-cs-<rand>`, không bao giờ giá trị.
- **SSH agent**: forwarding mặc định bật. Các khóa ở lại trên host.
- **Quản trị**: chỉ các quy tắc cho phép của tổ chức cấp quyền. Các quy tắc từ chối cục bộ vẫn áp dụng.
- **Ranh giới**: hypervisor, không phải phân tách đặc quyền trong VM.

## Safety modes for unmatched calls
type: comparison
from: manuals/docker-sandboxes-101/sections/5-5-permissions-safety-and-hooks.md

| Yếu tố | `strict` | `balanced` | `restricted` | `autonomous` |
|---|---|---|---|---|
| Nhãn `safe` | ask | allow | allow | allow |
| Nhãn `destructive` | ask | ask | deny | allow |
| Nhãn `unknown` | ask | ask | deny | allow |

## Refusals and fixes
type: troubleshooting
from: phases/19-capstone-projects/26-sandbox-runner-denylist/code/main.py, projects/sandbox-ladder/solution/cli.py, projects/sandbox-ladder/solution/stage3.rs, projects/sandbox-ladder/solution/main.rs, manuals/docker-sandboxes-101/sections/3-3-sbx-policy-init-allow-deny-and-check-network.md, manuals/docker-sandboxes-101/sections/3-4-sbx-policy-log-and-the-proxy.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `is on the denylist` | Basename của argv[0] nằm trong `DEFAULT_DENYLIST` | Sử dụng một công cụ khác hoặc thay đổi `denylist` |
| `use a script file instead of -c/-e` | Trình thông dịch với một cờ mã inline | Ghi mã vào một file script |
| `set shell=True to opt in` | Siêu ký tự trong argv khi shell tắt | Tách lệnh thành argv |
| `resolves outside project root` | `../`, một đường dẫn tuyệt đối hoặc một symlink ra ngoài | Giữ các đường dẫn dưới `project_root` |
| Lỗi `Limit` từ bộ lập kế hoạch | Không có profile đủ trong ngân sách | Tăng `--budget`. Một kernel cần 5 |
| `Docker probe cannot establish independent guest kernel` | `--docker-image` với `host_kernel=true` | Chỉ sử dụng mô phỏng chính sách |
| `conflicts with existing allow rule` | Từ chối trên một cho phép trong một phạm vi | `sbx policy rm network` trước |
| `403 Forbidden`, body 90 byte | Không quy tắc nào khớp, yêu cầu phê duyệt | Thêm một quy tắc cho phép. Nó không phải lỗi mạng |

## Q&A
type: qa
from: projects/sandbox-ladder/solution/main.rs, projects/sandbox-ladder/solution/stage2.rs, projects/sandbox-ladder/README.md, projects/sandbox-ladder/solution/cli.py, phases/19-capstone-projects/26-sandbox-runner-denylist/docs/en.md, manuals/docker-sandboxes-101/sections/5-5-permissions-safety-and-hooks.md

- **`network=true` có cấp mạng không?** Không. Nó nghĩa là yêu cầu từ chối mạng.
- **Tất cả bốn nhu cầu tại ngân sách 4?** `Limit`. Chỉ `microvm-fixture` có một kernel, tại chi phí 5.
- **Phép thăm dò Docker có chứng minh một microVM không?** Không. Nó chỉ kiểm thử ghi root và route mặc định.
- **Sandbox bài học có phải một ranh giới OS không?** Không. Nó không sử dụng namespace, cgroup hoặc seccomp.
- **Các quyền agent có phải một ranh giới không?** Không. Chúng chạy phía client. Sử dụng một sandbox để cô lập.

## Tips
type: tips
from: phases/19-capstone-projects/26-sandbox-runner-denylist/docs/en.md, manuals/docker-sandboxes-101/sections/5-5-permissions-safety-and-hooks.md, manuals/docker-sandboxes-101/sections/3-5-sbx-secret-set-import-and-set-custom.md, manuals/docker-sandboxes-101/sections/3-4-sbx-policy-log-and-the-proxy.md

- Chạy các agent không giám sát với `--safety restricted`.
- Đặt các lệnh phá hủy trong `deny`. Không chế độ hoặc cho phép hook nào ghi đè nó.
- Lưu các khóa với `sbx secret set`, không bao giờ với `-e KEY`.
- Tắt `ssh.agentForwardingEnabled` cho một agent bạn sẽ không cho ký.
- Một cho phép host cho qua bất kỳ body nào. Thu hẹp một API với một quy tắc HTTP kit.
- Trong production, thêm một container hoặc microVM, bỏ các capability, mount root chỉ đọc.
