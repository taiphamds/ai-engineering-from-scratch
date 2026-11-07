---
id: agent-benchmarks
title: Agent Benchmarks: SWE-bench to OSWorld
code: AB
subtitle: Chọn benchmark, đặt cổng bằng đúng kiểm thử, kiểm tra nhiễm dữ liệu và so sánh các lượt chạy trên mẫu số bằng nhau.
hue: 28
sources: phases/14-agent-engineering/19-benchmarks-swebench-gaia, phases/14-agent-engineering/20-benchmarks-webarena-osworld, phases/16-multi-agent-and-swarms/24-evaluation-coordination-benchmarks, projects/harness-bench
source_hash: 7ff044c00ba88674
---

## Single-agent benchmarks side by side
type: comparison
span: 2
from: phases/14-agent-engineering/19-benchmarks-swebench-gaia/docs/en.md, phases/14-agent-engineering/20-benchmarks-webarena-osworld/docs/en.md

| Yếu tố | SWE-bench | GAIA | WebArena | OSWorld |
|---|---|---|---|---|
| Kiểm thử | Vá mã | Dùng công cụ tổng quát | Tác vụ web, chân trời dài | Tác vụ máy tính thực |
| Kích thước | 2,294 issue, 12 repo Python | 466 câu hỏi, 300 riêng tư | 812 tác vụ, 4 ứng dụng | 369 tác vụ, 3 hệ điều hành |
| Đầu vào agent | Codebase tại commit trước sửa + issue | Câu hỏi. Web, đa phương thức | Ứng dụng tự host + tiện ích | Ảnh chụp màn hình 1920×1080 |
| Bộ đánh giá | Các kiểm thử FAIL_TO_PASS và PASS_TO_PASS | Không nêu | Dựa trên thực thi, API gym | Không nêu |
| Tốt nhất lúc phát hành | SWE-agent 12.5% | GPT-4 với plugin 15% | Agent GPT-4 14.41% | Mô hình tốt nhất 12.24% |
| Con người | Không nêu | 92% | 78.24% | 72.36% |
| Bẫy chính | Nhiễm dữ liệu | Nhầm với benchmark mã | Phiên bản ứng dụng được ghim đã cũ | Grounding GUI |

## Multi-agent benchmarks side by side
type: comparison
span: 2
from: phases/16-multi-agent-and-swarms/24-evaluation-coordination-benchmarks/docs/en.md

| Yếu tố | MARBLE | COMMA | MedAgentBoard | SWE-bench Pro |
|---|---|---|---|---|
| Đo | Cấu trúc liên kết sao, chuỗi, cây, đồ thị | Thông tin bất đối xứng đa phương thức | 4 loại tác vụ y tế | Không nhiễm dữ liệu, mốc cắt muộn hơn |
| Chấm điểm | KPI mốc, tiến độ từng phần | Hợp tác agent-agent | Đa agent so với LLM đơn so với quy tắc | 1865 bài toán, 41 repo |
| Điểm nổi bật | Đồ thị tốt nhất cho nghiên cứu | Mô hình tiên phong chật vật so với ngẫu nhiên | Đa agent KHÔNG chiếm ưu thế | ~23% trên Pro so với 70%+ trên Verified |
| Bài học | Lập kế hoạch nhận thức thêm ~3% | Đo trước khi tuyên bố | Nhiều hệ thống được thiết kế quá mức | Chỉ Verified không phải bằng chứng |

## Use X when
type: tips
from: phases/14-agent-engineering/19-benchmarks-swebench-gaia/docs/en.md, phases/14-agent-engineering/20-benchmarks-webarena-osworld/docs/en.md, phases/16-multi-agent-and-swarms/24-evaluation-coordination-benchmarks/docs/en.md

- SWE-bench Verified: một agent mã. Luôn báo cáo điểm Verified.
- SWE-bench Pro: kiểm tra thực tế về nhiễm dữ liệu. Pro là kiểm thử đặt cổng hiện tại.
- GAIA: một agent tổng quát. Dùng phần chia bảng xếp hạng riêng tư.
- AgentBench: so sánh đa môi trường qua 8 môi trường.
- WebArena Verified: một agent web. Tự host nó để đánh giá liên tục.
- OSWorld: một agent desktop. Chạy nó trong một nhóm VM.
- MARBLE: bạn so sánh các cấu trúc liên kết trên cùng cơ sở.
- AgentArch: bạn phải giải thích từng lớp của stack doanh nghiệp.
- Eval tùy chỉnh: các luồng sản phẩm của bạn. Ghi lại quỹ đạo chuẩn cho 20 tác vụ hàng đầu của bạn.

## SWE-bench gate: run_task
type: flow
from: phases/14-agent-engineering/19-benchmarks-swebench-gaia/code/main.py, phases/14-agent-engineering/19-benchmarks-swebench-gaia/docs/en.md

1. **Harness**: sao chép `state_before`. Đếm các kiểm tra FAIL_TO_PASS và PASS_TO_PASS đạt.
2. **Agent**: áp dụng bản vá vào bản sao trạng thái.
3. **Harness**: đếm lại các kiểm tra đạt trên trạng thái mới.
4. **Cổng sửa lỗi**: tất cả kiểm thử FAIL_TO_PASS phải đạt sau bản vá.
5. **Cổng không suy giảm**: `ptp_broke` phải bằng 0.
6. **Kết quả**: `resolved` chỉ là true khi cả hai cổng đạt.
7. **Báo cáo**: tỷ lệ giải quyết là số tác vụ đã giải quyết trên tất cả tác vụ.

## Harness Bench pipeline
type: architecture
from: projects/harness-bench/solution, projects/harness-bench/README.md

```arch
node | cases | 1,1 | Cases JSON | ID, Prompt, Expected | store
node | load | 2,1 | Cases() | strict decode, max 1000
node | eval | 3,1 | EvaluatePolicy() | 3 policies, call budget | process
node | board | 4,1 | Leaderboard() | equal denominators
node | rec | 2,2 | Recording | authored_fixture | store
node | http | 3,2 | HTTPModel() | chat-completions | model
node | score | 4,2 | Correct() | exact answer contract
edge | cases | load |
edge | load | eval | cases
edge | rec | eval | NewModel
edge | http | eval | ContextModel
edge | eval | score | answer
edge | eval | board | Result
```

## Run the lessons and the project
type: command-table
span: 2
from: phases/14-agent-engineering/19-benchmarks-swebench-gaia/docs/en.md, phases/14-agent-engineering/20-benchmarks-webarena-osworld/docs/en.md, phases/16-multi-agent-and-swarms/24-evaluation-coordination-benchmarks/docs/en.md, projects/harness-bench/README.md, projects/harness-bench/stages

| Lệnh | Chức năng |
|---|---|
| `python3 code/main.py` | Chạy harness đồ chơi của các bài học 14.19, 14.20 và 16.24 |
| `python3 scripts/project_test.py harness-bench --init /tmp/harness-bench-work` | Tạo workspace của người học |
| `python3 scripts/project_test.py harness-bench --stage 1 --path /tmp/harness-bench-work --strict` | Chấm một giai đoạn |
| `python3 scripts/project_test.py harness-bench --all --solution --strict` | Chấm lời giải tham chiếu |
| `go run . --budget 2 --out /tmp/orchard-budget.json` | Phát lại Orchard với 2 lời gọi mỗi chính sách |
| `go run . --cases <cases.json> --endpoint <url> --model <model>` | Gọi mô hình chat-completions trực tiếp |
| `--key-env <VAR>` | Đặt tên biến môi trường chứa khóa |

## Toy harness metrics in Python
type: annotated-code
lang: python
from: phases/14-agent-engineering/19-benchmarks-swebench-gaia/code/main.py, phases/14-agent-engineering/20-benchmarks-webarena-osworld/code/main.py, phases/16-multi-agent-and-swarms/24-evaluation-coordination-benchmarks/code/main.py

```python
resolved = (ftp_post == len(task.fail_to_pass)) and (ptp_broke == 0)
score = steps + modalities + tools    # GAIA level: <=2 is 1, <=5 is 2, else 3
efficiency = steps / task.gold_steps  # trajectory efficiency, 1.0 is gold
delta = r["accuracy_seen"] - r["accuracy_held"]
contam_flag = "*" if delta > 0.1 else " "  # held-set accuracy is canonical
vs_random = r["accuracy_held"] - rand_baseline  # baseline 0.15
r = run_bench(sys, n_seen=40, n_held=160, seed=17)
```

## CLI defaults
type: defaults
from: projects/harness-bench/solution/main.go, projects/harness-bench/README.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `--cases` | fixtures/orchard-cases.json | Mảng JSON các trường hợp |
| `--recording` | fixtures/orchard-recording.json | Bị bỏ qua khi `--endpoint` được đặt |
| `--budget` | 4 | Lời gọi mô hình mỗi chính sách, tối đa 10000 |
| `--timeout` | 30s | Hạn chót mỗi chính sách, tối đa 5 phút |
| `--temperature` | 0 | Temperature lấy mẫu HTTP |
| `--max-tokens` | 128 | Trần token đầu ra HTTP |
| Giới hạn trường hợp | 1000 | File bị giới hạn ở một MiB |
| Giới hạn yêu cầu HTTP | mười giây | Chuyển hướng và endpoint có truy vấn bị từ chối |

## Troubleshooting
type: troubleshooting
span: 2
from: projects/harness-bench/stages, projects/harness-bench/solution, projects/harness-bench/README.md, phases/14-agent-engineering/19-benchmarks-swebench-gaia/docs/en.md, phases/14-agent-engineering/20-benchmarks-webarena-osworld/docs/en.md, phases/16-multi-agent-and-swarms/24-evaluation-coordination-benchmarks/code/main.py

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| `Cases` trả về `ErrConflict` | Hai trường hợp dùng chung ID | Cho mỗi trường hợp ID duy nhất |
| `Cases` trả về lỗi trên câu trả lời hợp lệ | Khóa `Expected` viết sai | Sửa khóa. Trường không xác định bị từ chối |
| `Leaderboard` trả về `ErrConflict` | Digest tập dữ liệu, digest mô hình hoặc ngân sách khác nhau | Chạy lại tất cả chính sách trên một cấu hình |
| `15 min` không đạt khi so với `15 minutes` | Hợp đồng câu trả lời chính xác | Khai báo các biến thể trong hợp đồng riêng |
| Trạng thái là `budget-exhausted` | Một lần thử lại tiêu hết ngân sách | Các trường hợp sau vẫn ở trong `Total`. Tăng `--budget` |
| `recording exhausted for requested prompt` | Thiếu prompt hoặc mảng đã dùng hết | Thêm prompt chính sách chính xác vào `responses` |
| SWE-bench 50% giảm xuống 35% trên SWE-bench+ | Rò rỉ lời giải trong văn bản issue | Báo cáo điểm Verified và SWE-bench+ |
| Delta trên 0.1, cờ `*` | Tác vụ đã thấy có điểm cao hơn tác vụ giữ riêng | Chỉ trích dẫn độ chính xác tập giữ riêng |

## Numbers to remember
type: concepts
from: phases/14-agent-engineering/19-benchmarks-swebench-gaia/docs/en.md, phases/14-agent-engineering/20-benchmarks-webarena-osworld/docs/en.md, phases/16-multi-agent-and-swarms/24-evaluation-coordination-benchmarks/docs/en.md, projects/harness-bench/README.md

- **SWE-bench+**: 32.67% bản vá thành công rò rỉ lời giải. 31.08% có kiểm thử yếu.
- **Mốc cắt**: hơn 94% issue SWE-bench có trước mốc cắt của hầu hết mô hình.
- **OSWorld-Human**: các agent hàng đầu dùng số bước nhiều hơn chuẩn 1.4-2.7x.
- **OSWorld-G**: 564 mẫu chỉ grounding. Nó tách grounding khỏi lập kế hoạch.
- **Lợi ích nhóm agent**: delta ~30-40 điểm trên SWE-bench Pro.
- **Thuế phối hợp**: xuất hiện sau ~4 agent trên cấu trúc liên kết đồ thị.
- **Phát lại Orchard**: cơ sở 1/3 trong 3 lời gọi, thử lại khi lỗi 2/3 trong 4, bằng chứng 3/3 trong 3.
- **Không được đo**: chi phí, an toàn đối kháng, lĩnh vực của bạn và 1% tệ nhất ở các đuôi.

## Claim checklist
type: qa
from: phases/16-multi-agent-and-swarms/24-evaluation-coordination-benchmarks/docs/en.md, phases/14-agent-engineering/19-benchmarks-swebench-gaia/docs/en.md, projects/harness-bench/README.md

- **Benchmark và phần chia nào?** Verified so với Pro là khoảng cách lớn. Con số trên phần chia sai là vô giá trị.
- **Kiểm tra nhiễm dữ liệu?** Benchmark được phát hành sau mốc cắt huấn luyện không? Nếu không, xử lý thận trọng.
- **Mức cơ sở nào?** LLM đơn, ngẫu nhiên và công trình đa agent trước đó. Không phải bản sao chưa tinh chỉnh của cùng hệ thống.
- **Ý nghĩa thống kê?** N lần thử, p-value và khoảng tin cậy. Lượt chạy đơn lẻ gây hiểu lầm.
- **Chi phí được công bố?** Token mỗi tác vụ và thời gian thực. Báo cáo P50/P75/P95, không phải một con số.
- **Bằng chứng so sánh được?** Cùng SHA-256 tập dữ liệu, SHA-256 cấu hình mô hình và ngân sách lời gọi.
- **Thử lại khi trả lời sai?** Không. Thử lại khi lỗi không bao giờ xem câu trả lời kỳ vọng.
