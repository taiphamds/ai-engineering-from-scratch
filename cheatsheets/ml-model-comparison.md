---
id: ml-model-comparison
title: Classical Models Compared
code: CC
subtitle: Hồi quy tuyến tính và logistic, các cây và rừng, SVM, KNN và Naive Bayes đặt cạnh nhau, với khi nào dùng từng loại.
hue: 30
sources: phases/02-ml-fundamentals/02-linear-regression, phases/02-ml-fundamentals/03-logistic-regression, phases/02-ml-fundamentals/04-decision-trees, phases/02-ml-fundamentals/05-support-vector-machines, phases/02-ml-fundamentals/06-knn-and-distances, phases/02-ml-fundamentals/14-naive-bayes
source_hash: e76464be4e3d4e8a
---

## Models side by side
type: comparison
span: 2
from: phases/02-ml-fundamentals/02-linear-regression/docs/en.md, phases/02-ml-fundamentals/03-logistic-regression/docs/en.md, phases/02-ml-fundamentals/04-decision-trees/docs/en.md, phases/02-ml-fundamentals/05-support-vector-machines/docs/en.md, phases/02-ml-fundamentals/06-knn-and-distances/docs/en.md, phases/02-ml-fundamentals/14-naive-bayes/docs/en.md

| Mô hình | Huấn luyện bằng | Ranh giới, chi phí dự đoán và bộ nhớ |
|---|---|---|
| Hồi quy tuyến tính | Hạ gradient | Một siêu phẳng. Phương trình chuẩn là $O(n^3)$ theo số đặc trưng |
| Hồi quy logistic | binary cross-entropy | Luôn tuyến tính. Ranh giới tại p = 0.5 |
| Cây quyết định | Độ không thuần Gini | Các vùng hình chữ nhật từ các phép chia tham lam. Phương sai cao |
| Rừng ngẫu nhiên | Bagging | Bỏ phiếu đa số hoặc trung bình của nhiều cây |
| SVM | Hinge loss | Biên lớn nhất. Chỉ lưu các vector hỗ trợ |
| KNN | Lười | Không huấn luyện. $O(n \cdot d)$ mỗi truy vấn, lưu toàn bộ dữ liệu |
| Naive Bayes | Đếm các tần suất | Tuyến tính. Dự đoán là một phép nhân ma trận |

## Scaling and best data
type: comparison
from: phases/02-ml-fundamentals/02-linear-regression/docs/en.md, phases/02-ml-fundamentals/04-decision-trees/docs/en.md, phases/02-ml-fundamentals/05-support-vector-machines/docs/en.md, phases/02-ml-fundamentals/06-knn-and-distances/docs/en.md, phases/02-ml-fundamentals/14-naive-bayes/docs/en.md

| Mô hình | Đổi tỷ lệ các đặc trưng | Thắng trên |
|---|---|---|
| Hồi quy tuyến tính | có | Các đường cơ sở cho mọi tác vụ hồi quy |
| Các cây và rừng | không | Dữ liệu bảng, các kiểu hỗn hợp, dưới 10k hàng |
| SVM | có | Dữ liệu nhỏ hoặc thưa nhiều chiều |
| KNN | có | Dữ liệu nhỏ, tối đa khoảng 20-50 đặc trưng |
| NB đa thức | không | Văn bản với ít mẫu huấn luyện |
| NB Gaussian | không | Các đặc trưng liên tục gần một đường cong chuông |

## Use each model when
type: tips
from: phases/02-ml-fundamentals/02-linear-regression/docs/en.md, phases/02-ml-fundamentals/03-logistic-regression/docs/en.md, phases/02-ml-fundamentals/04-decision-trees/docs/en.md, phases/02-ml-fundamentals/05-support-vector-machines/docs/en.md, phases/02-ml-fundamentals/06-knn-and-distances/docs/en.md, phases/02-ml-fundamentals/14-naive-bayes/docs/en.md

- Dùng hồi quy tuyến tính làm đường cơ sở cho mọi tác vụ hồi quy.
- Dùng hồi quy logistic cho các câu trả lời có-hoặc-không với xác suất và một ranh giới tuyến tính.
- Dùng một rừng ngẫu nhiên cho các bảng phẳng. Nó gần như không cần tinh chỉnh siêu tham số.
- Dùng một SVM cho dữ liệu nhỏ hoặc văn bản thưa với các đặc trưng TF-IDF.
- Dùng KNN khi dữ liệu thay đổi thường xuyên và bạn muốn thời gian huấn luyện bằng không.
- Dùng TF-IDF với MultinomialNB cho văn bản có ít hơn 10,000 mẫu huấn luyện.
- Dùng BernoulliNB cho văn bản ngắn. Đặt `binary=True` trong CountVectorizer.

## Losses and formulas
type: concepts
from: phases/02-ml-fundamentals/02-linear-regression/docs/en.md, phases/02-ml-fundamentals/03-logistic-regression/docs/en.md, phases/02-ml-fundamentals/04-decision-trees/docs/en.md, phases/02-ml-fundamentals/05-support-vector-machines/docs/en.md, phases/02-ml-fundamentals/06-knn-and-distances/docs/en.md, phases/02-ml-fundamentals/14-naive-bayes/docs/en.md

- **MSE**: $\frac{1}{n} \sum (\hat{y} - y)^2$. Gradient cho w là $\frac{2}{n} \sum (\hat{y} - y) x$.
- **R bình phương**: $1 - SS_{\text{res}} / SS_{\text{tot}}$. 1.0 là hoàn hảo. 0.0 bằng trung bình.
- **Sigmoid**: $\sigma(z) = 1 / (1 + e^{-z})$. Tại $z = 0$ nó cho 0.5.
- **Binary cross-entropy**: $-\frac{1}{n} \sum (y \log p + (1-y) \log(1-p))$. Gradient $\frac{1}{n} \sum (p - y) x$.
- **Gini**: $1 - \sum_k p_k^2$. 6 mèo và 4 chó cho 0.48.
- **Hinge**: $\max(0, 1 - y f(x))$. Bằng không ngoài biên.
- **Kernel RBF**: $\exp(-\gamma \lVert x - z \rVert^2)$. Gần 1 cho các điểm gần.
- **NB đa thức**: $(\text{count} + \alpha) / (\text{total} + \alpha \cdot V)$, được cộng tổng trong không gian log.

## Scale, then fit
type: annotated-code
lang: python
from: phases/02-ml-fundamentals/05-support-vector-machines/docs/en.md, phases/02-ml-fundamentals/06-knn-and-distances/docs/en.md, phases/02-ml-fundamentals/14-naive-bayes/docs/en.md

```python
clf = Pipeline([
    ("scaler", StandardScaler()),                       # SVM and KNN need it
    ("svm", SVC(kernel="rbf", C=1.0, gamma="scale")),   # dual form, kernels
])
clf.fit(X_train, y_train)
clf.score(X_test, y_test)                               # accuracy
clf['svm'].n_support_                                   # support vectors
("svm", LinearSVC(C=1.0, max_iter=10000))               # large data, primal
("knn", KNeighborsClassifier(n_neighbors=5, metric="euclidean"))
mnb = MultinomialNB(alpha=1.0)                          # counts, no scaling
mnb.fit(X_train_counts, y_train)
```

## Grow a random forest
type: flow
from: phases/02-ml-fundamentals/04-decision-trees/docs/en.md, phases/02-ml-fundamentals/04-decision-trees/code/trees.py

1. **Bootstrap**: lấy mẫu các hàng có hoàn lại. Khoảng 63% các hàng xuất hiện.
2. **Ngoài túi**: các hàng khác có thể xác thực cây.
3. **Tập con đặc trưng**: mỗi phép chia thấy $\sqrt{n_{\text{features}}}$ đặc trưng cho phân loại.
4. **Chia tham lam**: chọn đặc trưng và ngưỡng có mức tăng thông tin cao nhất.
5. **Dừng**: một node thuần hoặc một giới hạn cắt tỉa trước kết thúc nhánh.
6. **Lặp lại**: xây `n_trees` cây. Mặc định là 100.
7. **Tổng hợp**: bỏ phiếu đa số cho các lớp, lấy trung bình cho hồi quy.

## Knobs that trade bias and variance
type: command-table
from: phases/02-ml-fundamentals/05-support-vector-machines/docs/en.md, phases/02-ml-fundamentals/06-knn-and-distances/docs/en.md, phases/02-ml-fundamentals/04-decision-trees/docs/en.md, phases/02-ml-fundamentals/14-naive-bayes/docs/en.md, phases/02-ml-fundamentals/02-linear-regression/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `C` lớn | Biên hẹp, ít phân loại sai hơn. Overfit |
| `C` nhỏ | Biên rộng, nhiều vi phạm hơn. Underfit |
| `K = 1` | Sai số huấn luyện bằng không. Phương sai cao |
| `K = N` | Dự đoán lớp đa số. Độ chệch lớn nhất |
| Độ sâu tối đa | Dừng cây sớm. Cắt tỉa trước |
| NB `alpha` | Alpha cao hơn cho làm trơn mạnh hơn |
| Ridge $\lambda$ | Cao hơn cho các trọng số nhỏ hơn |
| SVR $\epsilon$ | Ống rộng hơn, ít vector hỗ trợ hơn |

## Defaults in the lesson code
type: defaults
from: phases/02-ml-fundamentals/04-decision-trees/code/trees.py, phases/02-ml-fundamentals/04-decision-trees/docs/en.md, phases/02-ml-fundamentals/06-knn-and-distances/code/knn.py, phases/02-ml-fundamentals/06-knn-and-distances/docs/en.md, phases/02-ml-fundamentals/05-support-vector-machines/code/svm.py, phases/02-ml-fundamentals/14-naive-bayes/code/naive_bayes.py, phases/02-ml-fundamentals/14-naive-bayes/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Cây `max_depth` | None | Phát triển đến khi mọi lá thuần |
| Cây `min_samples_split` | 2 | Một điều khiển cắt tỉa trước |
| Cây `criterion` | "gini" | Gini và entropy chia gần như giống nhau |
| Rừng `n_trees` | 100 | scikit-learn dùng `n_estimators=100` |
| Rừng `max_features` | "sqrt" | Hồi quy dùng n_features/3 |
| KNN `k` | 5 | Bắt đầu gần sqrt(N). K lẻ cho nhị phân |
| SVM `rbf_kernel` gamma | 0.5 | `polynomial_kernel` bậc 3 |
| GaussianNB `var_smoothing` | 1e-9 | Ngăn phép chia cho phương sai không |

## Failures and fixes
type: troubleshooting
from: phases/02-ml-fundamentals/03-logistic-regression/docs/en.md, phases/02-ml-fundamentals/04-decision-trees/docs/en.md, phases/02-ml-fundamentals/05-support-vector-machines/docs/en.md, phases/02-ml-fundamentals/06-knn-and-distances/docs/en.md, phases/02-ml-fundamentals/14-naive-bayes/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Logistic thất bại trên các đường tròn | Ranh giới luôn tuyến tính | Thêm các đặc trưng đa thức |
| Độ chính xác SVM kém | Các đặc trưng chưa đổi tỷ lệ làm méo biên | `StandardScaler` trong một `Pipeline` |
| `SVC` quá chậm | Dạng đối ngẫu là $O(n^2)$ đến $O(n^3)$ | Dạng nguyên thủy `LinearSVC` |
| KNN suy giảm với nhiều đặc trưng | Lời nguyền số chiều | PCA hoặc UMAP trước |
| Một cây thay đổi theo dữ liệu | Một cây đơn có phương sai cao | Dùng một rừng ngẫu nhiên |
| MDI xếp hạng một đặc trưng nhiễu cao | Thiên lệch về số lượng giá trị cao | Độ quan trọng hoán vị |
| NB cho xác suất 0 | Từ chưa thấy trong một lớp | Làm trơn Laplace, alpha 1 |
| MultinomialNB từ chối các đặc trưng | Các giá trị đặc trưng âm | GaussianNB hoặc dịch chuyển các giá trị |

## Questions
type: qa
from: phases/02-ml-fundamentals/02-linear-regression/docs/en.md, phases/02-ml-fundamentals/03-logistic-regression/docs/en.md, phases/02-ml-fundamentals/04-decision-trees/docs/en.md, phases/02-ml-fundamentals/05-support-vector-machines/docs/en.md, phases/02-ml-fundamentals/14-naive-bayes/docs/en.md

- **Tại sao không MSE cho hồi quy logistic?** Với một sigmoid, MSE không lồi. Binary cross-entropy lồi.
- **Tại sao NB hoạt động với một giả định sai?** Phân loại cần các thứ hạng đúng, không phải các xác suất đúng.
- **Tại sao một rừng thắng một cây?** Lấy trung bình các cây đã khử tương quan làm giảm phương sai mà không thêm độ chệch.
- **Tại sao chỉ các vector hỗ trợ có vai trò?** Các điểm ngoài biên có hinge loss bằng không.
- **NB hay hồi quy logistic?** Bắt đầu với NB. Chuyển khi dữ liệu lớn và NB chững lại.
- **Phương trình chuẩn hay hạ gradient?** Phương trình chuẩn cho dữ liệu nhỏ. Hạ gradient cho dữ liệu lớn.
- **Tôi có tin các xác suất NB không?** Không. Dùng `CalibratedClassifierCV` với `cv=5`.

## From-scratch classes
type: task-table
from: phases/02-ml-fundamentals/02-linear-regression/code/linear_regression.py, phases/02-ml-fundamentals/03-logistic-regression/code/logistic_regression.py, phases/02-ml-fundamentals/04-decision-trees/code/trees.py, phases/02-ml-fundamentals/05-support-vector-machines/code/svm.py, phases/02-ml-fundamentals/14-naive-bayes/code/naive_bayes.py

| Tác vụ | Mã |
|---|---|
| Đường thẳng dạng đóng | `LinearRegressionNormal()` |
| Độ không thuần node | `gini_impurity(labels)` |
| Giá trị kernel | `rbf_kernel(x, z, gamma=0.5)` |
| Hinge loss batch | `hinge_loss(X, y, w, b)` |
| Bộ phân loại văn bản | `MultinomialNB(alpha=1.0)` |
