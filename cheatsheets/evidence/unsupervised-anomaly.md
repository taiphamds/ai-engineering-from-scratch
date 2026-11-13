# Evidence: cheatsheets/unsupervised-anomaly.md

Abbreviations: L07 = phases/02-ml-fundamentals/07-unsupervised-learning, L16 = phases/02-ml-fundamentals/16-anomaly-detection, L10 = phases/01-math-foundations/10-dimensionality-reduction. d = docs/en.md. CL = L07/code/clustering.py, AD = L16/code/anomaly_detection.py, DR = L10/code/dim_reduction.py.

## Three jobs without labels (architecture, 7 nodes, 7 edges)
- Dữ liệu thô, không nhãn: L07/d:19-21
- PCA, giữ 90-95% phương sai: L10/d:89
- Phân cụm K-Means, DBSCAN, GMM: L07/d:31-42
- Bộ phát hiện Isolation Forest, LOF: L16/d:123, 166
- Sai số tái tạo, sai số cao là một ngoại lệ: L10/d:193
- Điểm bất thường, xếp hạng rồi ngưỡng: L16/d:207-209, 223-224
- Các điểm được gắn cờ đến con người đánh giá: L16/d:225

## From-scratch calls (task-table, 8)
- kmeans(data, k=3): CL:343
- find_best_k(data, max_k=6), inertia và silhouette: CL:349, CL:93
- dbscan(data, eps=1.5, min_samples=5), nhãn nhiễu -1: CL:352, L07/d:252, 272
- gmm(data, k=3): CL:358
- PCA(n_components=2) và fit_transform: DR:4, 35, L10/d:255-256
- kernel_pca(X, n_components, kernel="rbf", gamma=1.0): DR:197
- zscore_detect(X, threshold=3.0): AD:4
- iqr_detect(X, factor=1.5): AD:14

## The same in sklearn (annotated-code, 10 lines)
- các lần gọi KMeans, DBSCAN, GaussianMixture: L07/d:466-469
- SklearnPCA(n_components=2), explained_variance_ratio_: L10/d:288, 292
- TSNE(n_components=2, perplexity=30, random_state=42): L10/d:297
- UMAP(n_components=2, n_neighbors=15, min_dist=0.1, random_state=42): L10/d:308
- IsolationForest(n_estimators=100, contamination=0.05, random_state=42) và iso.fit(X_train): L16/d:340-341
- fit trên dữ liệu bình thường: L16/d:59
- LocalOutlierFactor(n_neighbors=20, contamination=0.05, novelty=True): L16/d:344
- OneClassSVM(kernel="rbf", gamma="auto", nu=0.05): L16/d:371

## Formulas (concepts, 8)
- inertia: L07/d:490
- silhouette, -1 đến +1: L07/d:63
- z-score và ngưỡng: L16/d:87-90, 451
- các hàng rào IQR: L16/d:106-113
- điểm cô lập, gần 1 bất thường, gần 0.5 bình thường: L16/d:151-155
- c(n) = 2 * H(n-1) - 2*(n-1)/n: L16/d:320
- tỷ lệ được giải thích: L10/d:184-186
- tỷ phần bị mất: L10/d:174-180

## Clustering: use X when (command-table, 5)
- K-Means: L07/d:113
- DBSCAN: L07/d:114, phát hiện nhiễu: L07/d:39, 80
- Phân cấp bộ nhớ O(n^2): L07/d:115
- GMM: L07/d:116, 107
- Ward linkage: L07/d:96

## Reduce and detect: use X when (command-table, 8)
- PCA tiền xử lý và nén: L10/d:122, 129
- t-SNE các lân cận cục bộ, < 10k mẫu: L10/d:124
- UMAP ở quy mô lớn, cục bộ + một phần toàn cục: L10/d:125
- Kernel PCA đa tạp phi tuyến, ma trận kernel n x n: L10/d:155, 158
- Z-score / IQR mỗi đặc trưng, rất nhanh: L16/d:191-192
- Isolation Forest không giả định, số chiều cao: L16/d:157, 193
- LOF các bất thường cục bộ, các mật độ khác nhau, chậm: L16/d:183-185, 194
- One-Class SVM nhỏ đến vừa, ma trận kernel bậc hai: L16/d:376

## Anomaly detection pipeline (flow, 7 steps)
1. dữ liệu baseline: L16/d:220
2. kỹ thuật đặc trưng, các thống kê cuộn, đặc trưng thời gian, tỷ lệ: L16/d:221
3. huấn luyện trên baseline: L16/d:222
4. chấm điểm dữ liệu mới: L16/d:223
5. ngưỡng là một quyết định kinh doanh: L16/d:224
6. cảnh báo và điều tra, đánh giá con người: L16/d:225
7. thu thập phản hồi, tinh chỉnh ngưỡng: L16/d:226

## Defaults and numbers (defaults, 8)
- Ngưỡng Z-score 3.0, 99.7%: L16/d:92, AD:4
- Hệ số IQR 1.5, 3.0 thận trọng hơn: L16/d:115, 121
- n_estimators 100: L16/d:162, AD:91
- max_samples 256: L16/d:163, AD:91
- ngưỡng predict 0.5: AD:130
- contamination 0.05, chỉ ngưỡng: L16/d:164, 340, 355
- t-SNE perplexity 30, điển hình 5-50: L10/d:297, 102
- phương sai được giữ 0.95 hoặc 0.90: L10/d:83, 190

## Failures and fixes (troubleshooting, 8)
- K-Means trên các mặt trăng, không hình cầu, DBSCAN eps=0.3: L07/d:430, 435-439
- K-Means cực tiểu cục bộ, khởi tạo K-Means++: L07/d:55, 472
- Z-score thất bại trên dữ liệu đa mode và các ngoại lệ trong huấn luyện: L16/d:96, 100
- các bất thường không gian chung bị IQR bỏ lỡ, Isolation Forest phát hiện: L16/d:119, L16/d:434
- 0.1% bất thường, độ chính xác 99.9% vô dụng, Precision@k và AUPRC: L16/d:200-202
- mệt mỏi cảnh báo, bắt đầu với một ngưỡng cao: L16/d:400
- điểm trung vị drift tăng, dữ liệu thay đổi hoặc mô hình lỗi thời: L16/d:427, 425
- các khoảng cách t-SNE giữa các cụm không có ý nghĩa: L10/d:103

## Abbreviations (glossary, 8)
- DBSCAN lõi, biên, nhiễu: L07/d:65, 73-76
- GMM các phép gán mềm: L07/d:98-100
- EM E-step và M-step: L07/d:102-105
- PCA phương sai tối đa: L10/d:47
- t-SNE bảo toàn các lân cận: L10/d:95
- UMAP nhanh hơn, cấu trúc toàn cục tốt hơn: L10/d:108-110
- LOF > 1.0 mật độ thấp hơn: L16/d:176-178
- AUPRC tốt hơn AUROC: L16/d:455

## Questions (qa, 6)
- khuỷu tay và silhouette cho K: L07/d:61-63
- mô hình hóa dữ liệu bình thường, các kiểu mới: L16/d:25, 62, 76
- bán giám sát mạnh nhất: L16/d:59
- các bất thường được gán nhãn cho đánh giá: L16/d:60
- mẫu con Isolation Forest: L16/d:157, 163
- các khoảng cách hội tụ trong số chiều cao: L10/d:31
