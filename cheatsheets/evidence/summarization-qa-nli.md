# Evidence: cheatsheets/summarization-qa-nli.md

Abbreviations: P05 = phases/05-nlp-foundations-to-advanced. S = P05/12-text-summarization, Q = P05/13-question-answering, M = P05/18-multilingual-nlp, N = P05/21-nli-textual-entailment. d = docs/en.md, c = code/main.py.

## Grounded QA with an NLI gate (architecture, 6 nodes, 5 edges)
- Câu hỏi: Q/d:28
- Retriever, top-k đoạn văn: Q/d:28
- Reader đoạn trích xuất hoặc LLM sinh: Q/d:26-30, 167
- Kiểm tra NLI, ngữ cảnh kéo theo câu trả lời, không kéo theo = bịa đặt: N/d:21, 92-101
- Corpus được tìm kiếm với BM25, dense hoặc lai: Q/d:145, 168
- Câu trả lời hoặc "Tôi không biết": Q/d:106, 121

## TextRank, step by step (flow, 5 steps)
1. sentence_split trên `.`, `!`, `?`, trả về tất cả khi n <= top_k: S/c:6-7, 22-24
2. similarity = overlap / (log(len1+1) + log(len2+1)): S/c:10-17
3. new_scores bắt đầu tại 1 - damping cộng các điểm lân cận có trọng số được giảm chấn: S/c:33-39
4. dừng dưới epsilon hoặc sau iterations: S/c:20, 33, 40-42
5. top_k theo điểm, sắp xếp lại theo thứ tự tài liệu: S/c:45-47

## Tasks in code (task-table, 8 rows)
- textrank(text, top_k=3, damping=0.85, iterations=50, epsilon=1e-4): S/d:58
- pipeline("summarization", model="facebook/bart-large-cnn"): S/d:95
- summarizer(article, max_length=120, min_length=60, do_sample=False): S/d:99
- rouge_scorer.RougeScorer(["rouge1", "rouge2", "rougeL"], use_stemmer=True): S/d:110
- pipeline("question-answering", model="deepset/roberta-base-squad2"): Q/d:43
- handle_impossible_answer=True được truyền vào lần gọi pipeline: Q/d:59
- exact_match(pred, gold), token_f1(pred, gold): Q/c:16, 20
- zs(text, candidate_labels=labels): N/d:84

## NLI and faithfulness (annotated-code, 10 lines)
- pipeline nli text-classification, facebook/bart-large-mnli, top_k=None trả về tất cả các nhãn: N/d:60-62
- nli({"text": premise, "text_pair": hypothesis})[0]: N/d:67
- pipeline zero-shot-classification: N/d:79
- lần gọi zs, các nhãn được sắp xếp theo điểm trong đầu ra: N/d:84-87
- thân is_faithful: N/d:95-98

## SQuAD normalization (annotated-code, 9 lines)
- thân normalize, các mạo từ và dấu câu được loại bỏ: Q/c:9-13
- exact_match("June 29th, 2007", "June 29, 2007") cho 0, token_f1 cho 0.67: các trường hợp tại Q/c:67, đầu ra của `python3 code/main.py`; Q/d:115
- "29 June 2007" cho EM 0, F1 1.00: trường hợp tại Q/c:68, đầu ra của `python3 code/main.py`
- refusal_from_score(top_retrieval_score, threshold=0.3): Q/c:34-35

## Metrics (concepts, 8 bullets)
- ROUGE-1, ROUGE-2 độ chồng lấp unigram và bigram: S/d:28
- ROUGE-L dãy con chung dài nhất, 40 tốt, 50 xuất sắc: S/d:28
- EM khớp nghiêm ngặt sau chuẩn hóa, nếu không 0: Q/d:115
- Token F1 điểm một phần, 2PR/(P+R): Q/d:115, Q/c:29-31
- BERTScore độ tương đồng embedding ngữ cảnh, được báo cáo cạnh ROUGE: S/d:121, 127
- G-Eval giám khảo LLM chain-of-thought, khớp ~80% với con người: S/d:124-125
- F1 cấp thực thể, các thực thể chỉ có trong bản tóm tắt đáng nghi: S/d:144
- RAGAS bốn chiều: Q/d:126-131

## Questions (qa, 5 bullets)
- Trích xuất an toàn hơn cho tin tức, y tế, pháp lý, tài chính. Trừu tượng cần kiểm tra tính xác thực: S/d:146
- Zero-shot qua NLI, nhãn làm giả thuyết, chọn kéo theo tối đa: N/d:47
- Ngôn ngữ nguồn: họ hàng gần tài nguyên cao trước, Hindi cho Indic: M/d:48-50
- Độ chính xác mỗi ngôn ngữ, tổng hợp che giấu đuôi dài: M/d:143
- RAGAS không tham chiếu, bốn chiều không có các tham chiếu chuẩn: Q/d:126, 133

## Tips (tips, 6 bullets)
- Luôn sử dụng stemming, "running" so với "run": S/d:115
- Báo cáo ROUGE-L, BERTScore, G-Eval, hiệu chuẩn trên 50-100 bản tóm tắt được con người gán nhãn: S/d:127
- Chỉ sử dụng ngữ cảnh, nói "Tôi không biết.": Q/d:106, 111
- Luôn kiểm tra trường score: Q/d:59
- Kiểm tra hợp lý 100 ví dụ được gán nhãn trước zero-shot: N/d:151
- Map-reduce chia chunk, không cắt ngắn: S/d:183

## Troubleshooting (troubleshooting, 8 rows)
- Hoán đổi thực thể "John Smith" / "John Brown", kiểm tra thực thể: S/d:135, 144
- Drift số "25,000" / "25 triệu", trích xuất hoặc kiểm tra tính xác thực: S/d:136, 146
- Pipeline trả về một đoạn khi null thắng, đặt handle_impossible_answer=True: Q/d:59
- Reader không thể sửa một đoạn văn bị thiếu, đo recall truy xuất: Q/d:122
- Chỉ giả thuyết ~60% từ "not", "nobody", "never", ANLI đối kháng: N/d:109-110, 42
- NLI một câu giảm 20+ F1 trên các tài liệu, sử dụng mô hình được huấn luyện DocNLI: N/d:111
- Dao động template 10+ điểm, hypothesis_template: N/d:90, 112
- Hindi 3-5x token, đầu ra sai tinh vi, kiểm tra fertility, byte_fallback=True: M/d:167, 171, 173

## Defaults and numbers (defaults, 8 rows)
- damping 0.85, mặc định PageRank: S/d:88, S/c:20
- iterations 50, epsilon 1e-4 dừng sớm: S/c:20, 40
- max_length 120 với min_length=60: S/d:99
- ngưỡng từ chối 0.3: Q/c:34, Q/d:178
- ngưỡng is_faithful 0.5: N/d:95, 98
- few-shot 100-500 ví dụ, 95-98% baseline tiếng Anh: M/d:28
- learning_rate 2e-5, cao hơn làm sụp đổ alignment: M/d:131, 139
- num_train_epochs 5 cho 100-500 ví dụ: M/d:130, 139

## Abbreviations (glossary, 8 bullets)
- tên đầy đủ ROUGE, độ chồng lấp n-gram / LCS: S/d:28, 198
- SQuAD Stanford Question Answering Dataset, EM + F1: Q/d:188
- NLI phân loại ba hướng: N/d:18, 164
- RTE tên cũ hơn cho NLI: N/d:165
- MultiNLI 433k cặp, 10 thể loại, corpus huấn luyện tiêu chuẩn: N/d:41
- ANLI đối kháng, con người viết các ví dụ để phá các mô hình: N/d:42
- XLM-R 100 ngôn ngữ, RoBERTa, CommonCrawl, Base 270M, Large 550M: M/d:35, 214
- NLLB No Language Left Behind, 200 ngôn ngữ, 55 ít tài nguyên: M/d:38, 215

## Pick a model (command-table, 8 rows)
- facebook/bart-large-cnn tin tức 3-5 câu tiếng Anh: S/d:154
- google/pegasus-pubmed các bài báo khoa học: S/d:155
- philschmid/bart-large-cnn-samsum hội thoại: S/d:157
- deepset/roberta-base-squad2 đoạn từ đoạn văn được cho: Q/d:143
- facebook/bart-large-mnli zero-shot nhẹ: N/d:123
- cross-encoder/nli-deberta-v3-base nhanh / biên: N/d:122
- joeddav/xlm-roberta-large-xnli phân loại zero-shot: M/d:155, 85
- facebook/nllb-200-distilled-600M dịch 200 ngôn ngữ: M/d:157
