---
id: ocr-documents
title: OCR and Document Understanding
code: OD
subtitle: Huấn luyện OCR CTC, chọn một stack tài liệu, truy xuất các trang với MaxSim và phê duyệt các trường đối chiếu với các đoạn nguồn chính xác.
hue: 165
sources: phases/04-computer-vision/19-ocr-document-understanding, phases/12-multimodal-ai/22-document-diagram-understanding, phases/12-multimodal-ai/23-colpali-vision-native-rag, phases/19-capstone-projects/04-multimodal-document-qa, projects/document-extraction-desk
source_hash: 31f050e1ba845909
---

## Classical OCR pipeline
type: architecture
from: phases/04-computer-vision/19-ocr-document-understanding/docs/en.md

```arch
node | img | 1,1 | Image | | client
node | det | 2,1 | Text detection | DB, EAST, CRAFT | model
node | box | 3,1 | Bounding boxes | word or line | store
node | crop | 4,1 | Crop each region | fixed height | process
node | rec | 4,2 | Recognition | CRNN + CTC | model
node | txt | 3,2 | Text strings | | store
node | lay | 2,2 | Layout ordering | reading order | process
node | out | 1,2 | Reading-order text | | client
edge | img | det |
edge | det | box |
edge | box | crop |
edge | crop | rec |
edge | rec | txt |
edge | txt | lay |
edge | lay | out |
```

## Tasks in code
type: task-table
from: phases/04-computer-vision/19-ocr-document-understanding/docs/en.md, phases/04-computer-vision/19-ocr-document-understanding/code/main.py, phases/12-multimodal-ai/22-document-diagram-understanding/code/main.py, phases/12-multimodal-ai/23-colpali-vision-native-rag/code/main.py, phases/19-capstone-projects/04-multimodal-document-qa/code/main.py

| Tác vụ | Mã |
|---|---|
| CTC loss | `ctc_loss(log_probs, targets, ...)` |
| Giải mã CTC tham lam | `greedy_ctc_decode(log_probs, blank=0)` |
| Bộ nhận dạng dòng | `TinyCRNN(vocab_size=40, hidden=128, feat=32)` |
| OCR production | `PaddleOCR(lang="en").ocr(image_path)` |
| Đầu vào LayoutLMv3 | `layoutlm_input(tokens)` |
| Schema JSON Donut | `donut_schema("invoice")` |
| Top-k trang theo MaxSim | `retrieve(query, pages, k=3)` |

## Train a CRNN with CTC
type: annotated-code
lang: python
from: phases/04-computer-vision/19-ocr-document-understanding/docs/en.md, phases/04-computer-vision/19-ocr-document-understanding/code/main.py

```python
vocab = ["_"] + list("0123456789abcdefghijklmnopqrstuvwxyz")  # blank at index 0
model = TinyCRNN(vocab_size=len(vocab))
opt = torch.optim.Adam(model.parameters(), lr=1e-3)
imgs, targets, target_lens = build_batch(strings, vocab)    # height 32
log_probs = model(imgs)                                     # (W', N, vocab)
input_lens = torch.full((8,), log_probs.size(0), dtype=torch.long)
loss = F.ctc_loss(log_probs, targets, input_lens, target_lens,
                  blank=0, reduction="mean", zero_infinity=True)
opt.zero_grad(); loss.backward(); opt.step()                # ~3 to ~0.2 in 200 steps
```

## MaxSim late interaction
type: annotated-code
lang: python
from: phases/12-multimodal-ai/23-colpali-vision-native-rag/code/main.py, phases/19-capstone-projects/04-multimodal-document-qa/code/main.py

```python
def maxsim(query_tokens, patches):
    s = 0.0
    for q in query_tokens:                      # one vector per query token
        best = max(cosine(q, p) for p in patches)  # best page patch
        s += best                               # sum over query tokens
    return s
scored = [(p.doc_id, maxsim(query.tokens, p.patches)) for p in pages]
scored.sort(key=lambda x: -x[1])                # top-k pages
idx = build_index(prune=True)                   # DocPruner on, 50% patches
hits = idx.retrieve(q, k=3)
```

## Commands
type: command-table
span: 2
from: projects/document-extraction-desk/README.md, projects/document-extraction-desk/solution/cli.py, phases/19-capstone-projects/04-multimodal-document-qa/code/ts/README.md, phases/19-capstone-projects/04-multimodal-document-qa/code/main.py

| Lệnh | Chức năng |
|---|---|
| `python3 cli.py sample.txt --schema schema.json --output output/review.html` | Xây dựng bàn đánh giá HTML và một báo cáo JSON |
| `--proposals <file>` | Tải các ứng viên OCR hoặc mô hình bên ngoài |
| `--approve <file>` | Áp dụng các quyết định tải xuống từ bàn HTML |
| `python3 scripts/project_test.py document-extraction-desk --all --solution --strict` | Chấm lời giải tham chiếu |
| `python main.py` | Chạy khung MaxSim và DocPruner capstone |
| `npm start` | Chạy tự kiểm tra trình xem một lần và thoát 0 |
| `npm run serve` | Khởi động máy chủ HTTP trình xem trên 127.0.0.1 |

## Vision-first document QA
type: flow
from: phases/19-capstone-projects/04-multimodal-document-qa/docs/en.md

1. **Nạp**: render mỗi trang PDF thành một PNG 1536x2048. Giữ `{doc_id, page_num, image_path}`.
2. **Embed**: chạy ColQwen2.5-v0.2. Nhận ~2048 vector patch có số chiều 128 mỗi trang.
3. **Cắt tỉa**: DocPruner giữ nửa số patch có tín hiệu cao nhất.
4. **Truy vấn**: embed các token truy vấn. Chạy MaxSim. Trả về top-k trang.
5. **Tổng hợp**: cung cấp truy vấn và top-5 hình ảnh trang cho VLM. Trích dẫn (doc_id, page).
6. **Bằng chứng**: vẽ các bounding box được trích dẫn dưới dạng lớp phủ trong trình xem.
7. **Dự phòng OCR**: chạy Nougat hoặc dots.ocr trên các trang dày đặc phương trình.
8. **Đánh giá**: báo cáo ViDoRe v3 nDCG@5 và M3DocVQA đối chiếu với OCR-rồi-văn-bản.

## Formulas and numbers
type: concepts
from: phases/04-computer-vision/19-ocr-document-understanding/docs/en.md, phases/12-multimodal-ai/23-colpali-vision-native-rag/docs/en.md

- **Rút gọn CTC**: gộp các phần lặp, rồi loại bỏ các blank. "h h h _ _ e e l l _ l l o _ _" cho "hello".
- **CER**: khoảng cách Levenshtein chia cho độ dài tham chiếu. WER tương tự theo từng từ.
- **MaxSim**: $\sum_i \max_j \cos(q_i, p_j)$ trên các token truy vấn $q_i$ và các patch trang $p_j$.
- **Lưu trữ ColPali**: 50 trang x 729 patch x 128 chiều x 4 byte = ~18 MB thô, ~2.3 MB sau 8x PQ.
- **Lưu trữ Text-RAG**: 50 chunk x 768 chiều x 4 byte = ~150 kB. ColPali nhiều hơn ~120x khi thô, ~15x sau PQ.
- **ViDoRe**: ColPali-v1 đạt ~80% nDCG@5. Text-RAG đạt ~50-60%.

## Defaults and limits
type: defaults
from: phases/04-computer-vision/19-ocr-document-understanding/docs/en.md, phases/19-capstone-projects/04-multimodal-document-qa/docs/en.md, projects/document-extraction-desk/solution/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Mục tiêu CER | < 2% | Trên các bản quét sạch |
| Chiều cao đầu vào CRNN | 32 | CNN pooling chiều cao về 1. Chiều rộng là thời gian |
| Render trang | 180 DPI | PyMuPDF trong capstone |
| DocPruner | 50% | Mất độ chính xác dưới 0.5% |
| Các trường schema | 1 đến 30 | Tên chữ thường, các nhãn duy nhất |
| Kích thước tài liệu | 100000 | Tối đa số ký tự |
| Các ứng viên | 300 | Tối đa đề xuất mỗi lần đánh giá |

## Pick a document stack
type: concepts
from: phases/12-multimodal-ai/22-document-diagram-understanding/docs/en.md, phases/12-multimodal-ai/23-colpali-vision-native-rag/docs/en.md, phases/04-computer-vision/19-ocr-document-understanding/docs/en.md

- **Các hóa đơn in ở quy mô lớn**: LayoutLMv3 + các quy tắc. Hiệu quả chi phí.
- **Hỗn hợp, viết tay, biểu mẫu**: VLM-native (PaliGemma 2 hoặc Qwen2.5-VL).
- **Các bài báo arXiv**: Nougat cho toán, một VLM cho các hình.
- **Có quy định quản lý**: pipeline OCR + bộ xác thực VLM để kiểm tra chéo.
- **Các biên nhận có cấu trúc cố định**: fine-tune Donut.
- **Các tài liệu thuần văn bản**: text-RAG. Nó đơn giản hơn và dùng ít lưu trữ hơn.
- **Các PDF phong phú về hình ảnh**: ColPali cho chất lượng, VisRAG cho quy mô.

## Troubleshooting
type: troubleshooting
from: projects/document-extraction-desk/solution/main.py, projects/document-extraction-desk/solution/cli.py, projects/document-extraction-desk/stages/03-review-and-approve/docs/en.md, phases/12-multimodal-ai/22-document-diagram-understanding/docs/en.md, phases/12-multimodal-ai/23-colpali-vision-native-rag/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| "Approval belongs to another document version" | Văn bản thay đổi, `sourceSha256` khác | Đánh giá lại phiên bản mới |
| "Proposal does not match its exact source span" | Trích dẫn không ở `start`, `end` | Sửa các offset của đề xuất |
| "Use an ISO date: YYYY-MM-DD" | Văn bản trường ngày không phải ISO | Sửa văn bản nguồn |
| Trạng thái trường mơ hồ | Hai trích dẫn Seats | Chọn một đoạn với `--approve` |
| Donut thất bại trên một bài báo | Các mô hình không OCR là chuyên gia | Sử dụng Nougat cho các bài báo |
| Dữ liệu biểu đồ thiếu trong RAG | OCR làm mất dữ liệu biểu đồ | Embed hình ảnh trang với ColPali |

## Abbreviations
type: glossary
from: phases/04-computer-vision/19-ocr-document-understanding/docs/en.md, phases/12-multimodal-ai/22-document-diagram-understanding/docs/en.md, phases/12-multimodal-ai/23-colpali-vision-native-rag/docs/en.md

- **CTC**: Connectionist Temporal Classification. Huấn luyện không cần các nhãn mỗi bước thời gian.
- **CRNN**: các đặc trưng conv + BiLSTM + CTC. Baseline năm 2015.
- **VLM-OCR**: một mô hình thị giác-ngôn ngữ được huấn luyện hoặc prompt cho OCR.
- **DocVQA**: tiêu chuẩn VQA tài liệu. Điểm số được trích dẫn nhiều nhất.
- **ViDoRe**: Visual Document Retrieval Evaluation. Chỉ số là nDCG@5.
- **PQ**: product quantization. Thu nhỏ lưu trữ ~8x.

## Questions
type: qa
from: phases/04-computer-vision/19-ocr-document-understanding/docs/en.md, phases/12-multimodal-ai/22-document-diagram-understanding/docs/en.md, phases/12-multimodal-ai/23-colpali-vision-native-rag/docs/en.md, projects/document-extraction-desk/README.md

- **Tại sao CTC?** Nó huấn luyện không cần căn chỉnh cấp ký tự.
- **Khi nào các pipeline OCR vẫn thắng?** Quy mô quét khổng lồ, các lỗi tất định, đầu ra có thể kiểm toán.
- **Tại sao MaxSim thay vì trung bình?** Mỗi token truy vấn chọn patch tốt nhất của nó. Các patch không liên quan không làm loãng nó.
- **Các offset có chứng minh giá trị đúng không?** Không. Chúng chứng minh nguồn gốc. Một người đánh giá xác nhận trường.
