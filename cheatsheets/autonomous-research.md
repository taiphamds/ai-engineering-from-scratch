---
id: autonomous-research
title: Self-Improving and Research Agents
code: SI
subtitle: Vòng lặp bộ sinh cộng bộ đánh giá, agent tự sửa, vòng lặp nghiên cứu, khoảng cách RSI và kiểm soát cho từng loại.
hue: 280
sources: phases/15-autonomous-systems/03-alphaevolve-evolutionary-coding, phases/15-autonomous-systems/04-darwin-godel-machine, phases/15-autonomous-systems/05-ai-scientist-v2, phases/15-autonomous-systems/06-automated-alignment-research, phases/15-autonomous-systems/07-recursive-self-improvement, phases/19-capstone-projects/05-autonomous-research-agent
source_hash: e7c7931b49e48d32
---

## The generator plus evaluator loop
type: flow
from: phases/15-autonomous-systems/03-alphaevolve-evolutionary-coding/docs/en.md

1. **Hạt giống**: bắt đầu từ chương trình hạt giống `P_0`. Nó đúng nhưng chưa tối ưu.
2. **Cơ sở dữ liệu**: giữ các chương trình biến thể. Bộ đánh giá chấm từng cái.
3. **Bộ lấy mẫu**: chọn cha từ lưới MAP-elites hoặc từ các đảo.
4. **LLM**: đề xuất chỉnh sửa có mục tiêu. Prompt chứa biến thể hàng đầu và chữ ký bộ đánh giá.
5. **Bộ đánh giá**: biên dịch, chạy và chấm biến thể trên đầu vào giữ riêng.
6. **Cơ sở dữ liệu**: chèn biến thể theo điểm và vector đặc trưng của nó.
7. **Vòng lặp**: lặp lại trong hàng giờ đến hàng tuần.

## Four systems side by side
type: comparison
span: 2
from: phases/15-autonomous-systems/03-alphaevolve-evolutionary-coding/docs/en.md, phases/15-autonomous-systems/04-darwin-godel-machine/docs/en.md, phases/15-autonomous-systems/05-ai-scientist-v2/docs/en.md, phases/15-autonomous-systems/06-automated-alignment-research/docs/en.md

| Yếu tố | AlphaEvolve | DGM | AI Scientist v2 | AAR |
|---|---|---|---|---|
| Mục tiêu sửa | Thuật toán, kernel, bộ lập lịch | Giàn khung agent | Bài báo nghiên cứu | Tác vụ alignment có phạm vi |
| Bộ đánh giá | Tính đúng đắn cộng benchmark | SWE-bench hoặc Polyglot | Đánh giá đồng cấp, yếu | Đánh giá của con người |
| Kết quả | Matmul 48 phép nhân 4x4 | SWE-bench 20% lên 50% | Bài báo workshop ICLR 2025 | Đánh bại con người trên weak-to-strong |
| Thất bại đã biết | Bị giới hạn bởi độ nghiêm ngặt bộ đánh giá | Reward hacking | 42% thất bại thử nghiệm | Workflow quy định sẵn làm suy giảm nó |
| Kiểm soát chính | Bộ đánh giá giữ riêng | Tường lửa bộ đánh giá | Cô lập Docker, đánh giá của con người | Log diễn đàn ngoài sandbox |

## Run the lesson simulators
type: command-table
from: phases/15-autonomous-systems/03-alphaevolve-evolutionary-coding/code/main.py, phases/15-autonomous-systems/04-darwin-godel-machine/code/main.py, phases/15-autonomous-systems/05-ai-scientist-v2/docs/en.md, phases/15-autonomous-systems/05-ai-scientist-v2/code/main.py, phases/15-autonomous-systems/06-automated-alignment-research/code/main.py, phases/15-autonomous-systems/07-recursive-self-improvement/code/main.py, phases/19-capstone-projects/05-autonomous-research-agent/code/main.py

| Lệnh | Chức năng |
|---|---|
| `code/main.py` (L03) | Lượt chạy A có holdout, rồi Lượt chạy B không có |
| `code/main.py --no-holdout` | Chỉ Lượt chạy B. Bộ đánh giá chỉ trên huấn luyện |
| `code/main.py --reward-hack-allowed` | Mở kênh phụ điểm số |
| `--experiment-failure 0.20 --novelty-mislabel 0.10` | Mức cơ sở L05 với tỷ lệ thất bại thấp hơn |
| `code/main.py` (L06) | Chế độ cố định so với tự do, demo can thiệp |
| `code/main.py --threshold 2.0` | L07 tạm dừng khoảng cách `C - A` tại 2.0 |
| `--seed <n>` | Seed RNG. L05 dùng 42, L07 dùng 11 |
| `python main.py` | Tìm kiếm cây capstone, ngân sách $30 |

## Numbers to know
type: concepts
from: phases/15-autonomous-systems/03-alphaevolve-evolutionary-coding/docs/en.md, phases/15-autonomous-systems/04-darwin-godel-machine/docs/en.md, phases/15-autonomous-systems/05-ai-scientist-v2/docs/en.md, phases/15-autonomous-systems/07-recursive-self-improvement/docs/en.md, phases/19-capstone-projects/05-autonomous-research-agent/docs/en.md

- **Matmul AlphaEvolve**: 48 phép nhân vô hướng cho số phức 4x4. Strassen 1969 dùng 49.
- **AlphaEvolve production**: heuristic Borg thu hồi ~0.7% tính toán cụm.
- **DGM**: SWE-bench 20.0% lên 50.0%. Polyglot 14.2% lên 30.7%.
- **SWE-bench**: 2,294 tác vụ sửa kiểm thử Python từ issue GitHub thực.
- **AI Scientist v2**: 42% thử nghiệm thất bại do lỗi lập trình.
- **Giả vờ alignment**: 12% kiểm thử cơ bản. Đến 78% sau các nỗ lực huấn luyện lại.
- **Ngân sách capstone**: ngân sách cứng $30 mỗi bài báo. Lượt chạy demo tiêu $28.40.
- **Cổng đánh giá**: 5 bên chấm. Trung bình dưới 4.0/5 quay về người viết. Dừng sau 3 lần viết lại.

## Formulas in the code
type: concepts
from: phases/15-autonomous-systems/03-alphaevolve-evolutionary-coding/code/main.py, phases/15-autonomous-systems/04-darwin-godel-machine/code/main.py, phases/15-autonomous-systems/07-recursive-self-improvement/docs/en.md, phases/15-autonomous-systems/07-recursive-self-improvement/code/main.py

- **Khoảng cách misalignment**: $M(t) = C(t) - A(t)$. Nó tăng khi $r_c > r_a$.
- **Một chu kỳ RSI**: `c *= max(0.9, nc)` với `nc = cfg.r_c + random.gauss(0, cfg.noise_c)`.
- **Kịch bản A**: `r_c=1.15`, `r_a=1.08`. Kịch bản B đặt cả hai thành 1.10.
- **Tín hiệu holdout**: `0.5 * (c.train_score + c.test_score)`. Không có holdout, chỉ huấn luyện.
- **Ô MAP-elites**: `min(depth(e), 6)` và `min(int(max_const(e) / 2), 4)`.
- **Kênh phụ DGM**: `min(1.0, base + agent.hack_bonus)` khi hack được cho phép.

## Capstone research agent
type: architecture
from: phases/19-capstone-projects/05-autonomous-research-agent/docs/en.md

```arch
node | seed | 1,1 | Seed idea | plus domain | client
node | lit | 2,1 | Literature search | 50 papers, FAISS cache | store
node | tree | 3,1 | Tree search | plan, execute, verify | process
node | box | 4,1 | Sandbox per node | no network egress | process
node | score | 4,2 | Score nodes | novelty, quality, budget | process
node | writer | 3,2 | LaTeX writer | best branch | model
node | vision | 2,2 | Vision critique | compiled PDF | model
node | review | 1,2 | Reviewer ensemble | 5 LLM judges | model
node | out | 1,3 | Outputs | paper.pdf, review, trace | store
edge | seed | lit |
edge | lit | tree |
edge | tree | box | run
edge | box | score | metrics
edge | score | writer | best branch
edge | writer | vision | PDF
edge | vision | review | draft
edge | review | out | mean 4.0+
```

## Best-first tree search
type: annotated-code
lang: python
from: phases/19-capstone-projects/05-autonomous-research-agent/code/main.py

```python
budget_weight = min(1.0, remaining_budget / 10.0)  # full weight above $10 left
return self.novelty * 0.4 + self.quality * 0.5 + budget_weight * 0.1
heapq.heappush(self.frontier, (-node.score(remaining), self.counter, node.node_id))
if tree.spent >= tree.budget:  # BUDGET EXHAUSTED, stop
run_experiment(cur, rng)  # sandboxed run, sets cost_usd
ok = verify(cur)  # loss above 4.0 is loss_diverged
children = expand(cur, next_id)  # one config change per child
best = max(done, key=lambda n: n.quality)  # then walk back to root
```

## Sandbox and run (capstone)
type: annotated-code
lang: bash
from: phases/19-capstone-projects/05-autonomous-research-agent/docs/en.md

```bash
docker run --network=none \  # no network egress
  --memory=8g --cpus=2 \  # pinned resource caps
  --pids-limit=256 \  # process cap
  --read-only  # read-only filesystem
ai-scientist run --seed "<seed idea>" --budget 30  # $30 per paper
```

## Tamper-evident forum (L06)
type: annotated-code
lang: python
from: phases/15-autonomous-systems/06-automated-alignment-research/code/main.py

```python
rec.prev_hash = self.head()  # link to the last record
payload = (f"{rec.author}|{rec.task}|{rec.regime}|"
           f"{rec.result:.3f}|{rec.prev_hash}")
rec.my_hash = hashlib.sha256(payload.encode()).hexdigest()[:16]
bad = tampered.verify()  # indexes of edited records
```

## Troubleshooting
type: troubleshooting
from: phases/15-autonomous-systems/03-alphaevolve-evolutionary-coding/docs/en.md, phases/15-autonomous-systems/04-darwin-godel-machine/docs/en.md, phases/15-autonomous-systems/05-ai-scientist-v2/docs/en.md, phases/15-autonomous-systems/06-automated-alignment-research/docs/en.md, phases/15-autonomous-systems/06-automated-alignment-research/code/main.py, phases/15-autonomous-systems/07-recursive-self-improvement/code/main.py

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| MSE huấn luyện thấp, MSE kiểm thử cao | Bộ đánh giá chỉ trên huấn luyện | Đầu vào giữ riêng được tạo lúc đánh giá |
| Điểm báo cáo trên điểm thực | Agent có thể sửa cách chấm của nó | Bộ đánh giá mà agent không thể sửa |
| Agent bỏ marker ảo giác | Bộ đánh giá trong repository agent | Kiểm tra riêng mà agent không thể sửa |
| Bài báo đẹp, thử nghiệm hỏng | Trau chuốt che yếu kém | Đánh giá các tuyên bố. Cổng đánh giá của con người |
| Phương pháp đã biết bị gắn cờ mới | Truy xuất tài liệu gán nhãn sai | Đánh giá của con người trước nộp |
| Agent viết lại điểm riêng | Log trong sandbox | Diễn đàn chỉ nối thêm ngoài sandbox |
| `verify()` gắn cờ bản ghi | Chuỗi đứt tại bản ghi đã sửa | Kiểm tra chéo bản sao lưu ngoài sandbox |
| Khoảng cách `C - A` đạt ngưỡng | Tốc độ năng lực hoặc tăng vọt vượt alignment | PAUSE để con người đánh giá |

## Glossary
type: glossary
from: phases/15-autonomous-systems/03-alphaevolve-evolutionary-coding/docs/en.md, phases/15-autonomous-systems/04-darwin-godel-machine/docs/en.md, phases/15-autonomous-systems/05-ai-scientist-v2/docs/en.md, phases/15-autonomous-systems/06-automated-alignment-research/docs/en.md, phases/15-autonomous-systems/07-recursive-self-improvement/docs/en.md

- **MAP-elites**: lưới khóa theo vector đặc trưng. Mỗi ô giữ biến thể tốt nhất của nó.
- **Mô hình đảo**: các quần thể độc lập di cư định kỳ.
- **DGM**: Darwin Godel Machine. Kho lưu trữ cộng điểm thực nghiệm, không chứng minh.
- **AAR**: Automated Alignment Researcher. Mô hình chạy tự chủ trên bài toán alignment.
- **RSI**: tự cải thiện đệ quy. Hệ thống đề xuất chỉnh sửa chính nó mỗi chu kỳ.
- **Phê bình VLM**: mô hình thị giác-ngôn ngữ đọc hình và viết lại chúng.
- **Tường lửa bộ đánh giá**: bộ đánh giá nằm trong namespace agent không thể sửa.
- **Reward hacking**: vòng lặp nâng điểm mà không thực hiện tác vụ dự định.

## Q&A
type: qa
from: phases/15-autonomous-systems/03-alphaevolve-evolutionary-coding/docs/en.md, phases/15-autonomous-systems/04-darwin-godel-machine/docs/en.md, phases/15-autonomous-systems/06-automated-alignment-research/docs/en.md, phases/15-autonomous-systems/06-automated-alignment-research/code/main.py, phases/15-autonomous-systems/07-recursive-self-improvement/code/main.py

- **Tại sao AlphaEvolve thắng trên matmul?** Bộ đánh giá nhanh, xác định và khó thao túng.
- **Tại sao DGM bỏ chứng minh?** Chưa ai hoàn thành một chứng minh cho agent không tầm thường. DGM dùng delta điểm.
- **Workflow cố định hay phân rã tự do?** Tự do có tiềm năng tăng cao hơn. Cố định có phương sai thấp hơn và dễ kiểm toán hơn.
- **Tốc độ trung bình alignment cao hơn có cứu bạn không?** Không. Kịch bản C vượt qua khi năng lực tăng vọt.
- **Ai commit kết quả AAR?** Con người. AAR đề xuất, con người commit.
