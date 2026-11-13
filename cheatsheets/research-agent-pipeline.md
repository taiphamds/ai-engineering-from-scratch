---
id: research-agent-pipeline
title: Research Agent Pipeline from Scratch
code: RP
subtitle: Sinh các giả thuyết, truy xuất các bài báo, chạy các thí nghiệm trong sandbox, đánh giá các kết quả, và xuất bản một báo cáo có trích dẫn.
hue: 165
sources: phases/19-capstone-projects/05-autonomous-research-agent, phases/19-capstone-projects/50-hypothesis-generator, phases/19-capstone-projects/51-literature-retrieval, phases/19-capstone-projects/52-experiment-runner, phases/19-capstone-projects/53-result-evaluator, projects/research-report-agent
source_hash: e3bed71e0634229b
---

## The research loop
type: architecture
from: phases/19-capstone-projects/50-hypothesis-generator/docs/en.md, phases/19-capstone-projects/51-literature-retrieval/docs/en.md, phases/19-capstone-projects/52-experiment-runner/docs/en.md, phases/19-capstone-projects/53-result-evaluator/docs/en.md, phases/19-capstone-projects/05-autonomous-research-agent/docs/en.md

```arch
node | gen | 1,1 | HypothesisGenerator | lesson 50, ranked queue | model
node | ret | 2,1 | RetrievalClient | lesson 51, BM25 + citation graph | store
node | run | 3,1 | ExperimentRunner | lesson 52, subprocess limits | process
node | eval | 4,1 | Evaluator | lesson 53, paired t test | process
node | seed | 1,2 | Seed prompt | temperature ramp | client
node | tree | 2,2 | Tree search | novelty, quality, budget | process
node | write | 3,2 | LaTeX writer | vision critique | model
node | rev | 4,2 | Reviewer ensemble | 5 judges | model
edge | seed | gen |
edge | gen | ret | queue head
edge | ret | run | not settled
edge | run | eval | ExperimentResult
edge | eval | gen | verdict
edge | tree | write | best branch
edge | write | rev | draft
```

## Run it
type: command-table
span: 2
from: phases/19-capstone-projects/50-hypothesis-generator/code/main.py, phases/19-capstone-projects/51-literature-retrieval/code/main.py, phases/19-capstone-projects/52-experiment-runner/code/main.py, phases/19-capstone-projects/53-result-evaluator/code/main.py, phases/19-capstone-projects/05-autonomous-research-agent/code/main.py, phases/19-capstone-projects/05-autonomous-research-agent/docs/en.md, projects/research-report-agent/README.md, projects/research-report-agent/solution/run_report.py

| Lệnh | Chức năng |
|---|---|
| `python3 code/main.py` | Demo các bài học 50 đến 53. In JSON |
| `python main.py` | Tìm kiếm cây Bài học 05, ngân sách $30 |
| `docker run --network=none --memory=8g --cpus=2 --pids-limit=256 --read-only` | Sandbox cho một thí nghiệm |
| `run_report.py "<question>" --out out/ --code <dir>` | Báo cáo, trace và JSON bằng chứng |
| `run_report.py --eval heldout/questions.json` | Chấm điểm các fixture công khai |
| `run_report.py "<question>" --model replay --cassette <file>` | Lập kế hoạch từ các phản hồi đã ghi lại |
| `run_report.py "<question>" --corpus <dir> --compare <old>/report.json` | Ghi `changes.json` |
| `project_test.py research-report-agent --stage <n> --path <dir>` | Chấm một giai đoạn và tất cả các giai đoạn trước |

## Loop calls in code
type: task-table
span: 2
from: phases/19-capstone-projects/50-hypothesis-generator/code/main.py, phases/19-capstone-projects/51-literature-retrieval/code/main.py, phases/19-capstone-projects/52-experiment-runner/code/main.py, phases/19-capstone-projects/53-result-evaluator/code/main.py

| Tác vụ | Mã |
|---|---|
| Cấu hình mức tăng dần | `GeneratorConfig(n_passes=4, t_min=0.2, t_max=1.1)` |
| Soạn nháp và xếp hạng | `queue, logs = generator.run(seed_prompt)` |
| Xây dựng một retriever | `build_client(RetrievalConfig(top_k_lexical=5, max_hops=2))` |
| Tìm kiếm các bài báo | `result = client.search(query)` |
| Chạy một đặc tả | `ExperimentRunner().run(spec)` |
| Quét một núm | `AblationRunner(runner).sweep(base, "k", [4, 8, 16, 32])` |
| Chọn chỉ số | `MetricSpec(name="perplexity", direction=LOWER, scale=LOG)` |
| Đánh giá các lần chạy | `evaluator.evaluate(1, metric_spec, candidates, baselines)` |

## Spec a sandboxed experiment
type: annotated-code
lang: python
from: phases/19-capstone-projects/52-experiment-runner/code/main.py, phases/19-capstone-projects/52-experiment-runner/docs/en.md

```python
base = ExperimentSpec(
    spec_id="demo_base", hypothesis_id=1,
    script_path=script,                       # prints one json line
    config={"k": 16, "steps": 4, "sleep_s": 0.0},
    seed=7,                                   # sent as config["__seed"]
    wall_timeout_s=15.0,                      # hard, killed on exceed
    memory_cap_mb=256,                        # soft, polled RSS
    metric_keys=["perplexity", "final_loss"],
)
runner = ExperimentRunner()
base_result = runner.run(base)                # terminal: ok, timeout, oom, crash
base_result.to_dict()                         # metrics, peak_rss_mb, stderr_tail
ablate(base, "k", [4, 8])                     # spec_id demo_base_k_4
```

## Report agent run
type: flow
from: projects/research-report-agent/solution/report_agent/pipeline.py, projects/research-report-agent/solution/report_agent/critic.py, projects/research-report-agent/solution/report_agent/writer.py, projects/research-report-agent/solution/report_agent/planner.py, projects/research-report-agent/README.md

1. **index**: `BM25Index(documents)` xếp hạng corpus markdown trong Rust.
2. **plan**: `plan_research` tách câu hỏi thành tối đa 4 khía cạnh.
3. **gather**: `gather_snippets` giữ 3 đoạn trích mỗi khía cạnh với các offset.
4. **write**: `write_report` soạn các câu với các dấu `[S1]`.
5. **verify**: `review` chấm điểm mỗi câu. `apply_verdicts` loại bỏ phần còn lại.
6. **state**: `decide_state` cho completed, needs_review hoặc failed.
7. **publish**: `write_outputs` ghi report.html, report.json và trace.json.

## Scores and formulas
type: concepts
from: phases/19-capstone-projects/50-hypothesis-generator/docs/en.md, phases/19-capstone-projects/51-literature-retrieval/docs/en.md, phases/19-capstone-projects/53-result-evaluator/docs/en.md, phases/19-capstone-projects/05-autonomous-research-agent/code/main.py, projects/research-report-agent/solution/report_agent/evaluate.py

- **Khoảng cách cosine**: `1 - dot(a, b)` trên các vector đơn vị.
- **rank_score**: 0.4 tính mới + 0.3 tính cụ thể + 0.3 khả năng kiểm thử.
- **final_score**: 0.5 BM25 chuẩn hóa + 0.3 đồ thị + 0.2 độ gần đây.
- **graph_score**: 1 cho một kết quả từ vựng, 0.6 tại một hop, 0.3 tại hai hop.
- **Điểm nút**: tính mới 0.4 + chất lượng 0.5 + trọng số ngân sách 0.1.
- **Cải thiện**: (baseline - candidate) / abs(baseline) khi thấp hơn tốt hơn.
- **t ghép cặp**: `t_stat = mean / sqrt(variance / n)`, df là n - 1.
- **Điểm báo cáo**: 100 x (0.4 precision + 0.3 recall + 0.3 sự kiện).

## Loop defaults
type: defaults
from: phases/19-capstone-projects/50-hypothesis-generator/code/main.py, phases/19-capstone-projects/51-literature-retrieval/code/main.py, phases/19-capstone-projects/52-experiment-runner/code/main.py, phases/19-capstone-projects/53-result-evaluator/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `n_passes` | 6 | `t_min` 0.2 đến `t_max` 1.2 |
| `novelty_threshold` | 0.25 | Khoảng cách thấp hơn là một bản trùng lặp |
| BM25 `k1`, `b` | 1.5 | `b` là 0.75 |
| `top_k_lexical` | 10 | Các seed cho lượt đi đồ thị |
| `max_hops` | 2 | Các giá trị trên 2 được chặn |
| `wall_timeout_s` | 30.0 | `memory_cap_mb` là 512 |
| `improvement_threshold` | 0.02 | Thay đổi nhỏ hơn là nhiễu |
| `significance_threshold` | 0.05 | p-value lớn hơn là nhiễu |

## Report agent defaults
type: defaults
from: projects/research-report-agent/solution/report_agent/critic.py, projects/research-report-agent/solution/report_agent/evaluate.py, projects/research-report-agent/solution/report_agent/writer.py, projects/research-report-agent/solution/report_agent/planner.py, projects/research-report-agent/solution/run_report.py, projects/research-report-agent/README.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `--model` | rules | Cũng replay hoặc live |
| Ngân sách `max_steps` | 50 | `BudgetExceeded` cho failed |
| Ngân sách `max_tokens` | 20000 | `estimate_tokens` là len / 4 |
| Ngưỡng `review` | 0.6 | Độ chồng lấp cần để giữ một câu |
| Ngưỡng `citation_precision` | 0.8 | Nghiêm ngặt hơn critic |
| `max_facets` | 4 | Tổng quan, cách thức, rủi ro, khi nào |
| `max_sentences` | 3 | Mỗi phần |
| Điểm tham chiếu | 87.5 | Sáu câu hỏi công khai, trên 100 |

## Failures and fixes
type: troubleshooting
from: phases/19-capstone-projects/50-hypothesis-generator/code/main.py, phases/19-capstone-projects/50-hypothesis-generator/docs/en.md, phases/19-capstone-projects/52-experiment-runner/docs/en.md, phases/19-capstone-projects/53-result-evaluator/docs/en.md, phases/19-capstone-projects/53-result-evaluator/code/main.py, phases/19-capstone-projects/05-autonomous-research-agent/code/main.py, projects/research-report-agent/solution/report_agent/critic.py, projects/research-report-agent/solution/report_agent/planner.py, projects/research-report-agent/README.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Log hiển thị `parse:no hypothesis block found` | Phản hồi không có khối được gắn thẻ | Giữ temperature tại hoặc dưới 1.2 |
| Mỗi lượt ghi log `duplicate` | Các bản nháp chia sẻ hầu hết danh từ | Mở rộng seed prompt và chạy lại |
| `terminal` là `crash` với các chỉ số | Mã thoát khác không | Sửa script. Các lần chạy một phần được tính là thất bại |
| `PairingError` | Các seed khác nhau giữa các danh sách | Chạy lại cả hai nhánh với cùng các seed |
| Phán quyết `noise` với một mức tăng lớn | Ít hơn 2 cặp, không p-value | Chạy thêm các seed |
| Nút thất bại `loss_diverged` | Loss trên 4.0 | Loại bỏ nhánh đó. Mở rộng các nhánh khác |
| Câu bị loại bỏ: các tên hoặc số không trong nguồn | Tên bị hoán đổi hoặc số bị thay đổi | Giữ cách viết trích xuất |
| `source` kế hoạch là `rules-fallback` | JSON mô hình không hợp lệ hoặc cassette miss | Đọc ghi chú kế hoạch. Ghi lại cassette |

## Questions
type: qa
from: phases/19-capstone-projects/50-hypothesis-generator/docs/en.md, phases/19-capstone-projects/51-literature-retrieval/docs/en.md, phases/19-capstone-projects/52-experiment-runner/docs/en.md, phases/19-capstone-projects/53-result-evaluator/docs/en.md, projects/research-report-agent/stages/05-verify-every-claim/docs/en.md

- **Tại sao tăng dần temperature?** Các bản nháp sau đi xa hơn. Dưới 0.2 mô hình lặp lại seed.
- **Tại sao đi trên đồ thị trích dẫn?** Nó tìm các bài báo sử dụng các từ khác truy vấn.
- **Tại sao chỉ hai hop?** Ba hop làm kết quả bùng nổ và lệch chủ đề.
- **Tại sao một tiến trình con?** Mã không đáng tin cậy không được làm bộ điều phối gặp sự cố.
- **Tại sao một núm mỗi lần?** Các lượt quét toàn phần giai thừa tăng theo hàm mũ.
- **Tại sao một kiểm định ghép cặp?** Mỗi seed cho một chênh lệch. Sàn nhiễu là sai số chuẩn của chúng.
- **needs_review có phải một thất bại không?** Không. Nó cho một người biết chính xác nơi cần xem.
