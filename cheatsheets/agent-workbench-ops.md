---
id: agent-workbench-ops
title: Repo Memory, Init Scripts and Handoffs
code: RM
subtitle: Định khung tác vụ, giữ trạng thái trong file được kiểm tra schema, thăm dò trước khởi động, và kết thúc mỗi phiên bằng gói chuyển giao.
hue: 30
sources: phases/14-agent-engineering/34-repo-memory-and-state, phases/14-agent-engineering/35-initialization-scripts, phases/14-agent-engineering/40-multi-session-handoff, phases/14-agent-engineering/41-workbench-for-real-repos, phases/14-agent-engineering/43-frame-the-task-before-code
source_hash: 02eda89dcde22cea
---

## One workbench session
type: flow
from: phases/14-agent-engineering/41-workbench-for-real-repos/docs/en.md, phases/14-agent-engineering/43-frame-the-task-before-code/docs/en.md, phases/14-agent-engineering/35-initialization-scripts/docs/en.md, phases/14-agent-engineering/40-multi-session-handoff/docs/en.md

1. **Định khung**: viết mục tiêu, dữ kiện, đường dẫn, chấp nhận và điều chưa biết trước mọi chỉnh sửa.
2. **Script khởi tạo**: thăm dò workbench. Khi thất bại, dừng và báo cho con người.
3. **Đọc**: tải hợp đồng phạm vi và `agent_state.json`.
4. **Chỉnh sửa**: chỉ thay đổi file được phép.
5. **Chứng minh**: chạy lệnh chấp nhận qua feedback runner.
6. **Phán xét**: chạy cổng xác minh, rồi người đánh giá.
7. **Dọn dẹp**: `clean_state.json` phải chứa danh sách rỗng.
8. **Chuyển giao**: tạo `handoff.md` và `handoff.json`.

## Commands
type: command-table
span: 2
from: phases/14-agent-engineering/34-repo-memory-and-state/docs/en.md, phases/14-agent-engineering/35-initialization-scripts/code/main.py, phases/14-agent-engineering/40-multi-session-handoff/docs/en.md, phases/14-agent-engineering/41-workbench-for-real-repos/docs/en.md, phases/14-agent-engineering/43-frame-the-task-before-code/docs/en.md, phases/14-agent-engineering/43-frame-the-task-before-code/code/main.py

| Lệnh | Chức năng |
|---|---|
| `python3 code/main.py` | Chạy demo bài học. Mỗi demo ghi file của nó cạnh script |
| `python3 code/main.py` trong bài học 34 | Ghi `workdir/agent_state.json` và `workdir/task_board.json` |
| `python3 code/main.py --no-cache` | Bài học 35: bỏ qua `prereqs.lock` và chạy mọi thăm dò |
| `python3 code/main.py --write-lkg` | Bài học 35: ghim HEAD hiện tại làm bản tốt cuối cùng đã biết |
| `git diff --name-only <baseline> HEAD` | Lệnh phía sau thăm dò `lkg_diff` |
| `python3 code/main.py` trong bài học 40 | Ghi `handoff.md` và `handoff.json` |
| `python3 -m unittest discover code/tests -v` | Bài học 43: kiểm thử bộ xác thực khung tác vụ |
| `python3 -m unittest tests.test_accounts` | Lệnh chấp nhận của khung ví dụ |

## Schema-first state
type: annotated-code
lang: python
from: phases/14-agent-engineering/34-repo-memory-and-state/code/main.py

```python
"required": ["schema_version", "active_task_id", "touched_files", "next_action"]
"active_task_id": {"type": ["string", "null"], "pattern": r"^(T-\d{3,}|)$"}
"status": {"enum": ["todo", "in_progress", "done", "blocked"]}
mgr = StateManager(state_path, STATE_SCHEMA)
state = mgr.load()                          # read, then validate
mgr.commit(state)                           # validate, then atomic_write
fd, tmp_name = tempfile.mkstemp(prefix=path.name + ".", dir=path.parent)
os.fsync(fh.fileno())                       # flush to disk first
os.replace(tmp_name, path)                  # atomic rename
```

## Init probes
type: concepts
from: phases/14-agent-engineering/35-initialization-scripts/code/main.py, phases/14-agent-engineering/35-initialization-scripts/docs/en.md

- **`probe_runtime`**: thất bại dưới `REQUIRED_PYTHON`.
- **`probe_dependencies`**: `importlib.util.find_spec` cho mỗi dependency.
- **`probe_test_command`**: `shutil.which` trên lệnh kiểm thử.
- **`probe_env`**: thất bại khi thiếu biến môi trường.
- **`probe_state_freshness`**: cảnh báo khi trạng thái cũ hoặc không có.
- **`probe_lkg_diff`**: thất bại khi vượt ngân sách diff file.
- **Thăm dò**: trả về `(name, status, detail)`.
- **Báo cáo**: `init_report.json`. Thoát 1 khi có bất kỳ thất bại nào.

## Defaults and numbers
type: defaults
from: phases/14-agent-engineering/35-initialization-scripts/code/main.py, phases/14-agent-engineering/34-repo-memory-and-state/code/main.py, phases/14-agent-engineering/40-multi-session-handoff/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `REQUIRED_PYTHON` | (3, 10) | Sàn thăm dò runtime |
| `STATE_FRESHNESS_SECONDS` | 24 * 60 * 60 | Trạng thái cũ hơn cho cảnh báo |
| `LOCK_TTL_SECONDS` | 24 * 60 * 60 | Lock mới bỏ qua các thăm dò |
| `PROBE_BUDGET_SECONDS` | 3.0 | Đạt chậm hơn trở thành cảnh báo |
| `LKG_FILE_DIFF_BUDGET` | 50 | Nhiều file thay đổi hơn là thất bại |
| `schema_version` | 1 | Giá trị enum duy nhất được phép |
| `TAIL_K` | 5 | Các bản ghi phản hồi giữ trong chuyển giao |
| Tổng rủi ro đánh giá | 7 | Dưới mức đó, chuyển giao thêm cảnh báo |

## Seven handoff fields
type: concepts
from: phases/14-agent-engineering/40-multi-session-handoff/docs/en.md, phases/14-agent-engineering/40-multi-session-handoff/code/main.py

- **`summary`**: một đoạn về những gì đã làm.
- **`changed_files`**: diff nhìn lướt.
- **`commands_run`**: những gì thực sự được thực thi.
- **`failed_attempts`**: những gì đã thử và tại sao thất bại.
- **`open_risks`**: những gì có thể gây hại phiên tiếp theo, với mức độ nghiêm trọng.
- **`next_action`**: bước cụ thể đầu tiên. Trường then chốt.
- **`verdict_pointer`**: `outputs/verification/<task_id>.json` và đánh giá.
- **`feedback_tail`**: các bản ghi `TAIL_K` cuối cộng mọi lần thoát khác không.

## Prompt-only versus workbench
type: comparison
from: phases/14-agent-engineering/41-workbench-for-real-repos/code/main.py, phases/14-agent-engineering/41-workbench-for-real-repos/docs/en.md

| Kết quả | Chỉ prompt | Được workbench hướng dẫn |
|---|---|---|
| `tests_actually_run` | False | True |
| `acceptance_met` | False | True |
| `files_outside_scope` | 2 | 0 |
| `handoff_quality` | thiếu | gói đầy đủ |
| `reviewer_total` | 3 | 9 |
| Các bước | Đọc, sửa, tuyên bố hoàn thành | 8 bước, khởi tạo đến chuyển giao |

## Task frame
type: annotated-code
lang: python
from: phases/14-agent-engineering/43-frame-the-task-before-code/code/main.py, phases/14-agent-engineering/43-frame-the-task-before-code/docs/en.md

```python
frame = TaskFrame(
    goal="Prevent duplicate email addresses during signup",
    allowed_paths=["app/accounts.py", "tests/test_accounts.py"],
    forbidden_paths=["migrations/**", "deploy/**"],
    acceptance=["python3 -m unittest tests.test_accounts"],
    facts=[RepositoryFact("Duplicate errors use status 409",
                          "tests/test_accounts.py:44")],  # receipt
    unknowns=["Whether email comparison is case-insensitive"])
issues = validate(frame)          # empty list means READY
render(frame)                     # Markdown, Status: READY or BLOCKED
```

## Classify each unknown
type: concepts
from: phases/14-agent-engineering/43-frame-the-task-before-code/docs/en.md

- **Có thể khám phá**: repository hoặc hệ thống đang chạy có thể trả lời. Tiếp tục.
- **Có thể quyết định**: hợp đồng tác vụ trao quyền cho agent. Tiếp tục.
- **Con người**: thay đổi hành vi sản phẩm, chi phí, rủi ro hoặc tương thích công khai. Tạm dừng.
- **Trì hoãn**: ngoài phần này. Đặt nó vào những điều không phải mục tiêu.

## Troubleshooting
type: troubleshooting
span: 2
from: phases/14-agent-engineering/34-repo-memory-and-state/docs/en.md, phases/14-agent-engineering/34-repo-memory-and-state/code/main.py, phases/14-agent-engineering/35-initialization-scripts/docs/en.md, phases/14-agent-engineering/35-initialization-scripts/code/main.py, phases/14-agent-engineering/40-multi-session-handoff/code/main.py, phases/14-agent-engineering/43-frame-the-task-before-code/code/main.py

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| Phiên tiếp theo làm lại công việc đã xong | Trạng thái nằm trong chat, không trong repo | Giữ trạng thái trong JSON được kiểm tra schema trong repo |
| Phiên tiếp tục trên trạng thái hỏng | `write_text()` với ngoại lệ bị che | Dùng `atomic_write`: `mkstemp`, `fsync`, `os.replace` |
| `does not match` trên `T-bogus` | Id tác vụ vi phạm mẫu | Dùng id như T-001 |
| `init failed; refuse to launch agent` | Thăm dò có trạng thái fail | Sửa thăm dò. Không khởi động agent |
| `lkg_diff` thất bại, file thay đổi vượt ngân sách | Hơn 50 file kể từ bản tốt cuối cùng đã biết | Con người phê chuẩn mốc bằng `--write-lkg` |
| Thăm dò đạt chuyển thành cảnh báo với `slow:` | Thăm dò vượt ngân sách 3 giây | Đưa nó khỏi khởi tạo hoặc cache kết quả |
| `no next_action recorded; needs human` | Trạng thái không có `next_action` | Đặt `next_action` trước chuyển giao |
| Khung `Status: BLOCKED` | `validate` tìm thấy vấn đề | Sửa từng dòng dưới Blocking issues |

## Questions
type: qa
from: phases/14-agent-engineering/34-repo-memory-and-state/docs/en.md, phases/14-agent-engineering/35-initialization-scripts/docs/en.md, phases/14-agent-engineering/40-multi-session-handoff/docs/en.md, phases/14-agent-engineering/43-frame-the-task-before-code/docs/en.md

- **Điều gì vào bộ nhớ repo?** Dữ liệu hữu ích ba tháng nữa trong lần chạy lại CI.
- **Hai lượt khởi tạo liên tiếp?** Lượt thứ hai là no-op trừ timestamp mới.
- **Chuyển giao không có `next_action`?** Nó là báo cáo trạng thái, không phải chuyển giao.
- **`handoff.md` và `handoff.json` khác nhau?** JSON được ưu tiên.
- **Khi nào dừng đọc repo?** Khi mỗi quyết định có bằng chứng, được giao quyền, hoặc là điều chưa biết.
- **Khi nào kết thúc?** Ở 50-75% ngân sách ngữ cảnh, không phải ở 95%.

## Tips
type: tips
from: phases/14-agent-engineering/34-repo-memory-and-state/docs/en.md, phases/14-agent-engineering/40-multi-session-handoff/docs/en.md, phases/14-agent-engineering/43-frame-the-task-before-code/docs/en.md, phases/14-agent-engineering/35-initialization-scripts/docs/en.md

- Giữ artifact lớn ngoài `agent_state.json`. Chỉ lưu đường dẫn.
- Ghi log mỗi ID lời gọi công cụ vào `pending_calls.jsonl` trước thực thi.
- Nối mỗi thay đổi vào `state.events.jsonl`. Chụp snapshot vào `state.json`.
- Giữ một chuyển giao đang hoạt động trên mỗi nhánh và chủ đề.
- Cho mỗi dữ kiện bằng chứng: đường dẫn file và dòng.
- Khởi tạo không có mạng và không lời gọi LLM.
