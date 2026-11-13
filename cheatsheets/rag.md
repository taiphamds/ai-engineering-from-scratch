---
id: rag
title: Retrieval-Augmented Generation (RAG)
code: RA
subtitle: Chia chunk, lập chỉ mục, truy xuất, hợp nhất, rerank, sinh với các trích dẫn và chấm mỗi giai đoạn. Python từ các bài học.
hue: 100
sources: phases/11-llm-engineering/06-rag, phases/11-llm-engineering/07-advanced-rag, phases/05-nlp-foundations-to-advanced/13-question-answering, phases/05-nlp-foundations-to-advanced/23-chunking-strategies-rag, phases/19-capstone-projects/64-chunking-strategies-advanced, phases/19-capstone-projects/65-hybrid-retrieval-bm25-dense, phases/19-capstone-projects/66-reranker-cross-encoder, phases/19-capstone-projects/67-query-rewriting-hyde, phases/19-capstone-projects/68-rag-eval-precision-recall, phases/19-capstone-projects/69-end-to-end-rag-system
source_hash: daba05d015cad49c
---

## End-to-end RAG pipeline
type: architecture
from: phases/19-capstone-projects/69-end-to-end-rag-system/docs/en.md, phases/19-capstone-projects/69-end-to-end-rag-system/code/main.py

```arch
node | docs | 1,1 | Documents | offline indexing
node | chunk | 2,1 | Chunker | recursive split
node | index | 3,1 | HybridIndex | BM25 + dense
node | gen | 4,1 | Generator | cited answer or refuse
node | query | 1,2 | User query |
node | rewrite | 2,2 | Rewriter | HyDE, multi-query, decompose
node | retr | 3,2 | Retriever | RRF, top_n 12
node | rerank | 4,2 | Reranker | cross-encoder, top_k 5
edge | docs | chunk |
edge | chunk | index | chunks
edge | query | rewrite |
edge | rewrite | retr | rewrites
edge | index | retr | search
edge | retr | rerank | top_n
edge | rerank | gen | top_k
```

## One query: Pipeline.query
type: flow
from: phases/19-capstone-projects/69-end-to-end-rag-system/code/main.py, phases/19-capstone-projects/69-end-to-end-rag-system/docs/en.md

1. **Rewriter**: `pick_strategy` chọn decompose cho " and ", hyde cho api hoặc config, nếu không multiquery.
2. **HyDE**: BM25 tìm kiếm truy vấn. Dense tìm kiếm đoạn văn giả định.
3. **Các truy vấn phụ**: mỗi bản viết lại tìm kiếm riêng. `rrf` hợp nhất các danh sách được xếp hạng.
4. **HybridIndex**: BM25 top 8 và dense top 8, được hợp nhất, giữ `top_n` 12.
5. **Reranker**: điểm cross-encoder cộng 0.3 nhân độ chồng lấp truy vấn. Giữ `top_k` 5.
6. **Bộ sinh**: điểm cao nhất dưới `REFUSE_THRESHOLD` cho "Tôi không biết."
7. **Bộ sinh**: nếu không một câu từ tối đa 2 chunk, mỗi cái với một anchor `[doc_id:chunk_index]`.

## Tasks in code
type: task-table
from: phases/19-capstone-projects/64-chunking-strategies-advanced/code/main.py, phases/19-capstone-projects/65-hybrid-retrieval-bm25-dense/code/main.py, phases/19-capstone-projects/67-query-rewriting-hyde/code/main.py, phases/19-capstone-projects/68-rag-eval-precision-recall/code/main.py, phases/19-capstone-projects/69-end-to-end-rag-system/code/main.py

| Tác vụ | Mã |
|---|---|
| Các chunk cửa sổ cố định | `fixed_window(doc_id, text, size=400, overlap=80)` |
| Chia chunk tại các tiêu đề | `structural_markdown(doc_id, text)` |
| Chấm điểm một bộ chia chunk | `eval_recall(chunker, fixture, ks=(1, 3, 5))` |
| Hợp nhất các danh sách được xếp hạng | `rrf(rankings, k=60, weights=[1.0, 1.0])` |
| Truy xuất qua một rewriter | `retrieve_with_rewriter(query, rewriter, retriever)` |
| Rerank các ứng viên | `rerank(model, query, candidates, top_k)` |
| Điểm xếp hạng có mức độ | `ndcg_at_k(retrieved, graded, k)` |
| Chạy bản demo có gate | `python3 code/main.py` thoát 1 khi FAIL |

## Hybrid retrieval with RRF
type: annotated-code
lang: python
from: phases/19-capstone-projects/65-hybrid-retrieval-bm25-dense/code/main.py

```python
retriever = HybridRetriever()                # BM25Index + DenseIndex
for d in CORPUS:
    retriever.add(d)                         # indexes both modalities
result = retriever.search(q, k_each=5, k_out=5)
result["bm25"], result["dense"], result["fused"]  # three ranked lists
bm25 = BM25Index(k1=1.5, b=0.75)             # title tokens count 3 times
idf = math.log((n - df + 0.5) / (df + 0.5) + 1.0)  # stays positive
score[doc.doc_id] += w * (1.0 / (k + rank + 1))    # rank starts at 0
```

## Assemble and query the pipeline
type: annotated-code
lang: python
from: phases/19-capstone-projects/69-end-to-end-rag-system/code/main.py

```python
p = Pipeline()                        # chunker, index, rewriter, reranker
p.ingest(CORPUS)                      # recursive split, target 400
p.train_reranker_on(TRAIN_TRIPLES)    # fits the small cross-encoder
result = p.query("<question>")
result.answer                         # sentences plus anchors
result.citations                      # list of doc_id:chunk_index
result.rewriter_strategy              # hyde, multiquery or decompose
result.latency_ms                     # rewrite, retrieve, rerank, generate
```

## Chunking strategies
type: command-table
from: phases/19-capstone-projects/64-chunking-strategies-advanced/docs/en.md, phases/19-capstone-projects/64-chunking-strategies-advanced/code/main.py, phases/05-nlp-foundations-to-advanced/23-chunking-strategies-rag/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `recursive_split` | Văn xuôi không có cấu trúc. Baseline đơn mạnh nhất |
| `structural_markdown` | Tài liệu Markdown, RFC và API. Cắt tại các tiêu đề |
| `sentence_chunks` | Các đoạn dài một chủ đề. Mục tiêu 500 |
| `semantic_chunks` | Các đoạn ngắn hỗn hợp chủ đề. Ngưỡng 0.6 |
| `fixed_window` | Chỉ là một đối chứng. Cắt giữa ký hiệu trong mã |
| Parent-document | Tìm kiếm các con nhỏ, trả về cha. Khử trùng lặp các cha |
| Truy xuất có ngữ cảnh | Thêm trước 50-100 từ ngữ cảnh LLM vào mỗi chunk |
| Chia chunk muộn | Embed toàn bộ tài liệu theo từng token, rồi pooling mỗi chunk |

## Key formulas
type: concepts
from: phases/11-llm-engineering/06-rag/docs/en.md, phases/11-llm-engineering/07-advanced-rag/docs/en.md, phases/19-capstone-projects/68-rag-eval-precision-recall/docs/en.md, phases/19-capstone-projects/68-rag-eval-precision-recall/code/main.py

- **Cosine**: $\cos(a, b) = \frac{a \cdot b}{\lVert a \rVert \, \lVert b \rVert}$, từ -1 đến 1.
- **Số hạng BM25**: $\mathrm{IDF}(t) \frac{tf \, (k_1 + 1)}{tf + k_1 (1 - b + b \, |d| / \mathrm{avgdl})}$
- **RRF**: $\mathrm{RRF}(d) = \sum_R \frac{1}{k + \mathrm{rank}_R(d)}$
- **Precision@k**: các tài liệu chuẩn trong top k, chia cho k.
- **Recall@k**: các tài liệu chuẩn trong top k, chia cho tất cả các tài liệu chuẩn.
- **MRR**: trung bình của 1 / thứ hạng của tài liệu liên quan đầu tiên.
- **Gain DCG**: $\frac{2^{rel} - 1}{\log_2(i + 2)}$ cho vị trí $i$ từ 0.
- **nDCG@k**: DCG chia cho DCG của thứ tự lý tưởng. Từ 0 đến 1.

## Defaults and numbers
type: defaults
from: phases/19-capstone-projects/65-hybrid-retrieval-bm25-dense/code/main.py, phases/19-capstone-projects/65-hybrid-retrieval-bm25-dense/docs/en.md, phases/11-llm-engineering/06-rag/docs/en.md, phases/11-llm-engineering/07-advanced-rag/docs/en.md, phases/19-capstone-projects/66-reranker-cross-encoder/docs/en.md, phases/19-capstone-projects/69-end-to-end-rag-system/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| BM25 `k1` | 1.5 | Mã Bài học 11.07 sử dụng 1.2 |
| BM25 `b` | 0.75 | 0 bỏ qua độ dài, 1 chuẩn hóa đầy đủ |
| RRF `k` | 60 | Hạng 1 cộng 1/61 |
| Kích thước chunk | 256-512 | Token, với chồng lấp 50 token |
| Các chunk mỗi truy vấn | 5 đến 10 | 2,500-5,000 token ngữ cảnh |
| Pool rerank N | 50 đến 200 | Cross-encoder giữ top K |
| `top_n`, `top_k` | 12 | Pipeline giữ 5 sau rerank |
| `REFUSE_THRESHOLD` | 0.05 | Dưới nó câu trả lời là "Tôi không biết." |

## Troubleshooting
type: troubleshooting
from: phases/19-capstone-projects/68-rag-eval-precision-recall/docs/en.md, phases/11-llm-engineering/07-advanced-rag/docs/en.md, phases/19-capstone-projects/66-reranker-cross-encoder/docs/en.md, phases/19-capstone-projects/67-query-rewriting-hyde/docs/en.md, phases/05-nlp-foundations-to-advanced/23-chunking-strategies-rag/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| recall@k và precision@k thấp | Chunk cắt câu trả lời, hoặc retriever bỏ lỡ nó | Sửa các ranh giới hoặc thêm một phương thức |
| recall@k tốt, MRR thấp | Chunk đúng không ở vị trí 1 | Thêm một reranker cross-encoder |
| MRR cao, độ trung thực thấp | Bộ sinh bịa nội dung | Buộc trích dẫn hoặc từ chối trong prompt |
| Độ trung thực cao, độ liên quan thấp | Câu trả lời có cơ sở nhưng ngoài chủ đề | Viết lại truy vấn |
| Mã chính xác `E-4021` bị bỏ lỡ | Embedding xem nó như nhiễu | Thêm BM25 và hợp nhất với RRF |
| Rerank không cho thấy mức tăng | N bằng K | Đặt N ít nhất 3 lần K |
| HyDE loại bỏ tài liệu đúng | Định danh bịa trong đoạn văn | Giới hạn độ dài, gán trọng số BM25 thấp hơn |
| Các mảnh 40 token | Các chunk ngữ nghĩa không có sàn | Áp đặt `min_tokens` |

## Abbreviations
type: glossary
from: phases/11-llm-engineering/06-rag/docs/en.md, phases/11-llm-engineering/07-advanced-rag/docs/en.md, phases/19-capstone-projects/66-reranker-cross-encoder/docs/en.md, phases/19-capstone-projects/68-rag-eval-precision-recall/docs/en.md

- **RAG**: Retrieval-Augmented Generation. Truy xuất, đặt trong prompt, sinh.
- **BM25**: Best Matching 25. Xếp hạng từ khóa với IDF và chuẩn hóa độ dài.
- **RRF**: Reciprocal Rank Fusion. Cộng 1/(k + rank) trên các danh sách được xếp hạng.
- **HyDE**: Hypothetical Document Embeddings. Tìm kiếm với một câu trả lời giả.
- **MRR**: Mean Reciprocal Rank. Trung bình của 1/rank của kết quả đầu tiên.
- **nDCG**: Normalized Discounted Cumulative Gain. Chất lượng xếp hạng có mức độ.
- **Qrels**: các nhãn chuẩn. Các truy vấn với các tài liệu chuẩn và câu trả lời.
- **Bi / cross-encoder**: embed truy vấn và tài liệu riêng, hoặc đọc chúng cùng nhau.

## Questions
type: qa
from: phases/19-capstone-projects/65-hybrid-retrieval-bm25-dense/docs/en.md, phases/11-llm-engineering/07-advanced-rag/docs/en.md, phases/19-capstone-projects/68-rag-eval-precision-recall/docs/en.md, phases/19-capstone-projects/67-query-rewriting-hyde/docs/en.md, phases/11-llm-engineering/06-rag/docs/en.md

- **Tại sao RRF, không phải trộn điểm số?** Các điểm BM25 không bị chặn. Các thứ hạng so sánh xuyên các phương thức.
- **Tại sao chỉ rerank top N?** Một cross-encoder chậm hơn một bi-encoder 100-1000x.
- **Tại sao dẫn recall@k?** Bộ sinh có thể loại bỏ một chunk tệ. Nó không thể dùng một chunk chưa từng thấy.
- **Tại sao một câu trả lời HyDE sai giúp?** Retriever sử dụng các từ của nó, không phải các sự kiện của nó.
- **RAG hay fine-tuning?** RAG cho các sự kiện. Fine-tuning cho phong cách, giọng điệu hoặc một mẫu suy luận.

## Tips
type: tips
from: phases/05-nlp-foundations-to-advanced/23-chunking-strategies-rag/docs/en.md, phases/05-nlp-foundations-to-advanced/13-question-answering/docs/en.md, phases/19-capstone-projects/66-reranker-cross-encoder/docs/en.md, phases/19-capstone-projects/68-rag-eval-precision-recall/docs/en.md

- Bắt đầu với recursive 512 token. Đo recall@5 trên một tập đánh giá 50 truy vấn.
- Bảo mô hình chỉ sử dụng ngữ cảnh và nói "Tôi không biết."
- Ghim bi-encoder, cross-encoder và N cùng nhau.
- Đánh giá với một họ mô hình khác bộ sinh.
- Chia lát qrels theo lớp truy vấn: nguyên văn, diễn đạt lại, nhiều chủ đề.
- Phân tầng đánh giá: 20 truy vấn trong CI, 200 hằng đêm, 2000 hằng tuần.
