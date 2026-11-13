---
id: time-series
title: Time Series Fundamentals
code: TS
subtitle: Kiểm tra tính dừng, xây dựng các đặc trưng trễ, xác thực walk-forward, đánh bại các baseline ngây thơ. Các bước đi ngẫu nhiên và chuỗi Markov.
hue: 170
sources: phases/02-ml-fundamentals/15-time-series, phases/01-math-foundations/22-stochastic-processes, phases/02-ml-fundamentals/16-anomaly-detection
source_hash: 32f26254a2e7a0f0
---

## From series to honest forecast
type: architecture
from: phases/02-ml-fundamentals/15-time-series/docs/en.md, phases/02-ml-fundamentals/15-time-series/code/time_series.py

```arch
node | raw | 1,1 | Raw series | plot it first
node | stat | 2,1 | Stationarity check | rolling mean and std
node | diff | 3,1 | Differencing | at most two rounds
node | lags | 4,1 | Lag features | values at t-1 or earlier
node | wf | 4,2 | walk_forward_split | train before test
node | model | 3,2 | Model | Ridge, SimpleAR, ARIMA
node | base | 2,2 | Baselines | persistence, seasonal naive
node | score | 1,2 | Score | MAE, RMSE, MAPE
edge | raw | stat |
edge | stat | diff | drifts
edge | diff | lags |
edge | lags | wf |
edge | wf | model | folds
edge | model | base | must beat
edge | base | score |
```

## Walk-forward validation
type: flow
from: phases/02-ml-fundamentals/15-time-series/docs/en.md

1. **Huấn luyện**: fit trên dữ liệu đến thời điểm t.
2. **Dự đoán**: dự báo t+1, hoặc t+1 đến t+k cho nhiều bước.
3. **Trượt**: di chuyển cửa sổ về phía trước.
4. **Lặp lại**: mỗi fold kiểm thử đến sau tất cả dữ liệu huấn luyện của nó.
5. **Cửa sổ mở rộng**: tập huấn luyện tăng. Sử dụng nó khi dữ liệu cũ vẫn liên quan.
6. **Cửa sổ trượt**: kích thước cố định. Sử dụng nó khi thế giới thay đổi và dữ liệu cũ gây hại.

## Tasks in code
type: task-table
from: phases/02-ml-fundamentals/15-time-series/code/time_series.py

| Tác vụ | Mã |
|---|---|
| Loại bỏ một xu hướng | `difference(series, order=1)` |
| Các thống kê cuộn và một phán quyết | `check_stationarity(series, window=50)` |
| ACF đến một độ trễ | `autocorrelation(series, max_lag=20)` |
| Chuỗi thành X và y | `make_lag_features(series, n_lags)` |
| Các fold theo thứ tự thời gian | `walk_forward_split(n_samples, n_splits=5, min_train=50)` |
| AR trên các đặc trưng trễ | `SimpleAR(n_lags=5).fit_series(series)` |
| Nhiều bước đệ quy | `forecast(last_values, n_steps)` |
| Sai số phần trăm, bỏ qua các giá trị không | `mape(y_true, y_pred)` |

## Library versions
type: annotated-code
lang: python
from: phases/02-ml-fundamentals/15-time-series/docs/en.md

```python
X, y = make_lag_features(series, n_lags=10)
for train_idx, test_idx in walk_forward_split(len(X)):
    model = Ridge(alpha=1.0)
    model.fit(X[train_idx], y[train_idx])
    predictions = model.predict(X[test_idx])
model = ARIMA(train_series, order=(5, 1, 2))      # p, d, q
fitted = model.fit()
forecast = fitted.forecast(steps=30)            # 30 steps ahead
tscv = TimeSeriesSplit(n_splits=5)                # sklearn walk-forward
scores = cross_val_score(model, X, y, cv=TimeSeriesSplit(n_splits=5))
```

## Core definitions
type: concepts
from: phases/02-ml-fundamentals/15-time-series/docs/en.md

- **Các thành phần**: xu hướng, tính mùa vụ và phần dư. Một phần dư nhiễu trắng nghĩa là phân tách hoạt động.
- **Dừng**: trung bình, phương sai và tự tương quan không thay đổi theo thời gian.
- **Lấy sai phân**: $\text{diff}[t] = \text{value}[t] - \text{value}[t-1]$
- **ACF**: tương quan của chuỗi với một bản sao có độ trễ. Sử dụng các độ trễ đến nơi nó không đáng kể.
- **PACF**: tự tương quan tại độ trễ k sau khi ảnh hưởng của các độ trễ ngắn hơn được loại bỏ.
- **ARIMA(p, d, q)**: p giá trị trước đây, d vòng lấy sai phân, q lỗi trước đây.
- **MAE / RMSE / MAPE**: sai số tuyệt đối trung bình, căn sai số bình phương, sai số phần trăm.
- **Căn chỉnh mục tiêu**: mục tiêu tại t. Mọi đặc trưng sử dụng t-1 hoặc trước đó.

## Pick an approach
type: command-table
from: phases/02-ml-fundamentals/15-time-series/docs/en.md

| Lệnh | Chức năng |
|---|---|
| Các đặc trưng trễ + ML | Nhiều đặc trưng bên ngoài. Khởi đầu mạnh nhất với boosting |
| ARIMA | Một chuỗi đơn biến, ngắn hạn. SARIMA cho các mùa |
| Làm trơn hàm mũ | Xu hướng đơn giản + tính mùa vụ với Holt-Winters |
| Các mạng neural | Các chuỗi dài, nhiều chuỗi |
| Dự báo đệ quy | Đưa các dự đoán trở lại. Sử dụng cho 1-5 bước |
| Dự báo trực tiếp | Một mô hình mỗi chân trời. Sử dụng cho các chân trời dài |
| Nhiều đầu ra | Một mô hình xuất tất cả các chân trời |

## Defaults and numbers
type: defaults
from: phases/02-ml-fundamentals/15-time-series/docs/en.md, phases/02-ml-fundamentals/15-time-series/code/time_series.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Cửa sổ `check_stationarity` | 50 | Kích thước cửa sổ cuộn |
| Giới hạn dịch chuyển trung bình | 0.5 | Nhân độ lệch chuẩn chuỗi, nửa đối chiếu với nửa |
| Giới hạn tỷ lệ phương sai | 2.0 | Trên nó, được gắn cờ không dừng |
| p-value ADF | 0.05 | Dưới nó, bác bỏ không dừng |
| `max_lag` | 20 | Mặc định tự tương quan |
| `n_splits`, `min_train` | 5 | min_train=50 hàng trước kiểm thử đầu tiên |
| Các cửa sổ cuộn | 7 và 14 | Trung bình, độ lệch chuẩn, tối thiểu, tối đa theo ngày |
| Tính mùa vụ hằng tuần | độ trễ 7 | Có thể cả 14 |

## Mistakes and fixes
type: troubleshooting
from: phases/02-ml-fundamentals/15-time-series/docs/en.md, phases/02-ml-fundamentals/15-time-series/code/time_series.py

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| MSE chia ngẫu nhiên thấp hơn | Rò rỉ tương lai | Walk-forward hoặc chia theo thời gian |
| Backtest gần hoàn hảo | Đặc trưng tại thời điểm t được bao gồm | Kiểm toán mọi căn chỉnh đặc trưng |
| Bỏ lỡ mẫu mùa vụ | Tập kiểm thử ngắn hơn một chu kỳ | Giữ lại một chu kỳ mùa vụ đầy đủ |
| Doanh thu tăng gấp đôi, mô hình chậm theo | Thang tuyệt đối thay đổi | Mô hình hóa thay đổi phần trăm |
| Overfit với nhiều độ trễ | "Nhiều lịch sử hơn tốt hơn" | Chọn các độ trễ từ ACF |
| Mô hình tuyến tính drift | Xu hướng chưa được loại bỏ | Lấy sai phân trước, mô hình hóa sau |
| Thua seasonal naive | Rò rỉ, đánh giá sai, hoặc chuỗi ngẫu nhiên | Sửa lỗi trước tinh chỉnh |
| Các lỗi tăng trong production | Thế giới thay đổi | Huấn luyện lại trên dữ liệu gần đây |

## Stochastic processes in code
type: annotated-code
lang: python
from: phases/01-math-foundations/22-stochastic-processes/code/stochastic.py, phases/01-math-foundations/22-stochastic-processes/docs/en.md

```python
positions = random_walk_1d(n_steps, seed=None)    # std grows as sqrt(n)
mc = MarkovChain(P, state_names=names)            # rows of P sum to 1
pi = mc.stationary_distribution()                 # left eigenvector, eigenvalue 1
states = mc.simulate(start_state=0, n_steps=100000, seed=42)
traj = langevin_dynamics(grad_U, x0, dt, temperature, n_steps)
samples, acc_rate = metropolis_hastings(
    target_log_prob=bimodal_log_prob,
    proposal_std=2.0, x0=np.array([0.0]), n_samples=100000, seed=42)
samples_flat = samples[10000:, 0]                 # burn-in discarded
```

## Random walks and Markov chains
type: concepts
from: phases/01-math-foundations/22-stochastic-processes/docs/en.md

- **Bước đi ngẫu nhiên**: trung bình 0, độ lệch chuẩn $\sqrt{n}$. 10000 bước cho khoảng 100.
- **Tính chất Markov**: trạng thái tiếp theo chỉ phụ thuộc trạng thái hiện tại.
- **Phân phối dừng**: $\pi P = \pi$. Chuỗi thời tiết cho [0.55, 0.18, 0.27].
- **Hội tụ**: cần một chuỗi bất khả quy và phi chu kỳ.
- **Spectral gap**: 1 trừ trị riêng thứ hai. Một gap 0.2 trộn trong khoảng 5 bước.
- **Bước Brown**: $B(t + dt) = B(t) + \sqrt{dt} \, z$
- **Langevin**: $x_{t+1} = x_t - dt \, \nabla U(x_t) + \sqrt{2 T \, dt} \, z_t$
- **Metropolis-Hastings**: chấp nhận với $\min(1, a)$. Nhắm khoảng 23% chấp nhận.

## Anomalies in time
type: tips
from: phases/02-ml-fundamentals/16-anomaly-detection/docs/en.md

- 90 độ bình thường vào mùa hè và bất thường vào mùa đông. Các bất thường theo ngữ cảnh cần các đặc trưng thời gian.
- Các bất thường tập thể cần các phương pháp nhận biết chuỗi. Năm mươi lần đăng nhập thất bại liên tiếp là một cuộc tấn công.
- Thêm các thống kê cuộn, tỷ lệ và đặc trưng thời gian từ sự kiện cuối.
- Các thống kê cuộn trên 30 ngày cần 30 ngày lịch sử được đệm tại thời điểm chấm điểm.
- Theo dõi phân phối điểm bất thường. Một ngưỡng cố định drift lỗi thời.

## Questions
type: qa
from: phases/02-ml-fundamentals/15-time-series/docs/en.md

- **Tại sao không k-fold?** Các mẫu không độc lập. Các fold ngẫu nhiên làm rò rỉ tương lai vào huấn luyện.
- **Bao nhiêu lần sai phân?** Hầu hết các chuỗi thực cần tối đa hai vòng.
- **Bao nhiêu độ trễ?** Sử dụng ACF. Các đỉnh tại độ trễ 12 trên dữ liệu hằng tháng nghĩa là tính mùa vụ hằng năm.
- **Các cây có cần lấy sai phân không?** Các mô hình cây xử lý các xu hướng. Các mô hình tuyến tính cần tính dừng.
- **Doanh thu lệch?** Dự báo trong không gian log, rồi lấy hàm mũ.
- **Baseline nào trước?** Giá trị cuối, rồi seasonal naive, rồi trung bình trượt.
