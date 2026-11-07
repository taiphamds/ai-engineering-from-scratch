---
id: embeddings-vector-search
title: Embeddings and Vector Search
code: EV
subtitle: Mã hóa văn bản, chọn một thước đo, tính kích thước các vector, chọn một chỉ mục và khắc phục recall kém. Python, NumPy và FAISS.
hue: 170
sources: phases/11-llm-engineering/04-embeddings, phases/05-nlp-foundations-to-advanced/22-embedding-models-deep-dive, phases/05-nlp-foundations-to-advanced/03-word-embeddings-word2vec, phases/05-nlp-foundations-to-advanced/04-glove-fasttext-subword, phases/05-nlp-foundations-to-advanced/14-information-retrieval-search, phases/01-math-foundations/14-norms-and-distances, phases/02-ml-fundamentals/06-knn-and-distances, phases/04-computer-vision/20-image-retrieval-metric, phases/19-capstone-projects/65-hybrid-retrieval-bm25-dense
source_hash: 16665e2c8ff93f4e
---

## Retrieve, then rerank
type: architecture
from: phases/11-llm-engineering/04-embeddings/docs/en.md, phases/05-nlp-foundations-to-advanced/22-embedding-models-deep-dive/docs/en.md, phases/05-nlp-foundations-to-advanced/14-information-retrieval-search/docs/en.md

```arch
node | docs | 1,1 | Documents | split into chunks
node | enc | 2,1 | Bi-encoder | text to vector
node | norm | 3,1 | L2 normalize | unit length
node | idx | 4,1 | Vector index | HNSW or flat
node | q | 1,2 | Query | same model, query prefix
node | out | 2,2 | Top 10 | to the reader
node | rerank | 3,2 | Cross-encoder | scores pairs
node | topk | 4,2 | Top 100 | ANN search
edge | docs | enc | chunks
edge | q | enc | embed
edge | enc | norm |
edge | norm | idx | add
edge | idx | topk | search
edge | topk | rerank |
edge | rerank | out | top 10
```

## Encode, search, truncate
type: annotated-code
lang: python
from: phases/05-nlp-foundations-to-advanced/14-information-retrieval-search/docs/en.md, phases/05-nlp-foundations-to-advanced/22-embedding-models-deep-dive/docs/en.md, phases/02-ml-fundamentals/06-knn-and-distances/docs/en.md

```python
encoder = SentenceTransformer("BAAI/bge-small-en-v1.5")  # 384 dim
embeddings = encoder.encode(corpus, normalize_embeddings=True)  # unit vectors
q_emb = encoder.encode([query], normalize_embeddings=True)
sims = (embeddings @ q_emb.T).flatten()  # dot equals cosine
order = np.argsort(-sims)[:top_k]        # best first
def truncate(vectors, dim):              # Matryoshka cut
    out = vectors[:, :dim]
    return out / np.linalg.norm(out, axis=1, keepdims=True)  # renormalize
emb_256 = truncate(emb, 256)
index = faiss.IndexFlatL2(dimension)     # exact search
index.add(embeddings)
distances, indices = index.search(query_vectors, k=5)
```

## Tasks
type: task-table
from: phases/05-nlp-foundations-to-advanced/22-embedding-models-deep-dive/docs/en.md, phases/05-nlp-foundations-to-advanced/22-embedding-models-deep-dive/code/main.py, phases/11-llm-engineering/04-embeddings/code/embeddings.py, phases/05-nlp-foundations-to-advanced/03-word-embeddings-word2vec/docs/en.md, phases/05-nlp-foundations-to-advanced/04-glove-fasttext-subword/docs/en.md

| Tác vụ | Mã |
|---|---|
| Cắt ngắn một vector | `truncate_matryoshka(vec, 64)` |
| Nhị phân hóa một vector | `binarize(vec)` |
| Tìm kiếm theo khoảng cách Hamming | `engine.index.search(query_vec, top_k=5, metric="hamming")` |
| Hợp nhất các thứ hạng dense và sparse | `rrf_fuse([dense_ranked[:5], sparse_scores[:5]])` |
| Tải BGE-M3 | `BGEM3FlagModel("BAAI/bge-m3", use_fp16=True)` |
| Chạy một phép tương tự | `analogy(vocab, W, "man", "king", "woman")` |
| Vector cho một từ chưa thấy | `fasttext_vector(word, ngram_table)` |
| Đánh giá trên các tác vụ MTEB | `evaluation.run(encoder, output_folder="./mteb-results")` |

## Similarity math
type: concepts
from: phases/11-llm-engineering/04-embeddings/docs/en.md, phases/11-llm-engineering/04-embeddings/code/embeddings.py, phases/01-math-foundations/14-norms-and-distances/docs/en.md, phases/04-computer-vision/20-image-retrieval-metric/docs/en.md, phases/05-nlp-foundations-to-advanced/22-embedding-models-deep-dive/docs/en.md, phases/05-nlp-foundations-to-advanced/22-embedding-models-deep-dive/code/main.py

- **Cosine**: $\cos(a, b) = \frac{a \cdot b}{\lVert a \rVert \, \lVert b \rVert}$. Khoảng -1 đến 1. Bỏ qua độ dài.
- **Khoảng cách cosine**: $1 - \cos(a, b)$. Khoảng 0 đến 2.
- **Tích vô hướng**: $\sum_i a_i b_i$. Bằng cosine trên các vector đơn vị.
- **L2**: $\sqrt{\sum_i (a_i - b_i)^2}$. Nhỏ hơn là gần hơn.
- **Các vector đơn vị**: $\lVert a - b \rVert^2 = 2 - 2 \cos(a, b)$.
- **Hamming**: số bit khác nhau sau nhị phân hóa.
- **MaxSim**: token tài liệu tốt nhất cho mỗi token truy vấn, rồi cộng tổng.
- **RRF**: $\sum \frac{1}{k + \text{rank} + 1}$ trên các bảng xếp hạng, hạng từ 0.

## HNSW search
type: flow
from: phases/11-llm-engineering/04-embeddings/docs/en.md, phases/01-math-foundations/14-norms-and-distances/docs/en.md

1. **Xây dựng**: đặt từng vector vào một đồ thị nhiều lớp, liên kết với các láng giềng xấp xỉ.
2. **Các lớp trên**: thưa, với các liên kết dài giữa các cụm xa nhau.
3. **Lớp dưới cùng**: dày đặc, chứa mọi vector với các liên kết ngắn.
4. **Đi vào**: truy vấn bắt đầu ở lớp trên cùng.
5. **Đi xuống**: di chuyển tham lam đến các node gần hơn, rồi xuống một lớp.
6. **Trả về**: top-k xấp xỉ trong $O(\log n)$, không phải $O(n)$.
7. **Chi phí**: thường recall từ 95 đến 99 phần trăm. Mili giây tại 10 triệu vector.

## Choose an index
type: command-table
from: phases/04-computer-vision/20-image-retrieval-metric/docs/en.md, phases/01-math-foundations/14-norms-and-distances/docs/en.md, phases/02-ml-fundamentals/06-knn-and-distances/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `IndexFlatIP` | Tích trong chính xác. Cosine trên các vector đơn vị. Khoảng 100k vector |
| `IndexFlatL2` | L2 chính xác, không huấn luyện. Tối đa khoảng 1M vector |
| `IndexIVFFlat` | K ô, tìm kiếm vài ô gần nhất. Cần huấn luyện. Khoảng 10M |
| `IndexIVFPQ` | IVF cộng lượng tử hóa tích. 100M trở lên |
| `IndexHNSW` | Chỉ mục đồ thị. Nhanh nhất cho nhiều truy vấn. Chỉ mục lớn |
| LSH | Các phép chiếu băm ngẫu nhiên. Phát hiện gần trùng lặp |
| KD-tree, ball tree | Chính xác. Chỉ chiều thấp và trung bình |

## Size and compression
type: concepts
from: phases/11-llm-engineering/04-embeddings/docs/en.md, phases/05-nlp-foundations-to-advanced/22-embedding-models-deep-dive/docs/en.md

- **float32, 1536 chiều**: 6,144 byte mỗi vector. 61 GB cho 10 triệu.
- **3,072 chiều**: 12 KB mỗi vector ở độ chính xác đầy đủ.
- **Nhị phân**: 192 byte mỗi vector, nhỏ hơn 32x. Mất recall từ 5 đến 10 phần trăm.
- **Chấm điểm lại**: lượt nhị phân đầu tiên, rồi độ chính xác đầy đủ trên top 1000.
- **Matryoshka 256 trong 1536**: lưu trữ ít hơn 6x, mất khoảng 3 đến 5 phần trăm.
- **Cắt an toàn**: 1,536 xuống 256 thường an toàn. 1,536 xuống 64 thì không.

## Defaults in the code
type: defaults
from: phases/11-llm-engineering/04-embeddings/code/embeddings.py, phases/05-nlp-foundations-to-advanced/22-embedding-models-deep-dive/code/main.py, phases/05-nlp-foundations-to-advanced/04-glove-fasttext-subword/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `chunk_size` | 200 | Số từ mỗi chunk, `chunk_text` |
| `overlap` | 50 | Các từ dùng chung bởi hai chunk |
| `top_k` | 5 | Các kết quả mỗi lần tìm kiếm |
| `metric` | `"cosine"` | Cũng có dot, euclidean, hamming |
| RRF `k` | 60 | `rrf_fuse` |
| Số chiều `hash_embed` | 256 | Bộ embedding minh họa hash trick |
| `n_min` | 3 | Các n-gram FastText, `n_max` 6 |
| `x_max` | 100 | Trọng số GloVe, `alpha` 0.75 |

## Troubleshooting
type: troubleshooting
from: phases/05-nlp-foundations-to-advanced/22-embedding-models-deep-dive/docs/en.md, phases/05-nlp-foundations-to-advanced/22-embedding-models-deep-dive/code/main.py, phases/04-computer-vision/20-image-retrieval-metric/docs/en.md, phases/11-llm-engineering/04-embeddings/docs/en.md, phases/05-nlp-foundations-to-advanced/03-word-embeddings-word2vec/docs/en.md, phases/05-nlp-foundations-to-advanced/04-glove-fasttext-subword/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Recall bge thấp 3 đến 5 điểm | Không có tiền tố truy vấn | Thêm tiền tố từ model card vào đầu |
| Các vector bị cắt ngắn xếp hạng kém | Không chuẩn hóa lại sau khi cắt | Chia cho chuẩn một lần nữa |
| Recall giảm sau khi cắt ngắn | Cắt quá nhiều, hoặc không có huấn luyện Matryoshka | Xác thực trên tập đánh giá của bạn |
| Các láng giềng gần nhất thay đổi | Các quy ước cosine và L2 bị trộn | Khớp thước đo huấn luyện |
| Truy vấn và tài liệu không khớp | Mô hình bất đối xứng | Kiểm tra model card |
| `cosine: dim mismatch` | Các vector có kích thước khác nhau | Một mô hình và một số chiều cho cả hai |
| Các tài liệu dài không khớp gì | Một vector lấy trung bình mọi chủ đề | Chia chunk từ 256 đến 512 token, chồng lấp 50 |
| Từ chưa thấy không có vector | Word2Vec và GloVe không có dự phòng | Dùng các n-gram FastText |

## Abbreviations
type: glossary
from: phases/01-math-foundations/14-norms-and-distances/docs/en.md, phases/11-llm-engineering/04-embeddings/docs/en.md, phases/05-nlp-foundations-to-advanced/22-embedding-models-deep-dive/docs/en.md, phases/05-nlp-foundations-to-advanced/03-word-embeddings-word2vec/docs/en.md

- **ANN**: Láng giềng gần nhất xấp xỉ. Mất độ chính xác ít, tăng tốc độ lớn.
- **HNSW**: Thế giới nhỏ có thể điều hướng phân cấp. Chỉ mục đồ thị nhiều lớp.
- **IVF**: Chỉ mục tệp đảo ngược. Chỉ tìm kiếm một vài cụm.
- **PQ**: Lượng tử hóa tích. Tìm kiếm trong không gian nén.
- **LSH**: Băm nhạy cảm vị trí. Các phép chiếu băm ngẫu nhiên.
- **MTEB**: Benchmark embedding văn bản quy mô lớn. 56 tác vụ khi ra mắt, 100+ trong v2.
- **BEIR**: 18 tác vụ truy xuất zero-shot.
- **OOV**: Ngoài từ vựng. Một từ không được thấy trong huấn luyện.

## Questions
type: qa
from: phases/11-llm-engineering/04-embeddings/docs/en.md, phases/01-math-foundations/14-norms-and-distances/docs/en.md, phases/19-capstone-projects/65-hybrid-retrieval-bm25-dense/docs/en.md, phases/05-nlp-foundations-to-advanced/14-information-retrieval-search/docs/en.md, phases/04-computer-vision/20-image-retrieval-metric/docs/en.md

- **Cosine hay tích vô hướng?** Trên các vector được chuẩn hóa L2, lựa chọn không quan trọng.
- **Tại sao ANN?** Vét cạn tại 1M nhân 1536 là 1.5 tỷ phép nhân-cộng mỗi truy vấn.
- **Tại sao rerank?** Một cross-encoder đọc truy vấn và tài liệu cùng nhau. Nó chậm hơn nhưng chính xác hơn.
- **Tại sao RRF, không phải tổng điểm?** BM25 không bị chặn. Cosine trong -1 đến 1. Các thứ hạng so sánh được.
- **Con số nào cho một retriever RAG?** Recall@k. Không có đoạn đúng, không có câu trả lời.

## Tips
type: tips
from: phases/05-nlp-foundations-to-advanced/22-embedding-models-deep-dive/docs/en.md, phases/04-computer-vision/20-image-retrieval-metric/docs/en.md, phases/05-nlp-foundations-to-advanced/14-information-retrieval-search/docs/en.md, phases/11-llm-engineering/04-embeddings/docs/en.md

- Luôn đặt `normalize_embeddings=True`.
- Benchmark trên các truy vấn của chính bạn. Thứ hạng bảng xếp hạng là chưa đủ.
- Chỉ đổi một mô hình nếu nó thắng trên miền của bạn hơn 3 điểm.
- Báo cáo recall@1, @5 và @10 cạnh nhau.
- Đo độ trễ p99. Các điểm MTEB che giấu nó.
- Với một truy vấn thất bại, diff các bảng xếp hạng sparse và dense.
