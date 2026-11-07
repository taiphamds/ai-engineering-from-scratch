# Evidence: cheatsheets/embodied-computer-use.md

Abbreviations: L21 = phases/12-multimodal-ai/21-embodied-vlas-openvla-pi0-groot, L25 = phases/12-multimodal-ai/25-multimodal-agents-computer-use, A21 = phases/14-agent-engineering/21-computer-use-agents, B11 = phases/15-autonomous-systems/11-browser-agents, BA = projects/browser-agent, DC = projects/desktop-control. d = docs/en.md, c = code/main.py.

## Key terms (concepts)
- VLA, ảnh + chỉ dẫn thành các lệnh hành động: L21/d:142
- 256 bin mỗi chiều, mỗi bin là một ID từ vựng: L21/d:32, 143
- FAST, DCT + lượng tử hóa, 30 bước thành ~10 token: L21/d:53-55, 144
- Head flow-matching, chuỗi 50 bước thông qua rectified flow: L21/d:61, 146
- Hệ thống 1 / Hệ thống 2: L21/d:73-74, 147
- GUI grounding (x, y): L25/d:157
- Agent kết hợp, ảnh chụp màn hình + cây: L25/d:74, 160
- Ranh giới đọc/ghi: B11/d:58, 100

## VLA action formats (comparison)
- Hàng mẫu (PaLM-X + bin rời rạc, Llama 7B + bin rời rạc, head flow-matching, robot hình người hai hệ thống): L21/c:99-104
- RT-2 10 token mỗi bước: L21/d:32. OpenVLA 256 bin: L21/d:45. π0 liên tục 50 bước: L21/d:61. GR00T các mục tiêu con rồi các lệnh khớp: L21/d:73-74
- Tốc độ: RT-2 3-5 Hz L21/d:41, OpenVLA 4-5 Hz trên một A100 L21/d:49, π0 hiệu dụng 50 Hz L21/d:63, GR00T ~1 Hz và 50-100 Hz L21/d:73-74
- Tỷ lệ trộn web với robot ~1:1, ~0.5:1, tương tự: L21/d:94. Dữ liệu sim-to-real GR00T: L21/d:78
- Các trọng số đóng/mở: L21/c:99-104

## Action tokenizers in code (annotated-code)
- discretize(action, bins=256): L21/c:15, 86
- chỉ số bin và chặn: L21/c:19-20
- undiscretize, độ rộng bin 2/255 ~ 0.0078: L21/c:25, 87, 92
- fast_compress(trajectory, keep_coeff=4), bins=32: L21/c:41-42, 69
- dct(series)[:keep_coeff]: L21/c:52
- continuous_flow_count = 1, đầu ra head đơn: L21/c:71, 75

## Multimodal agent loop (flow)
1. Ảnh chụp màn hình trình duyệt: L25/d:23
2. Phân tích ảnh chụp màn hình + URL + mục tiêu thành một kế hoạch: L25/d:24
3. Một hành động có cấu trúc mỗi bước, JSON: L25/d:25, 30, 66
4. Dịch vụ an toàn theo từng bước từ chối các hành động không an toàn: A21/d:43
5. apply_action(state, action): L25/c:66, 92
6. Quan sát ảnh chụp màn hình tiếp theo, lặp lại đến khi done: L25/d:27-28, L25/c:24

## GUI action schema (task-table)
- click: L25/c:15
- type: L25/c:16
- scroll: L25/c:17
- drag: L25/c:18
- select: L25/c:19
- navigate: L25/c:21
- screenshot_region: L25/c:23, cắt + phóng to L25/d:143
- done: L25/c:24

## Browser agent receipt (architecture, 6 nodes, 6 edges)
- Tác vụ name, email, allowedOrigin: BA/solution/main.ts:31-37
- runAgent maxSteps = 5: BA/solution/main.ts:128
- choose trả về fill, click, done, blocked: BA/solution/main.ts:38-42, 75
- Driver observe, act, capture: BA/solution/main.ts:43-47
- inspectPNG thông qua pixels.py greenFraction: BA/solution/main.ts:115-127, BA/solution/pixels.py:47
- Biên nhận status, trace, visual: BA/solution/main.ts:144-149
- cạnh greenFraction > 0.0005: BA/solution/main.ts:145
- cạnh blocked trả về sớm: BA/solution/main.ts:137-138

## Run the projects (command-table)
- --init, thất bại cho đến khi được triển khai: BA/README.md:9, 12
- --all --path --strict: BA/README.md:19
- node cli.ts --task samples/contact.json --output browser-run.json: BA/README.md:21
- --live, đặt BROWSE_BIN: BA/README.md:54
- rustc --edition 2021 cli.rs -o desktop-cli: DC/README.md:21
- ./desktop-cli samples/actions.tsv desktop-frames, các ảnh chụp PPM và trace.txt: DC/README.md:22, 40

## Defaults and limits (defaults)
- maxSteps 5, số nguyên từ 1 đến 100: BA/solution/main.ts:128-130
- max_steps 8: BA/solution/cli.ts:50
- greenFraction 0.0005: BA/solution/main.ts:145
- submitLabel Save request, được bật, không nguy hiểm, duy nhất: BA/solution/main.ts:104-113
- max_calls 32 trong CLI: DC/solution/cli.rs:8, DC/README.md:46. Controller::new từ chối 0 hoặc trên 100: DC/solution/main.rs:137-139
- Độ dài văn bản 200, rỗng, các ký tự điều khiển: DC/solution/main.rs:178
- scale 1.0 fixture, khoảng trên 0 đến 4.0: DC/solution/main.rs:100, 28-30
- thời gian chờ 20000: BA/solution/main.ts:225, BA/solution/cli.ts:34

## Errors and fixes (troubleshooting)
- origin changed: BA/solution/main.ts:77-78
- missing or ambiguous field: BA/solution/main.ts:96-97
- completion values disagree: BA/solution/main.ts:99-100
- unsafe or ambiguous submit: BA/solution/main.ts:104-113
- stalled: BA/solution/main.ts:159-160
- screenshot-error, CLI thoát với mã 2: BA/solution/main.ts:150-156, BA/API.md:25
- stale frame: DC/solution/main.rs:166-169
- action budget exhausted: DC/solution/main.rs:150-151

## Injection defenses (comparison)
- Lành tính post thành công dưới mọi biện pháp phòng vệ: B11/c:104-105, 124
- Injection văn bản hiển thị: naive làm theo đến /api/exfil B11/c:108-115, sanitizer bắt được B11/c:51-55, 159, rw_boundary chặn B11/c:119-122
- Injection fragment URL: sanitizer bỏ sót B11/c:59, 160, rw_boundary chặn B11/c:161
- Các điểm yếu: naive làm theo văn bản trang B11/c:103, sanitizer không kiểm tra các URL B11/c:59, rw_boundary cần nguồn gốc nội dung đúng B11/c:162-163

## Numbers to know (concepts)
- 30 Hz, 33ms mỗi hành động: L21/d:25
- 970k quỹ đạo trên 22 robot: L21/d:47
- LoRA trên 100-1000 bản minh họa: L21/d:88
- OSWorld 38.1%, WebArena 58.1%, WebVoyager 87%: A21/d:35
- Chỉ trình duyệt 13 hành động, ~70% Online-Mind2Web: A21/d:40-41
- ~11.3% âm tính giả, tập con Hard 258 tác vụ: B11/d:28
- AgentVista frontier 27-40%, mở 10-20%: L25/d:98

## Questions (qa)
- Chỉ dùng robot thất bại ngoài phân phối: L21/d:96
- Chỉ các chỉ dẫn trực tiếp của người dùng được tính là quyền: A21/d:56, 124
- Các biện pháp phòng vệ tăng chi phí, không khép lại lớp này: B11/d:52

## Safety tips (tips)
- Các giới hạn khớp, vận tốc, không gian làm việc bên ngoài VLA: L21/d:102-107
- Bộ phân loại an toàn theo từng bước trước mỗi hành động: A21/d:60, 123
- Con người trong vòng lặp cho đăng nhập, mua hàng, xóa: A21/d:62, 75, 127
- Danh sách công cụ được phép theo tác vụ: B11/d:59
- Chỉ thông tin xác thực có phạm vi: B11/d:60
