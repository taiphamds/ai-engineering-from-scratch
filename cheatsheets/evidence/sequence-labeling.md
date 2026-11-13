# Evidence: cheatsheets/sequence-labeling.md

Abbreviations: N06 = phases/05-nlp-foundations-to-advanced/06-named-entity-recognition, N07 = phases/05-nlp-foundations-to-advanced/07-pos-tagging-parsing, N24 = phases/05-nlp-foundations-to-advanced/24-coreference-resolution, N25 = phases/05-nlp-foundations-to-advanced/25-entity-linking. d = docs/en.md, c = code/main.py.

## Extraction pipeline (architecture, 6 nodes, 5 edges)
- Thứ tự NER, coref, EL trên mỗi mention, một id KB mỗi thực thể: N25/d:141, N24/d:122
- NER với các nhãn token BIO thành các đoạn: N06/d:20, 37
- Coref xuất các cụm mention: N24/d:27
- Sinh ứng viên từ một chỉ mục alias, 10-30 ứng viên: N25/d:22, 31
- Phân giải nhập nhằng bằng prior + ngữ cảnh hoặc các embedding: N25/d:35-36
- Dự đoán NIL: N25/d:122, 182

## Core ideas (concepts, 8)
- BIO và New B-GPE, York I-GPE: N06/d:20, 37, 310
- BILOU thêm L-X và U-X: N06/d:311
- HMM tích của chuyển tiếp và phát xạ: N07/d:84, 87
- CRF phân biệt, các đặc trưng tùy ý, các chuỗi hợp lệ: N06/d:43, 312
- Viterbi trên lưới thẻ: N07/d:87, 247
- Phân tích phụ thuộc, một head, quan hệ được gán nhãn: N07/d:31, 246
- Các kiểu mention thực thể có tên, danh từ, đại từ, đồng vị: N24/d:29-34
- P(entity | mention) × context-similarity(entity, text): N25/d:35

## Rule-based pronoun resolver (flow, 6 steps)
1. extract_mentions, các đoạn viết hoa, các đại từ, "the X": N24/d:77, N24/c:27
2. resolve, các ứng viên ne và danh từ trước đó cho mỗi đại từ: N24/c:89-94
3. agreement_score, +1 số, -2 khi xung đột giới tính: N24/c:71-81
4. recency_score, gần hơn thắng: N24/c:84-86, N24/d:80
5. tổng cao nhất liên kết tiền ngữ: N24/c:98, N24/d:82
6. các cụm với union-find: N24/c:103-120

## Tasks in code (task-table, 8)
- spans_to_bio(tokens, spans): N06/c:34
- bio_to_spans(tokens, labels): N06/c:43
- word_shape(word): N06/c:6
- rule_based_ner(tokens): N06/c:20
- predict_mft(tokens, word_best, default_tag): N07/c:27
- train_hmm(examples, alpha=0.01): N07/c:31
- viterbi(tokens, transitions, emissions, tags, vocab, alpha=0.01): N07/c:52
- disambiguate(mention, context, use_prior=True): N25/c:43

## CRF and transformer NER (annotated-code, 9 lines)
- sklearn_crfsuite.CRF(algorithm="lbfgs", c1=0.1, c2=0.1, max_iterations=100, all_possible_transitions=True): N06/d:176
- c1 và c2 là L1 và L2, I-ORG không hợp lệ sau O: N06/d:181
- X_train = [to_features(s) ...], crf.fit: N06/d:177-178
- ~84 F1 trên CoNLL-2003: N06/d:302
- pipeline("ner", model="dslim/bert-base-NER", aggregation_strategy="simple"): N06/d:235
- aggregation_strategy gộp B-X, I-X: N06/d:246
- print(ner(...)): N06/d:236

## spaCy: tags, parse, entities, clusters (annotated-code, 10 lines)
- spacy.load("en_core_web_sm"), nlp("The cats were running at 3pm."): N07/d:173-174
- token.tag_, token.pos_, token.dep_, token.head.text: N07/d:176, Penn, UD, quan hệ: N07/d:195
- doc.ents, ent.text, ent.label_: N06/d:217-218
- iPhone được gán nhãn ORG trong mô hình nhỏ: N06/d:228
- spacy.load("en_coreference_web_trf") thử nghiệm: N24/d:63
- vòng lặp doc._.coref_clusters: N24/d:65-66

## Numbers to expect (defaults, 8)
- MFT ~85% trên Brown, sàn: N07/d:77
- HMM bigram ~93%, mức tăng từ các chuyển tiếp: N07/d:153
- CRF ~97%, BiLSTM-CRF hoặc transformer ~98%+: N07/d:157
- Những người chú thích đồng thuận 97%, qua 98% overfitting: N07/d:159
- PTB 36 thẻ, UD 17: N07/d:22, 243
- Coref ~83 F1 trên CoNLL-2012, trung bình của MUC, B³, CEAF: N24/d:44
- 10-30 ứng viên mỗi mention: N25/d:31
- NER cổ điển thắng dưới 50ms: N06/d:263

## Troubleshooting (troubleshooting, 8)
- Dịch chuyển miền, fine-tune trên miền của bạn: N06/d:270
- Các thực thể lồng nhau, dựa trên đoạn hoặc nhiều lượt: N06/d:271
- Các thực thể dài bị tách, aggregation_strategy hoặc hậu xử lý: N06/d:272
- F1 cấp token phóng đại, F1 cấp thực thể với seqeval: N06/d:294, 314
- Bùng nổ singleton, kiểm tra cả ba chỉ số: N24/d:105
- Giảm ~15 F1 trên 2,000 token: N24/d:106, cửa sổ trượt + gộp: N24/d:108
- Độ chệch độ phổ biến: N25/d:124, fine-tuning miền: N25/d:165, NIL: N25/d:122
- Các lỗi ranh giới mention làm giảm recall EL: N25/d:123

## Use X when (qa, 5)
- Cổ điển dưới 50ms, 98%+ F1, tại chỗ: N06/d:263-266, LLM zero-shot trước: N06/d:257
- PTB tiếng Anh cũ, UD đa ngôn ngữ: N07/d:225
- spaCy, stanza, trankit: N07/d:226
- BLINK hoặc REL, prior khớp chính xác cho độ trễ thấp: N25/d:134, 138
- LLM coref chỉ các trường hợp dễ, gộp quá mức và các mention bị bỏ: N24/d:42, 97

## Abbreviations (glossary, 7)
- NER: N06/d:309
- CRF: N06/d:312
- PTB / UD: N07/d:22, 244-245
- EL: N25/d:20, 178
- NIL: N25/d:182
- CoNLL F1: N24/d:164
- Cataphora: N24/d:51, 162

## Tips (tips, 4)
- Báo cáo cả hai phép đo, 99% trên recall 80% là một pipeline 80%: N25/d:46
- Gộp các cụm coref vào các thực thể NER, một id KB mỗi thực thể: N24/d:122, N25/d:141
- Ràng buộc EL LLM đến các id KB hợp lệ: N25/d:165
- Nhập nhằng danh từ-động từ saw, book, can, lấy mẫu 20 đầu ra: N07/d:228
