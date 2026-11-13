---
id: ml-system-design
title: ML System Design, Drift and Feature Stores
code: MS
subtitle: Định khung tác vụ, tính giá phục vụ, vượt các đường cơ sở, triển khai an toàn, bắt drift và độ lệch huấn luyện-phục vụ.
hue: 220
sources: phases/02-ml-fundamentals/01-what-is-machine-learning, phases/02-ml-fundamentals/19-ml-system-design, phases/02-ml-fundamentals/20-model-monitoring-and-drift, phases/02-ml-fundamentals/21-feature-stores-and-training-serving-skew
source_hash: 89d7b8dde8c0353a
---

## One definition, two readers
type: architecture
from: phases/02-ml-fundamentals/21-feature-stores-and-training-serving-skew/docs/en.md

```arch
node | raw | 1,1 | Raw events |
node | reg | 2,1 | Registry | feature definitions
node | off | 3,1 | Offline store | history with timestamps
node | pit | 4,1 | Point-in-time join | labels to training set
node | on | 3,2 | Online store | latest value per entity
node | serve | 2,2 | Serving request | a few milliseconds
node | log | 2,3 | Logged features | serving time
node | skew | 4,3 | Skew check | mismatch rate per feature
edge | raw | reg |
edge | reg | off | backfill
edge | off | pit |
edge | off | on | materialize
edge | on | serve |
edge | serve | log |
edge | log | skew |
edge | pit | skew |
```

## From goal to safe launch
type: flow
from: phases/02-ml-fundamentals/19-ml-system-design/docs/en.md

1. **Tác vụ**: nêu tên dự đoán, thực thể, chân trời và quyết định sử dụng nó.
2. **Các thước đo**: chọn các thước đo ngoại tuyến, trực tuyến, kinh doanh và guardrail trước mô hình.
3. **Các đường cơ sở**: đơn giản, heuristic và hệ thống hiện tại. Đặt một mức tăng tối thiểu trước.
4. **Dữ liệu**: kiểm tra nguồn nhãn, độ trễ nhãn và rằng mọi đặc trưng tồn tại tại thời điểm dự đoán.
5. **Các ngân sách**: đặt độ trễ p99, QPS đỉnh, chi phí mỗi ngày và mức lỗi thời.
6. **Shadow**: mô hình mới chấm điểm một bản sao của lưu lượng trực tiếp. Không ai sử dụng đầu ra của nó.
7. **Canary**: các quyết định thực cho 1 đến 5 phần trăm lưu lượng. Hoàn tác khi vi phạm một guardrail.
8. **Kiểm thử A/B**: chia ngẫu nhiên người dùng. Đo thước đo kinh doanh bằng một kiểm định thống kê.

## Toolkit calls
type: task-table
from: phases/02-ml-fundamentals/19-ml-system-design/code/main.py, phases/02-ml-fundamentals/20-model-monitoring-and-drift/code/main.py, phases/02-ml-fundamentals/21-feature-stores-and-training-serving-skew/code/main.py

| Tác vụ | Mã |
|---|---|
| Phương án rẻ nhất trong ngân sách | `choose_serving(workload, costs)` |
| Mức tăng so với đường cơ sở tốt nhất | `compare_to_baselines(..., min_lift=0.02)` |
| Chấm điểm một tài liệu thiết kế | `review_design_doc(doc, ready_score=0.85)` |
| Drift số, các bin thập phân vị | `psi(reference, current, bins=10)` |
| Khoảng cách CDF lớn nhất | `ks_statistic(sample_a, sample_b)` |
| Drift phân loại | `chi_square_test(reference_counts, current_counts)` |
| As-of join với TTL | `point_in_time_join(labels, rows, ttl_days)` |
| So sánh các đặc trưng được ghi nhật ký | `detect_skew(training, serving, features)` |

## Price batch and online serving
type: annotated-code
lang: python
from: phases/02-ml-fundamentals/19-ml-system-design/code/main.py

```python
refresh_hours = workload.max_staleness_hours - costs.batch_job_hours
if refresh_hours <= 0:                       # job longer than the limit
    return ServingPlan("batch", False, ...)
runs_per_day = 24.0 / refresh_hours
predictions = workload.entities * runs_per_day
dollars = (predictions / 1e6 * costs.batch_dollars_per_million
    + workload.requests_per_day / 1e6 * costs.lookup_dollars_per_million)
replicas = max(costs.min_replicas, math.ceil(workload.peak_qps / costs.replica_qps))
dollars = replicas * costs.replica_dollars_per_hour * 24.0   # online pays for idle
feasible = costs.online_latency_ms <= workload.latency_budget_ms
```

## Commands
type: command-table
from: phases/02-ml-fundamentals/19-ml-system-design/docs/en.md, phases/02-ml-fundamentals/20-model-monitoring-and-drift/docs/en.md, phases/02-ml-fundamentals/21-feature-stores-and-training-serving-skew/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `python3 code/main.py` | Chạy từng bản minh họa bài học bằng thư viện chuẩn |
| `python3 code/main.py my_design_doc.json` | Đánh giá tài liệu thiết kế của riêng bạn |
| `stats.ks_2samp(reference_amounts, current_amounts)` | Thống kê KS và p-value trong scipy |
| `stats.chi2_contingency(table)` | Thống kê chi-square, p-value và dof |
| `DummyClassifier(strategy="most_frequent")` | Đường cơ sở lớp đa số |
| `feast apply` | Đăng ký các định nghĩa đặc trưng trong Feast |
| `feast materialize-incremental <end time>` | Sao chép các giá trị mới nhất vào kho trực tuyến |
| `store.get_historical_features(entity_df=...)` | Các đặc trưng huấn luyện đúng thời điểm |

## Drift and skew formulas
type: concepts
from: phases/02-ml-fundamentals/20-model-monitoring-and-drift/docs/en.md, phases/02-ml-fundamentals/19-ml-system-design/docs/en.md

- **Drift hiệp biến**: `P(x)` thay đổi. Các bộ giám sát đầu vào thấy nó.
- **Drift tiên nghiệm**: `P(y)` thay đổi. Các bộ giám sát dự đoán và kết quả thấy nó.
- **Drift khái niệm**: `P(y | x)` thay đổi. Chỉ các bộ giám sát kết quả thấy nó.
- **PSI**: $\sum (\text{current} - \text{reference}) \cdot \ln(\text{current} / \text{reference})$ trên các bin.
- **KS D**: khoảng cách lớn nhất giữa hai CDF thực nghiệm. 0 cho giống hệt, 1 cho không chồng lấp.
- **Cramér's V**: căn bậc hai của chi2 / grand_total cho một bảng hai hàng.
- **Định luật Little**: đang xử lý = thông lượng nhân độ trễ. 400 rps ở 50 ms là 20.
- **Mức tăng**: điểm mô hình trừ điểm đường cơ sở mạnh nhất.

## Defaults and numbers
type: defaults
from: phases/02-ml-fundamentals/20-model-monitoring-and-drift/code/main.py, phases/02-ml-fundamentals/20-model-monitoring-and-drift/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `family_alpha` | 0.01 | Bonferroni, 0.005 cho mỗi trong hai kiểm định |
| `psi_warn` | 0.10 | PSI dưới 0.1 ổn định |
| `psi_drift` | 0.25 | Trên 0.25 là một dịch chuyển đáng kể |
| `ks_drift` | 0.10 | D phải vượt và p dưới alpha |
| `min_cramers_v` | 0.10 | Kích thước hiệu ứng cho các danh mục |
| `patience` | 2 | Các cửa sổ drift liên tiếp trước một cảnh báo |
| `window_size` | 500 | step=250, label_delay=500 |
| Chặn tỷ phần PSI | 0.0001 | Ngăn một log vô hạn |

## Failures and fixes
type: troubleshooting
from: phases/02-ml-fundamentals/19-ml-system-design/docs/en.md, phases/02-ml-fundamentals/20-model-monitoring-and-drift/docs/en.md, phases/02-ml-fundamentals/21-feature-stores-and-training-serving-skew/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Dịch vụ mô hình hết thời gian chờ | Không có kế hoạch cho thất bại | Dùng đường cơ sở heuristic |
| Job batch hằng đêm thất bại | Các điểm số bị thiếu | Phục vụ các điểm tốt cuối cùng, rồi quy tắc |
| Phân phối điểm nhảy vọt | Các quyết định sai ở quy mô lớn | Tạm dừng các hành động và cảnh báo một người |
| Các đầu vào drift, độ chính xác ổn định | Drift hiệp biến | Thường không cần gì. Theo dõi kết quả |
| Độ chính xác giảm, các đầu vào yên tĩnh | Drift khái niệm | Thu thập các nhãn mới, rồi huấn luyện lại |
| Ngoại tuyến 0.948, trực tiếp kém hơn | Join ngây thơ đọc các hàng tương lai | Join đúng thời điểm |
| Mặc định phục vụ -1, huấn luyện 365 | Hai đường mã | Một định nghĩa registry |
| 60 cảnh báo giả mỗi ngày | 50 đặc trưng hằng giờ ở 0.05 | Bonferroni, kích thước hiệu ứng, tính bền bỉ |

## Abbreviations
type: glossary
from: phases/02-ml-fundamentals/19-ml-system-design/docs/en.md, phases/02-ml-fundamentals/20-model-monitoring-and-drift/docs/en.md, phases/02-ml-fundamentals/21-feature-stores-and-training-serving-skew/docs/en.md

- **PSI**: Chỉ số ổn định quần thể. Từ chấm điểm tín dụng.
- **KS**: Kolmogorov-Smirnov. Kiểm định hai mẫu trên các CDF. Không cần các bin.
- **TTL**: thời gian sống. Một giá trị cũ hơn được tính là thiếu.
- **QPS**: các truy vấn mỗi giây. Tính quy mô cho đỉnh, không phải trung bình.
- **p99**: độ trễ mà 99 trong 100 yêu cầu giữ dưới.
- **CBPE**: Ước tính hiệu năng dựa trên độ tin cậy. Thất bại trên drift khái niệm.

## Questions
type: qa
from: phases/02-ml-fundamentals/01-what-is-machine-learning/docs/en.md, phases/02-ml-fundamentals/19-ml-system-design/docs/en.md, phases/02-ml-fundamentals/21-feature-stores-and-training-serving-skew/docs/en.md, phases/02-ml-fundamentals/20-model-monitoring-and-drift/docs/en.md

- **Khi nào không dùng ML?** Một quy tắc ngắn hoạt động, không có nhãn, không ai hành động, hoặc một lỗi là không thể chấp nhận.
- **Tại sao không AUC?** Nó lấy trung bình trên các ngưỡng bạn không bao giờ dùng. Thay vào đó, khớp quyết định.
- **Chia dữ liệu như thế nào?** Huấn luyện 60-80%, xác thực 10-20%, kiểm thử 10-20%. Giữ riêng giai đoạn mới nhất.
- **Phá một vòng lặp phản hồi như thế nào?** Giữ một phần giữ riêng ngẫu nhiên không bao giờ nhận can thiệp.
- **Tìm nguyên nhân độ lệch như thế nào?** So sánh lần đọc trực tuyến, tính toán mới và đường mã thứ hai.
- **Sau huấn luyện lại?** Kiểm thử trên các nhãn gần đây, shadow và canary, rồi đặt lại cửa sổ tham chiếu.
