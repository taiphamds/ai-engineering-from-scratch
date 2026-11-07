# Evidence: cheatsheets/classical-ml.md

Abbreviations: 02 = phases/02-ml-fundamentals/02-linear-regression, 03 = phases/02-ml-fundamentals/03-logistic-regression, 04 = phases/02-ml-fundamentals/04-decision-trees, 05 = phases/02-ml-fundamentals/05-support-vector-machines, 06 = phases/02-ml-fundamentals/06-knn-and-distances, 07 = phases/02-ml-fundamentals/07-unsupervised-learning, 08 = phases/02-ml-fundamentals/08-feature-engineering, 09 = phases/02-ml-fundamentals/09-model-evaluation, 10 = phases/02-ml-fundamentals/10-bias-variance, 11 = phases/02-ml-fundamentals/11-ensemble-methods, 12 = phases/02-ml-fundamentals/12-hyperparameter-tuning, 13 = phases/02-ml-fundamentals/13-ml-pipelines, 14 = phases/02-ml-fundamentals/14-naive-bayes, 17 = phases/02-ml-fundamentals/17-imbalanced-data, 18 = phases/02-ml-fundamentals/18-feature-selection, D = docs/en.md.


## Fit a model (task-table, 8)
- Ridge(alpha=1.0): 02/D:513
- LogisticRegression(class_weight="balanced"): 17/D:480, 492
- RandomForestClassifier(n_estimators=100, random_state=42): 04/D:429
- SVC(kernel="rbf", C=1.0, gamma="scale"): 05/D:334
- LinearSVC(C=1.0, max_iter=10000) cho tập dữ liệu lớn: 05/D:344-350
- KNeighborsClassifier(n_neighbors=5, metric="euclidean"): 06/D:330
- KMeans(n_clusters=3, random_state=42).fit(data): 07/D:466
- DBSCAN(eps=1.5, min_samples=5).fit(data), điểm nhiễu: 07/D:467, 76

## Metrics (command-table, 6)
- Công thức độ chính xác, gây hiểu lầm khi mất cân bằng: 09/D:103
- Precision, dương tính giả tốn kém: 09/D:104
- Recall, âm tính giả tốn kém: 09/D:105
- F1 trung bình điều hòa: 09/D:106
- AUC-ROC 0.5 ngẫu nhiên, 1.0 hoàn hảo, không phụ thuộc ngưỡng: 09/D:107
- R bình phương, âm khi kém hơn trung bình: 09/D:114

## Key formulas (concepts, 8)
- MSE: 02/D:52-54
- Phương trình chuẩn, O(n^3) theo đặc trưng: 02/D:101-105
- Chi phí Ridge: 02/D:150-152
- Log loss, p = sigma(wx + b): 03/D:79-81, 102
- Gini, 0 = thuần: 04/D:51-53, 458
- Dạng hinge biên mềm: 05/D:113-115
- Kernel RBF: 05/D:180-185
- Phân tách bias, phương sai, nhiễu: 10/D:59-61

## Leak-free preprocessing (annotated-code, 13 lines)
- rò rỉ X_scaled = scaler.fit_transform(X): 13/D:56, chú thích 13/D:63
- X_train_scaled, X_test_scaled: 13/D:69-70
- Pipeline scaler + LogisticRegression: 13/D:84-87
- pipe.fit, pipe.predict và mỗi bước gọi gì: 13/D:89-100
- cross_val_score(full_pipe, df, y, cv=5, scoring="accuracy"): 13/code/pipeline.py:550. Fit mỗi fold: 13/D:44, 315

## ColumnTransformer pipeline (architecture, 7 nodes)
- DataFrame thô với cột số và phân loại: 13/code/pipeline.py:520-527
- các cột số age, income, score: 13/code/pipeline.py:541
- các cột phân loại city, plan: 13/code/pipeline.py:542
- SimpleImputer median, rồi StandardScaler: 13/D:113-116
- SimpleImputer most_frequent, rồi OneHotEncoder: 13/D:118-121
- ColumnTransformer nối cả hai: 13/D:105-106, 123-126, 345
- Mô hình GradientBoostingClassifier, predict: 13/D:128-131, 13/code/pipeline.py:545-548

## Validate without leakage (flow, 7)
1. tập kiểm thử được chạm đúng một lần: 09/D:47
2. K fold, phân tầng: 09/D:84-90
3. scaler fit_transform trên dữ liệu huấn luyện: 13/D:94
4. mô hình fit trên dữ liệu đã scale: 13/D:95
5. scaler transform trên dữ liệu giữ riêng, rồi dự đoán: 13/D:98-99
6. trung bình K điểm: 09/D:86
7. báo cáo trên tập kiểm thử: 09/D:47, 49

## Tune hyperparameters (annotated-code, 12 lines)
- param_dist với loguniform, randint: 12/D:496-503
- Đối số RandomizedSearchCV n_iter=100, cv=5, scoring, random_state=42, n_jobs=-1: 12/D:505-513
- n_jobs=-1 tất cả lõi CPU, loguniform cho tốc độ, randint cho số nguyên: 12/D:518
- search.fit, best_params_, -best_score_: 12/D:514-516

## Starting values (defaults, 8)
- ngưỡng 0.5, hạ cho mất cân bằng: 17/D:159
- K = 5 hoặc 10: 09/D:88
- sqrt(n_features), n_features / 3: 11/D:70
- 100 cây: 04/D:429 (n_estimators=100)
- learning_rate 0.1, điển hình 0.01 đến 0.3: 11/D:265, 137
- max_depth 3: 11/D:265
- Naive Bayes alpha 1.0 Laplace: 14/D:171
- ngoài túi 36.8%, validation không tốn thêm: 11/D:66

## Troubleshooting (8)
- sai số huấn luyện và kiểm thử cao, bias: 10/D:158
- huấn luyện thấp, kiểm thử cao, phương sai: 10/D:159
- sai số kiểm thử tăng, dừng sớm: 10/D:161
- fit trên toàn bộ dữ liệu, Pipeline với cross_val_score: 13/D:254
- crash loại mới, handle_unknown="ignore": 13/D:133, 256
- độ chính xác 99% với không dương tính: 17/D:33-38. Cách sửa trọng số lớp và ngưỡng: 17/D:139-160
- đặc trưng chưa scale cho SVM: 05/D:341. KNN cần scale: 06/D:371
- giá trị tốt nhất ở biên tìm kiếm: 12/D:527

## Questions (qa, 5)
- MSE không lồi với sigmoid, log loss lồi: 03/D:77, 89
- biên SVM phụ thuộc norm của w: 05/D:341
- L1 đẩy trọng số về không: 10/D:101
- thêm dữ liệu không sửa bias cao: 09/D:120, 10/D:233
- trọng số lớp bằng oversampling về kỳ vọng: 17/D:155

## Tips (6)
- quét learning rate trước: 12/D:227
- thang log cho learning rate và regularization: 12/D:229
- n_estimators cao với dừng sớm: 12/D:231
- cross-validation lồng nhau cho ước lượng cuối: 12/D:525
- chỉ báo was_this_missing trước điền khuyết: 08/D:87
- ngưỡng từ tập validation: 17/D:163

## Abbreviations (glossary, 4)
- AUC-ROC: 09/D:107
- SMOTE nội suy k-NN của mẫu thiểu số: 17/D:522
- GMM, gán mềm, EM: 07/D:98-102, 493
- RFE, huấn luyện xếp hạng cắt tỉa lặp lại: 18/D:526
