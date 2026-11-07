---
id: feature-engineering
title: Feature Engineering and Pipelines
code: FE
subtitle: Điền khuyết, đổi tỷ lệ, mã hóa, chọn và ensemble bên trong một pipeline không rò rỉ. Python từ các bài học.
hue: 30
sources: phases/02-ml-fundamentals/08-feature-engineering, phases/02-ml-fundamentals/11-ensemble-methods, phases/02-ml-fundamentals/13-ml-pipelines, phases/02-ml-fundamentals/18-feature-selection
source_hash: 25a47477c7c00c8d
---

## One pipeline for mixed columns
type: architecture
from: phases/02-ml-fundamentals/13-ml-pipelines/docs/en.md

```arch
node | raw | 1,1 | Training data | X_train only
node | num | 2,1 | numeric_pipe | median impute, scale
node | cat | 2,2 | categorical_pipe | most_frequent, one-hot
node | pre | 3,1 | ColumnTransformer | preprocess step
node | model | 4,1 | Model | GradientBoostingClassifier
node | pred | 4,2 | Prediction | transform, then predict
edge | raw | num | numeric cols
edge | raw | cat | categorical cols
edge | num | pre |
edge | cat | pre |
edge | pre | model | fit
edge | model | pred |
```

## Build it in sklearn
type: annotated-code
lang: python
from: phases/02-ml-fundamentals/13-ml-pipelines/docs/en.md

```python
numeric_pipe = Pipeline([
    ("impute", SimpleImputer(strategy="median")),
    ("scale", StandardScaler()),
])
categorical_pipe = Pipeline([
    ("impute", SimpleImputer(strategy="most_frequent")),
    ("encode", OneHotEncoder(handle_unknown="ignore")),  # unseen city gives zeros
])
preprocessor = ColumnTransformer([
    ("num", numeric_pipe, ["age", "income", "score"]),
    ("cat", categorical_pipe, ["city", "gender", "plan"]),
])
full_pipeline = Pipeline([("preprocess", preprocessor),
                          ("model", GradientBoostingClassifier())])
```

## What fit and predict do
type: flow
from: phases/02-ml-fundamentals/13-ml-pipelines/docs/en.md, phases/02-ml-fundamentals/13-ml-pipelines/code/pipeline.py

1. **Chia trước**: `X_train, X_test = X[:800], X[800:]` trước bất kỳ fit nào.
2. **pipe.fit**: mỗi transformer gọi `fit_transform` trên X_train.
3. **pipe.fit**: bước cuối gọi `fit` trên X_train đã biến đổi.
4. **pipe.predict**: mỗi transformer gọi `transform`, không phải `fit_transform`.
5. **pipe.predict**: mô hình gọi `predict` trên X_test đã biến đổi.
6. **Cross-validation**: mỗi fold fit bộ tiền xử lý trên phần chia huấn luyện riêng của nó.

## Transform and encode tasks
type: task-table
from: phases/02-ml-fundamentals/08-feature-engineering/code/features.py

| Tác vụ | Mã |
|---|---|
| Đổi tỷ lệ về [0, 1] | `min_max_scale(values)` |
| Trung bình 0, độ lệch chuẩn 1 | `standardize(values)` |
| Nén độ lệch phải | `log_transform(values)` dùng log(v + 1) |
| Các bin độ rộng bằng nhau | `bin_values(values, n_bins=5)` |
| Các bình phương và cặp | `polynomial_features(row, degree=2)` |
| Trung bình mục tiêu được làm trơn | `target_encode(feature_values, target_values, smoothing=10)` |
| Đánh dấu các chỗ thiếu trước | `add_missing_indicator(values)` |
| Các trọng số văn bản | `tfidf(documents)` trả về vectors, vocab |

## Feature selection tasks
type: task-table
from: phases/02-ml-fundamentals/18-feature-selection/code/feature_selection.py, phases/02-ml-fundamentals/18-feature-selection/docs/en.md

| Tác vụ | Mã |
|---|---|
| Loại các cột gần như không đổi | `variance_threshold(X, threshold=0.01)` |
| Xếp hạng theo MI | `mutual_information(X, y, n_bins=10)` |
| Cắt tỉa theo trọng số | `rfe(X, y, n_features_to_select=5)` |
| Đặt các trọng số về không bằng L1 | `l1_feature_selection(X, y, alpha=0.1)` |
| Độ quan trọng theo mức tăng từ phân chia | `tree_importance(X, y, n_trees=50)` |
| sklearn RFE | `RFE(LogisticRegression(), n_features_to_select=10)` |
| sklearn L1 | `SelectFromModel(Lasso(alpha=0.01))` |
| Các cây sklearn | `rf.feature_importances_` |

## Ensembles: use X when
type: command-table
from: phases/02-ml-fundamentals/11-ensemble-methods/docs/en.md

| Lệnh | Chức năng |
|---|---|
| Bagging / Random Forest | Giảm phương sai. Dữ liệu nhiễu, nhiều đặc trưng |
| AdaBoost | Giảm độ chệch. Dữ liệu sạch. Bị ảnh hưởng bởi các ngoại lệ |
| Gradient Boosting | Giảm độ chệch. Dữ liệu bảng. Dễ overfit |
| XGBoost / LightGBM | Cả hai. Bắt đầu ở đây cho ML dữ liệu bảng trong production |
| Stacking | Cả hai. 1-2% độ chính xác cuối. Dùng các meta-feature CV |
| Bỏ phiếu mềm | Lấy trung bình các xác suất của các mô hình đa dạng |

## Boosting loops
type: annotated-code
lang: python
from: phases/02-ml-fundamentals/11-ensemble-methods/docs/en.md, phases/02-ml-fundamentals/11-ensemble-methods/code/ensembles.py

```python
weights = np.full(n, 1 / n)                  # AdaBoost starts uniform
err = np.clip(err, 1e-10, 1 - 1e-10)         # weighted stump error
alpha = 0.5 * np.log((1 - err) / err)        # low error, high vote
weights *= np.exp(-alpha * y * pred)         # misses gain weight
weights /= weights.sum()
self.initial_pred = np.mean(y)               # gradient boosting start
residuals = y - current_pred                 # squared error gradient
current_pred += self.lr * update             # shrink each tree
```

## Defaults and numbers
type: defaults
from: phases/02-ml-fundamentals/08-feature-engineering/code/features.py, phases/02-ml-fundamentals/11-ensemble-methods/docs/en.md, phases/02-ml-fundamentals/11-ensemble-methods/code/ensembles.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Mã hóa mục tiêu `smoothing` | 10 | Kéo các danh mục hiếm về trung bình toàn cục |
| Ngưỡng `remove_correlated` | 0.9 | Loại cột thứ hai của một cặp |
| `AdaBoostScratch` `n_estimators` | 50 | Các decision stump |
| `GradientBoostingScratch` | 100 | learning_rate=0.1, max_depth=3 |
| `BaggingClassifier` | 20 | n_estimators=20, max_depth=5 |
| Khoảng tốc độ học | 0.01 đến 0.3 | Nhỏ hơn cần nhiều cây hơn |
| Các hàng duy nhất bootstrap | 63.2% | 36.8% ngoài túi để xác thực |
| Các đặc trưng phân chia rừng | `sqrt(n_features)` | `n_features / 3` cho hồi quy |

## Pipeline failures
type: troubleshooting
from: phases/02-ml-fundamentals/13-ml-pipelines/docs/en.md, phases/02-ml-fundamentals/08-feature-engineering/docs/en.md, phases/02-ml-fundamentals/18-feature-selection/docs/en.md, phases/02-ml-fundamentals/11-ensemble-methods/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Điểm kiểm thử quá cao | Scaler fit trước khi chia | Dùng Pipeline với `cross_val_score` |
| Các đầu ra huấn luyện và phục vụ khác nhau | Các phép biến đổi bên ngoài pipeline | Một đối tượng Pipeline cho cả hai |
| Lỗi trên một thành phố mới | Encoder chưa bao giờ thấy giá trị | `OneHotEncoder(handle_unknown="ignore")` |
| Hỏng khi lược đồ thay đổi | Các tên cột hardcode | Các danh sách tên cột từ cấu hình |
| ID ngẫu nhiên xếp hạng cao | Thiên lệch số lượng giá trị của độ quan trọng cây | Kiểm tra bằng độ quan trọng hoán vị |
| Mã hóa mục tiêu overfit | Được mã hóa trên các hàng kiểm thử | Chỉ fit trên dữ liệu huấn luyện, làm trơn |
| Stacking rò rỉ | Các meta-feature từ dữ liệu đã fit | Sinh chúng bằng cross-validation |

## Formulas
type: concepts
from: phases/02-ml-fundamentals/08-feature-engineering/docs/en.md, phases/02-ml-fundamentals/18-feature-selection/docs/en.md, phases/02-ml-fundamentals/11-ensemble-methods/docs/en.md

- **TF-IDF**: $\frac{\text{count in doc}}{\text{words in doc}} \cdot \log \frac{\text{docs}}{\text{docs with word}}$
- **Thông tin tương hỗ**: $I(X; Y) = \sum_x \sum_y p(x, y) \log \frac{p(x, y)}{p(x) p(y)}$, bằng không khi độc lập.
- **Loss L1**: sai số dự đoán cộng $\alpha \sum \lvert w_i \rvert$. Alpha cao hơn đặt nhiều trọng số về không hơn.
- **Bỏ phiếu đa số**: 21 bộ phân loại ở 60% cho khoảng 74%. 101 cho 84%.
- **Chi phí RFE**: $N - \text{target}$ lần huấn luyện. 500 đặc trưng xuống 10 là 490 lượt chạy.
- **Các bin MI**: $\sqrt{n}$ bin hoặc quy tắc Sturges $1 + \log_2 n$.

## Questions
type: qa
from: phases/02-ml-fundamentals/08-feature-engineering/docs/en.md, phases/02-ml-fundamentals/13-ml-pipelines/docs/en.md, phases/02-ml-fundamentals/18-feature-selection/docs/en.md, phases/02-ml-fundamentals/11-ensemble-methods/docs/en.md

- **Tại sao đổi tỷ lệ các đặc trưng?** K-Means, KNN và SVM dùng khoảng cách. Đổi tỷ lệ làm mọi đặc trưng có vai trò bằng nhau.
- **Tại sao thêm một chỉ báo thiếu?** Bản thân việc dữ liệu bị thiếu có thể cung cấp thông tin.
- **Tại sao MI mà không phải tương quan?** MI bắt các liên kết bậc hai hoặc tuần hoàn. Tương quan có thể cho kết quả bằng không.
- **Tại sao bỏ phiếu mềm?** Nó dùng thông tin độ tin cậy. Nó thường tốt hơn bỏ phiếu cứng.
- **Điều gì làm một lượt chạy có thể tái lập?** Các seed cố định, các phụ thuộc được ghim, dữ liệu và các tệp cấu hình được đánh phiên bản.
- **Mô hình nào trước tiên trên dữ liệu bảng?** LightGBM hoặc XGBoost với các tham số mặc định.
