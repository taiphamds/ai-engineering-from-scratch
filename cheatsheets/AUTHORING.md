# Writing a cheat sheet

Tờ tra cứu là tài liệu tham khảo bạn dùng trong khi làm việc. Nó không phải bản tóm tắt bài học. Một file chứa một chủ đề. Bản build biến file thành poster: một trang ngang, tối đa hai trang.

Mỗi chủ đề là một file, `cheatsheets/<id>.md`. Id viết thường với dấu gạch nối.

## File shape

```text
---
id: sglang-serving
title: LLM Serving with SGLang
subtitle: Start, size, measure and fix an SGLang server. SGLang 0.5.22.
hue: 200
sources: manuals/sglang-101, phases/17-infrastructure-and-production/03-vllm-serving
---

## Start a server
type: annotated-code
lang: bash
from: manuals/sglang-101/sections/2-1-sglang-serve-and-the-three-processes.md

    ```bash
    sglang serve --model-path <model> --port 30000   # start the HTTP server
    ```
```

Front matter có năm khóa bắt buộc. `id`, `title` và `subtitle` là văn bản. Phụ đề có giới hạn 120 ký tự để vừa một dòng. `hue` là số từ 0 đến 359. Nó đặt màu poster. `sources` liệt kê các bài học, tài liệu hướng dẫn và dự án mà chủ đề bao phủ. Các trang bài học liên kết đến tờ tra cứu từ các đường dẫn này. Khóa tùy chọn `code` đặt hai chữ cái trên ô. Mặc định là các chữ cái đầu của tiêu đề. Mỗi chủ đề cần mã khác nhau. Khóa `source_hash` ghi lại các file nguồn mà tờ tra cứu được viết từ đó. Các script đặt `code` và `source_hash` cho bạn.

Mỗi khối bắt đầu bằng tiêu đề `## `. Tiêu đề là nhãn trên thanh màu. Các dòng `key: value` theo sau tiêu đề. Một dòng trống kết thúc chúng. Phần thân đến sau dòng trống.

| Khóa | Bắt buộc | Ý nghĩa |
|---|---|---|
| `type` | có | một trong các loại khối bên dưới |
| `from` | có | các đường dẫn repository phân tách bằng dấu phẩy chứa các dữ kiện của khối này |
| `lang` | cho mã | ngôn ngữ của khối `annotated-code` |
| `col` | không | cột poster, 1 đến 4. Không có nó, bản build đặt các khối theo thứ tự và cân bằng các cột |
| `span` | không | số cột khối sử dụng, 1 đến 4. Mã có chú thích, kiến trúc, mặc định và khắc phục sự cố mặc định dùng 2. Các loại khác dùng 1 |

## Block types

| Loại | Màu | Phần thân |
|---|---|---|
| `concepts` | tím | gạch đầu dòng: `- **Name**: one line` |
| `glossary` | tím | gạch đầu dòng: `- **ABBR**: what it stands for and one line` |
| `task-table` | xanh dương | bảng: `\| Task \| Code \|`. Đặt ô mã trong dấu backtick |
| `command-table` | xanh dương | bảng: `\| Command \| What it does \|` |
| `annotated-code` | mực | một code block có hàng rào với thẻ ngôn ngữ, như `bash` hoặc `python`. Đặt chú thích sau hai dấu cách trở lên. Bản build căn các chú thích thành một cột, và Copy sao chép mã không có chú thích |
| `flow` | xanh mòng két | danh sách đánh số: `1. **Actor**: what happens`. Bản build vẽ các bước đánh số |
| `architecture` | xanh mòng két | khối `arch` có hàng rào với các dòng `node` và `edge`, xem bên dưới |
| `defaults` | hổ phách | bảng: `\| Setting \| Default \| Note \|` |
| `comparison` | xám đá | bảng có 3 đến 5 cột: `\| Factor \| Option A \| Option B \|`. Cột đầu tiên nêu tên thứ bạn so sánh. Mỗi cột khác là một lựa chọn |
| `troubleshooting` | đỏ | bảng: `\| Symptom \| Cause \| Fix \|` |
| `qa` | xanh lá | gạch đầu dòng: `- **Question?** Answer.` |
| `tips` | xanh lá | gạch đầu dòng |

Đánh dấu giá trị người đọc thay thế bằng dấu ngoặc nhọn góc: `<model>`, `<port>`. Bản build tô màu chúng.

### Architecture blocks

```text
node | api | 1,1 | HTTP server | tokenizer manager
node | sched | 2,1 | Scheduler | batches and KV pool
edge | api | sched | ZMQ
```

Một dòng node là `node | <id> | <column>,<row> | <label> | <second line> | <kind>`. Các cột và hàng bắt đầu ở 1. Dòng thứ hai có thể trống. Loại là tùy chọn. Nó vẽ một dấu nhỏ ở góc hộp: `client`, `process`, `store`, `queue`, `gpu` hoặc `model`. Một dòng edge là `edge | <from id> | <to id> | <label>`. Nhãn có thể trống.

## Facts

Mọi dữ kiện phải đến từ một file trong danh sách `from` của khối: bài học, mã của bài học, mục tài liệu hướng dẫn hoặc bản ghi của tài liệu hướng dẫn. Không viết lệnh, cờ, tên API, mặc định hoặc con số không có trong các file đó. `node site/build-cheatsheets.js --check` thực thi một phần quy tắc này. Mỗi cờ (`--name`), mỗi tên có dấu gạch dưới, dấu chấm hoặc lời gọi, và mỗi giá trị mặc định phải xuất hiện trong ít nhất một file `from` của khối.

## Evidence files

Mỗi tờ tra cứu có file bằng chứng, `cheatsheets/evidence/<id>.md`. Nó bắt đầu bằng `# Evidence: cheatsheets/<id>.md` và có một mục `##` cho mỗi khối. Mỗi gạch đầu dòng nêu tên dữ kiện và `path:line` hoặc `path:line-line` chứa nó, ví dụ `phases/01-x/01-y/docs/en.md:12, 40-42`. Để rút ngắn đường dẫn, đưa một dòng ở trên cùng như `Abbreviations: L01 = phases/01-x/01-y, d = docs/en.md.` và viết `L01/d:12`. Dùng một cặp `KEY = path` cho mỗi khóa, không dùng danh sách hoặc khoảng khóa. `node site/build-cheatsheets.js --check` phân giải mọi tham chiếu. Nó thất bại khi đường dẫn không tồn tại, không nằm trong nguồn của chủ đề, hoặc trích dẫn dòng không nằm trong file, khi khối không có mục, và khi mục có ít gạch đầu dòng với tham chiếu hợp lệ hơn số hàng, bước, node hoặc mục của khối. Đưa một gạch đầu dòng cho mỗi dữ kiện.

## Prose

Dùng câu ngắn bằng Simplified Technical English. Dùng một dòng cho mỗi hàng hoặc gạch đầu dòng. Không dùng dấu gạch ngang, dấu chấm phẩy hoặc từ mang nghĩa bóng. Tờ tra cứu cho người đọc biết gõ gì và mong đợi gì. Nó không kể chuyện.

## The coverage map

`cheatsheets/topics.yaml` liệt kê mọi chủ đề với `id`, `title`, `kind` và `sources` của nó. Loại là `concept`, `commands`, `comparison`, `debugging`, `manual` hoặc `project`. Mọi bài học trong `phases/`, mọi tài liệu hướng dẫn và mọi dự án phải là nguồn của ít nhất một chủ đề. `node site/build-cheatsheets.js --check` thất bại khi có mục không phải là nguồn. `title` và `sources` của tờ tra cứu phải khớp mục của nó trong bản đồ.

Khi bạn thêm bài học, thêm nó vào một chủ đề trong bản đồ. Khi bạn thay đổi nguồn của chủ đề, chạy `node scripts/cheatsheets/generate.js --stamp <id>` để sao chép danh sách và hash mới vào tờ tra cứu.

## Stale and missing sheets

`node site/build-cheatsheets.js --status` liệt kê các chủ đề không có tờ tra cứu và những tờ tra cứu có file nguồn thay đổi sau khi chúng được viết. Workflow `.github/workflows/cheatsheets-generate.yml` viết các tờ tra cứu này bằng `scripts/cheatsheets/generate.js` và mở pull request để đánh giá. Để viết một tờ tra cứu trên máy bạn, đặt `ANTHROPIC_API_KEY`, cài `@anthropic-ai/sdk` và chạy `node scripts/cheatsheets/generate.js <id>`. Thêm `--model opus` cho mô hình lớn hơn. Script chạy kiểm tra dữ kiện trên mỗi phản hồi. Nó gửi lại các vấn đề cho mô hình tối đa hai lần, và không ghi gì cho chủ đề vẫn thất bại.

## Quality rubric

`node site/build-cheatsheets.js --check-quality` chấm điểm mọi tờ tra cứu và thất bại khi một tờ tra cứu thiếu quy tắc. Các quy tắc: 10 đến 14 khối, ít nhất 6 loại khối, sơ đồ luồng hoặc kiến trúc, khối qa hoặc tips, số lượng tối thiểu hàng tác vụ hoặc lệnh và hàng khắc phục sự cố cho loại chủ đề, khối annotated-code cho các chủ đề `commands` và `manual`, bảng so sánh cho chủ đề `comparison`, giá trị thực trong mọi hàng mặc định, không có khối sơ sài, không có hàng trùng, và tối đa 2 trang in.
