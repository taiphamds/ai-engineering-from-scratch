# Evidence: cheatsheets/debate-and-roles.md

Abbreviations: A = phases/16-multi-agent-and-swarms/07-society-of-mind-debate, B = phases/16-multi-agent-and-swarms/08-role-specialization, C = phases/14-agent-engineering/25-multi-agent-debate, D = phases/19-capstone-projects/10-multi-agent-software-team, E = projects/multi-agent-code-review-panel. d = docs/en.md, c = code/main.py.

## Debate protocol (flow, 6 steps)
1. N agent tạo một câu trả lời ban đầu: A/d:22, C/d:25
2. Vòng r = 2..R, đọc các câu trả lời vòng r-1 của các agent khác: A/d:23, C/d:26
3. Phê bình các agent ngang hàng và cập nhật: C/d:26-27, A/d:23
4. Đưa lại câu hỏi vào mỗi vòng để chống trôi chủ đề: A/d:56
5. Bỏ phiếu đa số sau R vòng: A/d:24, C/d:28
6. N agent x R vòng = N·R lần gọi LLM với ngữ cảnh tăng dần: A/d:57

## Debate topologies (comparison, 7 rows)
- Ai đọc của ai: C/d:112-114, C/c:37, 52-55
- Các trình chạy full_mesh_round và sparse_star_round: C/c:32, 43
- ops += len(peers), hub đọc các spoke, spoke cộng 1: C/c:39, 51, 56
- 60 so với 12 thao tác phê bình tại N=5, R=3: C/d:40-41
- 15 đề xuất: C/d:40-41
- Sụp đổ hội tụ và lỗi hub: C/d:64-65
- Các vòng bất đồng bắt buộc, luân phiên hoặc sử dụng nhiều hub: C/d:64-65

## Four canonical roles (concepts, 7)
- Người lập kế hoạch: B/d:20
- Người thực thi: B/d:22
- Người phê bình: B/d:24
- Người xác minh: B/d:26
- Người phê bình và người xác minh không phải cùng một vai trò: B/d:28
- Loại bỏ ảo giác qua giao tiếp, hỏi vai trò liên quan theo tên: B/d:44-46
- Code = SOP(Team), lược đồ đầu vào/đầu ra nghiêm ngặt: B/d:40

## Role pipeline in code (annotated-code, 8 lines)
- spec = planner(user_wish), 3 kiểm thử: B/c:94, 44
- art = executor(spec), chuỗi code của Artifact: B/c:96, 22-23
- crep = critic(spec, art), kiểm tra def, return, tên tác vụ: B/c:98, 60-65
- vrep = verifier(spec, art): B/c:100
- exec(art.code, ns, ns): B/c:74
- fn = ns.get(spec.task_name), lỗi khi không có đối tượng gọi được: B/c:77-79
- got = fn(*args) so với expected: B/c:83, 87-88
- if crep.approved and vrep.passed: B/c:102

## Software team architecture (architecture, 8 nodes, 7 edges)
- URL issue GitHub: D/d:28
- Kế hoạch của kiến trúc sư với các tác vụ con + giao diện: D/d:31-32
- Tệp bảng tác vụ / Redis: D/d:35
- Các lập trình viên A đến D, worktree + Daytona: D/d:39-42
- Người điều phối gộp thực hiện gộp ba chiều: D/d:46
- Người đánh giá: D/d:49, phê duyệt hoặc yêu cầu thay đổi: D/d:19
- Người kiểm thử trong sandbox sạch: D/d:83
- Mở PR sau khi các kiểm thử đạt: D/d:52
- Các nhãn cạnh plan_request, subtask, diff_ready, review_needed, approved, test_passed: D/c:25-32, 119, 126, 136, 140, 146, 166

## Task board messages (command-table, 8)
- plan_request với DAG của các tác vụ con: D/c:119-121, D/d:75
- subtask với các tệp gửi đến một lập trình viên: D/c:126-127
- diff_ready gửi đến merge_coord: D/c:136
- review_needed gửi đến reviewer: D/c:140-141
- review_feedback trở lại lập trình viên: D/c:150, D/d:81
- approved gửi đến tester: D/c:146
- test_passed gửi đến pr_opener: D/c:166
- test_failed với stacktraces trở lại lập trình viên: D/c:169, D/d:83

## Review panel API (task-table, 7)
- validateFinding(raw, files): E/API.md:10
- aggregate(reviews, files, quorum = 2): E/API.md:11
- runPanel(reviewers, budget, timeoutMs = 1000): E/API.md:12
- evaluate(predicted, expected): E/API.md:13
- JSON.stringify([f.file, f.line, f.rule]): E/solution/main.ts:70
- node cli.ts --input samples/review.json: E/README.md:21
- --pr-report /path/review.json: E/README.md:63

## Quorum and budget code (annotated-code, 7 lines)
- reviewer trùng lặp gây ngoại lệ: E/solution/main.ts:61
- seen.has(key) continue: E/solution/main.ts:71
- trạng thái consensus hoặc needs-review: E/solution/main.ts:86
- bất đồng từ tập severities: E/solution/main.ts:87
- spent + r.cost > budget, budget-skipped: E/solution/main.ts:113-114
- controller.abort() khi đến hạn, trạng thái timeout: E/solution/main.ts:129, 137
- precision bằng 0 khi không có dự đoán: E/solution/main.ts:155

## Defaults and numbers (defaults, 8)
- Giới hạn số vòng ở 3: A/d:86
- Giới hạn số agent ở 5: A/d:87
- N=3, R=2 do chi phí: C/d:30
- Tối đa 2 vòng sửa đổi giữa người phê bình và người thực thi rồi đến con người: B/d:105
- quorum mặc định "2": E/solution/cli.ts:10
- budget mặc định "3": E/solution/cli.ts:9
- timeout mặc định "1000": E/solution/cli.ts:11
- maxTurns = 12: D/code/ts/src/coordinator.ts:32

## Failure modes (troubleshooting, 7)
- Chuỗi nịnh chiều, lập trường đối lập: A/d:55
- Trôi chủ đề, đưa lại câu hỏi vào: A/d:56
- Bùng nổ tính toán, hơn 10x CoT: A/d:57, các giới hạn A/d:86-87
- Đồng nhất hóa prompt: C/d:66
- Lỗi hub: C/d:65
- Phản mẫu toàn LLM, thêm trình xác minh bằng mã: B/d:63
- Phê duyệt sai dưới 5%: D/d:124, D/d:144

## Numbers to remember (concepts, 6)
- 5-agent 5-vòng = 25 lần gọi: A/d:57
- NLSOM 129: A/d:51
- MAST 1642, 21.3%: B/d:50
- 10% đến 70%, 7x: B/d:52
- 40 lượt trở thành 160 lượt: D/d:23
- Các trọng số của thang đánh giá: D/d:115-119

## Questions (qa, 5)
- Các lỗi tương quan, tranh luận khử tương quan: A/d:41
- Chỉ các agent và chỉ các vòng đều đạt trạng thái ổn định, cả hai tạo ra bước nhảy: A/d:32-34
- Độ trễ, chi phí, các tra cứu đơn giản: C/d:51-53
- Đồng thuận đo lường sự ủng hộ, không phải sự thật: E/README.md:46
- Các id reviewer riêng biệt, không phải các báo cáo: E/stages/02-agreement/docs/en.md:13

## Ship checklist (tips, 6)
- Hai mô hình nền khác nhau: A/d:88
- Ghi nhật ký mọi vòng: A/d:90
- Một trình xác minh tất định: B/d:101
- Người phê bình trước, người xác minh sau: B/d:104
- Kế hoạch được đóng băng khi các lập trình viên bắt đầu: D/d:21
- Người đánh giá không thể phê duyệt các thay đổi của chính mình: D/d:21
