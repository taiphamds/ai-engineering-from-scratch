# Evidence: cheatsheets/time-series.md

Abbreviations: L15 = phases/02-ml-fundamentals/15-time-series, L22 = phases/01-math-foundations/22-stochastic-processes, L16 = phases/02-ml-fundamentals/16-anomaly-detection. d = docs/en.md. TS = L15/code/time_series.py, ST = L22/code/stochastic.py.

## From series to honest forecast (architecture, 8 nodes, 7 edges)
- Chuỗi thô, vẽ nó trước: L15/d:418
- Kiểm tra tính dừng, trung bình và độ lệch chuẩn cuộn: L15/d:90, TS:36-58
- Lấy sai phân, tối đa hai vòng: L15/d:92-98
- Các đặc trưng trễ, t-1 hoặc trước đó: L15/d:123, 145
- walk_forward_split, huấn luyện trước kiểm thử: L15/d:262-273, TS:89
- Mô hình Ridge, SimpleAR, ARIMA: L15/d:280, 344, 354
- Các baseline persistence, seasonal naive: L15/d:408-414
- Chấm điểm MAE, RMSE, MAPE: L15/d:389-391

## Walk-forward validation (flow, 6 steps)
1. huấn luyện đến t: L15/d:181
2. dự đoán t+1 hoặc t+1 đến t+k: L15/d:182
3. trượt cửa sổ: L15/d:183
4. lặp lại, kiểm thử sau huấn luyện: L15/d:184-186
5. cửa sổ mở rộng, dữ liệu cũ liên quan: L15/d:188
6. cửa sổ trượt, dữ liệu cũ gây hại: L15/d:188

## Tasks in code (task-table, 8)
- difference(series, order=1): TS:29
- check_stationarity(series, window=50) trả về các thống kê cuộn và is_stationary: TS:36, 57
- autocorrelation(series, max_lag=20): TS:60
- make_lag_features(series, n_lags): TS:75
- walk_forward_split(n_samples, n_splits=5, min_train=50): TS:89
- SimpleAR(n_lags=5) và fit_series(series): TS:106-107, 122
- forecast(last_values, n_steps), đệ quy: TS:126-140
- mape(y_true, y_pred), mask các giá trị không: TS:151-153

## Library versions (annotated-code, 11 lines)
- make_lag_features(series, n_lags=10) với walk_forward_split và Ridge(alpha=1.0): L15/d:341-346
- ARIMA(train_series, order=(5, 1, 2)), fitted = model.fit(), fitted.forecast(steps=30): L15/d:354-356
- TimeSeriesSplit(n_splits=5): L15/d:368
- cross_val_score với cv=TimeSeriesSplit(n_splits=5): L15/d:381

## Core definitions (concepts, 8)
- xu hướng, tính mùa vụ, phần dư, nhiễu trắng: L15/d:80-82
- định nghĩa tính dừng: L15/d:86, 446
- công thức lấy sai phân: L15/d:94-96
- ACF và các độ trễ cho đến không đáng kể: L15/d:112, 117
- PACF: L15/d:449
- ARIMA(p, d, q): L15/d:194-198
- MAE, RMSE, MAPE: L15/d:389-391
- bẫy căn chỉnh mục tiêu: L15/d:145

## Pick an approach (command-table, 7)
- Các đặc trưng trễ + ML, các đặc trưng bên ngoài, bắt đầu gradient boosting: L15/d:206, 212
- ARIMA đơn biến ngắn hạn, SARIMA: L15/d:207
- Làm trơn hàm mũ, Holt-Winters: L15/d:208
- Các mạng neural, các chuỗi dài, nhiều chuỗi: L15/d:210
- Đệ quy, 1-5 bước: L15/d:218, 224
- Trực tiếp, các chân trời dài hơn: L15/d:220, 224
- Nhiều đầu ra: L15/d:222

## Defaults and numbers (defaults, 8)
- window 50: TS:36
- dịch chuyển trung bình 0.5 độ lệch chuẩn: TS:55, L15/d:317
- tỷ lệ phương sai 2.0: TS:55, L15/d:317
- p-value ADF 0.05: L15/d:108
- max_lag 20: TS:60
- n_splits 5, min_train=50: TS:89
- các cửa sổ cuộn 7 và 14: L15/d:396
- độ trễ 7, có thể 14: L15/d:143

## Mistakes and fixes (troubleshooting, 8)
- chia ngẫu nhiên MSE thấp hơn, rò rỉ tương lai: TS:284-285, L15/d:230
- các đặc trưng tương lai, kiểm toán căn chỉnh: L15/d:231
- giữ lại chu kỳ mùa vụ đầy đủ: L15/d:232, 422
- thang thay đổi, thay đổi phần trăm: L15/d:233
- quá nhiều độ trễ, sử dụng ACF: L15/d:234
- các mô hình tuyến tính cần tính dừng, lấy sai phân trước: L15/d:235, 420
- thua seasonal naive là một lỗi: L15/d:414
- các lỗi tăng, huấn luyện lại trên dữ liệu gần đây: L15/d:424

## Stochastic processes in code (annotated-code, 9 lines)
- random_walk_1d(n_steps, seed=None): ST:4, sqrt(n): L22/d:43
- MarkovChain(P, state_names=names): ST:143, các hàng cộng thành 1: L22/d:80
- mc.stationary_distribution(): ST:145, vector riêng trái: L22/d:297
- mc.simulate(start_state=0, n_steps=100000, seed=42): ST:150
- langevin_dynamics(grad_U, x0, dt, temperature, n_steps): ST:65, L22/d:448
- lần gọi metropolis_hastings với proposal_std=2.0, n_samples=100000, seed=42: ST:207-213
- samples[10000:, 0], burn-in: ST:215, L22/d:215

## Random walks and Markov chains (concepts, 8)
- trung bình 0, độ lệch chuẩn sqrt(n), 10000 bước khoảng 100: L22/d:41-51
- tính chất Markov: L22/d:68
- pi P = pi, [0.55, 0.18, 0.27]: L22/d:92-94
- bất khả quy và phi chu kỳ: L22/d:116-118
- spectral gap 0.2 khoảng 5 bước: L22/d:124, 388
- bước Brown: L22/d:152-154
- cập nhật Langevin: L22/d:162-164
- MH min(1, a), khoảng 23%: L22/d:205, 218

## Anomalies in time (tips, 5)
- bất thường theo ngữ cảnh, 90 độ mùa hè so với mùa đông, các đặc trưng thời gian: L16/d:34, 37
- các bất thường tập thể, nhận biết chuỗi, năm mươi lần đăng nhập thất bại: L16/d:35, 37
- các thống kê cuộn, tỷ lệ, thời gian từ sự kiện cuối: L16/d:402
- bộ đệm lịch sử 30 ngày: L16/d:426
- giám sát phân phối điểm, drift ngưỡng: L16/d:399, 427

## Questions (qa, 6)
- không độc lập, các phần chia ngẫu nhiên rò rỉ: L15/d:23, 149
- tối đa hai vòng: L15/d:98
- ACF độ trễ 12 tính mùa vụ hằng năm: L15/d:116, 143
- các cây xử lý các xu hướng, tuyến tính cần tính dừng: L15/d:235
- không gian log rồi lấy hàm mũ: L15/d:428
- các baseline giá trị cuối, seasonal naive, trung bình trượt: L15/d:410-412
