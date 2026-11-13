# Evidence: cheatsheets/sandbox-policy.md

Abbreviations. L = phases/19-capstone-projects/26-sandbox-runner-denylist. SL = projects/sandbox-ladder. M = manuals/docker-sandboxes-101/sections. S31 = M/3-1-sbx-diagnose-and-the-microvm-boundary.md. S33 = M/3-3-sbx-policy-init-allow-deny-and-check-network.md. S34 = M/3-4-sbx-policy-log-and-the-proxy.md. S35 = M/3-5-sbx-secret-set-import-and-set-custom.md. S55 = M/5-5-permissions-safety-and-hooks.md. S72 = M/7-2-org-policies-profiles-and-the-audit-log.md.

## Front matter
- id, title, sources: cheatsheets/topics.yaml:1586-1592

## The profile ladder (comparison)
- Chi phí 1, 2, 3, 5: SL/solution/stage2.rs:9, 16, 23, 30
- Kiểm soát hệ thống file không, có, có, có: SL/solution/stage2.rs:6, 13, 20, 27
- Từ chối mạng không, không, có, có: SL/solution/stage2.rs:7, 14, 21, 28
- Kernel riêng không, không, không, có: SL/solution/stage2.rs:8, 15, 22, 29
- còn lại shared-host-kernel khi không có kernel, network-not-denied khi không có network: SL/solution/stage4.rs:10-15

## Run it (command-table)
- cli.py untrusted=true,secrets=true,network=true,host_kernel=false --budget 3: SL/README.md:30, đổi đường dẫn tham chiếu SL/README.md:33
- --docker-image xem trước: SL/README.md:37, SL/solution/cli.py:41,71-76
- --execute chạy các phép thăm dò trên một image cục bộ: SL/README.md:37, SL/solution/cli.py:77-94
- --stage 1 --path learning-artifacts/sandbox-ladder: SL/README.md:15
- --all --solution --strict: SL/README.md:40
- python3 code/main.py: L/docs/en.md:89
- python3 -m pytest code/tests/ -v: L/docs/en.md:90

## Planner steps (flow)
- các cặp key=boolean, Conflict khi lặp lại, Invalid khi khóa chưa biết: SL/solution/stage1.rs:10-28
- untrusted hoặc secrets cần filesystem, network cần từ chối mạng: SL/solution/stage2.rs:34-36, SL/README.md:5
- host_kernel cần kernel: SL/solution/stage2.rs:37, SL/README.md:5
- chi phí tối đa ngân sách, chi phí thấp nhất, rồi tên: SL/solution/stage3.rs:2-8
- plan in profile và các phần còn lại: SL/solution/stage4.rs:6-17
- schema_version 1, runtime_verified False: SL/solution/cli.py:65-70

## Planner output for the sample (annotated-code)
- profile=... mode=policy-simulation os_isolation=false: SL/solution/stage4.rs:6-8
- residual=shared-host-kernel: SL/solution/stage4.rs:10-11. container-fixture có kernel false: SL/solution/stage2.rs:19-24
- verify=runtime-configuration-and-escape-tests: SL/solution/stage4.rs:16
- "mode": "policy_simulation", "runtime_verified": False: SL/solution/cli.py:68-69
- container-fixture được chọn cho mẫu tại ngân sách 3: suy ra từ SL/solution/stage2.rs:34-37 và stage3.rs:5-6 (không chạy, cli.py biên dịch vào một thư mục tạm)

## The Docker probe command (annotated-code)
- docker run --rm --pull=never --network none --read-only --cap-drop ALL --security-opt no-new-privileges --pids-limit 32 --memory 64m --cpus 0.5 --user 65534:65534 image sh -c: SL/solution/cli.py:10-32
- chỉ image cục bộ: SL/README.md:37
- các phép thăm dò root_write và default_route: SL/solution/cli.py:33, SL/README.md:37

## Lesson runner checks (architecture)
- Sandbox.run argv, shell=False: L/code/main.py:262-269
- _check_executable_denylist: L/code/main.py:156-164
- _check_argv_interpreter, -c, -e, --eval: L/code/main.py:75-82,167-180
- _check_shell_metachars: L/code/main.py:84,183-193
- _check_path_jail realpath dưới root: L/code/main.py:215-236
- subprocess.run, danh sách cho phép env, timeout: L/code/main.py:304-321
- Các trường SandboxResult: L/code/main.py:96-108
- thứ tự các kiểm tra: L/code/main.py:273-293

## Lesson defaults (defaults)
- max_output_bytes 64 * 1024, dấu cắt ngắn: L/code/main.py:86,88,133
- timeout_seconds 30.0, demo 2.0: L/code/main.py:87,134,438
- DENIED_EXIT_CODE -100: L/code/main.py:24
- TIMED_OUT_EXIT_CODE -101: L/code/main.py:25
- env_allowlist: L/code/main.py:139,304-308
- shell False: L/code/main.py:266,183-185
- --budget 3: SL/solution/cli.py:40

## sbx network policy tasks (task-table)
- sbx policy init balanced: S33:11,129
- sbx policy ls --wide --json: S33:129
- sbx policy allow network --sandbox ... example.com: S34:64
- --deny-network trên create hoặc run: S33:82
- sbx policy check network --sandbox NAME host:port --json: S33:132
- sbx policy log, --json: S34:70
- sbx policy rm network --sandbox --id --force: S33:86
- sbx policy ls --source org: S72:45, S33:82

## How sbx decides (concepts)
- từ chối thắng: S33:84
- deny_kind implicit và explicit: S33:118
- check network, cổng 443, không phải method hoặc path, thoát 1: S33:92
- forward-bypass, không kiểm tra, không chèn thông tin xác thực: S34:66,135
- proxy-managed, sbx-cs-<rand>: S35:48
- SSH agent forwarding mặc định bật: S35:80
- quản trị, chỉ org allow cấp quyền, local deny áp dụng: S72:15
- hypervisor là ranh giới: S31:72

## Safety modes for unmatched calls (comparison)
- nhãn safe, ask, allow, allow, allow: S55:63-66
- nhãn destructive, ask, ask, deny, allow: S55:63-66
- nhãn unknown, ask, ask, deny, allow: S55:63-66

## Refusals and fixes (troubleshooting)
- is on the denylist: L/code/main.py:162-163, DEFAULT_DENYLIST L/code/main.py:27
- use a script file instead of -c/-e: L/code/main.py:176-179
- set shell=True to opt in: L/code/main.py:189-192
- resolves outside project root: L/code/main.py:231-235, symlink L/code/main.py:220-224
- lỗi Limit, kernel cần chi phí 5: SL/solution/stage3.rs:8, SL/solution/main.rs:13, SL/solution/stage2.rs:25-30
- Docker probe cannot establish independent guest kernel: SL/solution/cli.py:72-75
- conflicts with existing allow rule, rm trước: S33:86
- 403 Forbidden, 90 byte, phê duyệt, không phải lỗi mạng: S34:47-48,64,106,136

## Q&A (qa)
- network=true nghĩa là yêu cầu từ chối: SL/README.md:5
- ngân sách 4 với tất cả nhu cầu cho Limit, chi phí microvm 5: SL/solution/main.rs:12-13, SL/solution/stage2.rs:25-30
- Phép thăm dò Docker chỉ kiểm thử ghi root và route mặc định: SL/README.md:37, SL/solution/cli.py:93
- sandbox bài học không phải một ranh giới OS: L/docs/en.md:30,81
- các quyền phía client: S55:13,121

## Tips (tips)
- --safety restricted: S55:118
- các lệnh phá hủy trong deny: S55:119
- sbx secret set, không bao giờ -e KEY: S35:91
- ssh.agentForwardingEnabled: S35:94
- cho phép host cho qua bất kỳ body nào, quy tắc HTTP kit: S34:138
- các lớp production: L/docs/en.md:83
