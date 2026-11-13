---
id: summarization-qa-nli
title: Summarization, QA, NLI and Multilingual NLP
code: SQ
subtitle: Tóm tắt, trả lời, kiểm tra kéo theo và chuyển giao xuyên ngôn ngữ. Các mô hình, chỉ số, mặc định và thất bại.
hue: 285
sources: phases/05-nlp-foundations-to-advanced/12-text-summarization, phases/05-nlp-foundations-to-advanced/13-question-answering, phases/05-nlp-foundations-to-advanced/18-multilingual-nlp, phases/05-nlp-foundations-to-advanced/21-nli-textual-entailment
source_hash: 452c3d3b36b29868
---

## Grounded QA with an NLI gate
type: architecture
from: phases/05-nlp-foundations-to-advanced/13-question-answering/docs/en.md, phases/05-nlp-foundations-to-advanced/21-nli-textual-entailment/docs/en.md

```arch
node | q | 1,1 | Question | | client
node | retr | 2,1 | Retriever | top-k passages | process
node | read | 3,1 | Reader | span or LLM answer | model
node | nli | 4,1 | NLI check | context entails answer? | model
node | corpus | 2,2 | Corpus | BM25, dense or hybrid | store
node | out | 4,2 | Answer | or "I don't know" | client
edge | q | retr |
edge | corpus | retr | search
edge | retr | read | passages
edge | read | nli | answer
edge | nli | out | entailment
```

## Tasks in code
type: task-table
span: 2
from: phases/05-nlp-foundations-to-advanced/12-text-summarization/docs/en.md, phases/05-nlp-foundations-to-advanced/13-question-answering/docs/en.md, phases/05-nlp-foundations-to-advanced/13-question-answering/code/main.py, phases/05-nlp-foundations-to-advanced/21-nli-textual-entailment/docs/en.md

| Tác vụ | Mã |
|---|---|
| Tóm tắt trích xuất | `textrank(text, top_k=3, damping=0.85, iterations=50, epsilon=1e-4)` |
| Tóm tắt trừu tượng | `pipeline("summarization", model="facebook/bart-large-cnn")` |
| Sinh bản tóm tắt | `summarizer(article, max_length=120, min_length=60, do_sample=False)` |
| ROUGE với stemming | `rouge_scorer.RougeScorer(["rouge1", "rouge2", "rougeL"], use_stemmer=True)` |
| QA trích xuất | `pipeline("question-answering", model="deepset/roberta-base-squad2")` |
| Cho phép một câu trả lời trống | truyền `handle_impossible_answer=True` vào lần gọi pipeline |
| Các chỉ số SQuAD | `exact_match(pred, gold)` và `token_f1(pred, gold)` |
| Các nhãn chủ đề zero-shot | `zs(text, candidate_labels=labels)` |

## SQuAD normalization
type: annotated-code
lang: python
from: phases/05-nlp-foundations-to-advanced/13-question-answering/code/main.py

```python
def normalize(text):
    text = text.lower()
    text = re.sub(r"\b(a|an|the)\b", " ", text)  # remove articles
    text = re.sub(r"[^\w\s]", " ", text)         # remove punctuation
    return " ".join(text.split())

exact_match("June 29th, 2007", "June 29, 2007")  # 0.0
token_f1("June 29th, 2007", "June 29, 2007")     # 0.67
token_f1("29 June 2007", "June 29, 2007")        # 1.00, EM is 0
refusal_from_score(top_retrieval_score, threshold=0.3)  # True means refuse
```

## TextRank, step by step
type: flow
from: phases/05-nlp-foundations-to-advanced/12-text-summarization/code/main.py, phases/05-nlp-foundations-to-advanced/12-text-summarization/docs/en.md

1. **Tách**: `sentence_split` cắt sau `.`, `!` hoặc `?`. Ít câu: trả về tất cả.
2. **Đồ thị**: `similarity` là độ chồng lấp từ trên log của cả hai độ dài.
3. **Lặp**: mỗi điểm là `1 - damping` cộng các điểm lân cận được giảm chấn.
4. **Dừng**: thay đổi dưới `epsilon`, hoặc `iterations` lượt.
5. **Đầu ra**: top `top_k` câu, theo thứ tự tài liệu.

## Metrics
type: concepts
from: phases/05-nlp-foundations-to-advanced/12-text-summarization/docs/en.md, phases/05-nlp-foundations-to-advanced/13-question-answering/docs/en.md, phases/05-nlp-foundations-to-advanced/13-question-answering/code/main.py

- **ROUGE-1, ROUGE-2**: độ chồng lấp unigram và bigram với tham chiếu.
- **ROUGE-L**: dãy con chung dài nhất. 40 là tốt. 50 là xuất sắc.
- **EM**: khớp chính xác sau chuẩn hóa. Nếu không điểm là 0.
- **Token F1**: $F_1 = \frac{2PR}{P + R}$ trên độ chồng lấp token. Nó cho điểm một phần.
- **BERTScore**: độ tương đồng embedding ngữ cảnh. Báo cáo nó cạnh ROUGE.
- **G-Eval**: giám khảo LLM với chain-of-thought. Khớp con người ~80% số lần.
- **F1 cấp thực thể**: các thực thể chỉ xuất hiện trong bản tóm tắt đáng nghi.
- **RAGAS**: độ trung thực, độ liên quan câu trả lời, precision ngữ cảnh, recall ngữ cảnh.

## Questions
type: qa
from: phases/05-nlp-foundations-to-advanced/12-text-summarization/docs/en.md, phases/05-nlp-foundations-to-advanced/13-question-answering/docs/en.md, phases/05-nlp-foundations-to-advanced/18-multilingual-nlp/docs/en.md, phases/05-nlp-foundations-to-advanced/21-nli-textual-entailment/docs/en.md

- **Trích xuất hay trừu tượng?** Trích xuất cho văn bản tin tức, y tế, pháp lý và tài chính. Trừu tượng cần một kiểm tra tính xác thực.
- **Phân loại zero-shot hoạt động thế nào?** Mỗi nhãn trở thành một giả thuyết. Chọn nhãn với mức kéo theo cao nhất.
- **Ngôn ngữ nguồn nào cho chuyển giao?** Thử một ngôn ngữ họ hàng gần có tài nguyên cao trước. Hindi cho các đích Indic.
- **Tại sao độ chính xác mỗi ngôn ngữ?** Tổng hợp che giấu đuôi dài.
- **RAGAS có cần các câu trả lời chuẩn không?** Không. Nó chấm bốn chiều không có tham chiếu.

## Tips
type: tips
from: phases/05-nlp-foundations-to-advanced/12-text-summarization/docs/en.md, phases/05-nlp-foundations-to-advanced/13-question-answering/docs/en.md, phases/05-nlp-foundations-to-advanced/21-nli-textual-entailment/docs/en.md

- Luôn sử dụng stemming trong ROUGE. Nếu không "running" và "run" không khớp.
- Báo cáo ROUGE-L, BERTScore và G-Eval. Hiệu chuẩn trên 50-100 bản tóm tắt được con người gán nhãn.
- Bảo mô hình chỉ sử dụng ngữ cảnh và nói "Tôi không biết."
- Luôn kiểm tra trường `score` của pipeline QA.
- Chạy một kiểm tra hợp lý 100 ví dụ được gán nhãn trước khi bạn đưa phân loại zero-shot vào sử dụng.
- Cho đầu vào vượt cửa sổ ngữ cảnh, sử dụng map-reduce chia chunk, không cắt ngắn.

## NLI and faithfulness
type: annotated-code
lang: python
from: phases/05-nlp-foundations-to-advanced/21-nli-textual-entailment/docs/en.md

```python
nli = pipeline("text-classification",
               model="facebook/bart-large-mnli",
               top_k=None)                       # return all three labels
result = nli({"text": premise, "text_pair": hypothesis})[0]
zs = pipeline("zero-shot-classification", model="facebook/bart-large-mnli")
result = zs(text, candidate_labels=labels)       # labels sorted by score

def is_faithful(answer, context, threshold=0.5):
    result = nli({"text": context, "text_pair": answer})[0]
    entail = next(s for s in result if s["label"] == "entailment")
    return entail["score"] > threshold           # context supports the claim
```

## Troubleshooting
type: troubleshooting
from: phases/05-nlp-foundations-to-advanced/12-text-summarization/docs/en.md, phases/05-nlp-foundations-to-advanced/13-question-answering/docs/en.md, phases/05-nlp-foundations-to-advanced/18-multilingual-nlp/docs/en.md, phases/05-nlp-foundations-to-advanced/21-nli-textual-entailment/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Bản tóm tắt nói "John Brown" | Hoán đổi thực thể trong đầu ra trừu tượng | Gắn cờ các thực thể không trong nguồn |
| "25,000" trở thành "25 triệu" | Drift số | Sử dụng trích xuất hoặc một gate tính xác thực |
| Đoạn được trả về cho một câu hỏi không thể trả lời | Điểm null bị bỏ qua mặc định | Đặt `handle_impossible_answer=True` |
| Reader trông tệ | Retriever bỏ lỡ đoạn văn | Đo recall truy xuất trong top-`k` |
| ~60% chỉ từ giả thuyết | "not", "never" làm rò rỉ nhãn | Baseline chỉ giả thuyết, ANLI |
| Giảm 20+ F1 trên các tiền đề dài | Mô hình NLI cấp câu | Sử dụng một mô hình được huấn luyện DocNLI |
| Zero-shot dao động 10+ điểm | Nhạy cảm template | Tinh chỉnh `hypothesis_template` |
| Đầu ra Hindi sai tinh vi | 3-5x token mỗi từ | Kiểm tra fertility, `byte_fallback=True` |

## Defaults and numbers
type: defaults
from: phases/05-nlp-foundations-to-advanced/12-text-summarization/docs/en.md, phases/05-nlp-foundations-to-advanced/13-question-answering/code/main.py, phases/05-nlp-foundations-to-advanced/18-multilingual-nlp/docs/en.md, phases/05-nlp-foundations-to-advanced/21-nli-textual-entailment/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| TextRank `damping` | 0.85 | Mặc định PageRank |
| TextRank `iterations` | 50 | Dừng sớm dưới `epsilon` 1e-4 |
| BART `max_length` | 120 | Với `min_length=60` |
| Từ chối `threshold` | 0.3 | Điểm truy xuất cao nhất dưới nó: từ chối |
| Ngưỡng `is_faithful` | 0.5 | Điểm kéo theo phải trên nó |
| Các ví dụ few-shot | 100-500 | Ngôn ngữ đích. 95-98% tiếng Anh |
| `learning_rate` | 2e-5 | Các mức cao hơn làm sụp đổ alignment |
| `num_train_epochs` | 5 | An toàn cho 100-500 ví dụ |

## Abbreviations
type: glossary
from: phases/05-nlp-foundations-to-advanced/12-text-summarization/docs/en.md, phases/05-nlp-foundations-to-advanced/13-question-answering/docs/en.md, phases/05-nlp-foundations-to-advanced/18-multilingual-nlp/docs/en.md, phases/05-nlp-foundations-to-advanced/21-nli-textual-entailment/docs/en.md

- **ROUGE**: Recall-Oriented Understudy for Gisting Evaluation. Độ chồng lấp N-gram và LCS.
- **SQuAD**: Stanford Question Answering Dataset. Các chỉ số EM và F1.
- **NLI**: Natural Language Inference. Kéo theo, mâu thuẫn hoặc trung lập.
- **RTE**: Recognizing Textual Entailment. Tên cũ hơn cho NLI.
- **MultiNLI**: 433k cặp trên 10 thể loại. Corpus huấn luyện NLI tiêu chuẩn.
- **ANLI**: Adversarial NLI. Con người viết các cặp để phá các mô hình.
- **XLM-R**: RoBERTa 100 ngôn ngữ trên CommonCrawl. Base 270M, Large 550M.
- **NLLB**: No Language Left Behind. 200 ngôn ngữ, 55 ít tài nguyên.

## Pick a model
type: command-table
from: phases/05-nlp-foundations-to-advanced/12-text-summarization/docs/en.md, phases/05-nlp-foundations-to-advanced/13-question-answering/docs/en.md, phases/05-nlp-foundations-to-advanced/18-multilingual-nlp/docs/en.md, phases/05-nlp-foundations-to-advanced/21-nli-textual-entailment/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `facebook/bart-large-cnn` | Tóm tắt tin tức 3 đến 5 câu, tiếng Anh |
| `google/pegasus-pubmed` | Các bản tóm tắt bài báo khoa học |
| `philschmid/bart-large-cnn-samsum` | Các bản tóm tắt hội thoại |
| `deepset/roberta-base-squad2` | Đoạn trả lời từ một đoạn văn được cho |
| `facebook/bart-large-mnli` | Phân loại zero-shot nhẹ |
| `cross-encoder/nli-deberta-v3-base` | NLI nhanh cho biên |
| `joeddav/xlm-roberta-large-xnli` | Phân loại zero-shot trong nhiều ngôn ngữ |
| `facebook/nllb-200-distilled-600M` | Dịch, 200 ngôn ngữ |
