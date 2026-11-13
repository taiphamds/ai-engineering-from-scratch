# Evidence: cheatsheets/llm-evaluation.md

Abbreviations: P10 = phases/10-llms-from-scratch/10-evaluation, P11 = phases/11-llm-engineering/10-evaluation, P05E = phases/05-nlp-foundations-to-advanced/27-llm-evaluation-frameworks, P05L = phases/05-nlp-foundations-to-advanced/28-long-context-evaluation, L27 = phases/19-capstone-projects/27-eval-harness-fixture-tasks, L41 = phases/19-capstone-projects/41-eval-pipeline, L49 = phases/19-capstone-projects/49-lm-eval-harness, L70 = phases/19-capstone-projects/70-task-spec-format, L71 = phases/19-capstone-projects/71-classical-metrics, L72 = phases/19-capstone-projects/72-code-exec-metric, L73 = phases/19-capstone-projects/73-perplexity-calibration, L74 = phases/19-capstone-projects/74-leaderboard-aggregation, L75 = phases/19-capstone-projects/75-end-to-end-eval-runner, d = docs/en.md, c = code/main.py.

## Architecture: End-to-end eval runner (8 nodes, 9 edges)
- tasks.jsonl, xác thực: L75/d:26, L70/c:192
- ModelAdapter generate(prompt, task): L75/d:50-53, L75/c:56-59
- post_process: L75/d:29, L70/c:241
- điều phối score, metric_name: L75/d:30-31, L71/c:146
- tiến trình con run_candidate, 3 giây: L75/d:32, L72/c:30, 151
- EvalRun theo (model, task): L75/d:33, L74/d:36
- CalibrationReport ece, brier: L75/d:35-36, L73/c:189-199
- aggregate, JSON + markdown: L75/d:37-39, L74/c:169, 241, 254
- cạnh độ tin cậy adapter: L75/d:35, L75/c:49-53

## Flow: Score one task (7 steps)
1. kết xuất few-shot rồi prompt, dòng trống: L75/d:75, L70/d:90-99
2. lần gọi adapter, đo thời gian, văn bản và độ tin cậy: L75/d:76, 58-59
3. post_process theo quy tắc tác vụ: L75/d:77, L70/d:63
4. điều phối, score hoặc run_candidate: L75/d:78, 30-32
5. bản ghi EvalRun: L75/d:79
6. (confidence, correct) vào bộ đệm hiệu chuẩn: L75/d:80, L75/c:171-172
7. correct = score >= 1.0 cho exact_match, accuracy, code_exec, >= 0.5 chấm mức: L75/d:82, L75/c:99-102

## Pick and run a metric (task-table, 8)
- số học exact_match, strip_whitespace: L70/c:25-35, L70/d:42
- mcq exact_match, extract_letter: L70/c:36, L70/d:53, 108
- code_exec, extract_code_block: L70/c:37, L70/d:109
- tóm tắt rouge_l hoặc bleu_4: L70/c:39
- wilson_confidence_interval(successes, total, z=1.96): P11/code/eval_framework.py:183
- ELOTracker(k=32, initial_rating=1500): P10/d:215-216
- build_haystack(filler_text, needle, depth_ratio, total_tokens): P05L/d:60
- lm_eval --model hf --model_args pretrained=... --tasks mmlu: P10/d:426

## Harness API (annotated-code, 9 lines)
- validate_file trả về validated, errors. Trình chạy từ chối khi có errors: L70/c:192-194, L70/d:86
- score(metric_name, prediction, targets), F1 tốt nhất trên các mục tiêu: L71/c:146, L71/d:65, 123
- score_code_exec(prediction, assertions, timeout_s=DEFAULT_TIMEOUT_S), passed / total: L72/c:246, L72/d:41
- pass_at_k(n, c, k), bộ ước lượng không chệch: L72/c:253, L72/d:80
- CalibrationReport.from_predictions(confidences, correct, bins=10), ece, brier, populated_bins: L73/c:189-199
- perplexity(neg_log_probs, token_counts), exp(total nll / tokens): L73/c:53, L73/d:29-32
- aggregate(runs, b=500, alpha=0.05): L74/c:169-173. Trung bình, CI, tỷ lệ thắng: L74/d:54
- render_markdown(rows), dán vào một PR: L74/c:241, L75/d:104

## Post-process rules (command-table, 6)
- none trả về chuỗi không thay đổi: L70/d:105, L70/c:26
- strip_whitespace: L70/d:106, L70/c:27
- lower: L70/d:107, L70/c:28
- extract_letter [A-E], cho MCQ: L70/d:108, L70/c:29
- extract_code_block, cho mã: L70/d:109, L70/c:30
- extract_first_line, cho các lớp tóm tắt: L70/d:110, L70/c:31

## Key formulas (concepts, 8)
- Perplexity: P10/d:71
- F1 token: L71/d:51, 59-61
- BLEU-4 trung bình hình học của p_1..p_4 với BP: L71/d:71, 85
- Hình phạt ngắn gọn: L71/d:82
- ROUGE-L recall và precision từ LCS, F1: L71/d:93
- công thức pass@k: L72/d:83
- ECE các khoảng cách có trọng số: L73/d:39-47
- Brier mean((p_i - y_i)^2), phạt độ phân tán: L73/d:56-58

## Sample size and confidence (command-table, 5)
- 50 trường hợp, 19 điểm, không thể phát hiện hồi quy 5%: P11/d:162
- 100 trường hợp, 12 điểm, vừa đủ: P11/d:163
- 200 trường hợp, 9 điểm, có: P11/d:164
- 500 trường hợp, 5 điểm, tự tin: P11/d:165
- 1000 trường hợp, 3 điểm, chính xác: P11/d:166

## Defaults in the code (defaults, 8)
- DEFAULT_TIMEOUT_S 3.0, MAX_TIMEOUT_S 30.0: L72/c:30-31
- OUTPUT_CAP_BYTES 256 * 1024, "output overflow": L72/c:32, L72/d:76
- FEW_SHOT_MAX 8: L70/c:42, L70/d:61
- ECE bins 10, 15 quy ước so sánh: L73/c:189, L73/d:50
- bootstrap b 500, các hàm trợ giúp 1000: L74/c:102, 171, L74/d:102
- alpha 0.05: L74/c:172, L74/d:102
- max_workers 8: L75/c:141, L75/d:67
- ELO k 32, ban đầu 1500: P10/d:216

## Troubleshooting (troubleshooting, 8)
- perplexity dưới 1, log p so với -log p: L73/d:35
- padding trong mẫu số: L41/d:47
- NaN JSON lỗi bị loại: P05E/d:37
- tự đánh giá thổi phồng 10-20%: P05E/d:173
- thiên lệch vị trí, ngẫu nhiên hóa và chạy cả hai: P05E/d:174
- trung bình 0.85 che giấu 5% thảm họa, phân vị dưới cùng: P05E/d:175
- chỉ NIAH, thêm RULER hoặc multi-hop: P05L/d:133
- điểm trong [0, 100] chi phối trung bình: L74/d:58

## Abbreviations (glossary, 8)
- EM 1.0 hoặc 0.0 mỗi tác vụ: L71/d:47, P05E/d:14
- ECE: L73/d:39
- MMLU 15,908 câu hỏi, 57 môn: P10/d:503
- HumanEval 164 bài toán: P10/d:504
- SWE-bench 2,294 issue, 12 repo: P10/d:505
- NIAH: P05L/d:26, 189
- MRCR 8, 24, 100 cây kim: P05L/d:32
- RAGAS bốn thước đo: P05E/d:20

## Questions (qa, 5)
- 200 trường hợp cho các quyết định, 500+ cho các hệ thống sát nhau: P11/d:168
- pass@k che giấu một lần trong hai mươi: L27/d:90-92
- khoảng bootstrap ghép cặp loại trừ giá trị không: L74/d:100
- Spearman rho 0.7: P05E/d:51
- hiệu dụng cho suy luận 25-50% mức quảng cáo: P05L/d:47

## Tips (tips, 6)
- thang đánh giá được neo giảm phương sai 30-40%: P11/d:104
- đóng băng mô hình giám khảo và phiên bản: P05E/d:38
- ghim các tệp tác vụ bằng hàm băm: L49/d:166
- diff các dự đoán, --include-per-example: L49/d:132, 167, L49/c:478
- giữ dữ liệu đánh giá tách khỏi prompt và huấn luyện: P11/d:199
- các độ sâu 0, 0.25, 0.5, 0.75, 1.0: P05L/d:134
