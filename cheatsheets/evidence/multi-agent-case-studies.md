# Evidence: cheatsheets/multi-agent-case-studies.md

Abbreviations: C = phases/16-multi-agent-and-swarms/25-case-studies-2026-sota, T = phases/19-capstone-projects/10-multi-agent-software-team, F = projects/distributed-eval-farm. d = docs/en.md, c = code/main.py, S = F/solution.

## Three reference cases (comparison, 7 rows)
- Cấu trúc liên kết supervisor-worker, các vai trò SOP, nền tảng quần thể: C/c:25, 32, 39, C/d:3
- +90.2%, MacNet >1000 qua các DAG, ~2.3M tài khoản: C/d:22, 44, 61
- 15x token, ngân sách mỗi vai trò, định giá mỗi tương tác: C/d:102
- Agent phụ với ngữ cảnh mới, bàn giao artifact có cấu trúc, mô hình đe dọa prompt injection: C/c:26, 33, 41
- Bộ xác minh, Kỹ sư QA, các bộ xác thực trong mạng: C/d:100
- Các framework: C/c:28, 35, 42
- Chọn cho: C/d:107-109

## Common patterns (concepts, 7)
- Bộ điều phối + worker: C/d:98
- Các hợp đồng bàn giao tuân theo một schema: C/d:49, 99
- Xác minh hạng nhất: C/d:100
- Cấu trúc liên kết + nền tảng: C/d:101
- 1 agent 3-10 lần gọi công cụ, 10+ agent phụ: C/d:29
- Triển khai rainbow: C/d:31, 159
- Các hồ sơ và thông điệp agent không đáng tin cậy: C/d:75

## Map a design to a case (annotated-code, 9 lines)
- map_to_case population hoặc user_facing_network: C/c:58-60
- engineering hoặc roles_distinct: C/c:61-62
- research và trả về mặc định anthropic_research: C/c:63-67
- print_case(case_key): C/c:70-77, 107-108
- print_landscape() trên FRAMEWORK_LANDSCAPE: C/c:47, 80-86, 110

## Software team build steps (flow, 8 steps)
1. Bảng tác vụ các thông điệp có kiểu JSONL, đăng ký các thẻ: T/d:73
2. Kiến trúc sư plan_request với DAG, các giao diện rõ ràng: T/d:75
3. Các lập trình viên git worktree add mỗi tác vụ phụ: T/d:77
4. Gộp ba chiều vào nhánh staging: T/d:79
5. Người đánh giá không thể phê duyệt các diff của mình, review_feedback: T/d:81
6. Người kiểm thử sandbox sạch, các thất bại quay lại: T/d:83
7. Span mỗi thông điệp qua ranh giới vai trò với kích thước payload và mô hình: T/d:85
8. Histogram lỗi bàn giao: T/d:89

## Eval farm architecture (architecture, 8 nodes, 7 edges)
- cases.json với id, prompt, expected, response: F/README.md:40, F/API.md:7
- Phân vùng FNV-1a: F/API.md:27, F/stages/01-partition-stable-case-identities/docs/en.md:17
- farm.json dưới ledger.lock: F/API.md:25, F/stages/02-fence-each-shard-lease/docs/en.md:19
- run với pool Parallel, các đợt có giới hạn: F/API.md:17, 27
- ClaimShard khóa, tải, lấy, lưu bền vững: F/API.md:27
- WorkShard khớp chính xác bên ngoài khóa: F/API.md:27
- CompleteShard tải lại và Submit khi đang khóa: F/API.md:27
- Report độ bao phủ và các biên nhận: F/API.md:17, 29
- Cạnh InitFarm: F/API.md:27

## Eval farm commands (command-table, 8)
- go build -o /tmp/eval-farm . trong solution: F/README.md:32-33
- init: F/API.md:15
- run: F/API.md:17
- worker: F/API.md:16
- status: F/API.md:18
- demo: F/API.md:19
- --crash-after-claim thoát 86: F/API.md:23
- --all --solution --strict: F/README.md:68

## Eval farm contracts (task-table, 7)
- Partition(ids []string, shards int): S/stage1.go:5
- h := fnv.New32a(): S/stage1.go:19
- Acquire(l, worker, now, ttl): S/stage2.go:5
- Submit(l, worker, version, now, result): S/stage3.go:3
- Parallel(ctx, ids, workers, run): S/stage4.go:9
- Các trường lease: S/types.go:9-16
- ErrInvalid, ErrConflict, ErrLimit: S/types.go:5-7

## Lease and receipt rules (annotated-code, 10 lines)
- Xung đột Done hoặc lease còn hiệu lực: S/stage2.go:9-10
- l.Until = now + ttl, l.Version++: S/stage2.go:13-14
- chủ sở hữu và phiên bản trước: S/stage3.go:7
- cùng kết quả trên một lease đã hoàn thành: S/stage3.go:10-13
- hết hạn tại lần hoàn thành đầu tiên: S/stage3.go:16

## Defaults and limits (defaults, 8)
- --shards 4, 1..1024: S/main.go:26, F/API.md:21
- --workers 2, 1..64: S/main.go:27, F/API.md:21
- --lease-ms 30000: S/main.go:30, F/API.md:23
- --now-ms -1 đồng hồ thời gian thực: S/main.go:29, F/API.md:23
- --delay-ms 0, 0..60000: S/main.go:31, F/API.md:23
- --store farm-data: S/main.go:24
- 4 MiB snapshot toàn bộ lần chạy: F/README.md:73
- 1 MiB kết quả: F/stages/03-accept-idempotent-completion-receipts/docs/en.md:19

## Failure modes (troubleshooting, 8)
- Thoát 86, khôi phục tại lúc hết hạn: F/README.md:56, F/API.md:31
- Thoát 1 complete:false, chạy lại sau khi hết hạn: F/API.md:31, F/README.md:75
- Lỗi fencing, snapshot giữ nguyên: F/stages/04-run-a-bounded-local-worker-pool/docs/en.md:23
- Tập dữ liệu thay đổi thoát 1, store khác: F/API.md:31, F/stages/01-partition-stable-case-identities/docs/en.md:21
- Kế hoạch quá mơ hồ, các giao diện rõ ràng: T/d:75, 89
- Người đánh giá phê duyệt sai, phép thăm dò lỗi được chèn: T/d:89, 124
- Prompt injection lan truyền: C/d:69, 75
- Ảo giác khi không có bộ xác minh, 20-30% token: C/d:32, 137

## Numbers to remember (concepts, 6)
- 80% phương sai BrowseComp: C/d:23
- MAST 41-86.7%: C/d:118
- 247k sao trong ~4 tháng: C/d:77
- 50 issue SWE-bench Pro so với một Sonnet 4.7: T/d:87
- Các trọng số rubric: T/d:115-119
- Mẫu 3/4, hai đợt bốn tiến trình: F/README.md:40, 42

## Questions (qa, 5)
- Cửa sổ ngữ cảnh mới: C/d:23, 107
- SWE-bench Pro, Verified bị nhiễm: C/d:136
- Thắng trên mỗi đô la: T/d:23
- old/v1 thất bại sau new/v2: F/stages/03-accept-idempotent-completion-receipts/docs/en.md:17
- Khôi phục tại 109 đang chờ, thoát 1: F/README.md:56
