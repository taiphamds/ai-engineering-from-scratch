---
id: docker-sandboxes
title: Docker Sandboxes for Agents
code: DS
subtitle: Chạy một agent trong một microVM, kiểm soát mạng và các khóa của nó, lấy lại các commit của nó. sbx 0.47.0, docker-agent 1.149.0.
hue: 210
sources: manuals/docker-sandboxes-101
source_hash: 27c0ba82cd494898
---

## What runs where
type: architecture
from: manuals/docker-sandboxes-101/sections/1-1-sbx-and-docker-agent.md, manuals/docker-sandboxes-101/sections/2-2-sbx-exec-cp-and-ports.md, manuals/docker-sandboxes-101/sections/3-4-sbx-policy-log-and-the-proxy.md, manuals/docker-sandboxes-101/sections/3-5-sbx-secret-set-import-and-set-custom.md, manuals/docker-sandboxes-101/sections/2-4-sandboxd-diagnose-and-reset.md

```arch
node | cli | 1,1 | sbx CLI | host
node | daemon | 2,1 | sandboxd | sandboxd.sock, daemon.log
node | keys | 3,1 | Secret store | macOS Keychain
node | vm | 1,2 | Sandbox microVM | own kernel, private Docker Engine
node | agent | 2,2 | Agent | user agent, uid 1000
node | proxy | 3,2 | Forward proxy | gateway.docker.internal:3128
node | ws | 1,3 | Workspace | virtiofs, same absolute path
node | net | 3,3 | Allowed hosts | policy rules
edge | cli | daemon | socket
edge | daemon | vm | starts
edge | vm | agent | runs
edge | agent | proxy | HTTPS_PROXY
edge | keys | proxy | swap
edge | proxy | net | allowed
edge | vm | ws | mount
```

## One request leaves the sandbox
type: flow
from: manuals/docker-sandboxes-101/sections/2-1-sbx-run-create-stop-and-rm.md, manuals/docker-sandboxes-101/sections/3-3-sbx-policy-init-allow-deny-and-check-network.md, manuals/docker-sandboxes-101/sections/3-4-sbx-policy-log-and-the-proxy.md, manuals/docker-sandboxes-101/sections/3-5-sbx-secret-set-import-and-set-custom.md

1. **sbx create**: sandboxd kéo template và khởi động microVM.
2. **Agent**: gửi yêu cầu đến forward proxy trên máy chủ.
3. **Bộ cấp quyền**: một deny khớp thắng. Không có allow khớp là một deny ngầm định.
4. **Bị chặn**: proxy trả lời 403 bên trong TLS với "Approval required".
5. **Được phép**: proxy tạo đường hầm đến host dưới dạng `forward-bypass`.
6. **Bí mật đã ràng buộc**: proxy thay sentinel bằng giá trị được lưu.
7. **policy log**: một hàng mỗi host với kiểu proxy và quy tắc.

## Sandbox lifecycle
type: task-table
from: manuals/docker-sandboxes-101/capture/out/04-create.txt, manuals/docker-sandboxes-101/capture/out/07-template-save.txt, manuals/docker-sandboxes-101/capture/out/06-cp.txt, manuals/docker-sandboxes-101/capture/out/05-ports.txt, manuals/docker-sandboxes-101/capture/out/04-stop.txt, manuals/docker-sandboxes-101/capture/out/04-prune.txt, manuals/docker-sandboxes-101/capture/out/04-ls.txt, manuals/docker-sandboxes-101/sections/2-1-sbx-run-create-stop-and-rm.md

| Tác vụ | Mã |
|---|---|
| Tạo trên một kho mã | `sbx create shell <path> --name <name>` |
| Gắn lại | `sbx run --name <name>` |
| Chạy một lệnh với quyền root | `sbx exec -u root <name> sh -c '<cmd>'` |
| Sao chép một tệp vào | `sbx cp <host-file> <name>:/tmp/in.txt` |
| Công bố một cổng | `sbx ports <name> --publish 18081:8080` |
| Dừng và giữ trạng thái | `sbx stop <name>` |
| Loại bỏ các sandbox đã dừng | `sbx prune --force` |

## Secrets, MCP and health
type: task-table
from: manuals/docker-sandboxes-101/capture/out/10-set-custom.txt, manuals/docker-sandboxes-101/capture/out/10-import-dry-run.txt, manuals/docker-sandboxes-101/capture/out/11-mcp-add.txt, manuals/docker-sandboxes-101/capture/out/11-load.txt, manuals/docker-sandboxes-101/capture/out/02-daemon-status.txt, manuals/docker-sandboxes-101/capture/out/02-diagnose.txt, manuals/docker-sandboxes-101/capture/out/07-template-save.txt, manuals/docker-sandboxes-101/capture/out/27-sandbox-run.txt

| Tác vụ | Mã |
|---|---|
| Ràng buộc một bí mật với các host | `sbx secret set-custom --host <host> --env <VAR> --value <value>` |
| Tìm các khóa trong môi trường máy chủ | `sbx secret import --dry-run` |
| Đăng ký một máy chủ MCP | `sbx mcp add <name> --url <url>` |
| Gắn nó vào một sandbox | `sbx mcp load <name> --sandbox <sandbox>` |
| Chạy 13 phép kiểm tra | `sbx diagnose` |
| Lưu một template | `sbx template save <name> <tag> --output <file>.tar` |
| Chạy một tệp agent trong một sandbox | `docker-agent run --sandbox --exec <agent-file> '<prompt>'` |

## Clone mode round trip
type: annotated-code
lang: bash
from: manuals/docker-sandboxes-101/capture/out/08-clone-create.txt, manuals/docker-sandboxes-101/capture/out/08-clone-host.txt, manuals/docker-sandboxes-101/capture/out/08-clone-rm.txt, manuals/docker-sandboxes-101/sections/3-2-clone-and-run-sandbox-source.md, manuals/docker-sandboxes-101/sections/2-1-sbx-run-create-stop-and-rm.md

```bash
sbx create --clone shell <repo> \  # private clone, host repo read-only
  --name <name>  # source at /run/sandbox/source
sbx exec <name> sh -c '<edit and git commit>'  # agent commits in the clone
git -C <repo> remote -v  # sbx added sandbox-<name>
git -C <repo> fetch sandbox-<name>  # bring the commits back
sbx rm --force <name>  # VM, state and scoped secrets go
```

## Debug a blocked host
type: annotated-code
lang: bash
from: manuals/docker-sandboxes-101/capture/out/03-policy-init.txt, manuals/docker-sandboxes-101/capture/out/09-create.txt, manuals/docker-sandboxes-101/capture/out/09-blocked-by-rule.txt, manuals/docker-sandboxes-101/capture/out/09-policy-log.txt, manuals/docker-sandboxes-101/capture/out/09-allow.txt, manuals/docker-sandboxes-101/capture/out/09-rm-allow.txt, manuals/docker-sandboxes-101/capture/run.py

```bash
sbx policy init balanced  # once, before the first sandbox
sbx create shell --name m101-policy  # no workspace mount
sbx exec m101-policy sh -c \
  'curl -sS --max-time 10 https://example.com'  # Approval required
sbx policy log m101-policy  # forward, default deny
sbx policy allow network \
  --sandbox m101-policy example.com  # rule for one sandbox
sbx policy check network example.com \
  --sandbox m101-policy --verbose --json  # read allowed, rule
```

## What the agent sees inside
type: command-table
from: manuals/docker-sandboxes-101/capture/out/04-env.txt, manuals/docker-sandboxes-101/capture/out/10-env-sentinel.txt, manuals/docker-sandboxes-101/capture/out/09-policy-log.txt, manuals/docker-sandboxes-101/sections/3-4-sbx-policy-log-and-the-proxy.md, manuals/docker-sandboxes-101/sections/3-3-sbx-policy-init-allow-deny-and-check-network.md

| Lệnh | Chức năng |
|---|---|
| `HTTPS_PROXY=http://gateway.docker.internal:3128` | Forward proxy cho HTTP và HTTPS |
| `ANTHROPIC_API_KEY=proxy-managed` | Sentinel. Khóa thật ở lại trên máy chủ |
| `M101_RECV_KEY=sbx-cs-<rand>` | Giá trị giữ chỗ bí mật tùy chỉnh |
| `SSH_AUTH_SOCK=/run/ssh-agent.sock` | SSH agent của máy chủ, được chuyển tiếp theo mặc định |
| `forward-bypass` | Kiểu proxy trong nhật ký. Đường hầm, không kiểm tra |
| `transparent` | Kiểu proxy trong nhật ký. TCP khác, không chèn |
| `"deny_kind": "explicit"` | Một quy tắc đã từ chối nó. `implicit` nghĩa là không có allow |

## Defaults
type: defaults
from: manuals/docker-sandboxes-101/sections/r-1-sbx-commands.md, manuals/docker-sandboxes-101/sections/r-3-settings-keys-environment-variables-and-paths.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `--name` | `<agent>-<workdir>` | Đặt nó, để hai agent tách biệt |
| `-m, --memory` | 50% bộ nhớ máy chủ | Bị chặn từ 512 MiB đến 32 GiB |
| `--pull` | `always` | Cũng có `missing` hoặc `never` |
| `--skills` | `readonly` | Cũng có `off` hoặc `readwrite` |
| `secret set --refresh` | `55m` | Làm mới cho một nguồn động |
| `ssh.agentForwardingEnabled` | `true` | Tắt cho các agent bạn không tin cậy |
| `sandbox.disk.dockerVolume` | `10g` | Kích thước của `/var/lib/docker` |
| `kit.allowedSources` | `["docker.io/"]` | Các nguồn kit từ xa được phép |

## Key concepts
type: concepts
from: manuals/docker-sandboxes-101/sections/r-8-glossary-and-index-of-figures.md, manuals/docker-sandboxes-101/sections/3-3-sbx-policy-init-allow-deny-and-check-network.md

- **Sandbox**: một microVM với kernel riêng và một Docker Engine riêng tư.
- **Chế độ clone**: `--clone`. Agent làm việc trên một bản clone riêng tư. Các commit trở về thông qua một remote.
- **Cấu hình sẵn**: `allow-all`, `balanced` hoặc `deny-all`, được đặt một lần bằng `sbx policy init`.
- **Phạm vi chính sách**: `global` cho mọi sandbox, hoặc một sandbox với `--sandbox`.
- **Deny thắng**: một quy tắc deny được ưu tiên hơn một allow cho cùng host.
- **Sentinel**: giá trị giữ chỗ mà agent thấy thay cho một bí mật.

## Troubleshooting
type: troubleshooting
from: manuals/docker-sandboxes-101/capture/out/09-blocked.txt, manuals/docker-sandboxes-101/capture/out/05-ports-curl.txt, manuals/docker-sandboxes-101/capture/out/06-cp.txt, manuals/docker-sandboxes-101/capture/out/09-deny-conflict.txt, manuals/docker-sandboxes-101/capture/out/09-rm-allow.txt, manuals/docker-sandboxes-101/capture/out/07-template-save.txt, manuals/docker-sandboxes-101/sections/2-2-sbx-exec-cp-and-ports.md, manuals/docker-sandboxes-101/sections/3-5-sbx-secret-set-import-and-set-custom.md, manuals/docker-sandboxes-101/sections/3-2-clone-and-run-sandbox-source.md, manuals/docker-sandboxes-101/sections/2-4-sandboxd-diagnose-and-reset.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `Approval required for example.com:443.` | Không có quy tắc allow khớp | `sbx policy allow network --sandbox <name> <host>` |
| curl đến `::1` thất bại với mã thoát 7 | Cổng được công bố dưới dạng `tcp4` | Công bố `8080/tcp` cho cả hai họ |
| `copying between sandboxes is not supported` | `cp` cần một phía máy chủ | Sao chép qua máy chủ |
| Deny `conflicts with existing allow rule` | Allow và deny trong một phạm vi | `sbx policy rm network --id <uuid>` trước |
| Không có khóa API từ `~/.zshrc` | Môi trường máy chủ không được đọc kể từ v0.35.0 | `sbx secret set` hoặc `sbx secret import` |
| `ensure daemon: daemon exited unexpectedly` | vấn đề sandboxd | `sbx daemon status --json`, đọc `daemon.log` |

## Q&A
type: qa
from: manuals/docker-sandboxes-101/sections/1-1-sbx-and-docker-agent.md, manuals/docker-sandboxes-101/sections/2-1-sbx-run-create-stop-and-rm.md, manuals/docker-sandboxes-101/sections/3-4-sbx-policy-log-and-the-proxy.md, manuals/docker-sandboxes-101/sections/3-5-sbx-secret-set-import-and-set-custom.md, manuals/docker-sandboxes-101/sections/3-2-clone-and-run-sandbox-source.md

- **Tôi có cần Docker Desktop không?** Không. Bạn cần `sbx login`. Các container của agent không bao giờ hiện trong `docker ps` của máy chủ.
- **stop hay rm?** `sbx stop` giữ trạng thái. `sbx rm` xóa sandbox, trạng thái và các bí mật theo phạm vi của nó.
- **Một allow host có chặn tải lên gist không?** Không. Một allow host cho qua bất kỳ phương thức, đường dẫn và nội dung nào.
- **Agent có thấy khóa của tôi không?** Không. Nó thấy `proxy-managed`. Proxy thêm khóa sau VM.

## Tips
type: tips
from: manuals/docker-sandboxes-101/sections/2-1-sbx-run-create-stop-and-rm.md, manuals/docker-sandboxes-101/sections/3-3-sbx-policy-init-allow-deny-and-check-network.md, manuals/docker-sandboxes-101/sections/3-5-sbx-secret-set-import-and-set-custom.md, manuals/docker-sandboxes-101/sections/2-4-sandboxd-diagnose-and-reset.md, manuals/docker-sandboxes-101/sections/2-2-sbx-exec-cp-and-ports.md

- Đặt bộ nhớ, cổng, skill và các máy chủ MCP tĩnh khi tạo. Một lần gắn lại bỏ qua chúng.
- Chạy `sbx prune --dry-run` trước khi prune.
- Thêm các quy tắc hẹp bằng `--sandbox`. Giữ các quy tắc toàn cục cho các host mà mọi agent cần.
- Lưu các khóa bằng `sbx secret set`, không bao giờ bằng `-e KEY`.
- Ràng buộc một bí mật tùy chỉnh với các host chính xác. Proxy thay giá trị giữ chỗ ở bất cứ đâu.
