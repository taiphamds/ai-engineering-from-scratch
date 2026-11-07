# Evidence: cheatsheets/agent-benchmarks.md

Abbreviations: L19 = phases/14-agent-engineering/19-benchmarks-swebench-gaia, L20 = phases/14-agent-engineering/20-benchmarks-webarena-osworld, M24 = phases/16-multi-agent-and-swarms/24-evaluation-coordination-benchmarks, HB = projects/harness-bench, d = docs/en.md, c = code/main.py, S = HB/solution, St1 = projects/harness-bench/stages/01-load-unseen-benchmark-cases/docs/en.md, St2 = projects/harness-bench/stages/02-define-exactly-what-a-correct-answer-means/docs/en.md, St3 = projects/harness-bench/stages/03-run-a-harness-under-a-call-budget/docs/en.md, St4 = projects/harness-bench/stages/04-compare-runs-on-equal-denominators/docs/en.md.

## Single-agent benchmarks side by side (comparison)
- Kiểm thử: vá mã L19/d:3, dùng công cụ tổng quát L19/d:3, tác vụ web chân trời dài L20/d:25, tác vụ máy tính thực L20/d:39
- Kích thước: 2,294 issue từ 12 repo Python L19/d:32; 466 câu hỏi và 300 riêng tư L19/d:53; 812 tác vụ trong 4 ứng dụng L20/d:25; 369 tác vụ trên Ubuntu, Windows, macOS L20/d:39
- Đầu vào agent: codebase tại commit trước sửa cộng issue L19/d:33, web và đa phương thức L19/d:55, ứng dụng tự host cộng tiện ích L20/d:25-26; ảnh chụp màn hình 1920×1080 L20/d:41
- Bộ đánh giá: FAIL_TO_PASS và PASS_TO_PASS L19/d:35, dựa trên thực thi qua API gym L20/d:27. các bộ đánh giá GAIA và OSWorld không được nêu trong nguồn
- Tốt nhất lúc phát hành: SWE-agent 12.5% L19/d:37, GPT-4 với plugin 15% L19/d:54, agent GPT-4 14.41% L20/d:28, mô hình tốt nhất 12.24% L20/d:42
- Con người: 92% L19/d:54, 78.24% L20/d:28, 72.36% L20/d:42
- Bẫy chính: nhiễm dữ liệu L19/d:43-49, nhầm với benchmark mã L19/d:58, ứng dụng được ghim đã cũ L20/d:62, GUI grounding L20/d:46

## Multi-agent benchmarks side by side (comparison)
- Đo: các cấu trúc liên kết MARBLE M24/d:22, COMMA thông tin bất đối xứng M24/d:36, MedAgentBoard bốn loại M24/d:42, Pro không nhiễm dữ liệu với mốc cắt muộn hơn M24/d:56
- Chấm điểm: KPI mốc M24/d:22, hợp tác agent-agent M24/d:36, đa agent so với LLM đơn so với dựa trên quy tắc M24/d:42; 1865 bài toán trong 41 repo M24/d:56
- Điểm nổi bật: đồ thị tốt nhất cho nghiên cứu M24/d:26, chật vật so với mức cơ sở ngẫu nhiên M24/d:36, KHÔNG chiếm ưu thế M24/d:44, ~23% so với 70%+ M24/d:56
- Bài học: lập kế hoạch nhận thức ~3% M24/d:30, đo trước khi tuyên bố M24/d:38, được thiết kế quá mức M24/d:46, Verified không còn là bằng chứng M24/d:63

## Use X when (tips)
- SWE-bench Verified cho agent mã, báo cáo Verified: L19/d:102
- SWE-bench Pro kiểm tra thực tế, kiểm thử đặt cổng hiện tại: M24/d:54, 63
- GAIA phần chia bảng xếp hạng riêng tư: L19/d:103
- AgentBench đa môi trường, 8 môi trường: L19/d:62, 104
- WebArena Verified tự host đánh giá liên tục: L20/d:87
- OSWorld trong một nhóm VM: L20/d:88
- MARBLE so sánh các cấu trúc liên kết trên cùng cơ sở: M24/d:32
- AgentArch giải thích từng lớp: M24/d:52
- Quỹ đạo chuẩn cho 20 tác vụ hàng đầu: L20/d:90

## SWE-bench gate: run_task (flow)
1. sao chép state_before, số đếm trước: L19/c:35-37
2. áp dụng bản vá vào bản sao: L19/c:39
3. số đếm sau: L19/c:41-42
4. ftp_post bằng tất cả FAIL_TO_PASS: L19/c:46, L19/d:125
5. ptp_broke là 0: L19/c:45-46, L19/d:126
6. resolved: L19/c:46
7. tỷ lệ giải quyết: L19/c:113

## Harness Bench pipeline (architecture)
- JSON Cases với ID, Prompt, Expected: HB/README.md:31, S/types.go:12-17
- Cases() giải mã nghiêm ngặt, tối đa 1000: S/stage1.go:10-26, S/main.go:31
- EvaluatePolicy() 3 chính sách dưới ngân sách lời gọi: S/stage3.go:20-26, S/main.go:63-65
- Leaderboard() các mẫu số bằng nhau: S/stage4.go:9-44, St4:13
- Recording authored_fixture, NewModel: S/adapters.go:77, 90, S/main.go:46-51
- HTTPModel() chat-completions: S/adapters.go:109, HB/README.md:39
- Correct() hợp đồng chính xác: S/stage2.go:5-9, St2:13
- Các trường hợp biên: S/main.go:27-72

## Run the lessons and the project (command-table)
- python3 code/main.py: L19/d:95, L20/d:80, M24/d:106
- project_test.py --init: HB/README.md:15, St1:40
- --stage 1 --path --strict: HB/README.md:16, St1:41
- --all --solution --strict: HB/README.md:17
- go run . --budget 2 --out /tmp/orchard-budget.json: St3:50
- go run . --cases --endpoint --model: HB/README.md:36
- --key-env: HB/README.md:39

## Toy harness metrics in Python (annotated-code)
- quy tắc resolved: L19/c:46
- điểm GAIA và ngưỡng cấp độ: L19/c:63-68
- efficiency = steps / task.gold_steps: L20/c:136
- delta đã thấy trừ giữ riêng: M24/c:94
- contam_flag trên 0.1, tập giữ riêng chuẩn tắc: M24/c:95, 102
- vs_random, mức cơ sở 0.15: M24/c:96, 59
- run_bench(sys, n_seen=40, n_held=160, seed=17): M24/c:93

## CLI defaults (defaults)
- --cases fixtures/orchard-cases.json: S/main.go:13
- --recording fixtures/orchard-recording.json, endpoint vô hiệu hóa bản ghi: S/main.go:14-15
- --budget 4, tối đa 10000: S/main.go:20, 24
- --timeout 30s, tối đa 5 phút: S/main.go:21, 24
- --temperature 0: S/main.go:18, HB/README.md:39
- --max-tokens 128: S/main.go:19, HB/README.md:39
- 1000 trường hợp, một MiB: S/main.go:31, HB/README.md:31
- mười giây, từ chối chuyển hướng và endpoint mang truy vấn: HB/README.md:39

## Troubleshooting (troubleshooting)
- ID trùng cho ErrConflict: S/stage1.go:32-33, St1:21
- khóa Expected viết sai gây lỗi, trường không xác định bị từ chối: St1:33, S/stage1.go:15
- Leaderboard ErrConflict khi digest hoặc ngân sách không khớp: S/stage4.go:28-30, St4:21
- 15 min không đạt khi so với 15 minutes, hợp đồng riêng: St2:21
- budget-exhausted, các trường hợp sau vẫn ở mẫu số: S/stage3.go:26-27, St3:21, HB/README.md:45
- recording exhausted for requested prompt, prompt chính xác trong responses: S/adapters.go:99, HB/README.md:33
- SWE-bench 50% xuống 35% trên SWE-bench+, báo cáo cả hai: L19/d:49
- delta trên 0.1 cờ *, tập giữ riêng chuẩn tắc: M24/c:85, 95, 102

## Numbers to remember (concepts)
- 32.67% và 31.08%: L19/d:46
- hơn 94% có trước các mốc cắt: L19/d:45
- nhiều hơn 1.4-2.7x bước: L20/d:52
- 564 mẫu grounding, tách grounding khỏi lập kế hoạch: L20/d:51
- delta ~30-40 điểm: M24/d:63
- thuế phối hợp sau ~4 agent: M24/d:29
- Orchard 1/3, 2/3, 3/3: HB/README.md:29
- không đo: chi phí, an toàn, lĩnh vực, 1% tệ nhất: L19/d:68-71

## Claim checklist (qa)
- benchmark và phần chia, vô giá trị trên phần chia sai: M24/d:73
- kiểm tra nhiễm dữ liệu: M24/d:74
- so sánh mức cơ sở: M24/d:75
- ý nghĩa thống kê: M24/d:76
- công bố chi phí: M24/d:78, P50/P75/P95: L19/d:75
- bằng chứng so sánh được SHA-256 và ngân sách: HB/README.md:43
- thử lại khi lỗi không bao giờ xem câu trả lời kỳ vọng: HB/README.md:45
