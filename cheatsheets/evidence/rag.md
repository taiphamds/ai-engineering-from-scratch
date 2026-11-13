# Evidence: cheatsheets/rag.md

Abbreviations: P11 = phases/11-llm-engineering, P05 = phases/05-nlp-foundations-to-advanced, P19 = phases/19-capstone-projects, L64 = phases/19-capstone-projects/64-chunking-strategies-advanced, L65 = phases/19-capstone-projects/65-hybrid-retrieval-bm25-dense, L66 = phases/19-capstone-projects/66-reranker-cross-encoder, L67 = phases/19-capstone-projects/67-query-rewriting-hyde, L68 = phases/19-capstone-projects/68-rag-eval-precision-recall, L69 = phases/19-capstone-projects/69-end-to-end-rag-system, d = docs/en.md, c = code/main.py.

## Architecture: End-to-end RAG pipeline (8 nodes, 7 edges)
- Các tài liệu, các tài liệu nguồn: L69/d:26
- Bộ chia chunk recursive split: L69/d:94, L69/c:130-138
- HybridIndex BM25 + dense: L69/d:95, L69/c:212-223
- Truy vấn người dùng: L69/d:28
- Rewriter HyDE, multi-query, decompose: L69/d:96, L69/c:249-255
- Retriever RRF, top_n 12: L69/c:200, 220, 476
- Reranker cross-encoder, top_k 5: L69/d:97, L69/c:477, 515
- Bộ sinh câu trả lời có trích dẫn hoặc từ chối: L69/d:57-60, 98

## Flow: One query, Pipeline.query (7 steps)
1. pick_strategy " and " decompose, api/function/endpoint/config hyde, nếu không multiquery: L69/c:250-255, 491
2. HyDE: BM25 trên truy vấn, dense trên giả định: L69/c:225-229, 501-502
3. các truy vấn phụ được tìm kiếm riêng và hợp nhất với rrf: L69/c:503-509
4. BM25 top 8 và dense top 8, được hợp nhất, top_n 12: L69/c:220-223, 476, 510-511
5. cross-encoder cộng overlap_weight 0.3 nhân độ chồng lấp, top_k 5: L69/c:397-425, 477, 515
6. điểm cao nhất dưới REFUSE_THRESHOLD cho "Tôi không biết.": L69/c:431-432, 437-440
7. câu đầu của tối đa 2 chunk, mỗi cái với anchor [doc_id:chunk_index]: L69/c:93-94, 441-455, L69/d:57-60

## Tasks in code (task-table, 8)
- fixed_window(doc_id, text, size=400, overlap=80): L64/c:38, 381
- structural_markdown(doc_id, text): L64/c:229
- eval_recall(chunker, fixture, ks=(1, 3, 5)): L64/c:363
- rrf(rankings, k=60, weights=...): L65/c:143-147
- retrieve_with_rewriter(query, rewriter, retriever): L67/c:321-326
- rerank(model, query, candidates, top_k): L69/c:397-398
- ndcg_at_k(retrieved, graded, k): L68/c:84
- python3 code/main.py thoát 1 khi FAIL: L69/c:14, 704-717, 721

## Hybrid retrieval with RRF (annotated-code, 8 lines)
- HybridRetriever với BM25Index + DenseIndex: L65/c:166-176
- retriever.add mỗi tài liệu: L65/c:232-234
- retriever.search(q, k_each=5, k_out=5): L65/c:247
- các khóa kết quả bm25, dense, fused: L65/c:186-190
- BM25Index k1=1.5, b=0.75, field_weights title 3: L65/c:50-53
- công thức idf: L65/c:87, cộng một giữ IDF dương: L65/d:41
- score += w * (1.0 / (k + rank + 1)), enumerate từ 0: L65/c:155-156

## Assemble and query the pipeline (annotated-code, 8 lines)
- Pipeline() với chunker, index, rewriter, reranker: L69/c:471-477
- p.ingest(CORPUS), p.train_reranker_on(TRAIN_TRIPLES): L69/c:663-667
- Chunker mục tiêu 400: L69/c:131
- p.query trả về Result(answer, citations, top_k, rewriter_strategy, latency_ms): L69/c:462-468, 523-529
- các khóa độ trễ rewrite, retrieve, rerank, generate: L69/c:496, 512, 517, 521

## Chunking strategies (command-table, 8)
- recursive_split, văn xuôi không có cấu trúc, baseline đơn mạnh nhất: L64/d:114, 120
- structural_markdown, tài liệu Markdown / RFC / API: L64/d:64, 115
- sentence_chunks, dài một chủ đề, mục tiêu 500: L64/d:117
- semantic_chunks, ngắn hỗn hợp chủ đề, ngưỡng 0.6: L64/d:118
- fixed_window như một đối chứng, cắt giữa ký hiệu: L64/d:48, 100
- Parent-document, truy xuất con, trả về cha, khử trùng lặp: P05/23-chunking-strategies-rag/d:36, 152
- Truy xuất có ngữ cảnh, 50-100 từ ngữ cảnh: P05/23-chunking-strategies-rag/d:40, 161
- Chia chunk muộn, embed cấp token rồi pooling: P05/23-chunking-strategies-rag/d:38

## Key formulas (concepts, 8)
- Cosine, -1 đến 1: P11/06-rag/d:95-99
- Số hạng BM25: P11/07-advanced-rag/d:42-47
- RRF: P11/07-advanced-rag/d:55-60
- Precision@k: L68/d:47, L68/c:39-45
- Recall@k: L68/d:51, L68/c:48-52
- MRR: L68/d:57
- Gain DCG (2^rel - 1) / log2(i + 2): L68/c:74-81
- nDCG@k = DCG / IDCG, phạm vi 0 đến 1: L68/d:63, L68/c:84-91

## Defaults and numbers (defaults, 8)
- BM25 k1 1.5: L65/c:51, L65/d:90. Bài học 11.07 sử dụng 1.2: P11/07-advanced-rag/d:47, 186
- b 0.75, 0 bỏ qua độ dài, 1 đầy đủ: L65/c:52, L65/d:135
- RRF k 60, hạng 1 cộng 1/61: L65/c:145, L65/d:55
- kích thước chunk 256-512 với chồng lấp 50 token: P11/06-rag/d:131
- 5 đến 10 chunk, 2,500-5,000 token: P11/06-rag/d:174, 176
- pool rerank N 50 đến 200: L66/d:26
- top_n 12, top_k 5: L69/c:476-477
- REFUSE_THRESHOLD 0.05, REFUSE_TEXT: L69/c:431-432

## Troubleshooting (troubleshooting, 8)
- recall và precision thấp, chunker hoặc retriever: L68/d:132
- recall tốt, MRR thấp, reranker: L68/d:133
- MRR cao, độ trung thực thấp, buộc trích dẫn hoặc từ chối: L68/d:134
- độ trung thực cao, độ liên quan thấp, rewriter truy vấn: L68/d:135
- E-4021 bị embedding bỏ lỡ: P11/07-advanced-rag/d:34, khớp chính xác BM25: P11/07-advanced-rag/d:36-38
- N = K cho mức tăng bằng không, N ít nhất 3 lần K: L66/d:94
- HyDE bịa định danh, giới hạn độ dài, gán trọng số BM25 thấp hơn: L67/d:129
- các mảnh 40 token, áp đặt min_tokens: P05/23-chunking-strategies-rag/d:189

## Abbreviations (glossary, 8)
- RAG: P11/06-rag/d:417
- BM25 Best Matching 25: P11/07-advanced-rag/d:40, 515
- RRF: P11/07-advanced-rag/d:517
- HyDE: P11/07-advanced-rag/d:105
- MRR: L68/d:55, 174
- nDCG: L68/d:63
- Qrels: L68/d:178
- Bi-encoder, cross-encoder: L66/d:126-127

## Questions (qa, 5)
- RRF so với nội suy điểm số, BM25 không bị chặn: L65/d:61
- cross-encoder chậm hơn 100-1000x: P11/07-advanced-rag/d:74
- recall@k được dẫn, bộ sinh không thể dùng chunk chưa thấy: L68/d:53
- Câu trả lời sai HyDE vẫn giúp, phân phối token: L67/d:58
- RAG cho các sự kiện, fine-tuning cho phong cách, giọng điệu, mẫu suy luận: P11/06-rag/d:70

## Tips (tips, 6)
- recursive 512, recall@5 trên 50 truy vấn: P05/23-chunking-strategies-rag/d:207
- chỉ trả lời từ ngữ cảnh, nói "Tôi không biết": P05/13-question-answering/d:106, 111
- ghim bi-encoder, cross-encoder và N: L66/d:106
- họ mô hình khác cho bộ đánh giá: L68/d:140
- chia lát qrels theo lớp truy vấn: L68/d:146
- phân tầng 20 / 200 / 2000: L68/d:154
