---
id: multimodal-rag
title: Multimodal and Vision-Native RAG
code: MV
subtitle: Embed hình ảnh trang, chấm điểm với MaxSim, hợp nhất các phương thức, trích dẫn các vùng bằng chứng. Python và TypeScript từ các bài học.
hue: 285
sources: phases/12-multimodal-ai/23-colpali-vision-native-rag, phases/12-multimodal-ai/24-multimodal-rag-cross-modal, phases/19-capstone-projects/04-multimodal-document-qa, projects/visual-evidence-library
source_hash: f1c3b60c3549aa6a
---

## Vision-first document QA pipeline
type: architecture
from: phases/19-capstone-projects/04-multimodal-document-qa/docs/en.md

```arch
node | pdf | 1,1 | PDFs | page renderer, 180 DPI | client
node | emb | 2,1 | ColQwen2.5-v0.2 | ~2048 patches per page | model
node | prune | 3,1 | DocPruner | 50% compression | process
node | idx | 4,1 | Multi-vector index | Vespa or Qdrant | store
node | query | 1,2 | Query | token embeddings | client
node | ret | 2,2 | Retrieve top-k | MaxSim | process
node | vlm | 3,2 | VLM answerer | query + page images | model
node | view | 4,2 | Viewer | boxes on source page | client
edge | pdf | emb | page images
edge | emb | prune | patches
edge | prune | idx |
edge | query | ret |
edge | idx | ret | MaxSim
edge | ret | vlm | top-k pages
edge | vlm | view | cited pages + regions
```

## Tasks in code
type: task-table
from: phases/12-multimodal-ai/23-colpali-vision-native-rag/code/main.py, phases/19-capstone-projects/04-multimodal-document-qa/code/main.py, phases/12-multimodal-ai/24-multimodal-rag-cross-modal/code/main.py, projects/visual-evidence-library/solution/main.py

| Tác vụ | Mã |
|---|---|
| Chấm điểm một trang | `maxsim(query_tokens, patches)` |
| Xếp hạng các trang đồ chơi | `retrieve(query, pages, k=3)` |
| Cắt tỉa các patch | `doc_prune(patches, keep_fraction=0.5)` |
| Lập chỉ mục với cắt tỉa | `build_index(prune=True)` |
| Hợp nhất ba phương thức | `fuse([t, i, a], [0.3, 0.4, 0.3])` |
| Thử lại khi độ tin cậy thấp | `agentic_loop(query, confidence_floor=0.8)` |
| Kiểm tra một manifest | `validate_manifest(manifest, root)` |
| Tìm kiếm các vùng văn bản | `search(assets, query, limit=20)` |

## Run the lessons and the project
type: command-table
from: phases/19-capstone-projects/04-multimodal-document-qa/code/main.py, phases/19-capstone-projects/04-multimodal-document-qa/code/ts/README.md, phases/19-capstone-projects/04-multimodal-document-qa/code/ts/package.json, projects/visual-evidence-library/README.md
span: 2

| Lệnh | Chức năng |
|---|---|
| `python main.py` | Khung MaxSim capstone cộng với một ablation cắt tỉa |
| `npm start` | Lượt tự kiểm tra trình xem với `--demo`. Thoát 0 |
| `npm run serve` | Trình xem HTTP trên 127.0.0.1. Cổng trống khi `PORT` chưa đặt |
| `npm test` | Các kiểm thử fixture, escape HTML và route |
| `python3 scripts/project_test.py visual-evidence-library --init my-visual-evidence-library` | Tạo workspace chưa hoàn chỉnh |
| `python3 scripts/project_test.py visual-evidence-library --stage 1 --path my-visual-evidence-library` | Chấm giai đoạn 1 |
| `python3 main.py --manifest ./fixtures/manifest.json --query "return dry seeds" --out ./visual-output` | Ghi index.html và evidence.json |
| `python3 demo.py` | Chạy tìm kiếm trên các fixture gốc |

## MaxSim late interaction
type: annotated-code
lang: python
from: phases/19-capstone-projects/04-multimodal-document-qa/code/main.py

```python
def max_sim_score(query_tokens, doc_patches):
    total = 0.0
    for q in query_tokens:            # one vector per query token
        best = -1e9
        for p in doc_patches:         # every patch on the page
            s = dot(q, p)
            if s > best:
                best = s
        total += best                 # sum of the best match per token
    return total
idx = build_index(prune=True)         # DocPruner keeps 50% of patches
hits = idx.retrieve(q, k=3)           # list of (Page, score)
```

## Score fusion and agentic retry
type: flow
from: phases/12-multimodal-ai/24-multimodal-rag-cross-modal/code/main.py, phases/12-multimodal-ai/24-multimodal-rag-cross-modal/docs/en.md

1. **Phân rã**: "quiet" đi đến âm thanh, "vegan brunch" đến văn bản, "natural light" đến hình ảnh.
2. **text_retrieve**: số đếm từ khóa trong văn bản đánh giá, chia cho số từ khóa.
3. **image_retrieve**: các gợi ý truy vấn ánh xạ đến các thẻ như `natural_light` và `airy`.
4. **audio_retrieve**: "quiet" cho `1.0 - r.ambient_db / 80.0`. Nếu không 0.5.
5. **fuse**: tổng có trọng số với các trọng số 0.3, 0.4, 0.3. `top_k` giữ 3.
6. **Kiểm tra**: điểm cao nhất dưới `confidence_floor` thêm " bright windows low noise".
7. **Vòng 2**: hợp nhất lại với các trọng số 0.3, 0.5, 0.2.
8. **grounded_generate**: mỗi kết quả trích dẫn đánh giá, các thẻ hình ảnh và dB môi trường.

## Options side by side
type: comparison
from: phases/12-multimodal-ai/23-colpali-vision-native-rag/docs/en.md

| Yếu tố | ColPali | VisRAG | Text-RAG |
|---|---|---|---|
| Các vector trang | $N_p$ vector patch | Một vector được pooling | Một vector mỗi chunk |
| Chấm điểm | MaxSim | Bi-encoder | Cosine trên các chunk |
| Bước OCR | Không có | Không có | OCR / pdftotext |
| Lưu trữ | ~15x text-RAG sau PQ | Nhỏ hơn | ~150 kB mỗi 50 chunk |
| Recall | Mạnh | Yếu hơn | Mất biểu đồ và bảng |
| Sử dụng cho | Chất lượng | Quy mô | Các tài liệu thuần văn bản |

## Use X when
type: tips
from: phases/12-multimodal-ai/23-colpali-vision-native-rag/docs/en.md, phases/12-multimodal-ai/24-multimodal-rag-cross-modal/docs/en.md

- Sử dụng ColPali hoặc ColQwen2 cho các báo cáo tài chính, bài báo, hợp đồng và hồ sơ y tế.
- Sử dụng VisRAG khi tốc độ lập chỉ mục và lưu trữ quan trọng hơn recall.
- Sử dụng text-RAG cho các bài viết wiki, log trò chuyện và các kho lưu trữ nhiều triệu trang.
- Sử dụng text-RAG khi quy định yêu cầu văn bản OCR có thể trích xuất.
- Sử dụng CLIP hoặc SigLIP 2 cho văn bản và hình ảnh. Sử dụng CLAP cho văn bản và âm thanh.
- Sử dụng hợp nhất điểm số trước. Nâng cấp lên hợp nhất MoE khi A/B cho thấy các chiến thắng rõ ràng.

## Formulas and numbers
type: concepts
from: phases/12-multimodal-ai/23-colpali-vision-native-rag/docs/en.md, phases/19-capstone-projects/04-multimodal-document-qa/docs/en.md

- **MaxSim**: $\sum_i \max_j \cos(q_i, p_j)$ trên các token truy vấn và patch trang.
- **Lưu trữ ColPali**: 50 * 729 * 128 * 4 byte = ~18 MB thô, ~2.3 MB sau 8x PQ.
- **Lưu trữ Text-RAG**: 50 chunk * 768 chiều * 4 byte = ~150 kB.
- **PQ**: thu nhỏ lưu trữ ~8x và giữ độ tương đồng vector.
- **ViDoRe**: ColPali-v1 ~80% nDCG@5. Text-RAG ~50-60%.
- **Trang ColQwen**: ~2048 embedding patch có số chiều 128.
- **DocPruner**: nén 50% với mất độ chính xác < 0.5%.
- **Các mục tiêu capstone**: 10k trang, top-5 trang đến VLM, câu trả lời dưới 2s.

## Defaults
type: defaults
from: phases/19-capstone-projects/04-multimodal-document-qa/code/main.py, phases/12-multimodal-ai/24-multimodal-rag-cross-modal/code/main.py, projects/visual-evidence-library/solution/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `EMB_DIM` | 16 | Các vector patch giả trong capstone |
| `keep_fraction` | 0.5 | `doc_prune` giữ ít nhất 1 patch |
| Truy xuất k | 5 | Các trang hàng đầu theo MaxSim |
| `confidence_floor` | 0.8 | `main` truyền 0.7 |
| Giới hạn `search` | 20 | Phải nằm giữa 1 và 100 |
| `--query` | seed return | CLI thư viện bằng chứng |
| `--model` | local-vision-model | Sử dụng với `--vision-image` |
| `--out` | visual-output | Chứa index.html và evidence.json |

## Manifest and proposal errors
type: troubleshooting
from: projects/visual-evidence-library/solution/main.py, projects/visual-evidence-library/README.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Asset IDs must be nonempty and unique | `id` trống hoặc lặp lại | Cấp cho mỗi asset một id duy nhất |
| Image dimensions must be positive integers at most 20000 | `width` hoặc `height` không hợp lệ | Khai báo các kích thước pixel nguyên |
| Asset must be an image inside the manifest directory | Đường dẫn thoát root hoặc hậu tố sai | Sử dụng .svg, .png, .jpg hoặc .jpeg dưới root |
| Asset exceeds 5 MB | File lớn | Thu nhỏ hình ảnh |
| Bounding box lies outside the declared image dimensions | x + w hoặc y + h quá lớn | Sửa `bbox` |
| Model-proposed text needs explicit review before indexing | `reviewed` không phải true | Kiểm tra hình ảnh, rồi đặt reviewed=true |
| Vision extraction requires --provider-url, --width and --height | Thiếu cờ | Truyền cả ba |
| Image bytes do not match the extension | Magic byte PNG hoặc JPEG khác | Sử dụng phần mở rộng đúng |

## Abbreviations
type: glossary
from: phases/12-multimodal-ai/23-colpali-vision-native-rag/docs/en.md, phases/12-multimodal-ai/24-multimodal-rag-cross-modal/docs/en.md, phases/19-capstone-projects/04-multimodal-document-qa/docs/en.md

- **MaxSim**: độ tương đồng tối đa mỗi token truy vấn, cộng trên toàn truy vấn.
- **ViDoRe**: Visual Document Retrieval Evaluation. Chỉ số nDCG@5.
- **PQ / OPQ**: product quantization. Nén các vector patch.
- **VisRAG**: pooling mỗi trang thành một vector với một VLM.
- **M3DocRAG**: truy xuất các trang trên nhiều tài liệu để suy luận nhiều trang.
- **Hợp nhất MoE**: một mạng gating định tuyến đến các expert phương thức.
- **MuRAG**: bài báo năm 2022 khởi đầu RAG đa phương thức.
- **Vùng bằng chứng**: một bbox trên trang nguồn cho đoạn câu trả lời.

## Questions
type: qa
from: phases/12-multimodal-ai/23-colpali-vision-native-rag/code/main.py, phases/12-multimodal-ai/23-colpali-vision-native-rag/docs/en.md, phases/12-multimodal-ai/24-multimodal-rag-cross-modal/docs/en.md, projects/visual-evidence-library/README.md

- **Tại sao MaxSim, không phải độ tương đồng trung bình?** Các patch không liên quan làm loãng trung bình.
- **Bạn trích dẫn các nguồn hỗn hợp như thế nào?** Văn bản `[1]`, hình ảnh `[img 3]`, âm thanh `[audio 2 at 0:34]`.
- **Bạn chấm RAG xuyên phương thức như thế nào?** Recall@k mỗi phương thức và độ chính xác top-k hợp nhất.
- **Thư viện bằng chứng có thực hiện OCR không?** Không. Nó lập chỉ mục các hình chữ nhật văn bản được cung cấp.
- **Độ bao phủ truy vấn là gì?** Các từ khớp chia cho các từ truy vấn. Nó không phải độ tin cậy.
