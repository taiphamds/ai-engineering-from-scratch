# Evidence: cheatsheets/ml-evaluation-metrics.md

Abbreviations: P2 = phases/02-ml-fundamentals. EV = P2/09-model-evaluation, BV = P2/10-bias-variance, HT = P2/12-hyperparameter-tuning, IM = P2/17-imbalanced-data. d = docs/en.md. EVc = EV/code/evaluation.py, BVc = BV/code/bias_variance.py, IMc = IM/code/imbalanced.py.

## Diagnose train and test error (troubleshooting)
- huấn luyện cao, kiểm thử cao: độ chệch, thêm đặc trưng, mô hình phức tạp, ít regularization hơn: BV/d:158
- huấn luyện thấp, kiểm thử cao: phương sai, thêm dữ liệu, regularization, mô hình đơn giản hơn: BV/d:159
- huấn luyện giảm, kiểm thử tăng: dừng sớm: BV/d:161
- cả hai phẳng và cao, thêm dữ liệu sẽ KHÔNG giúp, thay mô hình: BV/d:233, 235
- khoảng cách lớn vẫn thu hẹp, thu thập thêm dữ liệu: BV/d:232, 235
- độ chính xác 99% vô dụng, dùng precision, recall, F1, AUPRC, MCC: EV/d:137, IM/d:13, 42
- scaler fit trước khi chia, tiền xử lý bên trong một Pipeline: EV/d:135, HT/d:523
- giá trị tốt nhất tại biên tìm kiếm, mở rộng khoảng: HT/d:527

## Split, tune, report (architecture)
- Toàn bộ tập dữ liệu: EV/d:29
- Tập huấn luyện 60-70%: EV/d:30
- Tập xác thực 15-20%: EV/d:31
- Tập kiểm thử 15-20%, dùng một lần: EV/d:32, EV/d:47
- Fit mô hình: EV/d:33
- Tinh chỉnh các siêu tham số, chọn các mô hình: EV/d:35, EV/d:46
- Mô hình cuối cùng: EV/d:37
- Báo cáo hiệu năng: EV/d:38

## Metric formulas (concepts)
- độ chính xác, gây hiểu lầm khi mất cân bằng: EV/d:103
- precision, các dương tính giả tốn kém: EV/d:104
- recall, các âm tính giả tốn kém: EV/d:105
- F1 trung bình điều hòa: EV/d:106
- F-beta, beta > 1 recall, F2 gian lận: IM/d:52
- MCC, -1 đến +1: IM/d:56
- AUC-ROC 0.5 ngẫu nhiên, 1.0 hoàn hảo: EV/d:107
- AUPRC ngẫu nhiên bằng tỷ lệ lớp dương: IM/d:54
- RMSE cùng đơn vị, MAE bền vững: EV/d:112-113
- Bias^2 + Variance + nhiễu: BV/d:61-65

## Fix a model step by step (flow)
1. huấn luyện, tính sai số huấn luyện và kiểm thử: BV/d:425
2. cả hai cao, độ chệch, chuyển đến bước 4: BV/d:426
3. huấn luyện thấp kiểm thử cao, phương sai, đường cong học, regularization: BV/d:427
4. đường cong xác thực, khoảng tối ưu: BV/d:428
5. đường cong học tại khoảng tối ưu, khoảng cách: BV/d:429
6. Ridge/Lasso alpha với cross_val_score, sai số CV thấp nhất: BV/d:430

## Cross-validate and tune (annotated-code)
- cross_val_score với StratifiedKFold(5), scoring="f1": EV/d:645
- param_dist loguniform(1e-4, 0.5), randint(2, 10), randint(50, 500): HT/d:499-503
- thang log cho tốc độ học: HT/d:519
- RandomizedSearchCV, n_iter=100, cv=5, neg_mean_squared_error, n_jobs=-1: HT/d:505-513
- search.fit, search.best_params_: HT/d:514-515
- outer_scores = cross_val_score(inner_cv, X, y, cv=5, ...): HT/d:216-217

## Search strategies (command-table)
- tìm kiếm lưới, hàm mũ: HT/d:40
- tìm kiếm ngẫu nhiên, nhiều giá trị duy nhất hơn mỗi ngân sách: HT/d:59
- Bayesian, surrogate + acquisition, ít lần đánh giá hơn 2-5x: HT/d:98-108
- Hyperband nhanh hơn 10-50x: HT/d:117-119
- MedianPruner, trung vị của các lần thử hoàn tất tại cùng bước: HT/d:489
- GridSearchCV: HT/d:493
- RandomizedSearchCV, n_jobs=-1 mọi lõi: HT/d:493, 519
- trial.suggest_float, log=True: HT/d:429, 451

## Pick an imbalance fix (defaults)
- < 70/30 nhẹ, các trọng số lớp trước: IM/d:197
- 70/30 đến 95/5 vừa, SMOTE + các trọng số lớp: IM/d:198, SMOTE + tinh chỉnh ngưỡng: IM/d:66
- > 95/5 nặng, kết hợp nhiều chiến lược: IM/d:199, 67
- < 1000 mẫu, oversample hoặc SMOTE, tránh undersampling: IM/d:203
- 1000-10000, SMOTE + tinh chỉnh ngưỡng: IM/d:204
- > 10000, undersampling ổn, hoặc các trọng số lớp: IM/d:205

## Numbers to know (defaults)
- K = 5 hoặc 10: EV/d:88
- ngưỡng 0.5, tối ưu thấp hơn khi mất cân bằng: IM/d:159
- 60 lần thử ngẫu nhiên, 95% trong 5%: HT/d:81
- Hyperband 81 cấu hình, 1 epoch, một phần ba đứng đầu: HT/d:119
- 675 lần fit, 5 x 5 x 27: HT/d:223
- n_bootstrap=200: BVc:36, BV/d:297
- SMOTE k=5, n_synthetic=100: IMc:29
- trọng số dương 10.0 cho 1000 mẫu với 50 dương: IM/d:141-143

## Questions (qa)
- phân tầng bảo toàn phân phối lớp: EV/d:90
- tập kiểm thử dùng một lần: EV/d:47, 143
- chỉ 1-2 trong 6 quan trọng: HT/d:78
- bagging phương sai cao, boosting độ chệch cao: BV/d:195
- các trọng số bằng oversampling theo kỳ vọng: IM/d:155
- ngưỡng nội suy p ~ n tệ nhất: BV/d:136, 139
- CV lồng hoặc tập kiểm thử chưa đụng tới: HT/d:525

## Tips (tips)
- chia trước, rồi tiền xử lý: EV/d:135
- tốc độ học trước, thang log: HT/d:227-229
- dừng sớm thay vì n_estimators: HT/d:231
- 60% ngân sách cho 2 đứng đầu: HT/d:233
- các mặc định, thô 20-50, tinh 50-100: HT/d:167-170
- quét các ngưỡng 0.0 đến 1.0, chọn F1 tốt nhất: IM/d:163-166

## From-scratch functions (task-table)
- stratified_kfold_split(y, k=5, seed=42): EVc:46
- auc_roc(y_true, y_scores): EVc:151
- smote(X_minority, k=5, n_synthetic=100, seed=42): IMc:29
- compute_class_weights(y): IMc:114
- find_optimal_threshold(y_true, y_probs, metric="f1"): IMc:158
