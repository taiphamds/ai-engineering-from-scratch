---
id: text-processing-classic
title: Classic Text Processing and TF-IDF
code: CT
subtitle: Tokenize, stem, lemmatize, đếm, gán trọng số với TF-IDF, phân loại cảm xúc và tìm các chủ đề với LDA hoặc BERTopic.
hue: 30
sources: phases/05-nlp-foundations-to-advanced/01-text-processing, phases/05-nlp-foundations-to-advanced/02-bag-of-words-tfidf, phases/05-nlp-foundations-to-advanced/05-sentiment-analysis, phases/05-nlp-foundations-to-advanced/15-topic-modeling
source_hash: 8993666a55a0debd
---

## Classic text pipeline
type: flow
from: phases/05-nlp-foundations-to-advanced/01-text-processing/docs/en.md, phases/05-nlp-foundations-to-advanced/02-bag-of-words-tfidf/docs/en.md, phases/05-nlp-foundations-to-advanced/05-sentiment-analysis/docs/en.md

1. **Tokenize**: tách chuỗi thành các token từ. Giữ dấu câu như các token riêng.
2. **Stem hoặc lemmatize**: stem để có tốc độ. Lemmatize với một thẻ POS khi ý nghĩa quan trọng.
3. **Phạm vi phủ định**: thêm tiền tố `NOT_` vào các token sau một từ phủ định cho đến dấu câu.
4. **Đếm**: bag of words. Một hàng mỗi tài liệu, một cột mỗi từ trong từ vựng.
5. **Gán trọng số**: TF-IDF giảm tỷ lệ các từ phổ biến. Các hàng L2 làm cosine thành tích vô hướng.
6. **Phân loại**: Naive Bayes cho một baseline, hồi quy logistic cho production.
7. **Đánh giá**: precision và recall mỗi lớp, macro-F1, ma trận nhầm lẫn.

## Tasks in code
type: task-table
span: 2
from: phases/05-nlp-foundations-to-advanced/01-text-processing/code/main.py, phases/05-nlp-foundations-to-advanced/02-bag-of-words-tfidf/code/main.py, phases/05-nlp-foundations-to-advanced/05-sentiment-analysis/docs/en.md, phases/05-nlp-foundations-to-advanced/15-topic-modeling/code/main.py

| Tác vụ | Mã |
|---|---|
| Tokenize, stem và lemmatize | `preprocess(text, pos_tagger=demo_pos_tagger)` |
| Porter bước 1a | `stem_step_1a(word)` |
| Lemmatizer bảng với dự phòng | `lemmatize(word, pos)` |
| Ma trận số đếm | `bag_of_words(docs, build_vocab(docs))` |
| Các hàng TF-IDF trên mặt cầu đơn vị | `l2_normalize(tfidf(bow))` |
| Xác định phạm vi phủ định | `apply_negation(tokens)` |
| Baseline Naive Bayes | `train_nb(docs_by_class, vocab, alpha=1.0)` |
| LDA bằng collapsed Gibbs sampling | `collapsed_gibbs_lda(docs, n_topics=3, n_iters=300, seed=42)` |

## NLTK: tokens, stems, lemmas
type: annotated-code
lang: python
from: phases/05-nlp-foundations-to-advanced/01-text-processing/docs/en.md

```python
nltk.download("punkt_tab")
nltk.download("wordnet")
nltk.download("averaged_perceptron_tagger_eng")
tokens = word_tokenize(text)                      # contractions, Unicode
stems = [PorterStemmer().stem(t) for t in tokens] # all five phases
tagged = pos_tag(tokens)                          # Penn Treebank tags
lemmatizer = WordNetLemmatizer()
lemmas = [lemmatizer.lemmatize(t, nltk_pos_to_wordnet(tag)) for t, tag in tagged]  # V>v J>a R>r else n
```

## Sentiment baseline in scikit-learn
type: annotated-code
lang: python
from: phases/05-nlp-foundations-to-advanced/05-sentiment-analysis/docs/en.md

```python
pipe = Pipeline([
    ("tfidf", TfidfVectorizer(
        ngram_range=(1, 2),       # bigrams, so not_good is a feature
        min_df=2,
        sublinear_tf=True,        # dampens repeated words
        stop_words=None)),        # keeps negations
    ("clf", LogisticRegression(C=1.0, max_iter=1000)),
])
pipe.fit(X_train, y_train)
print(pipe.score(X_test, y_test))  # 75% to 85% on SST-2 with the 3 flags
```

## Vectorizer knobs
type: command-table
from: phases/05-nlp-foundations-to-advanced/02-bag-of-words-tfidf/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `CountVectorizer()` | Tokenization, từ vựng và BoW trong một lần gọi |
| `TfidfVectorizer()` | Thêm gán trọng số IDF và chuẩn hóa L2 |
| `ngram_range=(1, 2)` | Bao gồm các bigram. Thường tăng phân loại |
| `min_df=2` | Loại bỏ các từ trong ít hơn 2 tài liệu |
| `max_df=0.95` | Loại bỏ các từ trong hơn 95% tài liệu |
| `stop_words="english"` | Danh sách stopword tích hợp. Không cho cảm xúc |
| `sublinear_tf=True` | Sử dụng `1 + log(tf)` thay vì `tf` thô |
| `get_feature_names_out()` | Liệt kê từ vựng theo thứ tự cột |

## Topic models
type: annotated-code
lang: python
from: phases/05-nlp-foundations-to-advanced/15-topic-modeling/docs/en.md

```python
cv = CountVectorizer(max_features=max_features, stop_words="english",
                     min_df=2, max_df=0.9)   # LDA needs raw counts
X = cv.fit_transform(documents)
lda = LatentDirichletAllocation(n_components=n_topics, random_state=42,
                                max_iter=50, learning_method="online")
doc_topic = lda.fit_transform(X)           # (n_docs, n_topics), rows sum to 1
topic_model = BERTopic(
    embedding_model="sentence-transformers/all-MiniLM-L6-v2",
    min_topic_size=15)                     # library default is 10
topics, probs = topic_model.fit_transform(documents)
info = topic_model.get_topic_info()       # Topic -1 is the outlier bucket
```

## Formulas
type: concepts
from: phases/05-nlp-foundations-to-advanced/02-bag-of-words-tfidf/docs/en.md, phases/05-nlp-foundations-to-advanced/05-sentiment-analysis/docs/en.md, phases/05-nlp-foundations-to-advanced/15-topic-modeling/docs/en.md

- **TF-IDF**: $\frac{\mathrm{count}(w \text{ in } d)}{|d|} \cdot \log\frac{N}{\mathrm{df}(w)}$
- **IDF được làm trơn**: $\log\frac{n + 1}{d + 1} + 1$. Một từ trong mọi tài liệu giữ IDF 1.
- **Hàng L2**: chia mỗi hàng cho norm của nó. Các tài liệu dài dừng chi phối.
- **Naive Bayes**: log prior cộng tổng log $P(\text{word} \mid \text{class})$. Lấy giá trị tối đa.
- **Laplace**: $(\mathrm{count} + \alpha) / (\mathrm{total} + \alpha |V|)$. Không có xác suất bằng không.
- **Hồi quy logistic**: sigmoid của $Xw + b$. Dự đoán 1 tại 0.5 hoặc hơn.
- **Macro-F1**: trung bình F1 mỗi lớp, được gán trọng số bằng nhau.
- **c_v coherence**: NPMI của các cặp từ hàng đầu, được so sánh bằng cosine. Cao hơn tốt hơn.

## Defaults
type: defaults
from: phases/05-nlp-foundations-to-advanced/05-sentiment-analysis/docs/en.md, phases/05-nlp-foundations-to-advanced/15-topic-modeling/docs/en.md, phases/05-nlp-foundations-to-advanced/15-topic-modeling/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| NB `alpha` | 1.0 | Mặc định giảng dạy. 0.01 phổ biến trong thực tế |
| LR `l2` | 0.01 | Bắt đầu ở đây và tinh chỉnh. Các đặc trưng thưa overfit |
| LR `epochs`, `lr` | 500 | Learning rate 0.05 |
| LR `C` | 1.0 | Với `max_iter=1000` trong scikit-learn |
| BERTopic `min_topic_size` | 10 | Sử dụng 50 hoặc 100 trên 10,000 tài liệu |
| Gibbs `alpha`, `beta` | 0.1 | Beta là 0.01. Cả hai phải dương |
| Gibbs `n_iters` | 200 | Demo chạy 300 |
| Số chủ đề | `max(5, round(sqrt(n_docs)))` | Chặn về 200 dưới 40,000 tài liệu |

## Troubleshooting
type: troubleshooting
from: phases/05-nlp-foundations-to-advanced/01-text-processing/docs/en.md, phases/05-nlp-foundations-to-advanced/02-bag-of-words-tfidf/docs/en.md, phases/05-nlp-foundations-to-advanced/05-sentiment-analysis/docs/en.md, phases/05-nlp-foundations-to-advanced/15-topic-modeling/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Độ chính xác giảm sau triển khai | Tiền xử lý huấn luyện và suy luận khác nhau | Đưa một hàm tiền xử lý vào mô hình |
| Các token thay đổi sau một nâng cấp | Drift phiên bản thư viện | Ghim các phiên bản. Đóng băng 20 câu mẫu |
| `ponies` stem thành `poni` | Chỉ quy tắc `ies` bước 1a | Sử dụng Porter đầy đủ với bước 1b |
| `watched` giữ `watched` | Bảng lemma không có quy tắc `ed` | Sử dụng WordNet hoặc spaCy |
| "not good" được đọc là tích cực | Danh sách stopword loại bỏ các phủ định | `stop_words=None` cộng các bigram |
| Điểm cao, lớp thiểu số tệ | Micro-F1 hoặc độ chính xác trên mất cân bằng | Báo cáo macro-F1, AUPRC trên 95-5 |
| LDA các chủ đề rác | Các stopword và từ thường gặp | Đặt `min_df` và `max_df` |
| Nhiều tài liệu trong chủ đề -1 | Bucket ngoại lệ HDBSCAN | Kiểm tra `min_topic_size`, đọc các tài liệu -1 |

## Use X when
type: qa
from: phases/05-nlp-foundations-to-advanced/01-text-processing/docs/en.md, phases/05-nlp-foundations-to-advanced/02-bag-of-words-tfidf/docs/en.md, phases/05-nlp-foundations-to-advanced/05-sentiment-analysis/docs/en.md, phases/05-nlp-foundations-to-advanced/15-topic-modeling/docs/en.md

- **Stem hay lemmatize?** Stem cho lập chỉ mục tìm kiếm. Lemmatize cho văn bản người dùng đọc.
- **NLTK hay spaCy?** NLTK để dạy và hoán đổi các phần. spaCy cho tốc độ production.
- **TF-IDF hay embedding?** TF-IDF cho spam, log, ít dữ liệu và các mô hình có thể giải thích.
- **Khi nào một transformer?** Mỉa mai, các khía cạnh, chuyển dịch cảm xúc và các ngôn ngữ ít tài nguyên.
- **LDA hay BERTopic?** LDA cho các tài liệu dài với các hỗn hợp chủ đề. BERTopic cho văn bản ngắn.
- **Không GPU?** Sử dụng LDA hoặc NMF.

## Tips
type: tips
from: phases/05-nlp-foundations-to-advanced/02-bag-of-words-tfidf/docs/en.md, phases/05-nlp-foundations-to-advanced/05-sentiment-analysis/docs/en.md, phases/05-nlp-foundations-to-advanced/15-topic-modeling/docs/en.md

- Giữ thưa. TF-IDF dày đặc cho 100k tài liệu không vừa trong bộ nhớ.
- Đọc 5 dự đoán sai mỗi lớp trước khi bạn tin một chỉ số.
- Sinh lại baseline trên pipeline của riêng bạn, không phải con số của bài báo.
