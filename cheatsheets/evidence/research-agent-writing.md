# Evidence: cheatsheets/research-agent-writing.md

Abbreviations: L54 = phases/19-capstone-projects/54-paper-writer, L55 = phases/19-capstone-projects/55-critic-loop, L56 = phases/19-capstone-projects/56-iteration-scheduler, L57 = phases/19-capstone-projects/57-end-to-end-research-demo. d = docs/en.md, c = code/main.py.

## End-to-end research demo (architecture, 8 nodes, 8 edges)
- Các giả thuyết seed alpha, beta, gamma: L57/c:114-120
- IterationScheduler với bộ chọn UCB: L57/d:26, L56/d:44
- 3 slot song song dưới dạng các tác vụ asyncio: L57/c:222-224, L56/d:74, 91
- Bus kết quả, phần thưởng mỗi nhánh, các thống kê UCB quay lại bộ lập lịch: L57/d:28-30, L56/d:39-40
- paper.trigger đến pick_best_branch, phần thưởng trung bình cao nhất: L57/d:30-31, 88, L57/c:123-136
- CriticLoop trên một MiniPaper, năm điểm số: L57/d:92, L57/c:231-238
- mini_to_full_paper vào PaperWriter, tex, bib, manifest: L57/d:98, L57/c:240-248
- DemoReport với stop_reason: L57/d:61-67, L57/c:94-101

## Run the lessons (command-table, 4 rows)
- 54 ghi paper.tex, references.bib, manifest.json vào một thư mục tạm: L54/c:7, 233-235, 263-270
- 55 in kết quả vòng lặp với trace: L55/c:8, 372-373, 120-128
- 56 in stop_reason, paper_triggers, branches: L56/c:9, 352-360
- 57 in best_branch, critic_status, paper_sections: L57/c:10, 270-281

## Calls in code (task-table, 8 rows)
- read_experiment_manifest(experiments, out_dir): L54/c:188, 279
- render_latex(paper): L54/c:125
- PaperWriter(prose=prose).write(paper, out_dir): L54/c:216-260, 305-306
- make_deterministic_critic_pair(): L55/c:353-354, 366
- CriticLoop(critic=..., reviser=..., max_rounds=6, target_score=8.0): L55/c:367, L57/c:232-237
- make_deterministic_runner(base_rewards, noise=0.04, delay_ms=2.0, seed=seed): L57/c:216-221
- await sched.run(seed): L56/c:158, 344
- pick_best_branch(sched_report), mini_to_full_paper(critic_result.paper, branch): L57/c:229, 240

## Declare the paper skeleton (annotated-code, 14 lines)
- Paper(title, authors=["Lab Bot"], abstract, sections, figures, bibliography): L54/c:63-70, 280-299
- Section(id="method", title="Method", cites=["jones2021"], figure_refs=[figs[0].id]): L54/c:287-288
- Các nhãn sec:<id> và fig:<id>: L54/c:45-47, 58-60, L54/d:50
- BibEntry(key="jones2021", entry_type="article", fields=...): L54/c:296-297
- MockProseGenerator(outlines=...): L54/c:300-304
- PaperWriter(prose=prose), các gate trước bất kỳ file nào: L54/c:305, 226-231, L54/d:93-100

## Run the UCB scheduler (annotated-code, 14 lines)
- Hypothesis(id="h-a-1", branch="branch-a"): L56/c:329-331
- make_deterministic_runner(base_rewards=..., seed=7, delay_ms=2.0): L56/c:335-338
- phần thưởng base + N(0, noise): L56/c:303
- IterationScheduler(runner, slots=3, max_experiments=20, paper_threshold=0.7, prune_floor=0.25, prune_after_runs=3, expander=deterministic_expander): L56/c:339-343
- deterministic_expander sinh hai phần tiếp nối: L56/c:319-325
- asyncio.run(sched.run(seed)) trả về SchedulerReport: L56/c:344, 348-349
- report.to_dict() với stop_reason, paper_triggers: L56/c:91-99, 345

## Critic round and stop rules (flow, 7 steps)
1. Năm chiều 0 đến 10: L55/c:18-24, 214-253, L55/d:32-36
2. Một đề xuất mỗi chiều dưới 8.0: L55/c:256-297
3. Tất cả năm >= target_score dừng với target: L55/c:154-155, 174-184, L55/d:70
4. Mức tăng trung bình trong plateau_epsilon trong 2 vòng cho plateau: L55/c:157-164, 193-199, L55/d:70
5. Reviser chỉnh sửa expand-body, add-method-section: L55/c:300-350
6. Sau max_rounds trạng thái stopped, lý do budget: L55/c:203-211
7. Target thắng plateau thắng budget: L55/d:72

## Formulas and scores (concepts, 8 bullets)
- UCB1 trung bình + c sqrt(ln(total_runs) / runs): L56/d:64-66, L56/c:106-111
- Nhánh chưa thử float("inf"): L56/c:107-108, L56/d:68
- Cắt tỉa dưới prune_floor sau prune_after_runs: L56/c:229-235, L56/d:70
- Trigger bài báo một lần mỗi nhánh tại paper_threshold: L56/c:221-227, L56/d:95
- Độ rõ ràng min(10.0, 3.0 + avg_body / 50.0): L55/c:220
- Bằng chứng min(10.0, 2.0 + 2.0 * fig_refs + 1.5 * cites): L55/c:231
- Tính mới 9.0, 6.0, 3.0 theo originality_tag: L55/c:222-227
- Tính nguyên bản demo high >= 0.8, medium >= 0.6: L57/c:139-144, L57/d:92

## Loop defaults (defaults, 8 rows)
- max_rounds 5, ValueError dưới 1: L55/c:138, 143-144
- target_score 8.0 trên mọi chiều: L55/c:139, L55/d:70
- plateau_epsilon 0.1, plateau_window 2: L55/c:140-141
- slots 3: L56/c:120
- max_experiments 50, max_seconds 30.0: L56/c:121-122
- exploration_c sqrt(2): L56/c:123, L56/d:68
- paper_threshold 0.7, paper.trigger: L56/c:124, 225
- prune_floor 0.2, prune_after_runs 3: L56/c:125-126

## Errors and fixes (troubleshooting, 6 rows)
- trích dẫn khóa danh mục tài liệu tham khảo chưa biết: L54/c:93-98
- tham chiếu id hình chưa biết: L54/c:99-103
- NoTriggerError khi không nhánh nào vượt ngưỡng bài báo, bộ viết không được gọi: L57/c:128-129, L57/d:84
- Năm vòng phẳng, phán quyết budget, lỗi critic: L55/d:120
- Nhánh bị cắt tỉa được loại khỏi hàng đợi và bỏ qua: L56/c:149-150, 234-235
- Trace loại error với repr(exc): L56/c:202-207

## Questions (qa, 4 bullets)
- Bộ khung trước, xác thực trước văn xuôi: L54/d:26
- Critic đọc manifest, không phân tích LaTeX: L54/d:89
- Tham lam không bao giờ khám phá, đồng đều không bao giờ khai thác: L56/d:26
- Demo điều chỉnh sys.path để import các bài học trước: L57/d:41, L57/c:28-35
