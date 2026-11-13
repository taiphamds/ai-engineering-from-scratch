---
id: unsupervised-anomaly
title: Clustering, Dimensionality Reduction and Anomalies
code: CD
subtitle: Phân cụm, giảm và gắn cờ các ngoại lệ không có nhãn. K-Means, DBSCAN, GMM, PCA, Isolation Forest, LOF.
hue: 280
sources: phases/02-ml-fundamentals/07-unsupervised-learning, phases/02-ml-fundamentals/16-anomaly-detection, phases/01-math-foundations/10-dimensionality-reduction
source_hash: 3ccb116dd003a31f
---

## Three jobs without labels
type: architecture
from: phases/02-ml-fundamentals/07-unsupervised-learning/docs/en.md, phases/02-ml-fundamentals/16-anomaly-detection/docs/en.md, phases/01-math-foundations/10-dimensionality-reduction/docs/en.md

```arch
node | raw | 1,2 | Raw data | no labels
node | pca | 2,1 | PCA | keep 90-95% variance
node | clu | 3,1 | Clustering | K-Means, DBSCAN, GMM
node | det | 2,3 | Detector | Isolation Forest, LOF
node | rec | 3,2 | Reconstruction error | high error is an outlier
node | score | 3,3 | Anomaly score | rank, then threshold
node | flag | 4,2 | Flagged points | human review
edge | raw | pca |
edge | pca | clu | reduced
edge | pca | rec |
edge | raw | det |
edge | det | score |
edge | rec | flag |
edge | score | flag |
```

## From-scratch calls
type: task-table
from: phases/02-ml-fundamentals/07-unsupervised-learning/code/clustering.py, phases/01-math-foundations/10-dimensionality-reduction/code/dim_reduction.py, phases/02-ml-fundamentals/16-anomaly-detection/code/anomaly_detection.py

| Tác vụ | Mã |
|---|---|
| K cụm, các nhãn cứng | `kmeans(data, k=3)` |
| Inertia và silhouette mỗi K | `find_best_k(data, max_k=6)` |
| Các vùng dày đặc, nhiễu là -1 | `dbscan(data, eps=1.5, min_samples=5)` |
| Các nhãn mềm với EM | `gmm(data, k=3)` |
| Chiếu lên 2 trục | `PCA(n_components=2).fit_transform(X)` |
| Tách các vòng | `kernel_pca(X, n_components, kernel="rbf", gamma=1.0)` |
| Gắn cờ theo các độ lệch chuẩn | `zscore_detect(X, threshold=3.0)` |
| Gắn cờ ngoài các hàng rào | `iqr_detect(X, factor=1.5)` |

## The same in sklearn
type: annotated-code
lang: python
from: phases/02-ml-fundamentals/07-unsupervised-learning/docs/en.md, phases/02-ml-fundamentals/16-anomaly-detection/docs/en.md, phases/01-math-foundations/10-dimensionality-reduction/docs/en.md

```python
km = KMeans(n_clusters=3, random_state=42).fit(data)
db = DBSCAN(eps=1.5, min_samples=5).fit(data)
gmm_model = GaussianMixture(n_components=3, random_state=42).fit(data)
sklearn_pca = SklearnPCA(n_components=2)          # explained_variance_ratio_
tsne = TSNE(n_components=2, perplexity=30, random_state=42)
reducer = UMAP(n_components=2, n_neighbors=15, min_dist=0.1, random_state=42)
iso = IsolationForest(n_estimators=100, contamination=0.05, random_state=42)
iso.fit(X_train)                                  # fit on normal data
lof = LocalOutlierFactor(n_neighbors=20, contamination=0.05, novelty=True)
oc_svm = OneClassSVM(kernel="rbf", gamma="auto", nu=0.05)
```

## Formulas
type: concepts
from: phases/02-ml-fundamentals/07-unsupervised-learning/docs/en.md, phases/02-ml-fundamentals/16-anomaly-detection/docs/en.md, phases/01-math-foundations/10-dimensionality-reduction/docs/en.md

- **Inertia**: tổng các khoảng cách bình phương từ mỗi điểm đến tâm cụm của nó. Thấp hơn chặt hơn.
- **Silhouette**: $(b - a) / \max(a, b)$, từ -1 (cụm sai) đến +1.
- **Z-score**: $(x - \text{mean}) / \text{std}$. Gắn cờ khi giá trị tuyệt đối vượt ngưỡng.
- **Các hàng rào IQR**: $Q1 - \text{factor} \cdot IQR$ và $Q3 + \text{factor} \cdot IQR$, với $IQR = Q3 - Q1$.
- **Điểm cô lập**: $2^{-\text{average\_path\_length}(x) / c(n)}$. Gần 1 là một bất thường, gần 0.5 là bình thường.
- **c(n)**: `2 * H(n-1) - 2*(n-1)/n`, độ dài đường kỳ vọng của một tìm kiếm thất bại.
- **Tỷ lệ được giải thích**: $\text{eigenvalue}_k / \sum \text{all eigenvalues}$
- **Tỷ phần PCA bị mất**: các trị riêng bị loại bỏ trên tất cả các trị riêng.

## Clustering: use X when
type: command-table
from: phases/02-ml-fundamentals/07-unsupervised-learning/docs/en.md

| Lệnh | Chức năng |
|---|---|
| K-Means | Dữ liệu lớn, các cụm hình cầu, K đã biết. Bị các ngoại lệ gây hại |
| DBSCAN | K chưa biết, hình dạng bất kỳ, tìm nhiễu. Thất bại trên mật độ thay đổi |
| Phân cấp | Dữ liệu nhỏ, cần một dendrogram. Bộ nhớ $O(n^2)$ |
| GMM | Các cụm elip chồng lấp, các phép gán mềm |
| Ward linkage | Gộp với mức tăng nhỏ nhất trong phương sai nội cụm |

## Reduce and detect: use X when
type: command-table
from: phases/01-math-foundations/10-dimensionality-reduction/docs/en.md, phases/02-ml-fundamentals/16-anomaly-detection/docs/en.md

| Lệnh | Chức năng |
|---|---|
| PCA | Tiền xử lý và nén. Nhanh, phương sai toàn cục |
| t-SNE | Các biểu đồ 2D của các lân cận cục bộ. Dưới 10k mẫu |
| UMAP | Các biểu đồ 2D ở quy mô lớn. Một phần cấu trúc toàn cục |
| Kernel PCA | Đa tạp phi tuyến. Ma trận kernel là n nhân n |
| Z-score / IQR | Từng đặc trưng một. Rất nhanh |
| Isolation Forest | Không có giả định. Hoạt động trong số chiều cao |
| LOF | Các bất thường cục bộ, các cụm mật độ khác nhau. Chậm |
| One-Class SVM | Dữ liệu nhỏ đến vừa. Ma trận kernel tăng theo bậc hai |

## Anomaly detection pipeline
type: flow
from: phases/02-ml-fundamentals/16-anomaly-detection/docs/en.md

1. **Baseline**: thu thập một giai đoạn không có hoặc rất ít bất thường.
2. **Các đặc trưng**: thêm các thống kê cuộn, đặc trưng thời gian và tỷ lệ.
3. **Huấn luyện**: fit bộ phát hiện trên baseline. Nó học bình thường.
4. **Chấm điểm**: cấp cho mỗi quan sát mới một điểm bất thường.
5. **Ngưỡng**: chọn ngưỡng cắt từ chi phí cảnh báo sai và bỏ lỡ.
6. **Cảnh báo**: gửi các điểm được gắn cờ đến con người đánh giá.
7. **Phản hồi**: ghi lại các bất thường thực và cảnh báo sai. Tinh chỉnh ngưỡng.

## Defaults and numbers
type: defaults
from: phases/02-ml-fundamentals/16-anomaly-detection/docs/en.md, phases/02-ml-fundamentals/16-anomaly-detection/code/anomaly_detection.py, phases/01-math-foundations/10-dimensionality-reduction/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Z-score `threshold` | 3.0 | 99.7% dữ liệu Gaussian nằm trong |
| IQR `factor` | 1.5 | 3.0 gắn cờ ít điểm hơn |
| `n_estimators` | 100 | Các cây cô lập. Thường đủ |
| `max_samples` | 256 | Các hàng mỗi cây, từ bài báo gốc |
| Ngưỡng `predict` | 0.5 | Điểm trên nó là một bất thường |
| `contamination` | 0.05 | Chỉ đặt ngưỡng cắt, không các điểm |
| t-SNE perplexity | 30 | Phạm vi điển hình 5-50 |
| Phương sai được giữ | 0.95 | Hoặc 0.90 cho ngưỡng cắt PCA |

## Failures and fixes
type: troubleshooting
from: phases/02-ml-fundamentals/07-unsupervised-learning/docs/en.md, phases/02-ml-fundamentals/16-anomaly-detection/docs/en.md, phases/01-math-foundations/10-dimensionality-reduction/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| K-Means tách các mặt trăng tệ | Các cụm không hình cầu | Sử dụng DBSCAN với eps=0.3 |
| Các kết quả K-Means thay đổi mỗi lần chạy | Cực tiểu cục bộ của inertia | Cố định seed hoặc sử dụng K-Means++ |
| Z-score bỏ lỡ các điểm | Dữ liệu đa mode hoặc các ngoại lệ trong huấn luyện | Sử dụng IQR hoặc Isolation Forest |
| Các phương pháp theo đặc trưng bỏ lỡ một điểm | Chỉ khác thường trong không gian chung | Sử dụng Isolation Forest |
| Độ chính xác 99.9%, không phát hiện | 0.1% bất thường, độ chính xác vô dụng | Precision@k và AUPRC |
| Những người vận hành bỏ qua các cảnh báo | Quá nhiều cảnh báo sai | Bắt đầu với một ngưỡng cao |
| Điểm trung vị drift tăng | Dữ liệu thay đổi hoặc mô hình lỗi thời | Huấn luyện lại trên dữ liệu bình thường gần đây |
| Các khoảng cách cụm t-SNE khác nhau | Các khoảng cách giữa các cụm không có ý nghĩa | Chỉ đọc các cụm |

## Abbreviations
type: glossary
from: phases/02-ml-fundamentals/07-unsupervised-learning/docs/en.md, phases/02-ml-fundamentals/16-anomaly-detection/docs/en.md, phases/01-math-foundations/10-dimensionality-reduction/docs/en.md

- **DBSCAN**: phân cụm dựa trên mật độ. Các điểm lõi, biên và nhiễu.
- **GMM**: Gaussian Mixture Model. K Gaussian với các phép gán mềm.
- **EM**: Expectation-Maximization. Các xác suất E-step, các tham số M-step.
- **PCA**: Principal Component Analysis. Các trục của phương sai tối đa.
- **t-SNE**: t-Distributed Stochastic Neighbor Embedding. Giữ các lân cận.
- **UMAP**: Uniform Manifold Approximation and Projection. Nhanh hơn, toàn cục hơn.
- **LOF**: Local Outlier Factor. Trên 1.0 là mật độ thấp hơn các lân cận.
- **AUPRC**: diện tích dưới đường precision-recall. Tốt hơn AUROC ở đây.

## Questions
type: qa
from: phases/02-ml-fundamentals/07-unsupervised-learning/docs/en.md, phases/02-ml-fundamentals/16-anomaly-detection/docs/en.md, phases/01-math-foundations/10-dimensionality-reduction/docs/en.md

- **Tôi chọn K thế nào?** Tìm khuỷu tay trong inertia. Kiểm tra điểm silhouette.
- **Tại sao mô hình hóa dữ liệu bình thường?** Các bất thường hiếm và thay đổi. Các lệch khỏi bình thường bao gồm các kiểu mới.
- **Thiết lập huấn luyện tốt nhất là gì?** Bán giám sát: chỉ fit trên một tập sạch dữ liệu bình thường.
- **Ít bất thường được gán nhãn?** Sử dụng chúng cho đánh giá, không huấn luyện.
- **Tại sao Isolation Forest nhanh?** Mỗi cây sử dụng một mẫu con nhỏ.
- **Tại sao giảm số chiều?** Các khoảng cách hội tụ trong số chiều cao. Tìm kiếm lân cận gần nhất dừng hoạt động.
