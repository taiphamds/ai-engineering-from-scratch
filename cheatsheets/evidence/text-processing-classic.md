# Evidence: cheatsheets/text-processing-classic.md

Abbreviations: T01 = phases/05-nlp-foundations-to-advanced/01-text-processing, T02 = phases/05-nlp-foundations-to-advanced/02-bag-of-words-tfidf, T05 = phases/05-nlp-foundations-to-advanced/05-sentiment-analysis, T15 = phases/05-nlp-foundations-to-advanced/15-topic-modeling. d = docs/en.md, c = code/main.py.

## Classic text pipeline (flow, 7 steps)
1. Tokenize, dấu câu như các token độc lập: T01/d:24, 49
2. Stem để có tốc độ, lemmatize khi ý nghĩa quan trọng, cần POS: T01/d:30, 250
3. Xác định phạm vi phủ định với NOT_ cho đến dấu câu: T05/d:130
4. Bag of words, các hàng là tài liệu, các cột là từ vựng: T02/d:22, 76
5. TF-IDF giảm tỷ lệ các từ có ở khắp nơi: T02/d:24, các hàng L2 và cosine như tích vô hướng: T02/d:142
6. Naive Bayes cho baseline, hồi quy logistic cho production: T05/d:233
7. Precision và recall mỗi lớp, macro-F1, ma trận nhầm lẫn: T05/d:164-167

## Tasks in code (task-table, 8)
- preprocess(text, pos_tagger=demo_pos_tagger): T01/c:48, 73
- stem_step_1a(word): T01/c:11
- lemmatize(word, pos), bảng với dự phòng: T01/c:37-45
- bag_of_words, build_vocab: T02/c:12, 21
- l2_normalize(tfidf(bow)): T02/c:76
- apply_negation(tokens): T05/d:137
- train_nb(docs_by_class, vocab, alpha=1.0): T05/d:64
- collapsed_gibbs_lda(docs, n_topics=3, n_iters=300, seed=42): T15/c:99

## NLTK: tokens, stems, lemmas (annotated-code, 8 lines)
- nltk.download punkt_tab, wordnet, averaged_perceptron_tagger_eng: T01/d:145-147
- word_tokenize, các dạng rút gọn và Unicode: T01/d:154, 173
- PorterStemmer().stem, tất cả năm phase: T01/d:155, 173
- pos_tag, Penn Treebank: T01/d:157, 173
- WordNetLemmatizer, lemmatize với nltk_pos_to_wordnet: T01/d:156, 170
- Ánh xạ V thành v, J thành a, R thành r, nếu không n: T01/d:160-167

## Sentiment baseline in scikit-learn (annotated-code, 10 lines)
- Pipeline với TfidfVectorizer(ngram_range=(1, 2), min_df=2, sublinear_tf=True, stop_words=None): T05/d:195-196
- LogisticRegression(C=1.0, max_iter=1000): T05/d:197
- pipe.fit, pipe.score: T05/d:199-200
- stop_words=None giữ các phủ định, các bigram cho not_good, sublinear_tf giảm chấn, 75% đến 85% trên SST-2: T05/d:203

## Vectorizer knobs (command-table, 8)
- CountVectorizer: T02/d:163
- TfidfVectorizer thêm IDF và L2: T02/d:163
- ngram_range=(1, 2): T02/d:169
- min_df=2: T02/d:170
- max_df=0.95: T02/d:171
- stop_words="english", không cho cảm xúc: T02/d:172
- sublinear_tf=True, 1 + log(tf): T02/d:173
- get_feature_names_out(): T02/d:155

## Topic models (annotated-code, 10 lines)
- CountVectorizer(max_features, stop_words="english", min_df=2, max_df=0.9): T15/d:57-62
- LDA yêu cầu các số đếm thô: T15/d:82
- X = cv.fit_transform(documents): T15/d:63
- LatentDirichletAllocation(n_components, random_state=42, max_iter=50, learning_method="online"): T15/d:64-69
- doc_topic = lda.fit_transform(X), các hàng cộng thành 1: T15/d:30, 70
- BERTopic(embedding_model=..., min_topic_size=15), mặc định thư viện 10: T15/d:89-91, 103
- topics, probs = topic_model.fit_transform(documents): T15/d:95
- get_topic_info, Topic -1 bucket ngoại lệ: T15/d:96, 103

## Formulas (concepts, 8)
- công thức TF-IDF: T02/d:26-31
- IDF được làm trơn log((n+1)/(d+1)) + 1, IDF 1 cho các từ trong mọi tài liệu: T02/d:98, 101
- Các hàng L2, nếu không các tài liệu dài chi phối: T02/d:142
- Naive Bayes log prior cộng log các xác suất từ, tối đa: T05/d:82-90
- Laplace (counts + alpha) / (total + alpha * |V|): T05/d:75-77, 93
- Hồi quy logistic sigmoid(X @ w + b) >= 0.5: T05/d:101-102, 121
- Macro-F1 trung bình F1 mỗi lớp: T05/d:165
- c_v NPMI, cosine, cao hơn tốt hơn: T15/d:109

## Defaults (defaults, 8)
- NB alpha 1.0 mặc định giảng dạy, 0.01 phổ biến: T05/d:93
- LR l2 0.01, bắt đầu và tinh chỉnh: T05/d:105, 124
- epochs 500, lr 0.05: T05/d:105
- C 1.0, max_iter=1000: T05/d:197
- min_topic_size mặc định thư viện 10, 50 hoặc 100 trên 10,000 tài liệu: T15/d:103
- Gibbs alpha 0.1, beta 0.01, phải dương: T15/c:13, 16-17
- n_iters 200, demo 300: T15/c:13, 99
- Số chủ đề max(5, round(sqrt(n_docs))), chặn 200 dưới 40,000: T15/d:156

## Troubleshooting (troubleshooting, 8)
- Huấn luyện / suy luận không khớp, đưa tiền xử lý vào trong package mô hình: T01/d:211
- Drift khả năng tái tạo, ghim các phiên bản, đóng băng 20 câu: T01/d:209
- ponies thành poni từ quy tắc ies, bước 1b sửa nó: T01/d:80
- watched không trong bảng, dự phòng chỉ ing, sử dụng WordNet hoặc spaCy: T01/d:122
- Các phủ định bị stopword loại bỏ, stop_words=None cộng các bigram: T02/d:172, T05/d:203
- Micro-F1 trên mất cân bằng, macro-F1, AUPRC trên 95-5: T05/d:170, 172
- LDA các chủ đề rác từ các stopword và từ thường gặp: T15/d:158, min_df và max_df: T15/d:82
- -1 cụm ngoại lệ: T15/d:158, min_topic_size: T15/d:103, đọc định tính: T15/d:111

## Use X when (qa, 6)
- Stem cho lập chỉ mục tìm kiếm, lemmatize cho văn bản người dùng đọc: T01/d:30
- NLTK giảng dạy và hoán đổi, spaCy tốc độ production: T01/d:201-202
- TF-IDF cho spam, log, ít dữ liệu, khả năng giải thích: T02/d:177-180
- Transformer cho mỉa mai, chuyển dịch cảm xúc, các khía cạnh, các ngôn ngữ ít tài nguyên: T05/d:207-210
- LDA các tài liệu dài với các hỗn hợp, BERTopic văn bản ngắn: T15/d:117-118
- Không GPU, LDA hoặc NMF: T15/d:119

## Tips (tips, 3)
- Giữ thưa, 100k tài liệu dày đặc không vừa: T02/d:163
- Lấy 5 dự đoán sai mỗi lớp: T05/d:168
- Sinh lại baseline trên pipeline của bạn: T05/d:216
