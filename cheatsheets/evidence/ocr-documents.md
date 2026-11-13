# Evidence: cheatsheets/ocr-documents.md

Abbreviations: L0419 = phases/04-computer-vision/19-ocr-document-understanding, L1222 = phases/12-multimodal-ai/22-document-diagram-understanding, L1223 = phases/12-multimodal-ai/23-colpali-vision-native-rag, C04 = phases/19-capstone-projects/04-multimodal-document-qa, DESK = projects/document-extraction-desk. d = docs/en.md, c = code/main.py.

## Classical OCR pipeline (architecture, 8 nodes, 7 edges)
- Hình ảnh: L0419/d:35
- Phát hiện văn bản (DB, EAST, CRAFT): L0419/d:35
- Các bounding box từ/dòng: L0419/d:36
- Cắt mỗi vùng, chiều cao cố định: L0419/d:37, 49
- Nhận dạng (CRNN + CTC): L0419/d:38
- Các chuỗi văn bản: L0419/d:39
- Sắp xếp bố cục, thứ tự đọc: L0419/d:40, 50
- Văn bản theo thứ tự đọc: L0419/d:41

## Tasks in code (task-table, 7 rows)
- ctc_loss(log_probs, targets, input_lengths, target_lengths, blank=0): L0419/c:10, L0419/d:99
- greedy_ctc_decode(log_probs, blank=0): L0419/c:15
- TinyCRNN(vocab_size=40, hidden=128, feat=32): L0419/d:136
- paddleocr.PaddleOCR(lang="en").ocr(image_path): L0419/d:220
- layoutlm_input(tokens, patch_grid=(16, 16)): L1222/c:34
- donut_schema("invoice"): L1222/c:44, 92
- retrieve(query, pages, k=3): L1223/c:70

## Train a CRNN with CTC (annotated-code, 9 lines)
- vocab với "_" đầu tiên, blank tại chỉ số 0: L0419/d:192, 101
- TinyCRNN(vocab_size=len(vocab)), Adam lr=1e-3: L0419/d:202-203
- build_batch(strings, vocab), H = 32: L0419/d:179, 207
- log_probs shape (W', N, vocab): L0419/d:156, 208
- input_lens torch.full: L0419/d:209
- F.ctc_loss với blank, reduction="mean", zero_infinity=True: L0419/d:106-107
- opt.zero_grad(); loss.backward(); opt.step(): L0419/d:211
- loss ~3 đến ~0.2 trong 200 bước: L0419/d:214

## MaxSim late interaction (annotated-code, 10 lines)
- vòng lặp maxsim, cosine tối đa trên các patch, tổng: L1223/c:35-42
- danh sách đã chấm điểm với p.doc_id và maxsim: L1223/c:71
- sắp xếp theo -score: L1223/c:72
- build_index(prune=True), 50% patch: C04/c:122, 135, 134
- idx.retrieve(q, k=3): C04/c:147

## Commands (command-table, 7 rows)
- python3 cli.py sample.txt --schema schema.json --output output/review.html: DESK/README.md:13
- ghi HTML và JSON đi kèm: DESK/solution/cli.py:24-25
- --proposals, các ứng viên bên ngoài: DESK/solution/cli.py:13
- --approve, các quyết định từ bàn HTML: DESK/solution/cli.py:14
- python3 scripts/project_test.py document-extraction-desk --all --solution --strict: DESK/README.md:42
- python main.py: C04/c:9
- npm start, một lượt tự kiểm tra, thoát 0: C04/code/ts/README.md:32
- npm run serve, máy chủ HTTP trên 127.0.0.1: C04/code/ts/README.md:33

## Vision-first document QA (flow, 8 steps)
1. Render thành PNG 1536x2048, lưu bền vững {doc_id, page_num, image_path}: C04/d:68
2. ColQwen2.5-v0.2, ~2048 embedding patch có số chiều 128: C04/d:70
3. DocPruner giữ nửa có tín hiệu cao nhất: C04/d:70
4. Tháp truy vấn, MaxSim, top-k trang: C04/d:72
5. Qwen3-VL-30B với top-5 hình ảnh trang, trích dẫn (doc_id, page): C04/d:74
6. Các bounding box dưới dạng lớp phủ: C04/d:76
7. Nougat hoặc dots.ocr trên các trang dày đặc phương trình: C04/d:78
8. ViDoRe v3 nDCG@5, M3DocVQA, baseline OCR-rồi-văn-bản: C04/d:80

## Formulas and numbers (concepts, 6 bullets)
- CTC gộp các phần lặp và loại bỏ các blank, ví dụ "hello": L0419/d:54, 57-58
- CER Levenshtein / độ dài tham chiếu, WER cấp từ: L0419/d:80-81
- MaxSim sum_i max_j cos(q_i, p_j): L1223/d:53
- 50 x 729 x 128 x 4 byte ~18 MB thô, ~2.3 MB sau 8x PQ: L1223/d:96-98
- 50 chunk x 768 x 4 byte ~150 kB, ~120x thô và ~15x sau PQ: L1223/d:99, 101
- ColPali-v1 ~80% nDCG@5, text-RAG ~50-60%: L1223/d:82

## Defaults and limits (defaults, 7 rows)
- Mục tiêu CER < 2% trên các bản quét sạch: L0419/d:80
- chiều cao đầu vào 32, CNN pooling chiều cao về 1, chiều rộng là thời gian: L0419/d:179, 159
- 180 DPI PyMuPDF: C04/d:53
- DocPruner 50%, mất độ chính xác < 0.5%: C04/d:33, 56
- Schema cần 1 đến 30 trường, tên chữ thường, các nhãn duy nhất: DESK/solution/main.py:10-11, 15, 25
- tối đa 100000 ký tự: DESK/solution/main.py:33-34
- tối đa 300 ứng viên: DESK/solution/main.py:67

## Pick a document stack (concepts, 7 bullets)
- Các hóa đơn thuần in ở quy mô lớn, LayoutLMv3 + các quy tắc: L1222/d:125
- Các tài liệu hỗn hợp, VLM-native PaliGemma 2 hoặc Qwen2.5-VL: L1222/d:126
- arXiv, Nougat cho toán, VLM cho các hình: L1222/d:127
- Theo quy định, pipeline OCR + bộ xác thực VLM: L1222/d:128
- Các biên nhận có cấu trúc lặp lại, fine-tune Donut: L0419/d:233
- Các tài liệu thuần văn bản, text-RAG đơn giản và rẻ hơn: L1223/d:105
- ColPali cho chất lượng, VisRAG cho quy mô: L1223/d:72

## Troubleshooting (troubleshooting, 6 rows)
- 'Approval belongs to another document version', kiểm tra sourceSha256: DESK/solution/main.py:69-73
- 'Proposal does not match its exact source span': DESK/solution/main.py:84-85
- 'Use an ISO date: YYYY-MM-DD': DESK/solution/main.py:59-60
- Hai trích dẫn Seats cho kết quả mơ hồ, người đánh giá chọn: DESK/stages/03-review-and-approve/docs/en.md:25, DESK/solution/main.py:107-108
- Donut trên một bài báo khoa học thất bại: L1222/d:63
- OCR làm mất dữ liệu biểu đồ, ColPali embed hình ảnh trang: L1223/d:3

## Abbreviations (glossary, 6 bullets)
- CTC: L0419/d:13, 253
- CRNN: L0419/d:254
- VLM-OCR: L0419/d:259
- DocVQA: L1222/d:166
- ViDoRe, nDCG@5: L1223/d:80
- PQ ~8x: L1223/d:149

## Questions (qa, 4 bullets)
- CTC huấn luyện không cần căn chỉnh cấp ký tự: L0419/d:54
- Các pipeline OCR thắng về quy mô, độ tin cậy, đầu ra có thể kiểm toán: L1222/d:95-99
- MaxSim so với trung bình, các patch không liên quan làm loãng trung bình: L1223/c:97-99, L1223/d:43
- Các offset chứng minh nguồn gốc, người đánh giá xác nhận: DESK/README.md:45, DESK/solution/main.py:119
