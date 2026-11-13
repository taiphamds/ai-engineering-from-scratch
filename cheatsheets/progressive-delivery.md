---
id: progressive-delivery
title: Shadow, Canary and A/B Tests for LLMs
code: SC
subtitle: Các lần chạy shadow, các gate canary, rollback nhanh, các kiểm thử A/B tuần tự, các biện pháp bảo vệ chaos và các báo cáo drift cấu hình.
hue: 28
sources: phases/17-infrastructure-and-production/20-shadow-canary-progressive, phases/17-infrastructure-and-production/21-ab-testing-llm-features, phases/17-infrastructure-and-production/24-chaos-engineering-llm, projects/configuration-drift-explainer
source_hash: 496849859cbd8fe9
---

## Rollout sequence
type: flow
from: phases/17-infrastructure-and-production/20-shadow-canary-progressive/docs/en.md

1. **Shadow**: ứng viên nhận các bản sao yêu cầu production. Các đầu ra đi đến log, không đến người dùng.
2. **Log shadow**: diff đầu ra. Ghi log số token, độ trễ, các lần từ chối và lỗi.
3. **Canary**: chuyển lưu lượng 1%, 10%, 25%, 50%, 75%, 100%.
4. **Các gate**: kiểm tra năm chỉ số tại mỗi bước, mỗi 5 đến 15 phút.
5. **A/B**: tùy chọn. Chạy nó tại 50% khi mô hình mới khác biệt rõ rệt.
6. **Thăng cấp**: đến 100% khi tất cả các gate canary đạt.
7. **Rollback**: hoàn nguyên cờ. Đặt digest được ghim về mô hình trước.

## Canary gates in the simulator
type: defaults
from: phases/17-infrastructure-and-production/20-shadow-canary-progressive/code/main.py, phases/17-infrastructure-and-production/20-shadow-canary-progressive/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `STAGES` | 0.01, 0.10, 0.25, 0.50, 0.75, 1.00 | Sáu tỷ phần lưu lượng |
| `latency_p99_ms` | 1.5 | Baseline 900 ms |
| `cost_per_req` | 1.2 | Baseline 0.02. Vi phạm trên 20% |
| `error_rate` | 2.0 | 5xx cộng các lần từ chối rõ ràng |
| `output_len_p99` | 1.4 | Baseline 450 token |
| `thumbs_down_rate` | 1.5 | Baseline 0.03 |
| Nhiễu `rng.uniform` | 0.92, 1.08 | Nhiễu trên mỗi chỉ số được đo |

## Run the labs
type: task-table
from: phases/17-infrastructure-and-production/20-shadow-canary-progressive/code/main.py, phases/17-infrastructure-and-production/21-ab-testing-llm-features/code/main.py, phases/17-infrastructure-and-production/24-chaos-engineering-llm/code/main.py

| Tác vụ | Mã |
|---|---|
| Bộ mô phỏng canary, bài học 20 | `code/main.py` |
| Chèn một suy giảm chi phí 25% | `Regression(cost_mult=1.25)` |
| Chèn một suy giảm độ trễ 80% | `Regression(latency_mult=1.80)` |
| Kiểm tra một giai đoạn đối chiếu với các gate | `check_gates(metrics)` |
| Bộ mô phỏng A/B tuần tự, bài học 21 | `code/main.py` |
| Kích thước mẫu tại power 80% | `fixed_sample_size(baseline, lift)` |
| Mô phỏng một mức tăng 5% | `simulate(0.03, 0.0315)` |
| Bộ chạy chaos, bài học 24 | `run_experiment(e)` |

## Rollout and A/B terms
type: concepts
from: phases/17-infrastructure-and-production/20-shadow-canary-progressive/docs/en.md, phases/17-infrastructure-and-production/21-ab-testing-llm-features/docs/en.md

- **Chế độ shadow**: tác động người dùng bằng không. Một smoke test, không phải một kiểm thử chất lượng.
- **Canary**: rollout dần đến người dùng thực, với các gate chỉ số.
- **Tính không tất định**: biến thiên độ chính xác lên đến 15% giữa các lần chạy trên các đầu vào giống hệt.
- **Cờ chính sách**: rollback trong cấu hình. Nó mất vài giây, không phải vài giờ.
- **Ghim mô hình**: digest registry bất biến. Nó không tự động nâng cấp.
- **Đánh giá so với A/B**: một đánh giá hỏi "mô hình có thể làm công việc không?" Một kiểm thử A/B hỏi "người dùng có quan tâm không?"
- **CUPED**: hồi quy loại bỏ phương sai giai đoạn trước. Mức giảm điển hình là 30-70%.
- **SRM**: không khớp tỷ lệ mẫu. Một phần chia 50/50 cho 47/53 là bị hỏng.

## Sequential stop rule
type: annotated-code
lang: python
from: phases/17-infrastructure-and-production/21-ab-testing-llm-features/code/main.py

```python
required = fixed_sample_size(baseline, lift)  # 80% power, alpha 0.05
adjusted = int(required * 1.4)  # LLM non-determinism buffer
if n_a > 100 and n_b > 100 and sequential_stopped_at is None:
    z = z_statistic(success_a, n_a, success_b, n_b)
    n_total = n_a + n_b
    threshold = math.sqrt(2 * math.log(1 / 0.05) + math.log(n_total))  # grows with log(n)
    if abs(z) > threshold:
        sequential_stopped_at = n_total  # stop early on a clear winner
```

## Chaos planes
type: architecture
from: phases/17-infrastructure-and-production/24-chaos-engineering-llm/docs/en.md

```arch
node | control | 1,1 | Control plane | experiment scheduler | process
node | target | 2,1 | Target plane | services, pods, data stores | process
node | obs | 2,2 | Observability plane | trace-ID correlation | store
node | safety | 1,2 | Safety plane | kill switch, budget gates | process
node | feedback | 3,2 | Feedback loop | SLO, runbooks, code fixes | store
edge | control | target | inject fault
edge | target | obs | metrics, traces, logs
edge | obs | safety | burn rate
edge | safety | control | abort
edge | obs | feedback | findings
```

## Chaos runner experiments
type: command-table
from: phases/17-infrastructure-and-production/24-chaos-engineering-llm/code/main.py

| Lệnh | Chức năng |
|---|---|
| `ERROR_BUDGET_PER_DAY = 0.001` | SLO 99.9% |
| `EXPECTED_ERROR_RATE = 0.0005` | Tỷ lệ lỗi baseline |
| `burn_rate > 2.0` | Nửa đầu của quy tắc hủy |
| `e.blast_radius_pct > 0.2` | Nửa thứ hai. Cả hai phải đúng |
| `pod kill (1 decode replica)` | 5 phút, phạm vi tác động 5%. Hoàn thành |
| `provider 429 fallback` | 5 phút, phạm vi tác động 30%. Hủy |
| `malformed prompt tokenizer stall` | 3 phút, phạm vi tác động 10%. Hoàn thành |

## Drift explainer commands
type: command-table
span: 2
from: projects/configuration-drift-explainer/README.md

| Lệnh | Chức năng |
|---|---|
| `go run . --input fixtures/config.json --out /tmp/drift.json` | Ghi báo cáo drift vào một file |
| `go build -o /tmp/drift-explainer .` | Build binary |
| `/tmp/drift-explainer --input fixtures/config.json --check` | Trả về 2 khi drift tồn tại |
| `python3 scripts/project_test.py configuration-drift-explainer --init <work>` | Tạo một bộ khởi đầu mới |
| `python3 scripts/project_test.py configuration-drift-explainer --stage 1 --path <work> --strict` | Chấm một giai đoạn |
| `python3 scripts/project_test.py configuration-drift-explainer --all --solution --strict` | Chấm lời giải tham chiếu |

## Drift report
type: concepts
from: projects/configuration-drift-explainer/solution/main.go, projects/configuration-drift-explainer/README.md

- **Đầu vào**: `layers`, `observed` và `sensitive` tùy chọn. Các lớp sau thắng.
- **equal**: giá trị hiệu dụng và giá trị quan sát khớp nhau.
- **changed**: các giá trị khác nhau theo `reflect.DeepEqual`.
- **missing**: các lớp khai báo khóa. Cấu hình quan sát không khai báo.
- **unexpected**: cấu hình quan sát có một khóa mà không lớp nào khai báo.
- **Lịch sử**: mọi lớp đã đặt khóa, theo thứ tự. Các giá trị bị che vẫn ở lại.
- **Che giấu**: các tên password, secret, token, api-key và credential trở thành `[REDACTED]`.
- **Đầu ra**: `schemaVersion` 1. File có các quyền chỉ chủ sở hữu `0600`.

## Troubleshooting
type: troubleshooting
from: phases/17-infrastructure-and-production/20-shadow-canary-progressive/docs/en.md, phases/17-infrastructure-and-production/21-ab-testing-llm-features/docs/en.md, phases/17-infrastructure-and-production/24-chaos-engineering-llm/docs/en.md, projects/configuration-drift-explainer/README.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Chi phí tăng 40% một ngày sau khi chuyển | Không có bước shadow hoặc canary | Shadow trước. Gate chi phí tại 20% trên baseline |
| Rollback mất 3 giờ | Rollback cần một lần triển khai lại | Chuyển cờ chính sách. Ghim digest cũ |
| Các gate canary cảnh báo sai | Các gate nằm trong sàn nhiễu | Đặt các gate trên sàn nhiễu |
| Gate phản hồi nhiễu tại 1% | Chỉ 50-150 điểm dữ liệu mỗi cửa sổ | Tạm dừng lâu hơn tại mỗi bước |
| Phần chia 50/50 cho 47/53 | SRM. Phân bổ bị hỏng | Sửa hash phân bổ trước |
| A/B không bao giờ đạt ý nghĩa | Tính không tất định giảm kích thước mẫu hiệu dụng | Nhân kích thước mẫu với 1.3 đến 1.5 |
| OOM sau các 429 provider | Các lần thử lại gateway khuếch đại tính đồng thời | Chèn một 429 provider trong 5 phút |
| Giá trị bí mật trong báo cáo drift | Tên khóa vô hại che giấu một bí mật | Thêm khóa vào `sensitive` |

## Q&A
type: qa
from: phases/17-infrastructure-and-production/20-shadow-canary-progressive/docs/en.md, phases/17-infrastructure-and-production/21-ab-testing-llm-features/docs/en.md, phases/17-infrastructure-and-production/24-chaos-engineering-llm/code/main.py, projects/configuration-drift-explainer/README.md

- **Chế độ shadow có chứng minh chất lượng không?** Không. Nó chỉ phát hiện chi phí, độ dài, từ chối và các lỗi cứng.
- **Khi nào bạn bỏ qua bước A/B?** Khi mô hình mới chỉ là một phiên bản được cải thiện.
- **"Ổn định" có bằng baseline không?** Không. Ổn định nghĩa là trong phương sai dự kiến.
- **20 kiểm định tại độ tin cậy 95%?** Một dương tính giả do ngẫu nhiên. Sử dụng Bonferroni hoặc Benjamini-Hochberg.
- **Thí nghiệm chaos nào hủy?** Provider 429. Burn rate trên 2.0 và bán kính tác động trên 20%.
- **`--check` trả về gì khi có drift?** Trạng thái thoát 2.

## Tips
type: tips
from: phases/17-infrastructure-and-production/20-shadow-canary-progressive/docs/en.md, phases/17-infrastructure-and-production/24-chaos-engineering-llm/docs/en.md, projects/configuration-drift-explainer/README.md

- Sửa đường rollback trước khi bạn rollout. Nó không được cần một lần triển khai lại.
- Theo dõi chi phí mỗi yêu cầu. Một mô hình tốt hơn 20% có thể tốn 3x mỗi lần gọi.
- Tạm dừng chaos khi mức tiêu ngân sách lỗi hằng ngày vượt quá 2x dự kiến.
- Kiểm thử chaos đầu tiên: pod-kill một replica decode dưới lưu lượng ổn định.
- Nhịp: canary hằng tuần, game day hằng tháng, kiểm toán hằng quý.
- Đặt các định danh nguồn được nêu tên trong tên lớp, không bao giờ các giá trị bí mật.
