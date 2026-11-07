---
id: emergent-agent-societies
title: Negotiation, Simulation and Agent Economies
code: NS
subtitle: Contract Net, thương lượng OG-Narrator, bộ nhớ Smallville, các kiểm thử Lý thuyết tâm trí, phân bổ đóng góp Shapley và đấu giá giá thứ hai.
hue: 30
sources: phases/16-multi-agent-and-swarms/16-negotiation-bargaining, phases/16-multi-agent-and-swarms/17-generative-agents-simulation, phases/16-multi-agent-and-swarms/18-theory-of-mind-coordination, phases/16-multi-agent-and-swarms/21-agent-economies
source_hash: 9c7a6188a8e515ae
---

## Contract Net task market
type: flow
from: phases/16-multi-agent-and-swarms/16-negotiation-bargaining/docs/en.md, phases/16-multi-agent-and-swarms/16-negotiation-bargaining/code/main.py

1. **Người quản lý**: phân rã tác vụ thành các đơn vị.
2. **Người quản lý**: phát `cfp` với mô tả tác vụ đến những người thực hiện.
3. **Người chào giá**: trả về một **propose** với `(price, eta, confidence)`, hoặc một **refuse**.
4. **Người quản lý**: giữ các chào giá có price trong ngân sách và eta trong thời hạn.
5. **Người quản lý**: chọn giá trị lớn nhất của conf/price và gửi **accept-proposal**.
6. **Người quản lý**: gửi **reject-proposal** đến những người thua. Họ chào giá cho các tác vụ khác.

## Negotiation mechanisms
type: concepts
from: phases/16-multi-agent-and-swarms/16-negotiation-bargaining/docs/en.md

- **OG-Narrator**: một bộ tạo đề nghị tất định tính giá. LLM chỉ tường thuật.
- **Bộ tạo đề nghị**: thương lượng Rubinstein, chiến lược Zeuthen hoặc ăn miếng trả miếng về giá.
- **Quy tắc**: để LLM tường thuật. Không để LLM tính đề nghị.
- **Đề xuất có cấu trúc**: LLM soạn nó. Xác thực nó so với một lược đồ trước khi bạn gửi.
- **Che giấu CoT**: những người thắng tính chiến lược một cách riêng tư. Kênh công khai chỉ hiển thị đề nghị.
- **Thao túng persona**: một persona tuyệt vọng cho lợi ích cao hơn khoảng 20%.

## Bargaining in code
type: annotated-code
lang: python
from: phases/16-multi-agent-and-swarms/16-negotiation-bargaining/code/main.py

```python
state = BargainState(buyer_max=buyer_max, seller_min=seller_min)
og_narrator_bargain(state, rng, concession=0.35)  # buyer offer
seller_response(state, rng, concession=0.3)       # seller counter
move = max(1, int(concession * (state.seller_offer - prior)))
candidate = min(candidate, state.buyer_max)       # never past own max
naive_llm_bargain(state, rng)          # high variance, often outside ZOPA
bench_deal_rate(buyer_fn, label, trials=1000)     # deal rate in percent
winner = max(feasible, key=lambda b: b.confidence / max(b.price, 1))
```

## Generative agent loop
type: architecture
from: phases/16-multi-agent-and-swarms/17-generative-agents-simulation/docs/en.md, phases/16-multi-agent-and-swarms/17-generative-agents-simulation/code/main.py

```arch
node | obs | 1,1 | Observation | invitation from a neighbor | client
node | stream | 2,1 | Memory stream | append-only log | store
node | retr | 3,1 | Retrieval | top-k by combined score | process
node | refl | 2,2 | Reflection | new belief back into the stream | model
node | plan | 3,2 | Plan | day, hour, action | model
node | act | 4,2 | Act | move to HobbsCafe | process
edge | obs | stream | observe
edge | stream | retr | score
edge | stream | refl | important memories
edge | refl | stream | reflection entry
edge | retr | plan | top-k
edge | plan | act | tick
```

## Memory retrieval
type: annotated-code
lang: python
from: phases/16-multi-agent-and-swarms/17-generative-agents-simulation/code/main.py

```python
top = retrieve_top_k(stream, query="party cafe", tick=4, k=3)
recency = math.exp(-0.3 * (tick - m.ts))     # exponential decay by age
importance = m.importance / 10.0              # self-rated 1 to 10
relevance = 0.6 if any(w in m.content.lower() for w in query.lower().split()) else 0.1
score = recency + importance + relevance  # sorted, keep [:k]
a.reflect(tick)          # importance >= 6 in the last 5 ticks
a.update_plan(tick)      # belief adds Plan(tick=5, where="HobbsCafe")
action = a.act(tick)     # move when the plan tick arrives
```

## Theory of Mind and coordination
type: concepts
from: phases/16-multi-agent-and-swarms/18-theory-of-mind-coordination/docs/en.md, phases/16-multi-agent-and-swarms/18-theory-of-mind-coordination/code/main.py

- **Bậc không**: không có mô hình về những người khác. Agent chỉ hành động theo các quan sát của chính nó.
- **Bậc một**: một mô hình về niềm tin của từng agent khác. "Alice tin X."
- **Bậc hai**: các niềm tin đệ quy. "Alice tin rằng Bob tin X."
- **Trạng thái ToM**: thuộc tính `other_models`. Giữ nó dưới dạng `{agent_id: belief_list}`.
- **Các thước đo Riedl**: sự phân biệt gắn với danh tính, tính bổ trợ hướng mục tiêu, sức mạnh tổng hợp bậc cao.
- **Các tín hiệu thực**: tính bổ trợ theo thời gian, dự đoán trước và chỉnh sửa trước lượt T+2.
- **Minh họa**: `run_trial(n_agents, n_boxes, tom, seed, max_turns=10)` đếm các trùng lặp.

## Economy mechanisms in code
type: task-table
from: phases/16-multi-agent-and-swarms/21-agent-economies/code/main.py, phases/16-multi-agent-and-swarms/21-agent-economies/docs/en.md

| Tác vụ | Mã |
|---|---|
| Shapley chính xác, N nhỏ | `shapley_exact(value_fn, agents)` |
| Shapley lấy mẫu | `shapley_sampled(value_fn, agents, samples, rng)` |
| Đấu giá trung thực | `second_price(bids)` |
| Người thắng trả | `payment = sorted_bids[1].value` |
| Kho danh tiếng | `Reputation(alpha=0.95, floor=0.1)` |
| Cập nhật sau một tác vụ | `rep.update(agent, quality)` |
| Định tuyến theo danh tiếng | `weighted_choice(agents, rep.weights(agents), rng)` |

## Run the demos
type: command-table
from: phases/16-multi-agent-and-swarms/16-negotiation-bargaining/docs/en.md, phases/16-multi-agent-and-swarms/17-generative-agents-simulation/docs/en.md, phases/16-multi-agent-and-swarms/18-theory-of-mind-coordination/docs/en.md, phases/16-multi-agent-and-swarms/21-agent-economies/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `python3 code/main.py` trong 16-16 | LLM ngây thơ ~65-75% thỏa thuận, OG-Narrator ~85-95% |
| `python3 code/main.py` trong 16-17 | 3 trong 5 agent hội tụ tại bữa tiệc |
| `python3 code/main.py` trong 16-18 | ToM trùng lặp ~5%, bậc không ~35% |
| `python3 code/main.py` trong 16-21 | Định tuyến danh tiếng cho mức tăng chất lượng 10-20% |

## Defaults in the lesson code
type: defaults
from: phases/16-multi-agent-and-swarms/16-negotiation-bargaining/code/main.py, phases/16-multi-agent-and-swarms/17-generative-agents-simulation/code/main.py, phases/16-multi-agent-and-swarms/17-generative-agents-simulation/docs/en.md, phases/16-multi-agent-and-swarms/18-theory-of-mind-coordination/code/main.py, phases/16-multi-agent-and-swarms/21-agent-economies/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `max_rounds` | 5 | Các vòng thương lượng mỗi lần thử |
| Người mua `concession` | 0.35 | Người bán dùng 0.3 |
| Thương lượng `trials` | 1000 | Benchmark ToM dùng 200 |
| Truy xuất `k` | 3 | Top-k ký ức trong prompt |
| Tác nhân kích hoạt phản tư | 150 | Tổng độ quan trọng của các ký ức chưa xử lý |
| `max_turns` | 10 | Ngân sách thu thập token ToM |
| `alpha` | 0.95 | Suy giảm danh tiếng |
| `floor` | 0.1 | Điểm danh tiếng thấp nhất |

## Numbers to remember
type: concepts
from: phases/16-multi-agent-and-swarms/16-negotiation-bargaining/docs/en.md, phases/16-multi-agent-and-swarms/17-generative-agents-simulation/docs/en.md, phases/16-multi-agent-and-swarms/21-agent-economies/docs/en.md

- **OG-Narrator**: tỷ lệ thỏa thuận từ 26.67% đến 88.88%.
- **Cuộc thi**: ~180k cuộc đàm phán. Các agent che giấu đã thắng.
- **Các cặp đối xứng**: các kết quả bất bình đẳng trong khoảng 40% kịch bản.
- **Smallville**: 25 agent. 24 không biết về bữa tiệc.
- **Chi phí Shapley**: N=3 có 6 hoán vị. N=10 có 3.6M.
- **Lấy mẫu Shapley**: 100-1000 thứ tự.

## Failure modes
type: troubleshooting
from: phases/16-multi-agent-and-swarms/16-negotiation-bargaining/docs/en.md, phases/16-multi-agent-and-swarms/17-generative-agents-simulation/docs/en.md, phases/16-multi-agent-and-swarms/18-theory-of-mind-coordination/docs/en.md, phases/16-multi-agent-and-swarms/21-agent-economies/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Các đề nghị ngoài ZOPA | LLM tính giá | Bộ tạo đề nghị tất định |
| Đối tác biết giới hạn của bạn | Giá bảo lưu trong một dấu vết hiển thị | Scratchpad riêng tư tách biệt |
| Các agent vào các cửa hàng đóng cửa | Các lỗi chuẩn mực không gian | Phát hiện các vi phạm chuẩn mực một cách tường minh |
| Chi phí truy xuất tăng | Tràn bộ nhớ | Tóm tắt và cắt tỉa, làm suy giảm độ quan trọng thấp |
| Các mối quan hệ bị bịa ra | Ảo giác phản tư | Đặt các id ký ức nguồn vào prompt |
| Chỉ phối hợp trong các bản minh họa | Trang trí prompt, không có đối chứng | Điều kiện đối chứng và `p < 0.05` |
| Niềm tin gắn với agent sai | Chân trời dài, giới hạn ngữ cảnh | Kho ToM tường minh hoặc bên ngoài |
| Một nhà vận hành thổi phồng đóng góp | Tấn công Sybil | Các DID và chi phí làm giả danh tiếng |

## Questions
type: qa
from: phases/16-multi-agent-and-swarms/16-negotiation-bargaining/docs/en.md, phases/16-multi-agent-and-swarms/17-generative-agents-simulation/docs/en.md, phases/16-multi-agent-and-swarms/21-agent-economies/docs/en.md

- **Một mô hình lớn hơn có thương lượng tốt hơn không?** Không. Nó viết ngôn ngữ tốt hơn với lỗi chiến lược tương tự.
- **Tại sao Contract Net mở rộng vượt 100 người thực hiện?** Nó là phát và phản hồi, không phải trò chuyện đồng bộ.
- **Bạn có thể bỏ phần nào của Smallville?** Không phần nào. Mỗi phép loại bỏ làm giảm tính đáng tin.
- **Tại sao giá thứ hai?** Dưới phép tổng hợp đơn điệu, các agent chào giá giá trị thật của họ.
- **Khi nào các nền kinh tế agent có ý nghĩa?** Các mạng mở, các đầu ra có thể xác minh, công việc chân trời dài.

## Ship checklist
type: tips
from: phases/16-multi-agent-and-swarms/16-negotiation-bargaining/docs/en.md, phases/16-multi-agent-and-swarms/17-generative-agents-simulation/docs/en.md, phases/16-multi-agent-and-swarms/21-agent-economies/docs/en.md

- Giới hạn thương lượng ở 3-5 vòng. Chuyển cấp đến một người hòa giải khi deadlock.
- Từ chối các đề nghị ngoài ZOPA tại ranh giới giao thức.
- Bộ nhớ chỉ nối thêm. Các chỉnh sửa là các mục mới.
- Ghi nhật ký các ký ức top-k đã dẫn dắt mỗi hành động.
- Bắt đầu bằng danh tiếng, không phải token.
- Xác minh trước khi bạn thưởng.
