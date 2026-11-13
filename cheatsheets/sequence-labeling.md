---
id: sequence-labeling
title: NER, POS Tagging and Coreference
code: NP
subtitle: Các thẻ BIO, các bộ gán thẻ CRF và HMM, Viterbi, các phân tích phụ thuộc, cụm đồng tham chiếu và liên kết thực thể đến một KB.
hue: 160
sources: phases/05-nlp-foundations-to-advanced/06-named-entity-recognition, phases/05-nlp-foundations-to-advanced/07-pos-tagging-parsing, phases/05-nlp-foundations-to-advanced/24-coreference-resolution, phases/05-nlp-foundations-to-advanced/25-entity-linking
source_hash: 7dc1ba47e8b7fdac
---

## Extraction pipeline
type: architecture
from: phases/05-nlp-foundations-to-advanced/24-coreference-resolution/docs/en.md, phases/05-nlp-foundations-to-advanced/25-entity-linking/docs/en.md, phases/05-nlp-foundations-to-advanced/06-named-entity-recognition/docs/en.md

```arch
node | text | 1,1 | Document | | client
node | ner | 2,1 | NER | BIO token labels to spans | model
node | coref | 3,1 | Coref | mention clusters | model
node | cand | 3,2 | Candidate generation | alias index, 10-30 per mention | store
node | dis | 2,2 | Disambiguation | prior + context or embeddings | process
node | kb | 1,2 | KB id per entity | or NIL | store
edge | text | ner | tokens
edge | ner | coref | mentions
edge | coref | cand | each mention
edge | cand | dis | candidates
edge | dis | kb | top-1
```

## Core ideas
type: concepts
from: phases/05-nlp-foundations-to-advanced/06-named-entity-recognition/docs/en.md, phases/05-nlp-foundations-to-advanced/07-pos-tagging-parsing/docs/en.md, phases/05-nlp-foundations-to-advanced/24-coreference-resolution/docs/en.md, phases/05-nlp-foundations-to-advanced/25-entity-linking/docs/en.md

- **BIO**: `B-X` bắt đầu, `I-X` tiếp tục, `O` ở ngoài. `New B-GPE`, `York I-GPE`.
- **BILOU**: thêm `L-X` (cuối) và `U-X` (đơn vị) để có các ranh giới sạch hơn.
- **HMM**: $P = \prod_i P(t_i \mid t_{i-1}) \, P(w_i \mid t_i)$. Chuyển tiếp nhân phát xạ.
- **CRF**: phân biệt. Trộn các đặc trưng hình dạng từ, chữ hoa thường và lân cận. Áp đặt các chuỗi thẻ hợp lệ.
- **Viterbi**: quy hoạch động cho chuỗi thẻ tốt nhất trên lưới thẻ.
- **Phân tích phụ thuộc**: mỗi từ có một head và một nhãn quan hệ.
- **Các kiểu mention**: thực thể có tên, danh từ, đại từ, đồng vị.
- **Prior + ngữ cảnh**: `P(entity | mention) × context-similarity(entity, text)`.

## Rule-based pronoun resolver
type: flow
from: phases/05-nlp-foundations-to-advanced/24-coreference-resolution/docs/en.md, phases/05-nlp-foundations-to-advanced/24-coreference-resolution/code/main.py

1. **extract_mentions**: các đoạn viết hoa, đại từ bằng tra cứu, các cụm xác định "the X".
2. **resolve**: với mỗi đại từ, lấy các mention có tên và danh từ trước đó.
3. **agreement_score**: +1 cho khớp số. Xung đột giới tính tốn 2.
4. **recency_score**: các ứng viên gần hơn đạt điểm cao hơn.
5. **resolve**: liên kết ứng viên với tổng cao nhất.
6. **clusters**: union-find trên các liên kết cho một cụm mỗi thực thể.

## Tasks in code
type: task-table
span: 2
from: phases/05-nlp-foundations-to-advanced/06-named-entity-recognition/code/main.py, phases/05-nlp-foundations-to-advanced/07-pos-tagging-parsing/code/main.py, phases/05-nlp-foundations-to-advanced/25-entity-linking/code/main.py

| Tác vụ | Mã |
|---|---|
| Các đoạn thành nhãn BIO | `spans_to_bio(tokens, spans)` |
| Các nhãn BIO trở lại các đoạn | `bio_to_spans(tokens, labels)` |
| Hình dạng viết hoa | `word_shape(word)` |
| Baseline gazetteer | `rule_based_ner(tokens)` |
| Baseline thẻ thường gặp nhất | `predict_mft(tokens, word_best, default_tag)` |
| Huấn luyện HMM bigram | `train_hmm(examples, alpha=0.01)` |
| Giải mã các thẻ | `viterbi(tokens, transitions, emissions, tags, vocab, alpha=0.01)` |
| Liên kết một mention | `disambiguate(mention, context, use_prior=True)` |

## CRF and transformer NER
type: annotated-code
lang: python
from: phases/05-nlp-foundations-to-advanced/06-named-entity-recognition/docs/en.md

```python
crf = sklearn_crfsuite.CRF(algorithm="lbfgs",
    c1=0.1, c2=0.1,                   # L1 and L2 regularization
    max_iterations=100,
    all_possible_transitions=True)    # learns I-ORG after O is unlikely
X_train = [to_features(s) for s in sentences_tokenized]
crf.fit(X_train, bio_labels_train)    # ~84 F1 on CoNLL-2003
ner = pipeline("ner", model="dslim/bert-base-NER",
               aggregation_strategy="simple")  # merges B-X, I-X into spans
print(ner("Apple sued Google over its iPhone in the US."))
```

## spaCy: tags, parse, entities, clusters
type: annotated-code
lang: python
from: phases/05-nlp-foundations-to-advanced/07-pos-tagging-parsing/docs/en.md, phases/05-nlp-foundations-to-advanced/06-named-entity-recognition/docs/en.md, phases/05-nlp-foundations-to-advanced/24-coreference-resolution/docs/en.md

```python
nlp = spacy.load("en_core_web_sm")
doc = nlp("The cats were running at 3pm.")
for token in doc:
    print(token.tag_, token.pos_, token.dep_, token.head.text)  # Penn, UD, relation
for ent in doc.ents:
    print(f"{ent.text:20s} {ent.label_}")   # iPhone comes out ORG in sm
nlp = spacy.load("en_coreference_web_trf")   # experimental model
doc = nlp("<text>")                          # rerun with the coref model
for cluster in doc._.coref_clusters:
    print(cluster, "->", [m.text for m in cluster])
```

## Numbers to expect
type: defaults
from: phases/05-nlp-foundations-to-advanced/07-pos-tagging-parsing/docs/en.md, phases/05-nlp-foundations-to-advanced/24-coreference-resolution/docs/en.md, phases/05-nlp-foundations-to-advanced/25-entity-linking/docs/en.md, phases/05-nlp-foundations-to-advanced/06-named-entity-recognition/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Thẻ thường gặp nhất trên Brown | ~85% | Sàn cho bất kỳ bộ gán thẻ nào |
| HMM bigram trên Brown | ~93% | Mức tăng đến từ các chuyển tiếp |
| CRF với các đặc trưng | ~97% | BiLSTM-CRF hoặc transformer ~98%+ |
| Đồng thuận người chú thích, PTB | 97% | Qua 98% có khả năng là overfitting |
| Các bộ thẻ | 36 | PTB có 36 thẻ. UD có 17 |
| Coref SOTA, CoNLL-2012 | ~83 F1 | Trung bình của MUC, B³, CEAF |
| Các ứng viên mỗi mention | 10-30 | Từ chỉ mục alias |
| Độ trễ NER cổ điển | 50ms | Dưới nó, NER cổ điển thắng |

## Troubleshooting
type: troubleshooting
from: phases/05-nlp-foundations-to-advanced/06-named-entity-recognition/docs/en.md, phases/05-nlp-foundations-to-advanced/24-coreference-resolution/docs/en.md, phases/05-nlp-foundations-to-advanced/25-entity-linking/docs/en.md, phases/05-nlp-foundations-to-advanced/07-pos-tagging-parsing/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Mô hình CoNLL thất bại trên các hợp đồng | Dịch chuyển miền | Fine-tune trên miền của bạn |
| ORG và FACILITY chồng lấp | BIO không thể lồng các đoạn | NER dựa trên đoạn hoặc nhiều lượt |
| Thực thể dài bị tách thành hai | Các nhãn cấp token | `aggregation_strategy` hoặc hậu xử lý |
| F1 trông quá cao | F1 cấp token | F1 cấp thực thể với `seqeval` |
| Mọi mention có cụm riêng | Bùng nổ singleton | Kiểm tra MUC, B³ và CEAF cùng nhau |
| Coref giảm trên các tài liệu dài | Mất ~15 F1 trên 2,000 token | Cửa sổ trượt cộng gộp |
| Chọn sai thực thể nổi tiếng | Độ chệch độ phổ biến | Fine-tune miền, kiểm tra NIL |
| Recall EL giảm | NER cắt đoạn ngắn | Sửa các ranh giới mention ở thượng nguồn |

## Use X when
type: qa
from: phases/05-nlp-foundations-to-advanced/06-named-entity-recognition/docs/en.md, phases/05-nlp-foundations-to-advanced/07-pos-tagging-parsing/docs/en.md, phases/05-nlp-foundations-to-advanced/24-coreference-resolution/docs/en.md, phases/05-nlp-foundations-to-advanced/25-entity-linking/docs/en.md

- **NER cổ điển hay một LLM?** Cổ điển dưới 50ms, tại 98%+ F1, hoặc tại chỗ. Nếu không bắt đầu với một baseline LLM zero-shot.
- **PTB hay UD?** PTB cho các pipeline cũ chỉ tiếng Anh. UD cho công việc đa ngôn ngữ.
- **Bộ phân tích nào?** spaCy cho hầu hết production, stanza cho đa ngôn ngữ, trankit cho độ chính xác UD hàng đầu.
- **Phương pháp EL nào?** BLINK hoặc REL cho Wikipedia tiếng Anh. Prior khớp chính xác cho độ trễ thấp nhất.
- **Coref LLM?** Chỉ các trường hợp dễ. Nó gộp quá mức và bỏ các mention trong các tài liệu dài.

## Abbreviations
type: glossary
from: phases/05-nlp-foundations-to-advanced/06-named-entity-recognition/docs/en.md, phases/05-nlp-foundations-to-advanced/07-pos-tagging-parsing/docs/en.md, phases/05-nlp-foundations-to-advanced/24-coreference-resolution/docs/en.md, phases/05-nlp-foundations-to-advanced/25-entity-linking/docs/en.md

- **NER**: nhận dạng thực thể có tên. Gán nhãn các đoạn token bằng các kiểu.
- **CRF**: Conditional Random Field. Mô hình hóa các chuyển tiếp nhãn.
- **PTB / UD**: các bộ thẻ Penn Treebank và Universal Dependencies.
- **EL**: liên kết thực thể. Ánh xạ một mention đến một mục KB.
- **NIL**: không có mục KB khớp mention.
- **CoNLL F1**: trung bình của MUC, B³ và CEAF-φ4 F1.
- **Cataphora**: đại từ đến trước đối tượng quy chiếu của nó.

## Tips
type: tips
from: phases/05-nlp-foundations-to-advanced/25-entity-linking/docs/en.md, phases/05-nlp-foundations-to-advanced/24-coreference-resolution/docs/en.md, phases/05-nlp-foundations-to-advanced/07-pos-tagging-parsing/docs/en.md

- Báo cáo recall mention và độ chính xác phân giải nhập nhằng. 99% trên recall 80% là một pipeline 80%.
- Gộp các cụm coref vào các thực thể NER. Xuất một id KB mỗi thực thể, không phải mỗi mention.
- Ràng buộc liên kết thực thể LLM đến các id KB hợp lệ.
- Kiểm thử nhập nhằng danh từ-động từ (`saw`, `book`, `can`) trên 20 đầu ra được lấy mẫu.
