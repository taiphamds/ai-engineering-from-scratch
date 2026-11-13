---
id: research-agent-writing
title: Paper Writer, Critic and Iteration
code: PW
subtitle: Lập lịch các thí nghiệm với UCB, lặp một bản nháp với một critic năm điểm số, và xuất LaTeX, BibTeX và một manifest.
hue: 280
sources: phases/19-capstone-projects/54-paper-writer, phases/19-capstone-projects/55-critic-loop, phases/19-capstone-projects/56-iteration-scheduler, phases/19-capstone-projects/57-end-to-end-research-demo
source_hash: 68a4188a61fb9e49
---

## End-to-end research demo
type: architecture
from: phases/19-capstone-projects/57-end-to-end-research-demo/docs/en.md, phases/19-capstone-projects/57-end-to-end-research-demo/code/main.py, phases/19-capstone-projects/56-iteration-scheduler/docs/en.md

```arch
node | seed | 1,1 | Seed hypotheses | alpha, beta, gamma | client
node | sched | 2,1 | IterationScheduler | UCB picker | process
node | slots | 3,1 | 3 parallel slots | asyncio tasks | process
node | bus | 4,1 | Result bus | reward per branch | queue
node | pick | 4,2 | pick_best_branch | highest mean reward | process
node | critic | 3,2 | CriticLoop | five scores per round | model
node | writer | 2,2 | PaperWriter | tex, bib, manifest | process
node | report | 1,2 | DemoReport | stop_reason | store
edge | seed | sched |
edge | sched | slots | dispatch
edge | slots | bus | Result
edge | bus | sched | UCB stats
edge | bus | pick | paper.trigger
edge | pick | critic | MiniPaper
edge | critic | writer | mini_to_full_paper
edge | writer | report | manifest
```

## Run the lessons
type: command-table
span: 2
from: phases/19-capstone-projects/54-paper-writer/code/main.py, phases/19-capstone-projects/55-critic-loop/code/main.py, phases/19-capstone-projects/56-iteration-scheduler/code/main.py, phases/19-capstone-projects/57-end-to-end-research-demo/code/main.py

| Lệnh | Chức năng |
|---|---|
| `python3 code/main.py` (54) | Ghi paper.tex, references.bib, manifest.json vào một thư mục tạm |
| `python3 code/main.py` (55) | In kết quả vòng lặp critic và trace mỗi vòng |
| `python3 code/main.py` (56) | In stop_reason, các trigger bài báo và thống kê nhánh |
| `python3 code/main.py` (57) | In nhánh tốt nhất, trạng thái critic và các phần bài báo |

## Calls in code
type: task-table
span: 2
from: phases/19-capstone-projects/54-paper-writer/code/main.py, phases/19-capstone-projects/55-critic-loop/code/main.py, phases/19-capstone-projects/56-iteration-scheduler/code/main.py, phases/19-capstone-projects/57-end-to-end-research-demo/code/main.py

| Tác vụ | Mã |
|---|---|
| Các hình từ các đầu ra thí nghiệm | `figs = read_experiment_manifest(experiments, out_dir)` |
| Chỉ render LaTeX | `render_latex(paper)` |
| Điền văn xuôi và ghi ba file | `manifest = PaperWriter(prose=prose).write(paper, out_dir)` |
| Ghép critic và reviser | `critic, reviser = make_deterministic_critic_pair()` |
| Lặp một bản nháp | `CriticLoop(critic=critic, reviser=reviser, max_rounds=6, target_score=8.0)` |
| Các thí nghiệm giả lập | `make_deterministic_runner(base_rewards, noise=0.04, delay_ms=2.0, seed=seed)` |
| Lập lịch và chờ | `report = await sched.run(seed)` |
| Chọn và thăng cấp | `pick_best_branch(sched_report)`, rồi `mini_to_full_paper(critic_result.paper, branch)` |

## Declare the paper skeleton
type: annotated-code
lang: python
from: phases/19-capstone-projects/54-paper-writer/code/main.py, phases/19-capstone-projects/54-paper-writer/docs/en.md

```python
paper = Paper(
    title="<title>", authors=["Lab Bot"], abstract="<abstract>",
    sections=[
        Section(id="method", title="Method", cites=["jones2021"],
                figure_refs=[figs[0].id]),     # label sec:method
    ],
    figures=figs,                              # label fig:<id>
    bibliography=[
        BibEntry(key="jones2021", entry_type="article",
                 fields={"title": "On loops", "author": "Jones", "year": "2021"}),
    ],
)
prose = MockProseGenerator(outlines={"method": "<outline>"})
writer = PaperWriter(prose=prose)              # gates run before any file
```

## Run the UCB scheduler
type: annotated-code
lang: python
from: phases/19-capstone-projects/56-iteration-scheduler/code/main.py

```python
seed = [Hypothesis(id="h-a-1", branch="branch-a"),
        Hypothesis(id="h-b-1", branch="branch-b")]
runner = make_deterministic_runner(
    base_rewards={"branch-a": 0.85, "branch-b": 0.55},
    seed=7, delay_ms=2.0,
)                                              # reward is base + N(0, noise)
sched = IterationScheduler(
    runner=runner, slots=3, max_experiments=20,
    paper_threshold=0.7, prune_floor=0.25, prune_after_runs=3,
    expander=deterministic_expander,           # two follow-ups per high reward
)
report = asyncio.run(sched.run(seed))          # SchedulerReport
report.to_dict()                               # stop_reason, paper_triggers
```

## Critic round and stop rules
type: flow
from: phases/19-capstone-projects/55-critic-loop/docs/en.md, phases/19-capstone-projects/55-critic-loop/code/main.py

1. **Critic**: chấm điểm clarity, novelty, evidence, methodology và related_work từ 0 đến 10.
2. **Critic**: xuất một đề xuất cho mỗi chiều dưới 8.0.
3. **Harness**: tất cả năm tại hoặc trên `target_score` dừng với lý do target.
4. **Harness**: mức tăng trung bình tối đa `plateau_epsilon` trong 2 vòng dừng với plateau.
5. **Reviser**: áp dụng mỗi chỉnh sửa, ví dụ `expand-body` hoặc `add-method-section`.
6. **Harness**: sau `max_rounds` trạng thái là stopped với lý do budget.
7. **Thứ tự**: target thắng plateau. Plateau thắng budget.

## Formulas and scores
type: concepts
from: phases/19-capstone-projects/56-iteration-scheduler/docs/en.md, phases/19-capstone-projects/56-iteration-scheduler/code/main.py, phases/19-capstone-projects/55-critic-loop/code/main.py, phases/19-capstone-projects/57-end-to-end-research-demo/code/main.py

- **UCB1**: phần thưởng trung bình + c nhân sqrt(ln(total_runs) / runs).
- **Nhánh chưa thử**: `ucb_score` trả về `float("inf")`, nên nó chạy trước.
- **Cắt tỉa**: trung bình dưới `prune_floor` sau `prune_after_runs` lần thử.
- **Trigger bài báo**: trung bình nhánh tại hoặc trên `paper_threshold`, một lần mỗi nhánh.
- **Độ rõ ràng**: `min(10.0, 3.0 + avg_body / 50.0)`.
- **Bằng chứng**: `min(10.0, 2.0 + 2.0 * fig_refs + 1.5 * cites)`.
- **Tính mới**: 9.0 cho high, 6.0 cho medium, 3.0 cho low `originality_tag`.
- **Tính nguyên bản demo**: high tại phần thưởng 0.8 hoặc hơn, medium tại 0.6 hoặc hơn.

## Loop defaults
type: defaults
from: phases/19-capstone-projects/55-critic-loop/code/main.py, phases/19-capstone-projects/55-critic-loop/docs/en.md, phases/19-capstone-projects/56-iteration-scheduler/code/main.py, phases/19-capstone-projects/56-iteration-scheduler/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `max_rounds` | 5 | Ngân sách critic. Dưới 1 ném ValueError |
| `target_score` | 8.0 | Mọi chiều, không phải trung bình |
| `plateau_epsilon` | 0.1 | Cho `plateau_window` 2 vòng |
| `slots` | 3 | Các tác vụ asyncio song song |
| `max_experiments` | 50 | `max_seconds` là 30.0 |
| `exploration_c` | sqrt(2) | Trọng số khám phá UCB |
| `paper_threshold` | 0.7 | Kích hoạt `paper.trigger` |
| `prune_floor` | 0.2 | Sau `prune_after_runs` 3 lần thử |

## Errors and fixes
type: troubleshooting
from: phases/19-capstone-projects/54-paper-writer/code/main.py, phases/19-capstone-projects/55-critic-loop/docs/en.md, phases/19-capstone-projects/56-iteration-scheduler/code/main.py, phases/19-capstone-projects/57-end-to-end-research-demo/code/main.py, phases/19-capstone-projects/57-end-to-end-research-demo/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `PaperValidationError`: trích dẫn khóa danh mục tài liệu tham khảo chưa biết | Trích dẫn phần không có `BibEntry` | Thêm mục vào `bibliography` |
| `PaperValidationError`: tham chiếu id hình chưa biết | `figure_refs` đặt tên một hình bị thiếu | Thêm hình trước |
| `NoTriggerError` | Không nhánh nào đạt `paper_threshold` | Kiểm tra các phần thưởng nhánh đối chiếu với ngưỡng |
| Năm vòng phẳng, phán quyết budget | Các đề xuất không bao giờ tăng điểm | Sửa critic, không phải bản nháp |
| Nhánh không bao giờ được lập lịch lại | Nhánh bị cắt tỉa | Kiểm tra `prune_floor` và `prune_after_runs` |
| Sự kiện trace loại error | Tác vụ runner ném lỗi | Đọc `repr` của ngoại lệ trong trace |

## Questions
type: qa
span: 2
from: phases/19-capstone-projects/54-paper-writer/docs/en.md, phases/19-capstone-projects/55-critic-loop/docs/en.md, phases/19-capstone-projects/56-iteration-scheduler/docs/en.md, phases/19-capstone-projects/57-end-to-end-research-demo/docs/en.md

- **Tại sao một bộ khung trước?** Các gate kiểm tra các hình, trích dẫn và phần trước bất kỳ văn xuôi nào.
- **Critic đọc gì?** `manifest.json`. Nó không phân tích LaTeX.
- **Tại sao UCB?** Tham lam không bao giờ khám phá. Đồng đều không bao giờ khai thác.
- **Tại sao import, không sao chép?** Bản demo điều chỉnh `sys.path` và kết hợp các bài học trước.
