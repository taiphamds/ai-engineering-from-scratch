---
id: ml-evaluation-metrics
title: Model Evaluation, Bias-Variance and Tuning
code: ME
subtitle: Các phần chia và cross-validation, các công thức thước đo, chẩn đoán độ chệch-phương sai, các chiến lược tìm kiếm và các lớp mất cân bằng.
hue: 210
sources: phases/02-ml-fundamentals/09-model-evaluation, phases/02-ml-fundamentals/10-bias-variance, phases/02-ml-fundamentals/12-hyperparameter-tuning, phases/02-ml-fundamentals/17-imbalanced-data
source_hash: cea3e6a1e5fa41e7
---

## Diagnose train and test error
type: troubleshooting
from: phases/02-ml-fundamentals/10-bias-variance/docs/en.md, phases/02-ml-fundamentals/09-model-evaluation/docs/en.md, phases/02-ml-fundamentals/12-hyperparameter-tuning/docs/en.md, phases/02-ml-fundamentals/17-imbalanced-data/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Sai số huấn luyện cao, sai số kiểm thử cao | Độ chệch cao | Thêm đặc trưng, mô hình phức tạp, ít regularization hơn |
| Sai số huấn luyện thấp, sai số kiểm thử cao | Phương sai cao | Thêm dữ liệu, regularization, mô hình đơn giản hơn |
| Sai số huấn luyện giảm, sai số kiểm thử tăng | Overfitting đang diễn ra | Dừng sớm |
| Cả hai đường cong phẳng và cao | Độ chệch. Thêm dữ liệu sẽ không giúp | Thay mô hình |
| Khoảng cách lớn, xác thực vẫn giảm | Phương sai mà dữ liệu có thể sửa | Thu thập thêm dữ liệu |
| Độ chính xác 99%, không bắt được mẫu dương nào | Mất cân bằng lớp | F1, AUPRC hoặc MCC |
| Điểm xác thực quá lạc quan | Scaler fit trước khi chia | Tiền xử lý bên trong một `Pipeline` |
| Giá trị tốt nhất ở biên tìm kiếm | Khoảng quá hẹp | Mở rộng không gian tìm kiếm |

## Split, tune, report
type: architecture
from: phases/02-ml-fundamentals/09-model-evaluation/docs/en.md

```arch
node | data | 1,2 | Full dataset |
node | train | 2,1 | Train set | 60-70%
node | val | 2,2 | Validation set | 15-20%
node | test | 2,3 | Test set | 15-20%, use once
node | fit | 3,1 | Fit model |
node | tune | 3,2 | Tune hyperparameters | select models
node | final | 4,2 | Final model |
node | report | 4,3 | Report performance |
edge | data | train |
edge | data | val |
edge | data | test |
edge | train | fit |
edge | fit | tune | validate
edge | tune | final |
edge | final | report |
edge | test | report |
```

## Metric formulas
type: concepts
from: phases/02-ml-fundamentals/09-model-evaluation/docs/en.md, phases/02-ml-fundamentals/17-imbalanced-data/docs/en.md, phases/02-ml-fundamentals/10-bias-variance/docs/en.md

- **Độ chính xác**: $(TP + TN) / (TP + TN + FP + FN)$. Gây hiểu lầm với các lớp mất cân bằng.
- **Precision**: $TP / (TP + FP)$. Dùng nó khi các dương tính giả tốn kém.
- **Recall**: $TP / (TP + FN)$. Dùng nó khi các âm tính giả tốn kém.
- **F1**: $2PR / (P + R)$, trung bình điều hòa của precision và recall.
- **F-beta**: $(1+\beta^2) P R / (\beta^2 P + R)$. $\beta > 1$ đặt trọng số cho recall. F2 phổ biến cho gian lận.
- **MCC**: $(TP \cdot TN - FP \cdot FN) / \sqrt{\ldots}$. Nó đi từ -1 đến +1.
- **AUC-ROC**: 0.5 là đoán ngẫu nhiên, 1.0 là phân tách hoàn hảo.
- **AUPRC**: một mô hình ngẫu nhiên đạt điểm bằng tỷ lệ lớp dương.
- **RMSE và MAE**: RMSE là $\sqrt{\text{MSE}}$ theo đơn vị mục tiêu. MAE bền vững với các ngoại lệ.
- **Phân rã**: sai số kỳ vọng $= \text{Bias}^2 + \text{Variance} + \sigma^2$.

## Fix a model step by step
type: flow
from: phases/02-ml-fundamentals/10-bias-variance/docs/en.md

1. **Huấn luyện**: tính sai số huấn luyện và sai số kiểm thử.
2. **Cả hai cao**: một vấn đề độ chệch. Đi đến bước 4.
3. **Huấn luyện thấp, kiểm thử cao**: một vấn đề phương sai. Vẽ một đường cong học. Regularization nếu dữ liệu không giúp.
4. **Đường cong xác thực**: quét núm độ phức tạp chính. Tìm khoảng tối ưu.
5. **Đường cong học**: vẽ nó tại khoảng tối ưu. Một khoảng cách lớn cần dữ liệu hoặc regularization.
6. **Quét alpha**: thử các alpha Ridge hoặc Lasso với `cross_val_score`. Giữ sai số CV thấp nhất.

## Cross-validate and tune
type: annotated-code
lang: python
from: phases/02-ml-fundamentals/09-model-evaluation/docs/en.md, phases/02-ml-fundamentals/12-hyperparameter-tuning/docs/en.md

```python
scores = cross_val_score(model, X, y, cv=StratifiedKFold(5), scoring="f1")
param_dist = {
    "learning_rate": loguniform(1e-4, 0.5),      # log scale
    "max_depth": randint(2, 10),
    "n_estimators": randint(50, 500),
}
search = RandomizedSearchCV(GradientBoostingRegressor(), param_dist,
    n_iter=100, cv=5, scoring="neg_mean_squared_error", n_jobs=-1)
search.fit(X_train, y_train)
search.best_params_                               # best settings
outer_scores = cross_val_score(inner_cv, X, y, cv=5, scoring="neg_mean_squared_error")
```

## Search strategies
type: command-table
from: phases/02-ml-fundamentals/12-hyperparameter-tuning/docs/en.md

| Lệnh | Chức năng |
|---|---|
| Tìm kiếm lưới | Mọi tổ hợp. Chi phí tăng theo hàm mũ |
| Tìm kiếm ngẫu nhiên | Lấy mẫu các phân phối. Nhiều giá trị duy nhất hơn mỗi ngân sách |
| Tối ưu hóa Bayesian | Surrogate cộng acquisition. Ít lần đánh giá hơn 2-5x |
| Hyperband | Nhiều cấu hình trên các ngân sách nhỏ. Nhanh hơn 10-50x |
| `MedianPruner` | Dừng một lần thử kém hơn trung vị tại bước đó |
| `GridSearchCV` | Lưới vét cạn với cross-validation |
| `RandomizedSearchCV` | Tìm kiếm ngẫu nhiên với CV. `n_jobs=-1` dùng mọi lõi |
| `trial.suggest_float` | Mẫu Optuna. Thêm `log=True` cho lr |

## Pick an imbalance fix
type: defaults
from: phases/02-ml-fundamentals/17-imbalanced-data/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Nhẹ, dưới 70/30 | các trọng số lớp | Thử chúng trước |
| Vừa, 70/30 đến 95/5 | SMOTE + các trọng số lớp | Hoặc SMOTE với tinh chỉnh ngưỡng |
| Nặng, trên 95/5 | kết hợp nhiều chiến lược | SMOTE, các trọng số lớp và ngưỡng |
| Dưới 1000 mẫu | Oversample hoặc SMOTE, tránh undersampling | Dữ liệu nhỏ |
| 1000-10000 mẫu | SMOTE + tinh chỉnh ngưỡng | Dữ liệu vừa |
| Trên 10000 mẫu | Undersampling ổn, hoặc các trọng số lớp | Dữ liệu lớn |

## Numbers to know
type: defaults
from: phases/02-ml-fundamentals/09-model-evaluation/docs/en.md, phases/02-ml-fundamentals/12-hyperparameter-tuning/docs/en.md, phases/02-ml-fundamentals/17-imbalanced-data/docs/en.md, phases/02-ml-fundamentals/10-bias-variance/code/bias_variance.py, phases/02-ml-fundamentals/17-imbalanced-data/code/imbalanced.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| K fold | 5 | Hoặc 10 |
| Ngưỡng quyết định | 0.5 | Hạ nó cho các mẫu dương hiếm |
| Các lần thử tìm kiếm ngẫu nhiên | 60 | Xác suất 95% rơi trong 5% của tối ưu |
| Bắt đầu Hyperband | 81 | Các cấu hình ở 1 epoch. Giữ một phần ba đứng đầu |
| Các lần fit CV lồng | 675 | 5 ngoài x 5 trong x 27 điểm lưới |
| Các lần fit bootstrap | 200 | `n_bootstrap=200` trong phân rã |
| SMOTE `k` | 5 | `n_synthetic=100` |
| Trọng số lớp dương | 10.0 | 1000 mẫu, 50 dương |

## Questions
type: qa
from: phases/02-ml-fundamentals/09-model-evaluation/docs/en.md, phases/02-ml-fundamentals/10-bias-variance/docs/en.md, phases/02-ml-fundamentals/12-hyperparameter-tuning/docs/en.md, phases/02-ml-fundamentals/17-imbalanced-data/docs/en.md

- **Tại sao các fold phân tầng?** Mỗi fold giữ tỷ lệ lớp của toàn bộ tập dữ liệu.
- **Tại sao dùng tập kiểm thử một lần?** Mỗi lần xem và điều chỉnh biến nó thành một tập xác thực thứ hai.
- **Tại sao ngẫu nhiên hơn lưới?** Thường chỉ 1-2 trong 6 siêu tham số quan trọng.
- **Bagging hay boosting?** Bagging cho phương sai cao. Boosting cho độ chệch cao.
- **Các trọng số lớp hay oversampling?** Các trọng số bằng oversampling theo kỳ vọng, không có các bản trùng.
- **Dung lượng tệ nhất ở đâu?** Tại ngưỡng nội suy, nơi số tham số gần số mẫu.
- **Tôi báo cáo một điểm cuối cùng như thế nào?** Dùng CV lồng hoặc một tập kiểm thử bạn không bao giờ đụng tới trong khi tinh chỉnh.

## Tips
type: tips
from: phases/02-ml-fundamentals/09-model-evaluation/docs/en.md, phases/02-ml-fundamentals/12-hyperparameter-tuning/docs/en.md, phases/02-ml-fundamentals/17-imbalanced-data/docs/en.md

- Chia trước, rồi tiền xử lý.
- Tinh chỉnh tốc độ học trước. Tìm kiếm nó trên một thang log.
- Dùng dừng sớm thay cho tinh chỉnh `n_estimators`.
- Dành 60% ngân sách tinh chỉnh cho 2 siêu tham số đứng đầu.
- Bắt đầu với các mặc định thư viện. Tìm kiếm thô 20-50 lần thử, rồi tìm kiếm tinh 50-100.
- Quét các ngưỡng từ 0.0 đến 1.0 trên dữ liệu xác thực. Giữ F1 tốt nhất.

## From-scratch functions
type: task-table
from: phases/02-ml-fundamentals/09-model-evaluation/code/evaluation.py, phases/02-ml-fundamentals/17-imbalanced-data/code/imbalanced.py

| Tác vụ | Mã |
|---|---|
| Các fold phân tầng | `stratified_kfold_split(y, k=5, seed=42)` |
| Diện tích ROC | `auc_roc(y_true, y_scores)` |
| Các hàng thiểu số tổng hợp | `smote(X_minority, k=5, n_synthetic=100)` |
| Các trọng số lớp cân bằng | `compute_class_weights(y)` |
| Ngưỡng cắt tốt nhất theo F1 | `find_optimal_threshold(y_true, y_probs)` |
