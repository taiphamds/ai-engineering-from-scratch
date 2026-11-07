# Evidence: cheatsheets/agent-workbench-ops.md

Abbreviations: L34 = phases/14-agent-engineering/34-repo-memory-and-state, L35 = phases/14-agent-engineering/35-initialization-scripts, L40 = phases/14-agent-engineering/40-multi-session-handoff, L41 = phases/14-agent-engineering/41-workbench-for-real-repos, L43 = phases/14-agent-engineering/43-frame-the-task-before-code. d = docs/en.md, c = code/main.py.

## One workbench session (flow, 8 steps)
1. Định khung mục tiêu, dữ kiện, đường dẫn, chấp nhận, điều chưa biết trước chỉnh sửa: L43/d:12-14, 27-36, 103-110
2. Chạy script khởi tạo, báo thất bại rõ ràng và dừng: L41/d:57, L35/d:32, 49
3. Đọc hợp đồng phạm vi và trạng thái: L41/d:58-59
4. Chỉ sửa file được phép: L41/d:60
5. Chấp nhận qua feedback runner: L41/d:61
6. Cổng xác minh, rồi người đánh giá: L41/d:62-63
7. clean_state.json danh sách rỗng là tiền điều kiện: L40/d:65, 75
8. Tạo handoff.md và handoff.json: L41/d:64, L40/d:31, 55

## Commands (command-table, 8 rows)
- python3 code/main.py, file cạnh script: L34/d:83, L40/d:88, 93, L41/d:82, 87, L43/d:90, 95
- Bài học 34 ghi workdir/agent_state.json và workdir/task_board.json: L34/d:86
- --no-cache bỏ qua prereqs.lock: L35/c:190
- --write-lkg ghim HEAD làm bản tốt cuối cùng đã biết: L35/c:191
- git diff --name-only baseline HEAD: L35/c:126
- Bài học 40 ghi handoff.md và handoff.json: L40/d:88, 96
- python3 -m unittest discover code/tests -v: L43/d:96
- python3 -m unittest tests.test_accounts: L43/c:70

## Schema-first state (annotated-code, 9 lines)
- các khóa bắt buộc: L34/c:27
- kiểu và mẫu active_task_id: L34/c:30
- status enum todo, in_progress, done, blocked: L34/c:50
- StateManager(state_path, STATE_SCHEMA): L34/c:138
- load đọc rồi xác thực: L34/c:118-121
- commit xác thực rồi atomic_write: L34/c:123-125
- tempfile.mkstemp trong thư mục đích: L34/c:101
- os.fsync: L34/c:106
- os.replace đổi tên nguyên tử: L34/c:107, L34/d:92

## Init probes (concepts, 8)
- probe_runtime so với REQUIRED_PYTHON: L35/c:66-70
- probe_dependencies với importlib.util.find_spec: L35/c:74-78
- probe_test_command với shutil.which: L35/c:82-85
- probe_env thiếu biến môi trường: L35/c:89-93
- probe_state_freshness cảnh báo khi thiếu hoặc cũ: L35/c:97-104
- probe_lkg_diff thất bại khi vượt ngân sách: L35/c:108, 134-135
- probe trả về (name, status, detail): L35/d:68, 115
- init_report.json, thoát 1 khi thất bại: L35/c:216, 222-224

## Defaults and numbers (defaults, 8)
- REQUIRED_PYTHON (3, 10): L35/c:32
- STATE_FRESHNESS_SECONDS 24 * 60 * 60, cảnh báo khi cũ hơn: L35/c:36, 101-103
- LOCK_TTL_SECONDS 24 * 60 * 60, bỏ qua thăm dò khi mới: L35/c:37, 206-208
- PROBE_BUDGET_SECONDS 3.0, đạt chậm trở thành cảnh báo: L35/c:38, 58-60
- LKG_FILE_DIFF_BUDGET 50: L35/c:39, 134
- schema_version enum [1]: L34/c:29
- TAIL_K 5: L40/c:16, 43
- tổng đánh giá dưới 7 thêm rủi ro cảnh báo: L40/c:68-69

## Seven handoff fields (concepts, 8)
- summary, một đoạn về những gì đã làm: L40/d:39, L40/c:32
- changed_files, diff nhìn lướt: L40/d:40, L40/c:33
- commands_run, những gì thực sự được thực thi: L40/d:41, L40/c:34
- failed_attempts, những gì đã thử và tại sao thất bại: L40/d:42, L40/c:35
- open_risks, những gì có thể gây hại phiên sau với mức độ nghiêm trọng: L40/d:43, L40/c:36
- next_action là trường then chốt: L40/d:44, 47
- verdict_pointer outputs/verification/<task_id>.json và đánh giá: L40/d:45, L40/c:87-90
- feedback_tail, K cuối cộng các lần thoát khác không: L40/c:39, 42-53, L40/d:59

## Prompt-only versus workbench (comparison, 6 rows)
- tests_actually_run False / True: L41/c:57, 70
- acceptance_met False / True: L41/c:58, 71
- files_outside_scope 2 / 0: L41/c:48, 54, 59, 67, 72
- handoff_quality thiếu / gói đầy đủ: L41/c:60, 73
- reviewer_total 3 / 9: L41/c:61, 74
- các bước: đọc, sửa, tuyên bố hoàn thành so với 8 bước: L41/d:50-64

## Task frame (annotated-code, 11 lines)
- TaskFrame ví dụ goal, allowed_paths, forbidden_paths, acceptance: L43/c:65-70
- RepositoryFact với bằng chứng cho dòng 44 của tests/test_accounts.py: L43/c:73, L43/d:38
- unknowns không phân biệt hoa thường: L43/c:75
- validate trả về vấn đề, rỗng nghĩa là READY: L43/c:27-43, 48
- render Status READY hoặc BLOCKED: L43/c:46-49

## Classify each unknown (concepts, 4)
- Có thể khám phá, repository hoặc hệ thống đang chạy có thể trả lời: L43/d:69
- Có thể quyết định, hợp đồng tác vụ trao quyền cho agent: L43/d:70
- Con người, thay đổi hành vi sản phẩm, chi phí, rủi ro hoặc tương thích công khai: L43/d:71
- Trì hoãn, ngoài phần này, vào những điều không phải mục tiêu: L43/d:72
- tiếp tục qua điều có thể khám phá và đã giao quyền, tạm dừng ở con người: L43/d:74

## Troubleshooting (troubleshooting, 8)
- phiên sau làm lại công việc, cách sửa bộ nhớ repo: L34/d:19-21
- write_text() với ngoại lệ bị che, mkstemp, fsync, os.replace: L34/d:92
- T-bogus bị mẫu từ chối: L34/c:30, 82, 170-175. Id T-001: L34/c:151
- init failed; refuse to launch agent: L35/c:222-224, L35/d:49
- lkg_diff trên 50 file, con người phê chuẩn mốc: L35/d:83, L35/c:134-135, --write-lkg: L35/c:191
- thăm dò chậm trở thành cảnh báo, dấu hiệu 3 giây: L35/c:58-60, L35/d:87
- no next_action recorded; needs human: L40/c:74
- Status BLOCKED với Blocking issues: L43/c:48, 59-61

## Questions (qa, 6)
- ba tháng nữa trong lượt chạy lại CI: L34/d:45
- lượt khởi tạo thứ hai là no-op trừ timestamp: L35/d:53
- chuyển giao không có next_action là báo cáo trạng thái: L40/d:47
- JSON được ưu tiên khi chúng khác nhau: L40/d:55
- dừng trinh sát khi mỗi quyết định được hỗ trợ, giao quyền, hoặc chưa biết: L43/d:61
- kết thúc ở 50-75% ngữ cảnh, không phải 95%: L40/d:108

## Tips (tips, 6)
- artifact lớn ngoài agent_state.json, giữ đường dẫn: L34/d:96
- pending_calls.jsonl trước thực thi: L34/d:94
- state.events.jsonl và snapshot vào state.json: L34/d:98
- một chuyển giao hoạt động mỗi nhánh và chủ đề: L40/d:106
- dữ kiện cần bằng chứng, đường dẫn file và dòng: L43/d:38
- không mạng, không LLM trong khởi tạo: L35/d:87
