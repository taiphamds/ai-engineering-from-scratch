# Evidence: cheatsheets/docker-sandboxes.md

Abbreviations: S = manuals/docker-sandboxes-101/sections, C = manuals/docker-sandboxes-101/capture, O = manuals/docker-sandboxes-101/capture/out.

## Front matter
- ghim sbx 0.47.0, docker-agent 1.149.0: manual.json dòng 9-15

## What runs where (architecture, 8 nodes, 7 edges)
- CLI sbx nói chuyện với sandboxd qua một socket: S/1-1-sbx-and-docker-agent.md:13, O/02-daemon-status.txt:3
- sandboxd.sock, daemon.log: O/02-daemon-status.txt:3-4, S/2-4-sandboxd-diagnose-and-reset.md:21-22
- Kho bí mật, macOS Keychain: S/1-1-sbx-and-docker-agent.md:15, S/3-5-sbx-secret-set-import-and-set-custom.md:13
- microVM với kernel riêng và Docker Engine riêng tư: S/1-1-sbx-and-docker-agent.md:11, S/r-8-glossary-and-index-of-figures.md:48 (chỉ khái niệm)
- người dùng agent uid 1000: S/2-2-sbx-exec-cp-and-ports.md:11
- forward proxy gateway.docker.internal:3128 thông qua HTTPS_PROXY: S/3-4-sbx-policy-log-and-the-proxy.md:19,33
- proxy thay khóa sau khi yêu cầu rời VM: S/1-1-sbx-and-docker-agent.md:15
- workspace virtiofs tại cùng đường dẫn tuyệt đối: S/2-1-sbx-run-create-stop-and-rm.md:11
- các host được phép theo các quy tắc chính sách: S/3-4-sbx-policy-log-and-the-proxy.md:33 (cả hai đường đều thực thi các chính sách)

## One request leaves the sandbox (flow, 7)
- 1 sbx create kéo template và khởi động microVM: S/2-1-sbx-run-create-stop-and-rm.md:19-31
- 2 agent gửi yêu cầu đến forward proxy: S/3-4-sbx-policy-log-and-the-proxy.md:19, S/3-4-sbx-policy-log-and-the-proxy.md:33
- 3 deny thắng, không có allow khớp là một deny ngầm định: S/3-3-sbx-policy-init-allow-deny-and-check-network.md:84, S/3-3-sbx-policy-init-allow-deny-and-check-network.md:118
- 4 bị chặn đưa ra 403 bên trong TLS với nội dung phê duyệt: S/3-4-sbx-policy-log-and-the-proxy.md:47-64
- 5 host được phép tạo đường hầm dưới dạng forward-bypass: S/3-4-sbx-policy-log-and-the-proxy.md:64-66
- 6 bí mật đã ràng buộc, proxy thay giá trị giữ chỗ: S/3-5-sbx-secret-set-import-and-set-custom.md:74
- 7 policy log đưa ra một hàng mỗi host với kiểu proxy và quy tắc: S/3-4-sbx-policy-log-and-the-proxy.md:70, S/3-4-sbx-policy-log-and-the-proxy.md:104

## Sandbox lifecycle (task-table, 7)
- create shell <path> --name: O/04-create.txt:1
- run --name gắn lại: O/04-create.txt:16, S/2-1-sbx-run-create-stop-and-rm.md:58
- exec -u root sh -c: O/07-template-save.txt:1
- cp máy chủ đến SANDBOX:PATH: O/06-cp.txt:1
- ports --publish 18081:8080: O/05-ports.txt:1
- stop giữ trạng thái: O/04-stop.txt:1-2
- prune --force: O/04-prune.txt:5

## Secrets, MCP and health (task-table, 7)
- secret set-custom --host --env --value: O/10-set-custom.txt:1
- secret import --dry-run: O/10-import-dry-run.txt:1
- mcp add --url: O/11-mcp-add.txt:1
- mcp load --sandbox: O/11-load.txt:1
- diagnose (13 phép kiểm tra): O/02-diagnose.txt:1, S/3-1-sbx-diagnose-and-the-microvm-boundary.md:9 (13 phép kiểm tra, không có trong from; số đếm cũng có trong O/02-diagnose.txt "13 passed")
- template save --output tar: O/07-template-save.txt:14
- docker-agent run --sandbox --exec: O/27-sandbox-run.txt:1

## Clone mode round trip (annotated-code, 6 lines)
- create --clone shell --name: O/08-clone-create.txt:1. nguồn ro tại /run/sandbox/source: O/08-clone-create.txt:17
- agent commit trong clone: S/3-2-clone-and-run-sandbox-source.md:39, O/08-clone-commit.txt (thông qua S/3-2)
- git -C remote -v hiển thị sandbox-<name>: O/08-clone-host.txt:1
- git -C fetch sandbox-<name>: O/08-clone-host.txt:25, S/3-2-clone-and-run-sandbox-source.md:58-60
- rm --force loại bỏ VM, trạng thái, các bí mật theo phạm vi: O/08-clone-rm.txt:1, S/2-1-sbx-run-create-stop-and-rm.md:125

## Debug a blocked host (annotated-code, 9 lines)
- policy init balanced một lần: O/03-policy-init.txt:1
- create shell --name m101-policy, không mount: O/09-create.txt:1
- exec curl, Approval required: O/09-blocked-by-rule.txt:1 (lệnh), dòng Approval trong O/09-blocked.txt:12
- policy log: O/09-policy-log.txt:1,4 (forward, deny mặc định)
- policy allow network --sandbox: O/09-allow.txt:1-2
- policy check network --sandbox --verbose --json: C/run.py:854

## What the agent sees inside (command-table, 7)
- HTTPS_PROXY: O/04-env.txt (các dòng proxy), S/3-4-sbx-policy-log-and-the-proxy.md:19
- ANTHROPIC_API_KEY=proxy-managed: O/10-env-sentinel.txt:2
- M101_RECV_KEY=sbx-cs-<rand>: O/10-env-sentinel.txt:4
- SSH_AUTH_SOCK=/run/ssh-agent.sock, bật theo mặc định: O/04-env.txt, S/3-5-sbx-secret-set-import-and-set-custom.md:80
- forward-bypass, không kiểm tra: S/3-4-sbx-policy-log-and-the-proxy.md:66,135
- transparent, không chèn: S/3-4-sbx-policy-log-and-the-proxy.md:135
- deny_kind explicit so với implicit: S/3-3-sbx-policy-init-allow-deny-and-check-network.md:110,118

## Defaults (8)
- --name <agent>-<workdir>: S/r-1-sbx-commands.md:21
- -m, --memory 50% bộ nhớ máy chủ, 512 MiB đến 32 GiB: S/r-1-sbx-commands.md:21
- --pull always: S/r-1-sbx-commands.md:21
- --skills readonly: S/r-1-sbx-commands.md:21
- secret set --refresh 55m: S/r-1-sbx-commands.md:63
- ssh.agentForwardingEnabled true: S/r-3-settings-keys-environment-variables-and-paths.md:35
- sandbox.disk.dockerVolume 10g: S/r-3-settings-keys-environment-variables-and-paths.md:33
- kit.allowedSources ["docker.io/"]: S/r-3-settings-keys-environment-variables-and-paths.md:17

## Key concepts (6)
- Sandbox, một microVM với kernel riêng của nó: S/r-8-glossary-and-index-of-figures.md:48
- Chế độ clone, --clone: S/r-8-glossary-and-index-of-figures.md:20
- Cấu hình sẵn, allow-all, balanced hoặc deny-all: S/r-8-glossary-and-index-of-figures.md:42
- Phạm vi chính sách, toàn cục hoặc một sandbox: S/r-8-glossary-and-index-of-figures.md:41
- Deny thắng: S/3-3-sbx-policy-init-allow-deny-and-check-network.md:84
- Sentinel, giá trị giữ chỗ thay cho một bí mật: S/r-8-glossary-and-index-of-figures.md:51

## Troubleshooting (6)
- Approval required, không có quy tắc allow: O/09-blocked.txt:12, S/3-4-sbx-policy-log-and-the-proxy.md:106
- ::1 thoát với mã 7, tcp4 mặc định, công bố /tcp: O/05-ports-curl.txt:5-8, S/2-2-sbx-exec-cp-and-ports.md:72,115
- sao chép giữa các sandbox: O/06-cp.txt:16, S/2-2-sbx-exec-cp-and-ports.md:63
- deny xung đột với allow, rm trước: O/09-deny-conflict.txt:2, S/3-3-sbx-policy-init-allow-deny-and-check-network.md:86, O/09-rm-allow.txt:1
- không có khóa từ ~/.zshrc, môi trường máy chủ không được đọc kể từ v0.35.0: S/3-5-sbx-secret-set-import-and-set-custom.md:5,91
- lỗi ensure daemon, daemon status, daemon.log: S/2-4-sandboxd-diagnose-and-reset.md:5,100

## Q&A (4)
- không có Docker Desktop, sbx login, docker ps: S/1-1-sbx-and-docker-agent.md:11,13,126
- stop so với rm: S/2-1-sbx-run-create-stop-and-rm.md:110,125
- allow host cho qua bất kỳ yêu cầu nào, gist: S/3-4-sbx-policy-log-and-the-proxy.md:112
- agent thấy proxy-managed, proxy thêm khóa sau VM: S/1-1-sbx-and-docker-agent.md:15

## Tips (5)
- đặt khi tạo, gắn lại bỏ qua: S/2-1-sbx-run-create-stop-and-rm.md:94,182
- prune --dry-run trước: S/2-1-sbx-run-create-stop-and-rm.md:183
- các quy tắc hẹp với --sandbox: S/3-3-sbx-policy-init-allow-deny-and-check-network.md:130
- secret set, không bao giờ -e KEY: S/3-5-sbx-secret-set-import-and-set-custom.md:91
- ràng buộc bí mật tùy chỉnh với các host chính xác: S/3-5-sbx-secret-set-import-and-set-custom.md:93
