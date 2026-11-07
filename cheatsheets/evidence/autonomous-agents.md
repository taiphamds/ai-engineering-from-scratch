# Evidence: cheatsheets/autonomous-agents.md

Abbreviations: L01 = phases/15-autonomous-systems/01-long-horizon-agents, L10 = phases/15-autonomous-systems/10-claude-code-permission-modes, L12 = phases/15-autonomous-systems/12-durable-execution, L13 = phases/15-autonomous-systems/13-cost-governors, L14 = phases/15-autonomous-systems/14-kill-switches-canaries, L15 = phases/15-autonomous-systems/15-propose-then-commit, L16 = phases/15-autonomous-systems/16-checkpoints-rollback, D = docs/en.md, C = code/main.py.

## Operator tasks (task-table, 8)
- chế độ plan đánh giá trước: L10/D:24
- acceptEdits tự động duyệt ghi: L10/D:26
- max_budget_usd, max_turns: L13/D:48-49
- allowed_tools / disallowed_tools: L13/D:50
- kubectl delete pod dừng container: L14/D:31
- CircuitBreaker(threshold=5): L14/C:72
- phát lại với EventLog(path) và workflow(log, query): L12/C:91, 147-151
- k = p.key() khóa idempotency: L15/C:34-37, 79

## Control layers (architecture, 8 nodes, 7 edges)
- Lượt vòng lặp agent, lời gọi công cụ: L13/D:22-26
- Thang chế độ quyền plan đến bypassPermissions: L10/D:22-29
- Chồng giới hạn bộ quản lý chi phí: L13/D:20-33
- Công tắc dừng agent không thể ghi: L14/D:26, 35
- Circuit breaker closed, open, half-open: L14/D:44-46
- Truy cập token canary là báo động: L14/D:57
- Kho đề xuất propose, commit, verify: L15/D:22-31
- Log sự kiện khóa theo thread_id: L12/D:27, 44
- cạnh gov đến kill khi vượt: L13/D:33
- cạnh perm đến gov (auto cần ngân sách): L13/D:53
- cạnh prop đến log lưu bền vững: L15/D:41

## Propose, commit, verify (flow, 7)
1. propose ghi metadata, trạng thái waiting: L15/D:22-28, L15/C:85
2. người đánh giá là con người: L15/D:29
3. checklist_approve cả ba kiểm tra, approved: L15/C:110-119
4. tiền điều kiện, aborted-precondition: L16/C:94-97, L16/D:39
5. lưu bền vững ý định trước tác động phụ: L16/C:102-120, L16/D:83
6. xác minh bằng đọc lại, rollback: L16/C:122-128, L16/D:43-50
7. trạng thái kết thúc trả về kết quả được lưu: L16/C:80-92

## Durable activity (annotated-code, 14 lines)
- L12/C:51-66 (các dòng print 57 và 63 được bỏ)

## Governor and breaker (annotated-code, 12 lines)
- Các trường Governor max_turns 200, max_budget_usd 50.0: L13/C:37-38
- kiểm tra vòng lặp, phiên, tốc độ: L13/C:96-103
- kiểm tra công tắc dừng: L14/C:79-82
- breaker.record và break: L14/C:85-90, 37-46

## Permission modes (concepts, 6)
- chế độ plan, người dùng duyệt kế hoạch: L10/D:24
- chế độ default, hỏi cho hành động rủi ro: L10/D:25
- acceptEdits, ghi được tự động duyệt: L10/D:26
- chế độ auto, bộ phân loại đánh giá từng hành động: L10/D:27
- dontAsk, hành động chưa duyệt bị từ chối: L10/D:28
- bypassPermissions, chỉ container dùng rồi bỏ: L10/D:29

## Defaults in the simulators (defaults, 8)
- max_tokens_per_request 10_000: L13/C:36
- max_turns 200: L13/C:37
- max_budget_usd 50.0: L13/C:38, hủy khi vượt L13/D:49
- velocity_usd_per_min 5.0: L13/C:39
- velocity_window_min 10.0: L13/C:40
- monthly_cap_usd 500.0: L13/C:41
- threshold 5: L14/C:33
- probe half-open mặc định 1, 1 đến 3: L14/D:46

## Which cap catches what (concepts, 6)
- vòng lặp mất kiểm soát, giới hạn tốc độ: L13/D:39
- rò rỉ chậm, giới hạn ngày: L13/D:40
- bản phát hành lỗi, giới hạn tuần hoặc tháng: L13/D:41
- tăng vọt hợp lệ, giới hạn giờ hoặc ngày: L13/D:42
- trôi đối kháng chậm vượt bộ phát hiện thống kê: L14/D:70
- giới hạn cứng bắt trôi: L14/D:72
- hành động an toàn kết hợp, không bộ phát hiện nào bắt chúng: L14/D:80

## Troubleshooting (8)
- vòng lặp while True đơn giản chạy lại mọi thứ: L12/D:14-15
- phân kỳ phát lại, đăng ký tác động phụ: L12/D:108, 91
- thực thi hai lần khi không khóa idempotency: L15/D:35
- thấu chi khi không tiền điều kiện: L16/D:34-39
- đã commit không tác động phụ, xác minh: L16/C:107-115, L16/D:43-50
- phê duyệt máy móc, thách thức-và-phản hồi: L15/D:45-51
- hóa đơn tăng ba lần, giới hạn mỗi công cụ và cảnh báo tăng trưởng hằng ngày: L13/D:61
- bộ phát hiện trong tầm agent: L14/D:81

## Glossary (7)
- HITL: L15/D:1, L13/D:98
- chân trời METR độ tin cậy 50%: L01/D:16
- Denial of Wallet: L13/D:12, 91
- thread_id: L12/D:106
- Lease: L16/D:30
- Bán kính ảnh hưởng: L15/D:100
- SAGA: L16/D:57, 118

## Q&A (5)
- 99% mỗi bước thất bại một nửa trên 70 bước: L01/D:72
- chồng giới hạn: L13/D:37
- lưu bền vững mọi chuyển tiếp: L16/D:26
- khi thực thi bền vững không phù hợp: L12/D:63-64
- auto bỏ sót: L10/D:54-55

## Tips (6)
- không auto nếu không có max_budget_usd: L13/D:53
- kiểm tra công tắc dừng trên mọi hành động có hệ quả: L14/D:36
- con người bật lại tường minh: L14/D:38
- mỗi công cụ mới có giới hạn và cảnh báo riêng: L13/D:61
- luôn HITL khi không thể đảo ngược, không bao giờ cho đọc: L15/D:57, 59
- diễn tập rollback ít nhất một lần: L16/D:67
