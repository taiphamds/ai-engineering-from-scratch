---
id: word-embeddings
title: Word2Vec, GloVe and FastText
code: WG
subtitle: Đếm từ, gán trọng số bằng TF-IDF, huấn luyện vector dense và tách từ hiếm thành subword. Python từ các bài học.
hue: 25
sources: phases/05-nlp-foundations-to-advanced/02-bag-of-words-tfidf, phases/05-nlp-foundations-to-advanced/03-word-embeddings-word2vec, phases/05-nlp-foundations-to-advanced/04-glove-fasttext-subword
source_hash: 0383ae27ed824c5a
---

## Skip-gram with negative sampling
type: architecture
from: phases/05-nlp-foundations-to-advanced/03-word-embeddings-word2vec/docs/en.md

```arch
node | in | 1,1 | one-hot(center) | vocab size | client
node | w | 2,1 | W | center table, kept | store
node | h | 3,1 | hidden | d-dim, no nonlinearity | process
node | wp | 2,2 | W' | context table | store
node | out | 4,1 | sigmoid scores | 1 positive, k negatives | model
edge | in | w |
edge | w | h | lookup
edge | h | out | dot product
edge | wp | out | u_pos, u_negs
```

## One training step: train_pair
type: flow
from: phases/05-nlp-foundations-to-advanced/03-word-embeddings-word2vec/code/main.py, phases/05-nlp-foundations-to-advanced/03-word-embeddings-word2vec/docs/en.md

1. **Cặp**: `skipgram_pairs` phát mọi cặp (trung tâm, ngữ cảnh) bên trong `window`.
2. **Mẫu âm**: rút `k_neg` id ngẫu nhiên. Bỏ id trung tâm và ngữ cảnh.
3. **Điểm**: `sigmoid(v_c @ u_pos)` nên gần 1. `sigmoid(u_negs @ v_c)` gần 0.
4. **Sai số**: `pos_err` là điểm dương trừ 1.0. `neg_errs` là các điểm âm.
5. **Cập nhật W'**: trừ `lr` nhân sai số nhân `v_c` cho mỗi hàng ngữ cảnh.
6. **Cập nhật W**: trừ `lr * grad_center` khỏi hàng trung tâm.

## Tasks in code
type: task-table
span: 2
from: phases/05-nlp-foundations-to-advanced/02-bag-of-words-tfidf/code/main.py, phases/05-nlp-foundations-to-advanced/03-word-embeddings-word2vec/docs/en.md, phases/05-nlp-foundations-to-advanced/04-glove-fasttext-subword/docs/en.md

| Tác vụ | Mã |
|---|---|
| Ma trận đếm | `bag_of_words(docs, vocab)` |
| Hàng TF-IDF độ dài đơn vị | `l2_normalize(tfidf(bow))` |
| Huấn luyện skip-gram từ đầu | `train(docs, dim=16, window=2, k_neg=5, epochs=100, lr=0.05, seed=0)` |
| Truy vấn tương tự | `analogy(vocab, W, "man", "king", "woman")` |
| Số đếm đồng xuất hiện | `build_cooccurrence(docs, window=5)` |
| Huấn luyện GloVe | `glove_train(vocab, pair_counts, dim=16, epochs=100, lr=0.05, x_max=100, alpha=0.75, seed=0)` |
| n-gram FastText | `char_ngrams(word, n_min=3, n_max=6)` |
| Học và áp dụng BPE | `apply_bpe("lowest", learn_bpe(corpus, k_merges=10))` |

## Libraries in production
type: annotated-code
lang: python
from: phases/05-nlp-foundations-to-advanced/02-bag-of-words-tfidf/docs/en.md, phases/05-nlp-foundations-to-advanced/03-word-embeddings-word2vec/docs/en.md, phases/05-nlp-foundations-to-advanced/04-glove-fasttext-subword/docs/en.md

```python
tfidf = TfidfVectorizer().fit_transform(docs)  # IDF weights plus L2 norm
model = Word2Vec(sentences, vector_size=100, window=5,
                 min_count=1, sg=1, negative=5, workers=4, epochs=30)
model.wv.most_similar("cat", topn=3)           # nearest neighbours
fasttext.util.download_model("en", if_exists="ignore")
ft = fasttext.load_model("cc.en.300.bin")
ft.get_word_vector("zoomerapproved")           # OOV word still gets a vector
tok = AutoTokenizer.from_pretrained("gpt2")
tok.tokenize("unbelievably tokenized")         # Ġ marks a word boundary
```

## Formulas
type: concepts
from: phases/05-nlp-foundations-to-advanced/02-bag-of-words-tfidf/docs/en.md, phases/05-nlp-foundations-to-advanced/04-glove-fasttext-subword/docs/en.md

- **TF-IDF**: $\frac{\mathrm{count}(w \text{ in } d)}{|d|} \cdot \log\frac{N}{\mathrm{df}(w)}$
- **IDF làm trơn**: $\log\frac{n+1}{d+1} + 1$. Từ có trong mọi tài liệu giữ IDF 1.
- **Cosine**: tích vô hướng của các hàng đã chuẩn hóa L2. 1 là đồng nhất, 0 là trực giao.
- **Fit GloVe**: $v_i \cdot v_j + b_i + b_j \approx \log X_{ij}$
- **Trọng số GloVe**: $f(x) = (x / x_{max})^{\alpha}$ dưới `x_max`, ngược lại 1.0.
- **Đầu ra GloVe**: `W + W_tilde`. Tổng thắng một bảng riêng lẻ.
- **Vector FastText**: tổng các vector của n-gram ký tự của từ.
- **Từ vựng BPE**: `k + 256` token sau `k` lần gộp.

## Vectorizer knobs
type: command-table
from: phases/05-nlp-foundations-to-advanced/02-bag-of-words-tfidf/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `ngram_range=(1, 2)` | Thêm bigram. Thường giúp phân loại |
| `min_df=2` | Bỏ từ trong ít hơn 2 tài liệu |
| `max_df=0.95` | Bỏ từ trong hơn 95% tài liệu |
| `stop_words="english"` | Danh sách stopword tích hợp. Không dành cho cảm xúc |
| `sublinear_tf=True` | Dùng `1 + log(tf)` cho thuật ngữ lặp lại |
| `get_feature_names_out` | Liệt kê các cột từ vựng |

## Defaults and numbers
type: defaults
from: phases/05-nlp-foundations-to-advanced/03-word-embeddings-word2vec/docs/en.md, phases/05-nlp-foundations-to-advanced/04-glove-fasttext-subword/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `vector_size` của gensim | 100 | Vector dense thường là 100-300 |
| `window` của gensim | 5 | Mã từ đầu dùng 2 |
| `negative`, `k_neg` | 5 | Mẫu âm cho mỗi cặp dương |
| `sg` | 1 | Skip-gram. Tốt hơn cho từ hiếm |
| Độ lệch chuẩn khởi tạo | 0.1 | `rng.normal(0, 0.1, size=(vocab_size, dim))` |
| `x_max` của GloVe | 100 | Cặp tại hoặc trên nó nhận trọng số 1.0 |
| `alpha` của GloVe | 0.75 | Giảm trọng số cặp thường xuyên |
| Độ dài n-gram FastText | 3 đến 6 | Ký tự, với dấu `<` và `>` |

## Troubleshooting
type: troubleshooting
from: phases/05-nlp-foundations-to-advanced/02-bag-of-words-tfidf/docs/en.md, phases/05-nlp-foundations-to-advanced/03-word-embeddings-word2vec/docs/en.md, phases/05-nlp-foundations-to-advanced/04-glove-fasttext-subword/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| "không tốt" và "xuất sắc" trông giống nhau | BoW bỏ thứ tự từ | Thêm bigram hoặc dùng embedding |
| `Zoomer-approved` không có vector | OOV trong BoW và Word2Vec | Dùng FastText hoặc BPE |
| `bank` có một vector cho hai nghĩa | Embedding tĩnh | Dùng embedding theo ngữ cảnh |
| Tài liệu dài chi phối độ tương đồng | Các hàng chưa chuẩn hóa | Áp dụng `l2_normalize` |
| Mất tín hiệu phủ định | Loại bỏ stopword | Giữ stopword cho cảm xúc |
| Norm dưới 0.01 hoặc trên 100 | Lỗi huấn luyện | Gắn cờ mô hình |
| Đầu ra production sai âm thầm | Tokenizer và mô hình không khớp | Dùng tokenizer đi kèm mô hình |
| Ma trận dense 100k tài liệu không vừa | Chuyển sang dense quá sớm | Giữ sparse |

## Abbreviations
type: glossary
from: phases/05-nlp-foundations-to-advanced/02-bag-of-words-tfidf/docs/en.md, phases/05-nlp-foundations-to-advanced/03-word-embeddings-word2vec/docs/en.md, phases/05-nlp-foundations-to-advanced/04-glove-fasttext-subword/docs/en.md

- **BoW**: Túi Từ. Số đếm từ trong từ vựng. Thứ tự bị mất.
- **TF / DF**: tần suất thuật ngữ trong tài liệu, và số lượng tài liệu có từ đó.
- **IDF**: tần suất tài liệu nghịch đảo. Giảm trọng số từ xuất hiện khắp nơi.
- **CBOW**: Túi Từ Liên tục. Dự đoán trung tâm từ ngữ cảnh của nó.
- **Skip-gram**: dự đoán ngữ cảnh từ trung tâm. Mặc định.
- **GloVe**: Vector Toàn cục. Phân tích nhân tử ma trận đồng xuất hiện.
- **OOV**: Ngoài từ vựng. Word2Vec và GloVe thất bại với nó.
- **BPE**: Mã hóa Cặp Byte. Gộp cặp liền kề thường xuyên nhất, lặp lại.

## Questions
type: qa
from: phases/05-nlp-foundations-to-advanced/02-bag-of-words-tfidf/docs/en.md, phases/05-nlp-foundations-to-advanced/03-word-embeddings-word2vec/docs/en.md, phases/05-nlp-foundations-to-advanced/04-glove-fasttext-subword/docs/en.md

- **Khi nào TF-IDF vẫn thắng?** Spam, chủ đề, log, ít dữ liệu, độ trễ chặt chẽ, đầu ra giải thích được.
- **Tại sao lấy mẫu âm?** Softmax trên 100k từ quá chậm. Một tác vụ nhị phân thay thế nó.
- **Tại sao phép tương tự hoạt động?** `(king - man)` chứa một hướng "hoàng gia". Thêm nó vào `woman`.
- **GloVe hay FastText?** FastText cho lỗi chính tả, từ mới và hình thái học phong phú.
- **Huấn luyện tokenizer cho fine-tuning?** Không. Dùng tokenizer của mô hình tiền huấn luyện.

## Tips
type: tips
from: phases/05-nlp-foundations-to-advanced/02-bag-of-words-tfidf/docs/en.md, phases/05-nlp-foundations-to-advanced/03-word-embeddings-word2vec/docs/en.md, phases/05-nlp-foundations-to-advanced/04-glove-fasttext-subword/docs/en.md

- Dưới 500 ví dụ có nhãn, bắt đầu với baseline TF-IDF.
- Dưới khoảng 50k nhãn, thử embedding có trọng số TF-IDF.
- Đừng đánh giá embedding chỉ bằng độ chính xác tương tự. Thêm kiểm thử downstream.
- Tải vector tiền huấn luyện. Bạn hầu như không bao giờ tự huấn luyện Word2Vec.
- Tokenizer GPT, BERT và T5 học 30k-100k lần gộp.
