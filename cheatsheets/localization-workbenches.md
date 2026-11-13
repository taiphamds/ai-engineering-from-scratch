---
id: localization-workbenches
title: Localization and Glossary Tools
code: LG
subtitle: Chạy, cung cấp đầu vào và kiểm tra ba dự án bản địa hóa ưu tiên đánh giá. Chọn một mô hình đa ngôn ngữ và một ngôn ngữ nguồn.
hue: 28
sources: phases/05-nlp-foundations-to-advanced/18-multilingual-nlp, projects/subtitle-localization-desk, projects/ui-string-localization-workbench, projects/glossary-hovercard-publisher
source_hash: 8406a26bb6811eb3
---

## Three projects side by side
type: comparison
span: 2
from: projects/subtitle-localization-desk/README.md, projects/subtitle-localization-desk/project.json, projects/subtitle-localization-desk/solution/cli.py, projects/ui-string-localization-workbench/README.md, projects/ui-string-localization-workbench/solution/cli.ts, projects/glossary-hovercard-publisher/README.md, projects/glossary-hovercard-publisher/solution/cli.ts

| Yếu tố | Subtitle Localization Desk | UI String Localization Workbench | Glossary Hovercard Publisher |
|---|---|---|---|
| Xây dựng | WebVTT đã đánh giá và một bàn HTML | JSON locale đã đánh giá và một bản xem trước | Bài học HTML được chú giải |
| Ngôn ngữ | Python 3.10+ | Node 22.18 hoặc mới hơn | Node 22.18 hoặc mới hơn |
| Các khóa đầu vào | `vtt`, `translations`, `glossary`, `cps` | `locale`, `messages`, `proposals`, `values` | `glossary`, `lesson` |
| Các đầu ra | `review.html`, `translation-decisions.json`, `reviewed.vtt` | `locale.json`, `unresolved-strings.json`, `report.html` | `report.html`, `glossary.json`, `coverage.json` |
| Tệp đánh giá | `--decisions decisions.json` | đối số thứ ba `locale-review.json` | không có |
| Cổng cứng | `reviewed.vtt` chỉ khi mọi cue được phê duyệt | chỉ phê duyệt khi không có vấn đề | tập con HTML cân bằng |

## Run the reference
type: command-table
from: projects/subtitle-localization-desk/README.md, projects/ui-string-localization-workbench/README.md, projects/ui-string-localization-workbench/solution/cli.ts, projects/glossary-hovercard-publisher/README.md

| Lệnh | Chức năng |
|---|---|
| `python3 cli.py samples/input.json --output demo-output` | Bàn phụ đề trên mẫu |
| `python3 cli.py <input.json> --output <dir>` | Bàn phụ đề trên đầu vào của bạn |
| `node cli.ts sample.json output` | Bàn làm việc UI hoặc trình xuất bản thuật ngữ |
| `node cli.ts <input.json> <dir> <review.json>` | Bàn làm việc UI với đánh giá của bạn |
| `node cli.ts --help` | In dòng đối số |

## Build and grade your version
type: task-table
span: 2
from: projects/subtitle-localization-desk/README.md, projects/ui-string-localization-workbench/README.md, projects/glossary-hovercard-publisher/README.md

| Tác vụ | Mã |
|---|---|
| Tạo một bản khởi đầu | `python3 scripts/project_test.py <project> --init <dir>` |
| Chấm điểm một giai đoạn | `python3 scripts/project_test.py <project> --stage 1 --path <dir> --strict` |
| Chấm điểm mọi giai đoạn | `python3 scripts/project_test.py <project> --all --path <dir> --strict` |
| Lưu một báo cáo hoàn tất | `--report completion.json` |
| Chấm điểm bản tham chiếu | `python3 scripts/project_test.py <project> --all --solution --strict` |

## Subtitle desk pipeline
type: flow
from: projects/subtitle-localization-desk/API.md, projects/subtitle-localization-desk/solution/main.py, projects/subtitle-localization-desk/solution/cli.py

1. **parse_vtt**: đọc WebVTT thành các cue. Nó giữ các chuỗi dấu thời gian và cấp `cue-N` cho các cue không có id.
2. **propose**: nhận các bản dịch được cung cấp. Nó thay các thuật ngữ nguồn trong bảng thuật ngữ theo thứ tự dài nhất trước.
3. **inspect**: đếm các ký tự hiển thị và đặt `budget=floor(duration*cps)`.
4. **export_localized**: ràng buộc đánh giá với một `fingerprint` SHA-256 của các đề xuất và cps.
5. **Bạn**: chỉnh sửa `decisions.json`, đặt `approved` theo từng cue, rồi chạy lại với `--decisions`.
6. **CLI**: chỉ ghi `reviewed.vtt` khi mọi cue được phê duyệt.

## Subtitle input (samples/input.json)
type: annotated-code
lang: text
from: projects/subtitle-localization-desk/solution/samples/input.json, projects/subtitle-localization-desk/API.md

```text
{
  "vtt": "WEBVTT\n\nmap\n00:00.000 --> 00:03.000\nOpen the map.\n...",
  "translations": {
    "map": "Abre el map.",  # glossary turns it into "Abre el mapa."
    "label": "Escribe un nombre descriptivo ..."  # 2 s at cps 12, budget 24
  },
  "glossary": {"map": "mapa", "marker": "marcador"},  # source to target
  "cps": 12  # optional, the default is 17
}
```

## UI string workbench flow
type: architecture
from: projects/ui-string-localization-workbench/solution/main.ts, projects/ui-string-localization-workbench/solution/cli.ts, projects/ui-string-localization-workbench/README.md

```arch
node | in | 1,1 | sample.json | messages, proposals | client
node | read | 2,1 | readCatalog() | keys, placeholders | process
node | prop | 3,1 | proposeTranslations() | issues, needsContext | process
node | rev | 3,2 | reviewTranslations() | approve, reject, pending | process
node | loc | 1,2 | locale.json | approved strings | store
node | unr | 2,2 | unresolved-strings.json | keys with reasons | store
edge | in | read | messages
edge | read | prop | Message[]
edge | prop | rev | Proposal[]
edge | rev | loc | catalog
edge | rev | unr | unresolved
```

## Glossary publisher rules
type: concepts
from: projects/glossary-hovercard-publisher/solution/main.ts, projects/glossary-hovercard-publisher/README.md

- **Id thuật ngữ**: chữ thường, khớp `^[a-z][a-z0-9-]*$`, và duy nhất.
- **Các cụm từ**: một thuật ngữ hoặc bí danh không được lặp lại trong toàn bộ bảng thuật ngữ, bất kể chữ hoa/thường.
- **Đối sánh**: `matchTerms()` thử cụm từ dài nhất trước và cần các ranh giới từ.
- **Văn bản được bỏ qua**: văn bản bên trong `pre`, `code` và `a` giữ nguyên.
- **Các thuộc tính**: chỉ `class`, `id`, `title`, `lang` và `href` trên `a`.
- **Các liên kết**: `href` phải bắt đầu bằng `https://`, `http://` hoặc `#`.
- **Định nghĩa**: một nút native với `aria-expanded` hiển thị một span `role="note"`.

## Error messages and fixes
type: troubleshooting
from: projects/subtitle-localization-desk/solution/main.py, projects/subtitle-localization-desk/solution/cli.py, projects/ui-string-localization-workbench/solution/main.ts, projects/glossary-hovercard-publisher/solution/main.ts

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `stale review` | Các đề xuất hoặc cps thay đổi sau đánh giá | Dùng `decisions.json` mới từ `review.html` |
| `resolve glossary or acknowledge reading-budget overflow` | Cue được phê duyệt thiếu một thuật ngữ hoặc ngân sách | Thêm thuật ngữ hoặc đặt `override_budget` thành true |
| `STYLE and REGION are outside the supported subset` | VTT có các block STYLE hoặc REGION | Loại chúng. Các block NOTE bị bỏ qua |
| `Placeholder multiset changed` | Bản dịch bỏ hoặc thêm một `{name}` | Giữ mọi placeholder của nguồn |
| `Stale or invalid translation decision` | Bản dịch đánh giá khác với đề xuất | Tải xuống một `locale-review.json` mới |
| `Resolve translation issues or context before approving` | Khóa mơ hồ chưa được xác nhận | Đặt `acknowledgeContext` thành true |
| `Ambiguous repeated phrase` | Cùng cụm từ trong hai thuật ngữ | Cấp cho mỗi cụm từ một thuật ngữ |
| `Unsupported HTML element` | Thẻ ngoài tập con được phép | Chỉ dùng các thẻ được liệt kê |

## Defaults and limits
type: defaults
from: projects/subtitle-localization-desk/solution/main.py, projects/subtitle-localization-desk/solution/cli.py, projects/ui-string-localization-workbench/solution/main.ts, projects/ui-string-localization-workbench/solution/cli.ts

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `cps` | 17 | Phải dương và hữu hạn |
| `schema_version` | 1 | Trong `translation-decisions.json` |
| `approved` | `False` | Mọi cue bắt đầu chưa được phê duyệt |
| `override_budget` | `False` | Cần cho một phê duyệt vượt ngân sách |
| Độ dài đề xuất | 2000 | Tối đa ký tự mỗi đề xuất |
| `schemaVersion` | 1 | Bắt buộc trong `locale-review.json` |
| Thư mục đầu ra | `output` | Đối số thứ hai của các CLI Node |
| Mã thoát khi lỗi | 2 | Các CLI Node in thông báo |

## Pick a multilingual model
type: task-table
from: phases/05-nlp-foundations-to-advanced/18-multilingual-nlp/docs/en.md

| Tác vụ | Mã |
|---|---|
| Phân loại, 100 ngôn ngữ | `XLM-R-base` được fine-tuning |
| Phân loại zero-shot | `joeddav/xlm-roberta-large-xnli` |
| Dịch, 200 ngôn ngữ | `facebook/nllb-200-distilled-600M` |
| Ngôn ngữ ít tài nguyên | `XLM-V` hoặc một bản fine-tuning ngôn ngữ liên quan |
| Các epoch few-shot | `num_train_epochs=5` |
| Tốc độ học few-shot | `learning_rate=2e-5` |
| Các hệ chữ đuôi dài | `byte_fallback=True` |

## Source language choice
type: qa
from: phases/05-nlp-foundations-to-advanced/18-multilingual-nlp/docs/en.md, phases/05-nlp-foundations-to-advanced/18-multilingual-nlp/code/main.py

- **Tiếng Anh có luôn là nguồn tốt nhất không?** Không. Độ tương tự ngôn ngữ dự đoán chuyển giao tốt hơn kích thước corpus.
- **Đích Marathi?** `rank_source_languages()` đặt Hindi trên tiếng Anh.
- **Bao nhiêu nhãn đích?** 100 đến 500 ví dụ cho 95 đến 98 phần trăm đường cơ sở tiếng Anh.
- **Tại sao không dùng tốc độ học cao hơn?** Căn chỉnh đa ngôn ngữ sụp thành một mô hình chỉ tiếng Anh.
- **Thuế fertility là gì?** Hindi có thể cần số token gấp 3 đến 5 lần tiếng Anh.

## Tips
type: tips
from: phases/05-nlp-foundations-to-advanced/18-multilingual-nlp/docs/en.md, projects/subtitle-localization-desk/README.md, projects/ui-string-localization-workbench/README.md, projects/glossary-hovercard-publisher/README.md

- Báo cáo độ chính xác theo ngôn ngữ. Một giá trị tổng hợp che giấu đuôi dài.
- Kiểm tra fertility token hóa trên văn bản đích trước khi bạn huấn luyện.
- Mọi bản dịch cần một đánh giá của con người. Các công cụ chỉ đánh dấu các vấn đề.
- Bàn làm việc UI hỗ trợ các placeholder có tên đơn giản, không phải các thông điệp ICU.
- Các cụm từ thuật ngữ không bao giờ vượt qua các phần tử hoặc ranh giới thực thể.
- HTML chạy cục bộ và không gửi dữ liệu đến một dịch vụ bên thứ ba.
