# Evidence: cheatsheets/feature-engineering.md

Abbreviations: P2 = phases/02-ml-fundamentals. L08 = P2/08-feature-engineering, L11 = P2/11-ensemble-methods, L13 = P2/13-ml-pipelines, L18 = P2/18-feature-selection. d = docs/en.md. FE = L08/code/features.py, EN = L11/code/ensembles.py, PL = L13/code/pipeline.py, FS = L18/code/feature_selection.py.

## One pipeline for mixed columns (architecture, 6 nodes, 6 edges)
- Dữ liệu huấn luyện, chỉ fit trên dữ liệu huấn luyện: L13/d:41, 66-70
- numeric_pipe, điền khuyết trung vị và đổi tỷ lệ: L13/d:112-115
- categorical_pipe, điền khuyết most_frequent và one-hot: L13/d:117-120
- ColumnTransformer, bước preprocess: L13/d:122-128
- Mô hình GradientBoostingClassifier: L13/d:129
- Dự đoán, transform rồi predict: L13/d:97-99

## Build it in sklearn (annotated-code, 14 lines)
- numeric_pipe với SimpleImputer(strategy="median") và StandardScaler(): L13/d:112-115
- categorical_pipe với SimpleImputer(strategy="most_frequent") và OneHotEncoder(handle_unknown="ignore"): L13/d:117-120
- thành phố chưa thấy cho một vector không: L13/d:133
- preprocessor ColumnTransformer với các cột num và cat: L13/d:122-125
- full_pipeline với preprocess và GradientBoostingClassifier(): L13/d:127-130

## What fit and predict do (flow, 6 steps)
1. chia trước fit, X_train, X_test = X[:800], X[800:]: L13/d:64-71
2. scaler gọi fit_transform trên X_train: L13/d:93-94
3. mô hình gọi fit trên X_train đã đổi tỷ lệ: L13/d:95
4. scaler gọi transform, không phải fit_transform: L13/d:97-98
5. mô hình gọi predict trên X_test đã đổi tỷ lệ: L13/d:99
6. mỗi fold fit bộ tiền xử lý trên phần chia huấn luyện riêng của nó: PL:446, L13/d:44, 315

## Transform and encode tasks (task-table, 8)
- min_max_scale(values): FE:5, đổi tỷ lệ về [0, 1]: L08/d:48
- standardize(values): FE:13, trung bình 0 độ lệch chuẩn 1: L08/d:48
- log_transform(values), log(v + 1): FE:21-22
- bin_values(values, n_bins=5): FE:25
- polynomial_features(row, degree=2): FE:39
- target_encode(feature_values, target_values, smoothing=10): FE:71
- add_missing_indicator(values): FE:177
- tfidf(documents) trả về vectors, vocab: FE:109, 143

## Feature selection tasks (task-table, 8)
- variance_threshold(X, threshold=0.01): FS:37
- mutual_information(X, y, n_bins=10): FS:52
- rfe(X, y, n_features_to_select=5, ...): FS:91
- l1_feature_selection(X, y, alpha=0.1, ...): FS:119
- tree_importance(X, y, n_trees=50, ...): FS:200
- RFE(LogisticRegression(), n_features_to_select=10): L18/d:484
- SelectFromModel(Lasso(alpha=0.01)): L18/d:488
- rf.feature_importances_: L18/d:494

## Ensembles: use X when (command-table, 6)
- Bagging / Random Forest, phương sai, dữ liệu nhiễu, nhiều đặc trưng: L11/d:301
- AdaBoost, độ chệch, dữ liệu sạch, nhạy với các ngoại lệ: L11/d:302
- Gradient Boosting, độ chệch, dữ liệu bảng, dễ overfit: L11/d:303
- XGBoost / LightGBM, cả hai, dữ liệu bảng trong production, bắt đầu với các mặc định: L11/d:304, 312
- Stacking, cả hai, 1-2% cuối, các meta-feature cross-validation: L11/d:305, 175
- Bỏ phiếu mềm lấy trung bình các xác suất: L11/d:182, 306

## Boosting loops (annotated-code, 8 lines)
- weights = np.full(n, 1 / n): EN:67
- err = np.clip(err, 1e-10, 1 - 1e-10): EN:75
- alpha = 0.5 * np.log((1 - err) / err): EN:77, sai số thấp hơn alpha cao hơn: L11/d:114
- weights *= np.exp(-alpha * y * pred): EN:78, các mẫu bị phân loại sai nhận trọng số cao hơn: L11/d:114
- weights /= weights.sum(): EN:79
- self.initial_pred = np.mean(y): EN:175
- residuals = y - current_pred: EN:179, các phần dư sai số bình phương: L11/d:135
- current_pred += self.lr * update: EN:183, co rút: L11/d:137

## Defaults and numbers (defaults, 8)
- smoothing 10: FE:71, kéo về trung bình toàn cục: FE:82-84, L08/d:202-204
- ngưỡng remove_correlated 0.9: FE:241
- AdaBoostScratch n_estimators 50: EN:60
- GradientBoostingScratch 100, learning_rate=0.1, max_depth=3: EN:167
- BaggingClassifier 20, n_estimators=20, max_depth=5: EN:197
- tốc độ học 0.01 đến 0.3, nhỏ hơn cần nhiều cây hơn: L11/d:137
- bootstrap 63.2%, 36.8% ngoài túi: L11/d:66
- sqrt(n_features) và n_features / 3: L11/d:70

## Pipeline failures (troubleshooting, 7)
- fit trên toàn bộ dữ liệu, Pipeline với cross_val_score: L13/d:254
- các phép biến đổi bên ngoài pipeline, một đối tượng Pipeline: L13/d:255, 259
- các danh mục không rõ, OneHotEncoder(handle_unknown="ignore"): L13/d:256
- các tên cột hardcode, các danh sách từ cấu hình: L13/d:257
- cột ID ngẫu nhiên xếp hạng cao, độ quan trọng hoán vị: L18/d:151
- rò rỉ mã hóa mục tiêu, chỉ fit trên huấn luyện, làm trơn: L08/d:64, 575
- các meta-feature stacking thông qua cross-validation: L11/d:175

## Formulas (concepts, 6)
- TF-IDF: L08/d:72-78
- thông tin tương hỗ, bằng không khi độc lập: L18/d:79-83
- loss L1 và alpha: L18/d:125-129
- bỏ phiếu đa số 21 ở 60% khoảng 74%, 101 cho 84%: L11/d:33
- chi phí RFE N - target, 500 xuống 10 là 490: L18/d:119
- sqrt(n) bin hoặc quy tắc Sturges: L18/d:87

## Questions (qa, 6)
- đổi tỷ lệ cho K-Means, KNN, SVM: L08/d:48
- chỉ báo thiếu cung cấp thông tin: L08/d:87
- MI so với tương quan, bậc hai hoặc tuần hoàn: L18/d:85
- bỏ phiếu mềm dùng độ tin cậy: L11/d:182
- lượt chạy có thể tái lập, bốn thứ: L13/d:200-205
- LightGBM hoặc XGBoost với các mặc định trước: L11/d:312
