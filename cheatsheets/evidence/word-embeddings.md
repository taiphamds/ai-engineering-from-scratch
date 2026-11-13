# Evidence: cheatsheets/word-embeddings.md

Abbreviations: P05 = phases/05-nlp-foundations-to-advanced. B = P05/02-bag-of-words-tfidf, W = P05/03-word-embeddings-word2vec, G = P05/04-glove-fasttext-subword. d = docs/en.md, c = code/main.py.

## Skip-gram with negative sampling (architecture, 5 nodes, 4 edges)
- đầu vào one-hot(center) trên từ vựng: W/d:29, 32
- Bảng trung tâm W, embedding bạn giữ: W/d:29, 32-34, 71
- hidden d chiều, không phi tuyến: W/d:29, 32
- Bảng ngữ cảnh W': W/d:32, 71
- điểm sigmoid cho 1 mẫu dương và k mẫu âm: W/d:37, 88, 100-101
- tích vô hướng W[center] · W'[context]: W/d:88

## One training step: train_pair (flow, 6 steps)
1. skipgram_pairs trên cửa sổ: W/c:22-29
2. k_neg mẫu âm, id trung tâm và ngữ cảnh bị bỏ: W/c:70-71
3. sigmoid(v_c @ u_pos) gần 1, sigmoid(u_negs @ v_c) gần 0: W/c:48-49, W/d:114
4. pos_err = sigmoid(...) - 1.0, neg_errs: W/c:48-49
5. các hàng W_prime được cập nhật bằng lr * err * v_c: W/c:52-54
6. W[c_idx] -= lr * grad_center: W/c:51, 55

## Tasks in code (task-table, 8 rows)
- bag_of_words(docs, vocab): B/c:21
- l2_normalize(tfidf(bow)): B/c:76
- train(docs, dim=16, window=2, k_neg=5, epochs=100, lr=0.05, seed=0): W/d:119
- analogy(vocab, W, "man", "king", "woman"): W/d:160-162, 168
- build_cooccurrence(docs, window=5): G/d:43
- glove_train(vocab, pair_counts, dim=16, epochs=100, lr=0.05, x_max=100, alpha=0.75, seed=0): G/d:60
- char_ngrams(word, n_min=3, n_max=6): G/d:89
- learn_bpe(corpus, k_merges=10), apply_bpe("lowest", merges): G/d:170-172

## Libraries in production (annotated-code, 9 lines)
- TfidfVectorizer fit_transform, gán trọng số IDF và chuẩn hóa L2: B/d:158-159, 163
- Word2Vec(sentences, vector_size=100, window=5, min_count=1, sg=1, negative=5, workers=4, epochs=30): W/d:186-195
- model.wv.most_similar("cat", topn=3): W/d:198
- fasttext.util.download_model("en", if_exists="ignore"), fasttext.load_model("cc.en.300.bin"): G/d:185-186
- ft.get_word_vector("zoomerapproved"): G/d:188
- AutoTokenizer.from_pretrained("gpt2"), tok.tokenize("unbelievably tokenized"): G/d:196-197
- Ġ đánh dấu ranh giới từ: G/d:204

## Formulas (concepts, 8 bullets)
- TF-IDF = count/|d| · log(N/df): B/d:26-31
- IDF làm trơn log((n+1)/(d+1)) + 1, từ có trong mọi tài liệu giữ IDF 1: B/c:40, B/d:98, 101
- cosine = tích vô hướng của vector đã chuẩn hóa L2, 1 đồng nhất, 0 trực giao: B/d:142, 260
- GloVe v_i · v_j + b_i + b_j ≈ log(X[i][j]): G/d:24
- trọng số (x/x_max)^alpha dưới x_max, ngược lại 1.0: G/d:70, 84
- tổng W + W_tilde thắng một bảng: G/d:81, 84
- vector FastText = tổng các vector n-gram: G/d:26, 103
- Từ vựng BPE gồm k + 256 token: G/d:28

## Vectorizer knobs (command-table, 6 rows)
- ngram_range=(1, 2): B/d:169
- min_df=2: B/d:170
- max_df=0.95: B/d:171
- stop_words="english", không dành cho cảm xúc: B/d:172
- sublinear_tf=True, 1 + log(tf): B/d:173
- get_feature_names_out: B/d:155, 242

## Tips (tips, 5 bullets)
- dưới 500 ví dụ có nhãn, baseline TF-IDF trước: B/d:234
- embedding có trọng số TF-IDF dưới khoảng 50k ví dụ có nhãn: B/d:195, 214
- chỉ độ chính xác tương tự là không đủ: W/d:243
- tải vector tiền huấn luyện: W/d:201, G/d:181
- 30k-100k lần gộp trong tokenizer GPT / BERT / T5: G/d:177

## Defaults and numbers (defaults, 8 rows)
- vector_size 100, điển hình 100-300: W/d:188, 256
- window gensim 5, window từ đầu 2: W/d:189, W/c:22
- negative 5, k_neg=5: W/d:192, W/c:58
- sg 1 skip-gram, tốt hơn trên từ hiếm: W/d:191, 27
- khởi tạo rng.normal(0, 0.1, size=(vocab_size, dim)): W/d:79
- x_max 100, trọng số 1.0 tại hoặc trên: G/d:60, 70
- alpha 0.75, giảm trọng số cặp thường xuyên: G/d:60, 84
- n-gram 3 đến 6 ký tự bao bằng < và >: G/d:90, 103

## Troubleshooting (troubleshooting, 8 rows)
- "không tốt chút nào" so với "xuất sắc", mù ngữ nghĩa: B/d:184-189; bigram: B/d:169
- Zoomer-approved OOV, embedding subword: B/d:191, W/d:220, G/d:16
- bank đa nghĩa, embedding theo ngữ cảnh: W/d:216-218
- tài liệu dài chi phối khi không chuẩn hóa: B/d:142
- stopword mang phủ định trong cảm xúc: B/d:172, 234
- norm dưới 0.01 hoặc trên 100 là lỗi huấn luyện: W/d:241
- tokenizer-mô hình không khớp, không bao giờ đổi: G/d:212, 235
- giữ sparse cho 100k tài liệu: B/d:163

## Abbreviations (glossary, 8 bullets)
- BoW đếm, bỏ thứ tự: B/d:22, 255
- TF và DF: B/d:256-257
- IDF giảm trọng số từ xuất hiện khắp nơi: B/d:258
- CBOW dự đoán trung tâm từ ngữ cảnh: W/d:25
- Skip-gram dự đoán ngữ cảnh, trở thành mặc định: W/d:24, 27
- GloVe Vector Toàn cục, phân tích nhân tử đồng xuất hiện: G/d:24, W/d:203
- OOV, Word2Vec/GloVe thất bại: G/d:253, W/d:261
- BPE gộp cặp liền kề thường xuyên nhất: G/d:28, 252

## Questions (qa, 5 bullets)
- TF-IDF thắng: spam, chủ đề, log, ít dữ liệu, độ trễ, khả năng giải thích: B/d:177-180
- softmax trên 100k từ quá tốn kém, tác vụ nhị phân: W/d:37
- king - man nắm bắt "hoàng gia": W/d:172
- FastText cho lỗi chính tả / từ mới / hình thái học phong phú: G/d:211
- không tokenizer tùy chỉnh khi fine-tune LLM tiền huấn luyện: G/d:237
