---
id: multi-agent-case-studies
title: Multi-Agent Case Studies and Eval Farms
code: MF
subtitle: Ba hệ thống tham chiếu năm 2026, capstone nhóm phần mềm, và một trang trại đánh giá có fencing, có thể tiếp tục trong Go.
hue: 210
sources: phases/16-multi-agent-and-swarms/25-case-studies-2026-sota, phases/19-capstone-projects/10-multi-agent-software-team, projects/distributed-eval-farm
source_hash: 75cf32b6d4c0f5e0
---

## Three reference cases
type: comparison
from: phases/16-multi-agent-and-swarms/25-case-studies-2026-sota/docs/en.md, phases/16-multi-agent-and-swarms/25-case-studies-2026-sota/code/main.py

| Yếu tố | Anthropic Research | MetaGPT / ChatDev | OpenClaw / Moltbook |
|---|---|---|---|
| Cấu trúc liên kết | Supervisor-worker | Phân rã vai trò SOP | Nền tảng quy mô quần thể |
| Kết quả chính | +90.2% so với Opus 4 đơn agent | MacNet: >1000 agent qua các DAG | ~2.3M tài khoản agent trong vài ngày |
| Tín hiệu chi phí | 15x token mỗi truy vấn | Ngân sách mỗi vai trò | Định giá mỗi tương tác |
| Mẫu để sao chép | Agent phụ với ngữ cảnh mới | Bàn giao artifact có cấu trúc | Mô hình đe dọa prompt injection |
| Xác minh | Vai trò xác minh rõ ràng | Kỹ sư QA | Các bộ xác thực trong mạng |
| Framework | Claude Agent SDK hoặc LangGraph | CrewAI hoặc MetaGPT | Nền tảng tùy chỉnh + MCP + A2A |
| Chọn cho | Các tác vụ nghiên cứu và kiến thức | Các chuỗi công cụ kỹ thuật | Các sản phẩm xã hội có hiệu ứng mạng |

## Common patterns
type: concepts
from: phases/16-multi-agent-and-swarms/25-case-studies-2026-sota/docs/en.md

- **Bộ điều phối + worker**: mọi trường hợp đều có supervisor hoặc hiệu ứng mạng.
- **Hợp đồng bàn giao**: các artifact giữa các vai trò tuân theo một schema.
- **Xác minh**: một vai trò hạng nhất trong mọi trường hợp.
- **Mở rộng quy mô**: cấu trúc liên kết + nền tảng, không chỉ nhiều agent hơn.
- **Mở rộng mức nỗ lực**: đơn giản là 1 agent với 3-10 lần gọi công cụ. Phức tạp là 10+ agent phụ.
- **Triển khai rainbow**: giữ các phiên bản runtime cũ hoạt động cho các agent đang chạy.
- **Prompt injection**: xem các hồ sơ agent và thông điệp giữa các agent là đầu vào không đáng tin cậy.

## Map a design to a case
type: annotated-code
lang: python
from: phases/16-multi-agent-and-swarms/25-case-studies-2026-sota/code/main.py

```python
def map_to_case(d: Design) -> str:
    if d.task_type == "population" or d.user_facing_network:
        return "openclaw_moltbook"
    if d.task_type == "engineering" or d.roles_distinct:
        return "metagpt_chatdev"
    return "anthropic_research"        # research and the default
print_case(case_key)                   # patterns, framework, citation
print_landscape()                      # FRAMEWORK_LANDSCAPE rows
```

## Software team build steps
type: flow
from: phases/19-capstone-projects/10-multi-agent-software-team/docs/en.md

1. **Bảng tác vụ**: JSONL lưu trong file gồm các thông điệp có kiểu. Các agent đăng ký các thẻ.
2. **Kiến trúc sư**: phát ra một `plan_request` với một DAG gồm các tác vụ phụ và giao diện.
3. **Lập trình viên**: mỗi người nhận một tác vụ phụ trong một nhánh `git worktree add` mới.
4. **Điều phối viên gộp**: gộp ba chiều N nhánh vào một nhánh staging.
5. **Người đánh giá**: không thể phê duyệt các diff mình viết. Định tuyến `review_feedback` đến lập trình viên.
6. **Người kiểm thử**: chạy bộ kiểm thử trong một sandbox sạch. Các thất bại quay lại người phụ trách.
7. **Hạch toán**: một span mỗi thông điệp qua ranh giới vai trò với kích thước payload và mô hình.
8. **Phân tích sau sự cố**: một histogram lỗi bàn giao cho mỗi issue thất bại.

## Eval farm architecture
type: architecture
from: projects/distributed-eval-farm/README.md, projects/distributed-eval-farm/API.md, projects/distributed-eval-farm/stages/02-fence-each-shard-lease/docs/en.md

```arch
node | cases | 1,1 | cases.json | id, prompt, expected, response | client
node | part | 2,1 | Partition | FNV-1a into shards |
node | store | 3,1 | farm.json | under ledger.lock | store
node | run | 4,1 | run | Parallel pool, bounded waves | process
node | claim | 4,2 | ClaimShard | lock, load, acquire, persist | process
node | work | 3,2 | WorkShard | exact match outside the lock | process
node | done | 2,2 | CompleteShard | reload, Submit while locked | process
node | rep | 1,2 | Report | coverage and receipts | client
edge | cases | part |
edge | part | store | InitFarm
edge | store | run |
edge | run | claim | worker process
edge | claim | work | cases
edge | work | done | result
edge | done | rep |
```

## Eval farm commands
type: command-table
from: projects/distributed-eval-farm/README.md, projects/distributed-eval-farm/API.md, projects/distributed-eval-farm/stages/02-fence-each-shard-lease/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `go build -o /tmp/eval-farm .` | Build binary tham chiếu trong `solution` |
| `init --store DIR --input FILE --shards N` | Ràng buộc hash tập dữ liệu và số shard |
| `run ... --shards N --workers W` | Khởi chạy các đợt tiến trình có giới hạn |
| `worker --store DIR --worker-id NAME` | Nhận, đánh giá và gửi một shard |
| `status --store DIR` | Xác thực và báo cáo snapshot |
| `demo --input FILE` | In các snapshot sự cố và khôi phục |
| `--crash-after-claim` | Thoát 86 sau khi nhận bền vững |
| `--all --solution --strict` | Chấm tham chiếu với `project_test.py` |

## Eval farm contracts
type: task-table
from: projects/distributed-eval-farm/solution/stage1.go, projects/distributed-eval-farm/solution/stage2.go, projects/distributed-eval-farm/solution/stage3.go, projects/distributed-eval-farm/solution/stage4.go, projects/distributed-eval-farm/solution/types.go

| Tác vụ | Mã |
|---|---|
| Giai đoạn 1, shard ổn định mỗi ID | `Partition(ids []string, shards int)` |
| Hash một ID | `h := fnv.New32a()` |
| Giai đoạn 2, fence một lease | `Acquire(l, worker, now, ttl)` |
| Giai đoạn 3, chấp nhận một kết quả | `Submit(l, worker, version, now, result)` |
| Giai đoạn 4, pool có giới hạn | `Parallel(ctx, ids, workers, run)` |
| Các trường lease | `Shard, Worker, Version, Until, Result, Done` |
| Các lỗi | `ErrInvalid`, `ErrConflict`, `ErrLimit` |

## Lease and receipt rules
type: annotated-code
lang: go
from: projects/distributed-eval-farm/solution/stage2.go, projects/distributed-eval-farm/solution/stage3.go

```go
// Acquire: a done or live lease is a conflict
if l.Done || (l.Worker != "" && now < l.Until) {
l.Until = now + ttl
l.Version++
// Submit: check owner and version first
if l.Worker != worker || l.Version != version {
// a done lease accepts only the same result again
if l.Result == result {
// a first completion must come before expiry
if now >= l.Until {
```

## Defaults and limits
type: defaults
from: projects/distributed-eval-farm/solution/main.go, projects/distributed-eval-farm/API.md, projects/distributed-eval-farm/README.md, projects/distributed-eval-farm/stages/03-accept-idempotent-completion-receipts/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `--shards` | 4 | Số phân vùng cố định, phạm vi 1..1024 |
| `--workers` | 2 | Các tiến trình đồng thời, phạm vi 1..64 |
| `--lease-ms` | 30000 | Thời hạn nhận |
| `--now-ms` | -1 | Sử dụng đồng hồ thời gian thực |
| `--delay-ms` | 0 | Phạm vi 0..60000 |
| `--store` | farm-data | Thư mục trên cùng máy chủ |
| Kích thước snapshot | 4 MiB | Snapshot toàn bộ lần chạy |
| Kích thước kết quả | 1 MiB | Kết quả lớn nhất được chấp nhận |

## Failure modes
type: troubleshooting
from: projects/distributed-eval-farm/README.md, projects/distributed-eval-farm/API.md, projects/distributed-eval-farm/stages/04-run-a-bounded-local-worker-pool/docs/en.md, phases/19-capstone-projects/10-multi-agent-software-team/docs/en.md, phases/16-multi-agent-and-swarms/25-case-studies-2026-sota/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Worker thoát 86 | Sự cố có chủ ý sau khi nhận | Chạy lại tại ranh giới hết hạn |
| Lần chạy thoát 1 với complete:false | Các lease còn lại vẫn có chủ | Gọi run lại sau khi hết hạn |
| Worker cũ nhận lỗi fencing | Worker thay thế commit trước | Đúng như dự kiến. Snapshot giữ nguyên |
| Lần chạy thoát 1 trên tập dữ liệu thay đổi | Hash tập dữ liệu khác | Sử dụng một store khác |
| Không thể triển khai các tác vụ phụ | Kế hoạch quá mơ hồ | Mẫu kế hoạch với các giao diện rõ ràng |
| Người đánh giá phê duyệt một lỗi | Người đánh giá phê duyệt sai | Phép thăm dò lỗi được chèn, tinh chỉnh prompt |
| Prompt lan truyền sang các agent | Prompt injection ở quy mô lớn | Xem thông điệp giữa các agent là không đáng tin cậy |
| Các agent nghiên cứu ảo giác | Không có vai trò xác minh rõ ràng | Thêm một bộ xác minh, khoảng 20-30% token |

## Numbers to remember
type: concepts
from: phases/16-multi-agent-and-swarms/25-case-studies-2026-sota/docs/en.md, phases/19-capstone-projects/10-multi-agent-software-team/docs/en.md, projects/distributed-eval-farm/README.md

- **Sử dụng token**: giải thích 80% phương sai BrowseComp.
- **MAST**: tỷ lệ thất bại 41-86.7% trên các hệ thống đa agent thực tế.
- **OpenClaw**: 247k sao GitHub trong ~4 tháng.
- **Đánh giá capstone**: 50 issue SWE-bench Pro đối chiếu với một baseline Sonnet 4.7.
- **Rubric**: 25 pass@1, 20 tăng tốc, 20 chất lượng đánh giá, 20 token, 15 phối hợp.
- **Mẫu trang trại**: bốn bản ghi đạt 3/4. Hai đợt khởi chạy bốn tiến trình.

## Questions
type: qa
from: phases/16-multi-agent-and-swarms/25-case-studies-2026-sota/docs/en.md, phases/19-capstone-projects/10-multi-agent-software-team/docs/en.md, projects/distributed-eval-farm/README.md, projects/distributed-eval-farm/stages/03-accept-idempotent-completion-receipts/docs/en.md

- **Tại sao nghiên cứu đa agent thắng?** Mỗi agent phụ có một cửa sổ ngữ cảnh mới.
- **Benchmark nào?** SWE-bench Pro. Verified bị nhiễm.
- **Capstone đo lường điều gì?** Liệu đa agent có thắng trên mỗi đô la hay không, không chỉ liệu nó có hoạt động hay không.
- **Một worker đúng đến muộn có thể ghi đè không?** Không. old/v1 thất bại khi new/v2 đã hoàn thành shard.
- **Khôi phục tại 109 có chiếm lease không?** Không. Nó báo cáo một lần chạy đang chờ và thoát 1.
