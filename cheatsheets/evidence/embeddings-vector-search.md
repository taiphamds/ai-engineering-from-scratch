# Evidence: cheatsheets/embeddings-vector-search.md

Abbreviations: E = phases/11-llm-engineering/04-embeddings, D = phases/05-nlp-foundations-to-advanced/22-embedding-models-deep-dive, W2V = phases/05-nlp-foundations-to-advanced/03-word-embeddings-word2vec, FT = phases/05-nlp-foundations-to-advanced/04-glove-fasttext-subword, IR = phases/05-nlp-foundations-to-advanced/14-information-retrieval-search, NORM = phases/01-math-foundations/14-norms-and-distances, KNN = phases/02-ml-fundamentals/06-knn-and-distances, CV = phases/04-computer-vision/20-image-retrieval-metric, HY = phases/19-capstone-projects/65-hybrid-retrieval-bm25-dense.

## Retrieve, then rerank (architecture, 8 nodes, 7 edges)
- docs "Documents, split into chunks": E/docs/en.md:165
- enc "Bi-encoder, text to vector": E/docs/en.md:186
- norm "L2 normalize, unit length": IR/docs/en.md:112, D/docs/en.md:78
- idx "Vector index, HNSW or flat": E/docs/en.md:131, HY/docs/en.md:113
- q "Query, same model, query prefix": E/docs/en.md:186, D/docs/en.md:141
- topk "Top 100, ANN search": E/docs/en.md:190, 194-195
- rerank "Cross-encoder, scores pairs": E/docs/en.md:188, 196
- out "Top 10": E/docs/en.md:190, 197

## Encode, search, truncate (annotated-code, 12 lines)
- SentenceTransformer("BAAI/bge-small-en-v1.5"): D/docs/en.md:64. 384 chiều: D/docs/en.md:189
- encode với normalize_embeddings=True: IR/docs/en.md:101, 106
- sims = (embeddings @ q_emb.T).flatten(), tích vô hướng bằng cosine: IR/docs/en.md:107, 112
- order = np.argsort(-sims)[:top_k]: IR/docs/en.md:108
- truncate(vectors, dim), chuẩn hóa lại: D/docs/en.md:83-85, 91. emb_256: D/docs/en.md:87
- faiss.IndexFlatL2(dimension), index.add, index.search(query_vectors, k=5): KNN/docs/en.md:343-345. Chính xác: CV/docs/en.md:90

## Tasks (task-table, 8)
- truncate_matryoshka(vec, 64): D/code/main.py:34, 88
- binarize(vec): E/code/embeddings.py:94-95
- engine.index.search(query_vec, top_k=5, metric="hamming"): E/code/embeddings.py:372, 117-118
- rrf_fuse([dense_ranked[:5], sparse_scores[:5]]): D/code/main.py:105
- BGEM3FlagModel("BAAI/bge-m3", use_fp16=True): D/docs/en.md:98
- analogy(vocab, W, "man", "king", "woman"): W2V/docs/en.md:168
- fasttext_vector(word, ngram_table): FT/docs/en.md:106
- evaluation.run(encoder, output_folder="./mteb-results"): D/docs/en.md:128-129

## Similarity math (concepts, 8)
- Cosine, khoảng -1 đến 1, bỏ qua độ lớn: E/docs/en.md:101-105, NORM/docs/en.md:141-145
- Khoảng cách cosine 1 - cos, 0 đến 2: NORM/docs/en.md:147
- Tổng tích vô hướng, bằng cosine trên các vector đơn vị: E/docs/en.md:107-111, NORM/docs/en.md:176
- Công thức L2, nhỏ hơn là tương tự hơn: E/docs/en.md:113-117
- ||a - b||^2 = 2 - 2 cos(a, b) cho các vector đơn vị: CV/docs/en.md:72
- Hamming đếm các bit khác nhau: E/docs/en.md:214, E/code/embeddings.py:90-91
- MaxSim: D/docs/en.md:32
- RRF 1 / (k + rank + 1), hạng từ 0: D/code/main.py:59-63

## HNSW search (flow, 7)
1. đồ thị nhiều lớp, node liên kết với các láng giềng gần nhất xấp xỉ: E/docs/en.md:133, NORM/docs/en.md:429
2. các lớp trên thưa, tầm xa: E/docs/en.md:134
3. các lớp dưới dày đặc: E/docs/en.md:135, 145 ("Layer 0 (dense, all vectors)")
4. bắt đầu tại lớp trên cùng: E/docs/en.md:136
5. đi xuống tham lam: E/docs/en.md:136, NORM/docs/en.md:429
6. O(log n) thay vì O(n): E/docs/en.md:137
7. recall 95-99%, mili giây tại 10 triệu: E/docs/en.md:139

## Choose an index (command-table, 7)
- IndexFlatIP, cosine, 100k: CV/docs/en.md:90, 94
- IndexFlatL2, chính xác, không huấn luyện, ~1M: CV/docs/en.md:90
- IndexIVFFlat, K ô, huấn luyện, 10M: CV/docs/en.md:91, 94
- IndexIVFPQ, 100M+: CV/docs/en.md:94
- IndexHNSW, nhanh nhất cho nhiều truy vấn, chỉ mục lớn: CV/docs/en.md:92
- LSH phát hiện gần trùng lặp: NORM/docs/en.md:420
- KD-tree, ball tree, chiều thấp và trung bình: NORM/docs/en.md:418-419, KNN/docs/en.md:194

## Size and compression (concepts, 6)
- 1536 float32 = 6,144 byte, 61 GB cho 10M: E/docs/en.md:212
- 3,072 float = 12 KB: D/docs/en.md:19
- Nhị phân 192 byte, 32x, mất recall 5-10%: E/docs/en.md:214, 216
- Chấm điểm lại top-1000 ở độ chính xác đầy đủ: E/docs/en.md:216
- 256 trong 1536: lưu trữ ít hơn 6x, mất 3-5%: E/docs/en.md:208, 441
- 1,536 xuống 256 an toàn, xuống 64 thì không: D/docs/en.md:142

## Defaults in the code (defaults, 8)
- chunk_size 200: E/code/embeddings.py:6
- overlap 50: E/code/embeddings.py:6
- top_k 5: E/code/embeddings.py:109
- metric "cosine", cũng có dot, euclidean, hamming: E/code/embeddings.py:109, 113-118
- RRF k 60: D/code/main.py:59
- hash_embed số chiều 256: D/code/main.py:16
- n_min 3, n_max 6: FT/docs/en.md:89
- x_max 100, alpha 0.75: FT/docs/en.md:60, 84

## Troubleshooting (troubleshooting, 8)
- thiếu tiền tố bge, khoảng cách recall 3-5 điểm: D/docs/en.md:141
- chuẩn hóa lại sau khi cắt ngắn: D/docs/en.md:91
- cắt quá mức, không phải Matryoshka suy giảm: D/docs/en.md:91, 142
- trộn các quy ước cosine và L2: CV/docs/en.md:72
- mã hóa bất đối xứng, kiểm tra model card: D/docs/en.md:140
- "cosine: dim mismatch" ValueError: D/code/main.py:29-30
- embedding tài liệu dài lấy trung bình mọi thứ, 256-512 token với chồng lấp 50: E/docs/en.md:165, 182
- OOV không có dự phòng, FastText khắc phục: W2V/docs/en.md:220, FT/docs/en.md:16

## Abbreviations (glossary, 8)
- ANN: NORM/docs/en.md:414, 516
- HNSW: NORM/docs/en.md:429, 517
- IVF: NORM/docs/en.md:423-424
- PQ: NORM/docs/en.md:425-426
- LSH: NORM/docs/en.md:420
- MTEB 56 tác vụ, 100+ trong v2: D/docs/en.md:201
- BEIR 18 tác vụ zero-shot: D/docs/en.md:202
- OOV: W2V/docs/en.md:261

## Questions (qa, 5)
- được chuẩn hóa: lựa chọn không quan trọng: NORM/docs/en.md:197
- 1M x 1536 = 1.5 tỷ phép nhân-cộng: E/docs/en.md:129
- cross-encoder chung, chậm hơn, chính xác hơn: E/docs/en.md:188
- BM25 không bị chặn, cosine -1 đến 1, các hạng so sánh được: HY/docs/en.md:61
- Recall@k quan trọng nhất cho retriever RAG: IR/docs/en.md:157

## Tips (tips, 6)
- normalize_embeddings=True, luôn đặt nó: D/docs/en.md:78
- benchmark trên các truy vấn riêng: E/docs/en.md:95, D/docs/en.md:132
- đổi nếu thắng hơn 3 điểm: D/docs/en.md:160
- recall@1, @5, @10 cạnh nhau: CV/docs/en.md:82
- độ trễ p99 bị MTEB che giấu: D/docs/en.md:144
- diff các bảng xếp hạng sparse và dense: IR/docs/en.md:159
