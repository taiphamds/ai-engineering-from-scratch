---
id: classical-ml
title: Classical Machine Learning
code: CM
subtitle: Fit, validation, tinh chỉnh và sửa mô hình hồi quy, phân loại và phân cụm bằng scikit-learn.
hue: 120
sources: phases/02-ml-fundamentals/02-linear-regression, phases/02-ml-fundamentals/03-logistic-regression, phases/02-ml-fundamentals/04-decision-trees, phases/02-ml-fundamentals/05-support-vector-machines, phases/02-ml-fundamentals/06-knn-and-distances, phases/02-ml-fundamentals/07-unsupervised-learning, phases/02-ml-fundamentals/08-feature-engineering, phases/02-ml-fundamentals/09-model-evaluation, phases/02-ml-fundamentals/10-bias-variance, phases/02-ml-fundamentals/11-ensemble-methods, phases/02-ml-fundamentals/12-hyperparameter-tuning, phases/02-ml-fundamentals/13-ml-pipelines, phases/02-ml-fundamentals/14-naive-bayes, phases/02-ml-fundamentals/17-imbalanced-data, phases/02-ml-fundamentals/18-feature-selection
source_hash: e9148bde41cb124d
---

## Fit a model
type: task-table
col: 1
from: phases/02-ml-fundamentals/02-linear-regression/docs/en.md, phases/02-ml-fundamentals/17-imbalanced-data/docs/en.md, phases/02-ml-fundamentals/04-decision-trees/docs/en.md, phases/02-ml-fundamentals/05-support-vector-machines/docs/en.md, phases/02-ml-fundamentals/06-knn-and-distances/docs/en.md, phases/02-ml-fundamentals/07-unsupervised-learning/docs/en.md

| Tác vụ | Mã |
|---|---|
| Hồi quy regularization L2 | `Ridge(alpha=1.0)` |
| Bộ phân loại cho dương tính hiếm | `LogisticRegression(class_weight="balanced")` |
| Rừng ngẫu nhiên | `RandomForestClassifier(n_estimators=100, random_state=42)` |
| SVM kernel | `SVC(kernel="rbf", C=1.0, gamma="scale")` |
| SVM tuyến tính cho dữ liệu lớn | `LinearSVC(C=1.0, max_iter=10000)` |
| k láng giềng gần nhất | `KNeighborsClassifier(n_neighbors=5, metric="euclidean")` |
| Cụm K-Means | `KMeans(n_clusters=3, random_state=42).fit(data)` |
| Cụm mật độ và nhiễu | `DBSCAN(eps=1.5, min_samples=5).fit(data)` |

## Metrics
type: command-table
col: 2
from: phases/02-ml-fundamentals/09-model-evaluation/docs/en.md, phases/02-ml-fundamentals/17-imbalanced-data/docs/en.md

| Chỉ số | Công thức và cách dùng |
|---|---|
| Độ chính xác | $(TP + TN) / (TP + TN + FP + FN)$. Gây hiểu lầm trên lớp mất cân bằng |
| Precision | $TP / (TP + FP)$. Dùng khi dương tính giả tốn kém |
| Recall | $TP / (TP + FN)$. Dùng khi âm tính giả tốn kém |
| F1 | $2 \cdot P \cdot R / (P + R)$. Trung bình điều hòa của cả hai |
| AUC-ROC | 0.5 là ngẫu nhiên, 1.0 là hoàn hảo. Không phụ thuộc ngưỡng |
| R bình phương | $1 - SS_{\text{res}} / SS_{\text{tot}}$. Dưới 0 là kém hơn trung bình |

## Key formulas
type: concepts
col: 3
from: phases/02-ml-fundamentals/02-linear-regression/docs/en.md, phases/02-ml-fundamentals/03-logistic-regression/docs/en.md, phases/02-ml-fundamentals/04-decision-trees/docs/en.md, phases/02-ml-fundamentals/05-support-vector-machines/docs/en.md, phases/02-ml-fundamentals/10-bias-variance/docs/en.md

- **MSE**: $\text{MSE} = \frac{1}{n} \sum (y_{\text{predicted}} - y_{\text{actual}})^2$
- **Phương trình chuẩn**: $w = (X^T X)^{-1} X^T y$. Chi phí là $O(n^3)$ theo đặc trưng.
- **Ridge**: $\text{Cost} = \text{MSE} + \lambda \sum w_i^2$
- **Log loss**: $-\frac{1}{n} \sum \left( y \log(p) + (1-y) \log(1-p) \right)$, $p = \sigma(wx + b)$
- **Gini**: $\text{Gini}(S) = 1 - \sum_k p_k^2$. 0 là node thuần.
- **SVM biên mềm**: $\min \frac{1}{2} \lVert w \rVert^2 + C \sum_i \max(0, 1 - y_i (w^T x_i + b))$
- **Kernel RBF**: $K(x, z) = \exp(-\gamma \lVert x - z \rVert^2)$
- **Phân tách sai số**: $\text{Bias}^2 + \text{Variance} + \text{Irreducible Noise}$

## Leak-free preprocessing
type: annotated-code
col: 2
lang: python
from: phases/02-ml-fundamentals/13-ml-pipelines/docs/en.md, phases/02-ml-fundamentals/13-ml-pipelines/code/pipeline.py

```python
# Leaky: the scaler sees the test rows
X_scaled = scaler.fit_transform(X)
# Correct: fit on train, reuse on test
X_train_scaled = scaler.fit_transform(X_train)   # learn mean and std
X_test_scaled = scaler.transform(X_test)         # train statistics only
# Best: one Pipeline object for train and serve
pipe = Pipeline([
    ("scaler", StandardScaler()),
    ("model", LogisticRegression()),
])
pipe.fit(X_train, y_train)                       # fit_transform, then fit
predictions = pipe.predict(X_test)               # transform, then predict
scores = cross_val_score(full_pipe, df, y, cv=5, scoring="accuracy")  # refit per fold
```

## Validate without leakage
type: flow
col: 4
from: phases/02-ml-fundamentals/09-model-evaluation/docs/en.md, phases/02-ml-fundamentals/13-ml-pipelines/docs/en.md

1. **Chia**: giữ riêng tập kiểm thử. Chạm nó đúng một lần, ở cuối.
2. **Fold**: chia phần còn lại thành $K$ fold. Phân tầng theo tỷ lệ lớp.
3. **Fit**: scaler gọi `fit_transform` trên $K-1$ fold huấn luyện.
4. **Huấn luyện**: mô hình gọi `fit` trên fold huấn luyện đã scale.
5. **Chấm điểm**: scaler gọi `transform` trên fold validation, rồi mô hình dự đoán.
6. **Trung bình**: lặp cho mỗi fold và lấy trung bình $K$ điểm.
7. **Báo cáo**: chấm mô hình cuối trên tập kiểm thử.

## Questions
type: qa
col: 4
from: phases/02-ml-fundamentals/03-logistic-regression/docs/en.md, phases/02-ml-fundamentals/05-support-vector-machines/docs/en.md, phases/02-ml-fundamentals/10-bias-variance/docs/en.md, phases/02-ml-fundamentals/17-imbalanced-data/docs/en.md, phases/02-ml-fundamentals/09-model-evaluation/docs/en.md

- **Tại sao không MSE cho hồi quy logistic?** Với sigmoid nó không lồi. Log loss lồi.
- **Tại sao scale trước SVM?** Biên phụ thuộc vào $\lVert w \rVert$.
- **Tại sao L1 chọn đặc trưng?** Nó đẩy một số trọng số đúng về không.
- **Thêm dữ liệu có sửa bias cao không?** Không. Đổi mô hình.
- **Tại sao trọng số lớp thay vì oversampling?** Giống nhau về kỳ vọng, không hàng trùng.

## Tips
type: tips
col: 1
from: phases/02-ml-fundamentals/12-hyperparameter-tuning/docs/en.md, phases/02-ml-fundamentals/09-model-evaluation/docs/en.md, phases/02-ml-fundamentals/08-feature-engineering/docs/en.md, phases/02-ml-fundamentals/17-imbalanced-data/docs/en.md

- Quét learning rate trước. Giữ phần còn lại ở mặc định.
- Tìm learning rate và regularization trên thang log.
- Đặt n_estimators cao và để dừng sớm quyết định.
- Dùng cross-validation lồng nhau cho ước lượng cuối.
- Thêm cột was_this_missing trước khi điền khuyết.
- Chọn ngưỡng trên tập validation, không phải tập kiểm thử.

## ColumnTransformer pipeline
type: architecture
col: 1
from: phases/02-ml-fundamentals/13-ml-pipelines/docs/en.md, phases/02-ml-fundamentals/13-ml-pipelines/code/pipeline.py

```arch
node | raw | 1,1 | DataFrame | numeric and categorical
node | num | 1,2 | Numeric columns | age, income, score
node | cat | 2,2 | Categorical columns | city, plan
node | nimp | 1,3 | SimpleImputer | median, then StandardScaler
node | cimp | 2,3 | SimpleImputer | most_frequent, then OneHotEncoder
node | ct | 1,4 | ColumnTransformer | joins both outputs
node | model | 2,4 | Model | GradientBoostingClassifier, predict
edge | raw | num | select
edge | raw | cat | select
edge | num | nimp |
edge | cat | cimp |
edge | nimp | ct |
edge | cimp | ct |
edge | ct | model |
```

## Tune hyperparameters
type: annotated-code
col: 1
lang: python
from: phases/02-ml-fundamentals/12-hyperparameter-tuning/docs/en.md

```python
param_dist = {
    "learning_rate": loguniform(1e-4, 0.5),      # log scale for rates
    "max_depth": randint(2, 10),                 # integer range
    "n_estimators": randint(50, 500),
}
search = RandomizedSearchCV(
    GradientBoostingRegressor(), param_dist,
    n_iter=100, cv=5,                            # 100 samples, 5 folds each
    scoring="neg_mean_squared_error",            # negated, higher is better
    random_state=42, n_jobs=-1,                  # all CPU cores
)
search.fit(X_train, y_train)
print(search.best_params_, -search.best_score_)  # negate back to MSE
```

## Troubleshooting
type: troubleshooting
col: 3
from: phases/02-ml-fundamentals/10-bias-variance/docs/en.md, phases/02-ml-fundamentals/13-ml-pipelines/docs/en.md, phases/02-ml-fundamentals/17-imbalanced-data/docs/en.md, phases/02-ml-fundamentals/05-support-vector-machines/docs/en.md, phases/02-ml-fundamentals/12-hyperparameter-tuning/docs/en.md, phases/02-ml-fundamentals/06-knn-and-distances/docs/en.md

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| Sai số huấn luyện và kiểm thử cao | bias cao | thêm đặc trưng, mô hình phức tạp, ít regularization hơn |
| Sai số huấn luyện thấp, kiểm thử cao | phương sai cao | thêm dữ liệu, regularization, mô hình đơn giản hơn |
| Sai số kiểm thử tăng, huấn luyện giảm | overfitting đang diễn ra | dừng sớm |
| Điểm CV cao hơn production | scaler fit trên toàn bộ dữ liệu | Pipeline với cross_val_score |
| Crash trên loại mới | encoder chưa bao giờ thấy giá trị | `OneHotEncoder(handle_unknown="ignore")` |
| Độ chính xác 99%, không tìm thấy dương tính | mất cân bằng lớp | trọng số lớp, tinh chỉnh ngưỡng |
| SVM hoặc KNN điểm thấp | đặc trưng chưa scale | `StandardScaler()` trước |
| Giá trị tốt nhất ở biên tìm kiếm | khoảng quá hẹp | mở rộng không gian tìm kiếm |

## Starting values
type: defaults
col: 3
from: phases/02-ml-fundamentals/17-imbalanced-data/docs/en.md, phases/02-ml-fundamentals/09-model-evaluation/docs/en.md, phases/02-ml-fundamentals/11-ensemble-methods/docs/en.md, phases/02-ml-fundamentals/04-decision-trees/docs/en.md, phases/02-ml-fundamentals/14-naive-bayes/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Ngưỡng quyết định | 0.5 | hạ cho dương tính hiếm |
| Fold CV K | 5 | 10 cũng tiêu chuẩn |
| Đặc trưng mỗi lần chia, rừng | sqrt(n_features) | n_features / 3 cho hồi quy |
| Cây trong rừng | 100 | n_estimators trong mã bài học |
| learning_rate Boosting | 0.1 | điển hình 0.01 đến 0.3 |
| max_depth Boosting | 3 | lớp GradientBoosting bài học |
| alpha Naive Bayes | 1.0 | Làm trơn Laplace |
| Tỷ lệ ngoài túi | 36.8% | tập validation không tốn thêm |

## Abbreviations
type: glossary
col: 3
span: 2
from: phases/02-ml-fundamentals/09-model-evaluation/docs/en.md, phases/02-ml-fundamentals/17-imbalanced-data/docs/en.md, phases/02-ml-fundamentals/07-unsupervised-learning/docs/en.md, phases/02-ml-fundamentals/18-feature-selection/docs/en.md

- **AUC-ROC**: Diện tích dưới đường cong Receiver Operating Characteristic.
- **SMOTE**: mẫu thiểu số tổng hợp bằng nội suy k-NN.
- **GMM**: Gaussian Mixture Model. Cụm mềm bằng Expectation-Maximization.
- **RFE**: Recursive Feature Elimination. Huấn luyện, xếp hạng, cắt tỉa, lặp lại.
