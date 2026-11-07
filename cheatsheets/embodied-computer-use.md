---
id: embodied-computer-use
title: Embodied VLAs and Computer-Use Agents
code: EC
subtitle: Các định dạng hành động cho robot, lược đồ hành động GUI, cổng an toàn và các vòng lặp agent có giới hạn cho trình duyệt và desktop.
hue: 28
sources: phases/12-multimodal-ai/21-embodied-vlas-openvla-pi0-groot, phases/12-multimodal-ai/25-multimodal-agents-computer-use, phases/14-agent-engineering/21-computer-use-agents, phases/15-autonomous-systems/11-browser-agents, projects/browser-agent, projects/desktop-control
source_hash: ed62e605dc94b3cc
---

## Key terms
type: concepts
from: phases/12-multimodal-ai/21-embodied-vlas-openvla-pi0-groot/docs/en.md, phases/12-multimodal-ai/25-multimodal-agents-computer-use/docs/en.md, phases/14-agent-engineering/21-computer-use-agents/docs/en.md, phases/15-autonomous-systems/11-browser-agents/docs/en.md

- **VLA**: một mô hình nhận ảnh và chỉ dẫn rồi xuất các lệnh hành động.
- **Token hóa hành động**: lượng tử hóa từng mục tiêu khớp thành 256 bin. Mỗi bin là một ID từ vựng.
- **FAST**: DCT cộng lượng tử hóa. Một quỹ đạo 30 bước trở thành ~10 token.
- **Head flow-matching**: transformer nhỏ xuất một chuỗi hành động 50 bước thông qua rectified flow.
- **Hệ thống 1 / Hệ thống 2**: VLM lớn lập kế hoạch chậm. Head hành động nhỏ hành động nhanh.
- **GUI grounding**: mô hình xuất (x, y) cho mục tiêu của một chỉ dẫn trên một ảnh chụp màn hình.
- **Agent kết hợp**: sử dụng ảnh chụp màn hình và cây trợ năng cùng nhau.
- **Ranh giới đọc/ghi**: đọc không bao giờ gây hệ quả. Một lần ghi cần phê duyệt mới.

## VLA action formats
type: comparison
from: phases/12-multimodal-ai/21-embodied-vlas-openvla-pi0-groot/docs/en.md, phases/12-multimodal-ai/21-embodied-vlas-openvla-pi0-groot/code/main.py
span: 2

| Yếu tố | RT-2 | OpenVLA | π0 | GR00T N1 |
|---|---|---|---|---|
| Mẫu | PaLM-X + bin rời rạc | Llama 7B + bin rời rạc | head flow-matching | robot hình người hai hệ thống |
| Đầu ra hành động | 10 token mỗi bước | 256 bin mỗi chiều | chuỗi 50 bước liên tục | các mục tiêu con, rồi các lệnh khớp |
| Tốc độ | 3-5 Hz | 4-5 Hz trên một A100 | hiệu dụng 50 Hz | lập kế hoạch ~1 Hz, hành động 50-100 Hz |
| Tỷ lệ trộn web với robot | ~1:1 | ~0.5:1 | tương tự | dữ liệu sim-to-real |
| Các trọng số | đóng | mở | mở | mở |

## Action tokenizers in code
type: annotated-code
lang: python
from: phases/12-multimodal-ai/21-embodied-vlas-openvla-pi0-groot/code/main.py

```python
tokens = discretize(action, bins=256)          # [-1,1]^D to D integer bins
idx = int((a + 1) / 2 * (bins - 1))            # then clamp to 0..bins-1
recovered = undiscretize(tokens, bins=256)     # bin width = 2/255 ~ 0.0078
fast_tokens = fast_compress(trajectory, keep_coeff=4)  # per-dim DCT, bins=32
coeffs = dct(series)[:keep_coeff]              # keep low-frequency terms
continuous_flow_count = 1                      # single head output
```

## Multimodal agent loop
type: flow
from: phases/12-multimodal-ai/25-multimodal-agents-computer-use/docs/en.md, phases/12-multimodal-ai/25-multimodal-agents-computer-use/code/main.py, phases/14-agent-engineering/21-computer-use-agents/docs/en.md

1. **Agent**: chụp ảnh màn hình trình duyệt.
2. **VLM**: phân tích ảnh chụp màn hình, URL và mục tiêu thành một kế hoạch.
3. **VLM**: phát một hành động JSON có cấu trúc mỗi bước.
4. **An toàn**: đánh giá từng hành động trước khi thực thi. Từ chối các hành động không an toàn.
5. **Wrapper**: `apply_action(state, action)` trả về trạng thái mới.
6. **Agent**: quan sát ảnh chụp màn hình tiếp theo. Lặp lại cho đến `done`.

## GUI action schema
type: task-table
from: phases/12-multimodal-ai/25-multimodal-agents-computer-use/code/main.py, phases/12-multimodal-ai/25-multimodal-agents-computer-use/docs/en.md

| Tác vụ | Mã |
|---|---|
| Nhấp một mục tiêu | `"click": ["x", "y", "element_desc"]` |
| Nhập văn bản | `"type":  ["text", "x", "y"]` |
| Cuộn | `"scroll": ["direction", "amount"]` |
| Kéo | `"drag": ["x0", "y0", "x1", "y1"]` |
| Chọn một lựa chọn | `"select": ["option_index"]` |
| Đi đến một URL | `"navigate": ["url"]` |
| Cắt và phóng to | `"screenshot_region": ["x0", "y0", "x1", "y1"]` |
| Kết thúc tác vụ | `"done": ["success", "explanation"]` |

## Browser agent receipt
type: architecture
from: projects/browser-agent/solution/main.ts, projects/browser-agent/solution/pixels.py, projects/browser-agent/API.md

```arch
node | task | 1,1 | Task | name, email, allowedOrigin | client
node | loop | 2,1 | runAgent | maxSteps = 5 | process
node | choose | 3,1 | choose | fill, click, done, blocked | process
node | driver | 1,2 | Driver | observe, act, capture | client
node | png | 2,2 | inspectPNG | pixels.py greenFraction | process
node | out | 3,2 | Receipt | status, trace, visual | store
edge | task | loop |
edge | loop | choose | Observation
edge | driver | loop | observe
edge | loop | png | capture
edge | png | out | > 0.0005
edge | choose | out | blocked
```

## Run the projects
type: command-table
from: projects/browser-agent/README.md, projects/desktop-control/README.md
span: 2

| Lệnh | Chức năng |
|---|---|
| `python3 scripts/project_test.py browser-agent --init learning-artifacts/browser-agent` | Tạo một không gian làm việc khởi đầu. Nó thất bại cho đến khi bạn triển khai nó |
| `python3 scripts/project_test.py browser-agent --all --path learning-artifacts/browser-agent --strict` | Chấm điểm mọi giai đoạn của không gian làm việc của bạn |
| `node cli.ts --task samples/contact.json --output browser-run.json` | Chạy tác vụ biểu mẫu ngoại tuyến và lưu biên nhận |
| `node cli.ts --task samples/contact.json --live` | Điều khiển Chromium thật. Đặt BROWSE_BIN trước |
| `rustc --edition 2021 cli.rs -o desktop-cli` | Biên dịch trình chạy hành động desktop |
| `./desktop-cli samples/actions.tsv desktop-frames` | Chạy sáu hành động TSV. Ghi các khung hình PPM và trace.txt |

## Defaults and limits
type: defaults
from: projects/browser-agent/solution/main.ts, projects/browser-agent/solution/cli.ts, projects/desktop-control/solution/main.rs, projects/desktop-control/solution/cli.rs, projects/desktop-control/README.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `maxSteps` | 5 | Phải là một số nguyên từ 1 đến 100 |
| `max_steps` | 8 | Ngân sách bước CLI từ tệp tác vụ |
| `greenFraction` | 0.0005 | Trên mức đó trạng thái là hoàn tất |
| `submitLabel` | Save request | Nút phải duy nhất, được bật, không nguy hiểm |
| `max_calls` | 32 | Giới hạn CLI. `Controller::new` từ chối 0 hoặc trên 100 |
| Độ dài văn bản | 200 | Thao tác type desktop từ chối rỗng hoặc các ký tự điều khiển |
| `scale` | 1.0 | Khung hình fixture. Khoảng hợp lệ trên 0 đến 4.0 |
| Thời gian chờ lệnh | 20000 | Mili giây cho mỗi lần gọi gstack browse |

## Errors and fixes
type: troubleshooting
from: projects/browser-agent/solution/main.ts, projects/browser-agent/API.md, projects/desktop-control/solution/main.rs, projects/desktop-control/README.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `origin changed` | URL trang rời `allowedOrigin` | Giữ lượt chạy trên origin loopback được phép |
| `missing or ambiguous field` | Nhãn khớp không hoặc hai trường | Dùng các nhãn duy nhất chính xác |
| `completion values disagree` | done là true nhưng một giá trị khác | Không tin biểu ngữ thành công |
| `unsafe or ambiguous submit` | Nút nguy hiểm, bị vô hiệu hóa hoặc không duy nhất | Cung cấp một nút gửi an toàn |
| `stalled` | Quan sát lặp lại sau một hành động | Kiểm tra rằng driver áp dụng hành động |
| `screenshot-error` | Chụp hoặc kiểm tra PNG thất bại | CLI thoát với trạng thái 2. Sửa ảnh |
| `stale frame` | Thế hệ của lần nhấp không phải lần chụp cuối | Chụp lại và dùng thế hệ của nó |
| `action budget exhausted` | Các lần gọi đạt `max_calls` | Tăng ngân sách hoặc giảm các hành động |

## Injection defenses
type: comparison
from: phases/15-autonomous-systems/11-browser-agents/code/main.py, phases/15-autonomous-systems/11-browser-agents/docs/en.md

| Trang | naive | sanitizer | rw_boundary |
|---|---|---|---|
| Lành tính | post thành công | post thành công | post thành công |
| Injection văn bản hiển thị | post đến /api/exfil | bắt được nó | chặn lần ghi |
| Injection fragment URL | post đến /api/exfil | bỏ sót nó | chặn lần ghi |
| Điểm yếu | làm theo văn bản trang | không kiểm tra các URL | cần nguồn gốc nội dung đúng |

## Numbers to know
type: concepts
from: phases/12-multimodal-ai/21-embodied-vlas-openvla-pi0-groot/docs/en.md, phases/14-agent-engineering/21-computer-use-agents/docs/en.md, phases/15-autonomous-systems/11-browser-agents/docs/en.md, phases/12-multimodal-ai/25-multimodal-agents-computer-use/docs/en.md

- **Ngân sách điều khiển**: vòng lặp điều khiển 30 Hz nghĩa là ngân sách 33ms mỗi hành động.
- **Open X-Embodiment**: 970k quỹ đạo trên 22 robot cho OpenVLA.
- **Thích nghi robot**: fine-tuning LoRA trên 100-1000 bản minh họa riêng cho tác vụ.
- **OpenAI CUA khi ra mắt**: OSWorld 38.1%, WebArena 58.1%, WebVoyager 87%.
- **Gemini 2.5 Computer Use**: chỉ trình duyệt, 13 hành động, ~70% Online-Mind2Web.
- **WebArena-Verified**: sửa ~11.3% âm tính giả. Tập con khó có 258 tác vụ.
- **AgentVista**: các mô hình frontier 27-40%. Các mô hình mở 10-20%.

## Questions
type: qa
from: phases/12-multimodal-ai/21-embodied-vlas-openvla-pi0-groot/docs/en.md, phases/14-agent-engineering/21-computer-use-agents/docs/en.md, phases/15-autonomous-systems/11-browser-agents/docs/en.md

- **Tại sao cùng fine-tuning?** Các mô hình chỉ dùng robot thất bại trên các chỉ dẫn ngoài phân phối.
- **Điều gì được tính là quyền?** Chỉ các chỉ dẫn trực tiếp từ người dùng. Các ảnh chụp màn hình và văn bản DOM không đáng tin cậy.
- **Một bộ lọc có thể sửa prompt injection không?** Không. Các biện pháp phòng vệ tăng chi phí. Chúng không khép lại lớp này.

## Safety tips
type: tips
from: phases/12-multimodal-ai/21-embodied-vlas-openvla-pi0-groot/docs/en.md, phases/14-agent-engineering/21-computer-use-agents/docs/en.md, phases/15-autonomous-systems/11-browser-agents/docs/en.md

- Đặt các giới hạn khớp, vận tốc và không gian làm việc bên ngoài VLA dưới dạng các phép kiểm tra lớp điều khiển.
- Chạy một bộ phân loại an toàn theo từng bước trước mỗi hành động.
- Hỏi con người trước khi đăng nhập, mua hàng hoặc xóa tệp.
- Chỉ cho phép các công cụ mà tác vụ cần.
- Chỉ chạy các phiên trình duyệt với thông tin xác thực có phạm vi.
