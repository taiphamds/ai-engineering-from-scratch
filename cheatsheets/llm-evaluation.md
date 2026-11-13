---
id: llm-evaluation
title: Evaluating LLMs
code: EL
subtitle: Đặc tả các tác vụ, chấm điểm chúng, đánh giá bằng một thang đánh giá, hiệu chuẩn, xếp hạng với các khoảng và kiểm thử ngữ cảnh dài.
hue: 80
sources: phases/10-llms-from-scratch/10-evaluation, phases/11-llm-engineering/10-evaluation, phases/05-nlp-foundations-to-advanced/27-llm-evaluation-frameworks, phases/05-nlp-foundations-to-advanced/28-long-context-evaluation, phases/19-capstone-projects/27-eval-harness-fixture-tasks, phases/19-capstone-projects/41-eval-pipeline, phases/19-capstone-projects/49-lm-eval-harness, phases/19-capstone-projects/70-task-spec-format, phases/19-capstone-projects/71-classical-metrics, phases/19-capstone-projects/72-code-exec-metric, phases/19-capstone-projects/73-perplexity-calibration, phases/19-capstone-projects/74-leaderboard-aggregation, phases/19-capstone-projects/75-end-to-end-eval-runner
source_hash: f41ffc5fe2795abd
---

## End-to-end eval runner
type: architecture
from: phases/19-capstone-projects/75-end-to-end-eval-runner/docs/en.md, phases/19-capstone-projects/75-end-to-end-eval-runner/code/main.py, phases/19-capstone-projects/72-code-exec-metric/code/main.py

```arch
node | tasks | 1,1 | tasks.jsonl | validate_file
node | adapter | 2,1 | ModelAdapter | generate(prompt, task)
node | post | 3,1 | post_process | one rule per task
node | metric | 4,1 | score | metric_name dispatch
node | calib | 1,2 | CalibrationReport | ece, brier
node | board | 2,2 | aggregate | JSON + markdown
node | runs | 3,2 | EvalRun | one per model, task
node | exec | 4,2 | run_candidate | subprocess, 3 s
edge | tasks | adapter | render
edge | adapter | post | text
edge | post | metric |
edge | post | exec | code_exec
edge | metric | runs | score
edge | exec | runs | score
edge | adapter | calib | confidence
edge | runs | board |
edge | calib | board | report
```

## Score one task
type: flow
from: phases/19-capstone-projects/75-end-to-end-eval-runner/docs/en.md, phases/19-capstone-projects/75-end-to-end-eval-runner/code/main.py, phases/19-capstone-projects/70-task-spec-format/docs/en.md

1. **Kết xuất**: các ví dụ few-shot, rồi prompt, với một dòng trống ở giữa.
2. **Adapter**: `generate(prompt, task)` trả về văn bản và độ tin cậy. Trình chạy đo thời gian nó.
3. **post_process**: áp dụng quy tắc duy nhất của tác vụ.
4. **Điều phối**: `score` cho các thước đo văn bản, `run_candidate` cho `code_exec`.
5. **EvalRun**: một bản ghi với điểm số và tên thước đo.
6. **Bộ đệm hiệu chuẩn**: nối thêm cặp (độ tin cậy, đúng).
7. **Đúng**: điểm 1 cho exact_match, accuracy, code_exec. Ít nhất 0.5 cho các thước đo chấm mức.

## Pick and run a metric
type: task-table
span: 2
from: phases/19-capstone-projects/70-task-spec-format/code/main.py, phases/19-capstone-projects/71-classical-metrics/code/main.py, phases/11-llm-engineering/10-evaluation/code/eval_framework.py, phases/10-llms-from-scratch/10-evaluation/docs/en.md, phases/05-nlp-foundations-to-advanced/28-long-context-evaluation/docs/en.md

| Tác vụ | Mã |
|---|---|
| Chấm điểm số học | `"exact_match"` với `"strip_whitespace"` |
| Chấm điểm nhiều lựa chọn | `"exact_match"` với `"extract_letter"` |
| Chấm điểm mã được sinh | `"code_exec"` với `"extract_code_block"` |
| Chấm điểm một bản tóm tắt | `"rouge_l"` hoặc `"bleu_4"` |
| Khoảng trên một tỷ lệ đạt | `wilson_confidence_interval(successes, total, z=1.96)` |
| Xếp hạng theo các lần thắng từng cặp | `ELOTracker(k=32, initial_rating=1500)` |
| Cài một cây kim | `build_haystack(filler_text, needle, depth_ratio, total_tokens)` |
| Chạy một benchmark công khai | `lm_eval --model hf --model_args pretrained=<model> --tasks mmlu` |

## Harness API
type: annotated-code
lang: python
from: phases/19-capstone-projects/70-task-spec-format/code/main.py, phases/19-capstone-projects/70-task-spec-format/docs/en.md, phases/19-capstone-projects/71-classical-metrics/code/main.py, phases/19-capstone-projects/72-code-exec-metric/code/main.py, phases/19-capstone-projects/73-perplexity-calibration/code/main.py, phases/19-capstone-projects/74-leaderboard-aggregation/code/main.py

```python
tasks, errors = validate_file("tasks.jsonl")     # do not run if errors
s = score("f1", prediction, targets)             # best F1 over the targets
s = score_code_exec(prediction, assertions)      # passed / total, 3 s limit
p = pass_at_k(n=10, c=3, k=5)                    # unbiased estimator
report = CalibrationReport.from_predictions(confidences, correct)
report.ece, report.brier, report.populated_bins  # bins=10 by default
ppl = perplexity(neg_log_probs, token_counts)    # exp(total nll / tokens)
rows = aggregate(runs, b=500, alpha=0.05)        # mean, bootstrap CI, win rate
print(render_markdown(rows))                     # table for a PR comment
```

## Post-process rules
type: command-table
from: phases/19-capstone-projects/70-task-spec-format/docs/en.md, phases/19-capstone-projects/70-task-spec-format/code/main.py

| Lệnh | Chức năng |
|---|---|
| `none` | Trả về chuỗi không thay đổi |
| `strip_whitespace` | Loại khoảng trắng đầu và cuối |
| `lower` | Chuyển chuỗi về chữ thường |
| `extract_letter` | Ký tự đầu tiên trong `[A-E]`. Cho MCQ |
| `extract_code_block` | Nội dung của block có hàng rào đầu tiên. Cho mã |
| `extract_first_line` | Dòng không rỗng đầu tiên. Cho các lớp tóm tắt |

## Key formulas
type: concepts
from: phases/10-llms-from-scratch/10-evaluation/docs/en.md, phases/19-capstone-projects/71-classical-metrics/docs/en.md, phases/19-capstone-projects/72-code-exec-metric/docs/en.md, phases/19-capstone-projects/73-perplexity-calibration/docs/en.md

- **Perplexity**: $\mathrm{PPL} = \exp\left(-\frac{1}{N} \sum_i \log P(\text{token}_i \mid \text{context})\right)$
- **F1 token**: $\frac{2 P R}{P + R}$. P và R là phần chồng lấp token trên dự đoán và mục tiêu.
- **BLEU-4**: hình phạt ngắn gọn nhân trung bình hình học của $p_1$ đến $p_4$.
- **Hình phạt ngắn gọn**: 1 nếu $c \ge r$, nếu không $\exp(1 - r / c)$.
- **ROUGE-L**: LCS trên độ dài tham chiếu và trên độ dài ứng viên, rồi F1.
- **pass@k**: $1 - \binom{n - c}{k} / \binom{n}{k}$ cho $c$ lần đạt trong $n$ mẫu.
- **ECE**: độ tin cậy trừ độ chính xác theo bin, có trọng số theo kích thước bin, cộng tổng.
- **Brier**: $\mathrm{mean}((p_i - y_i)^2)$. Phạt độ phân tán mà ECE bỏ sót.

## Sample size and confidence
type: command-table
from: phases/11-llm-engineering/10-evaluation/docs/en.md

| Các trường hợp kiểm thử ở 90% | Độ rộng CI 95% |
|---|---|
| 50 | 19 điểm. Không thể phát hiện hồi quy 5% |
| 100 | 12 điểm. Vừa đủ |
| 200 | 9 điểm. Có |
| 500 | 5 điểm. Tự tin |
| 1000 | 3 điểm. Chính xác |

## Defaults in the code
type: defaults
from: phases/19-capstone-projects/72-code-exec-metric/code/main.py, phases/19-capstone-projects/70-task-spec-format/code/main.py, phases/19-capstone-projects/73-perplexity-calibration/code/main.py, phases/19-capstone-projects/73-perplexity-calibration/docs/en.md, phases/19-capstone-projects/74-leaderboard-aggregation/code/main.py, phases/19-capstone-projects/75-end-to-end-eval-runner/code/main.py, phases/10-llms-from-scratch/10-evaluation/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `DEFAULT_TIMEOUT_S` | 3.0 | Mỗi tác vụ. `MAX_TIMEOUT_S` là 30.0 |
| `OUTPUT_CAP_BYTES` | 256 * 1024 | Khi đó kết quả là "output overflow" |
| `FEW_SHOT_MAX` | 8 | Các ví dụ few-shot mỗi tác vụ |
| ECE `bins` | 10 | 15 là quy ước so sánh |
| Bootstrap `b` | 500 | Các hàm trợ giúp cấp thấp dùng 1000 |
| `alpha` | 0.05 | Khoảng phân vị 95% |
| `max_workers` | 8 | Thread pool trong `run_eval` |
| ELO `k` | 32 | Điểm bắt đầu 1500 |

## Troubleshooting
type: troubleshooting
from: phases/19-capstone-projects/73-perplexity-calibration/docs/en.md, phases/19-capstone-projects/41-eval-pipeline/docs/en.md, phases/05-nlp-foundations-to-advanced/27-llm-evaluation-frameworks/docs/en.md, phases/05-nlp-foundations-to-advanced/28-long-context-evaluation/docs/en.md, phases/19-capstone-projects/74-leaderboard-aggregation/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Perplexity dưới 1 | Adapter trả về log p, không phải -log p | Đổi dấu. Hàm từ chối nó |
| Perplexity quá tốt | Padding được tính trong mẫu số | Chỉ đếm các token không phải pad |
| Các điểm giám khảo bị mất | JSON lỗi cho NaN, trung bình loại nó | Bắt nó thành một thất bại tường minh |
| Giám khảo chấm mô hình của chính nó cao | Tự đánh giá thêm 10-20% | Đánh giá bằng một họ mô hình khác |
| Giám khảo từng cặp chọn đầu tiên | Thiên lệch vị trí | Ngẫu nhiên hóa thứ tự và chạy cả hai |
| Trung bình 0.85, người dùng phàn nàn | Trung bình che giấu 5% các thất bại thảm họa | Kiểm tra phân vị dưới cùng |
| Đạt NIAH, thất bại với tài liệu thật | NIAH chỉ kiểm thử truy xuất | Thêm RULER hoặc một kiểm thử multi-hop |
| Một tác vụ chi phối trung bình | Điểm trong [0, 100] | Trả về các tỷ phần trong [0, 1] |

## Abbreviations
type: glossary
from: phases/05-nlp-foundations-to-advanced/27-llm-evaluation-frameworks/docs/en.md, phases/19-capstone-projects/73-perplexity-calibration/docs/en.md, phases/10-llms-from-scratch/10-evaluation/docs/en.md, phases/05-nlp-foundations-to-advanced/28-long-context-evaluation/docs/en.md

- **EM**: Khớp chính xác. 1 hoặc 0 mỗi tác vụ sau chuẩn hóa.
- **ECE**: Sai số hiệu chuẩn kỳ vọng. Khoảng cách giữa độ tin cậy và độ chính xác.
- **MMLU**: Hiểu ngôn ngữ đa tác vụ quy mô lớn. 15,908 câu hỏi, 57 môn.
- **HumanEval**: 164 bài toán hoàn thành hàm Python.
- **SWE-bench**: 2,294 issue GitHub từ 12 repo Python.
- **NIAH**: Kim trong đống cỏ khô. Cài một sự thật vào nội dung lấp đầy, hỏi về nó.
- **MRCR**: Phân giải đồng tham chiếu nhiều vòng. 8, 24 hoặc 100 cây kim.
- **RAGAS**: Đánh giá sinh tăng cường truy xuất. Bốn thước đo RAG.

## Questions
type: qa
from: phases/11-llm-engineering/10-evaluation/docs/en.md, phases/19-capstone-projects/27-eval-harness-fixture-tasks/docs/en.md, phases/19-capstone-projects/74-leaderboard-aggregation/docs/en.md, phases/05-nlp-foundations-to-advanced/27-llm-evaluation-frameworks/docs/en.md, phases/05-nlp-foundations-to-advanced/28-long-context-evaluation/docs/en.md

- **Bao nhiêu trường hợp kiểm thử?** Ít nhất 200 cho một quyết định triển khai. 500 trở lên cho các hệ thống sát nhau.
- **Tại sao báo cáo cả pass@1?** pass@k che giấu một mô hình đúng một lần trong hai mươi lần thử.
- **Khi nào một khác biệt là thật?** Khi khoảng bootstrap của chênh lệch ghép cặp loại trừ giá trị không.
- **Khi nào tôi có thể tin một giám khảo?** Spearman rho so với các nhãn con người từ 0.7 trở lên.
- **Ngữ cảnh thực dài bao nhiêu?** Hiệu dụng cho suy luận thường là 25-50% cửa sổ được quảng cáo.

## Tips
type: tips
from: phases/11-llm-engineering/10-evaluation/docs/en.md, phases/05-nlp-foundations-to-advanced/27-llm-evaluation-frameworks/docs/en.md, phases/19-capstone-projects/49-lm-eval-harness/docs/en.md, phases/05-nlp-foundations-to-advanced/28-long-context-evaluation/docs/en.md

- Neo từng điểm trong thang đánh giá vào hành vi quan sát được. Phương sai giám khảo giảm 30-40%.
- Đóng băng mô hình giám khảo và phiên bản của nó.
- Ghim các tệp tác vụ bằng hàm băm trong bảng xếp hạng.
- Diff các dự đoán, không chỉ điểm số. Dùng `--include-per-example`.
- Giữ các trường hợp đánh giá tách khỏi các ví dụ prompt và huấn luyện.
- Kiểm thử các độ sâu kim 0, 0.25, 0.5, 0.75 và 1.0.
