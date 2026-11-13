# Evidence: cheatsheets/ml-model-comparison.md

Abbreviations: P2 = phases/02-ml-fundamentals. LR = P2/02-linear-regression, LG = P2/03-logistic-regression, DT = P2/04-decision-trees, SV = P2/05-support-vector-machines, KN = P2/06-knn-and-distances, NB = P2/14-naive-bayes. d = docs/en.md. Code files: LRc = LR/code/linear_regression.py, DTc = DT/code/trees.py, SVc = SV/code/svm.py, KNc = KN/code/knn.py, NBc = NB/code/naive_bayes.py.

## Models side by side (defaults)
- Hồi quy tuyến tính, gradient descent, siêu phẳng, phương trình chuẩn O(n^3): LR/d:62, 105, 115
- Hồi quy logistic, binary cross-entropy, ranh giới tuyến tính tại 0.5: LG/d:73, 77, 123
- Cây quyết định, độ hỗn tạp Gini, các vùng hình chữ nhật, tham lam, phương sai cao: DT/d:29, 49, 89, 135
- Random forest, bagging, bỏ phiếu đa số hoặc trung bình: DT/d:147, 155
- SVM, hinge loss, biên tối đa, chỉ lưu các support vector: SV/d:84, 117, 382
- KNN lười, không huấn luyện, O(n · d) mỗi truy vấn, lưu tập huấn luyện: KN/d:198-204
- Naive Bayes, đếm tần suất, tuyến tính, phép nhân ma trận: NB/d:191, 197, 200

## Scaling and best data (defaults)
- Hồi quy tuyến tính: chuẩn hóa các đặc trưng, baseline cho mọi tác vụ hồi quy: LR/d:23, 117
- Cây: các kiểu hỗn hợp không cần tiền xử lý, tập dữ liệu nhỏ < 10k hàng: DT/d:21, 182
- SVM: luôn điều chỉnh tỷ lệ, dữ liệu nhỏ và thưa nhiều chiều: SV/d:231-232, 341
- KNN: yêu cầu điều chỉnh tỷ lệ, hoạt động với tối đa khoảng 20-50 đặc trưng: KN/d:163, 305
- Multinomial NB: không điều chỉnh tỷ lệ, văn bản, các tập huấn luyện nhỏ: NB/d:23, 412
- Gaussian NB: không điều chỉnh tỷ lệ, các đặc trưng liên tục có đường cong hình chuông: NB/d:123, 129, 412

## Use each model when (tips)
- baseline hồi quy tuyến tính: LR/d:23
- hồi quy logistic có-hoặc-không với các xác suất, ranh giới tuyến tính: LG/d:3, 21, 123
- random forest, gần như không cần tinh chỉnh siêu tham số, cây mặc định cho các bảng phẳng: DT/d:188, 435
- SVM dữ liệu nhỏ, TF-IDF thưa: SV/d:231-232
- KNN khi dữ liệu thay đổi thường xuyên, thời gian huấn luyện bằng không: KN/d:209-211
- TF-IDF + MultinomialNB, ít hơn 10,000 mẫu: NB/d:372
- BernoulliNB văn bản ngắn, binary=True trong CountVectorizer: NB/d:376, 388

## Losses and formulas (concepts)
- MSE và gradient 2/n: LR/d:52-53, 79-82
- R bình phương, 1.0 hoàn hảo, 0.0 giá trị trung bình: LR/d:135-143
- Sigmoid, 0.5 tại z = 0: LG/d:47-54
- Binary cross-entropy và gradient (p - y) x: LG/d:79-80, 95-98
- Gini, 6 mèo 4 chó 0.48: DT/d:51-60
- Hinge, bằng không ngoài biên: SV/d:117
- RBF kernel, gần 1 cho các điểm gần nhau: SV/d:184, 188
- Làm trơn Multinomial NB, không gian log: NB/d:115-116, 178-181

## Scale, then fit (annotated-code)
- Pipeline, StandardScaler, SVC(kernel="rbf", C=1.0, gamma="scale"): SV/d:331-334
- clf.fit, clf.score, n_support_: SV/d:335-337
- LinearSVC(C=1.0, max_iter=10000), dạng primal cho dữ liệu lớn: SV/d:343, 350
- KNeighborsClassifier(n_neighbors=5, metric="euclidean"): KN/d:330
- MultinomialNB(alpha=1.0), mnb.fit(X_train_counts, y_train): NB/d:334-335
- MultinomialNB không điều chỉnh tỷ lệ: NB/d:412

## Grow a random forest (flow)
1. bootstrap có hoàn lại, khoảng 63%: DT/d:155
2. các hàng out-of-bag để xác thực: DT/d:155
3. sqrt(n_features) cho phân loại: DT/d:157
4. độ lợi thông tin cao nhất: DT/d:89, 99
5. nút thuần nhất hoặc giới hạn cắt tỉa trước: DT/d:246
6. n_trees mặc định 100: DTc:226
7. bỏ phiếu đa số hoặc trung bình: DT/d:147

## Knobs that trade bias and variance (command-table)
- C lớn biên hẹp, overfit: SV/d:104
- C nhỏ biên rộng, underfit: SV/d:105
- K = 1 lỗi huấn luyện bằng không, phương sai cao: KN/d:59
- K = N lớp đa số, độ chệch tối đa: KN/d:62
- max depth cắt tỉa trước: DT/d:109-110
- NB alpha cao hơn làm trơn mạnh hơn: NB/d:163
- Ridge lambda cao hơn trọng số nhỏ hơn: LR/d:154
- SVR epsilon ống rộng hơn ít support vector hơn: SV/d:216

## Defaults in the lesson code (defaults)
- max_depth=None, min_samples_split=2, criterion="gini": DTc:76-77
- các lá thuần nhất khi không dừng: DT/d:107
- Gini so với entropy gần như giống hệt: DTc:574, 636
- n_trees=100, max_features="sqrt": DTc:226-227, n_estimators=100: DT/d:429
- hồi quy n_features/3: DT/d:157
- k=5: KNc:50, sqrt(N) và K lẻ: KN/d:64
- rbf_kernel gamma=0.5, polynomial_kernel degree=3: SVc:29, 33
- var_smoothing=1e-9: NBc:49, làm trơn phương sai bằng không: NB/d:408

## Failures and fixes (troubleshooting)
- logistic trên các vòng tròn, ranh giới tuyến tính, các đặc trưng đa thức: LG/d:123, 509
- SVM các đặc trưng chưa điều chỉnh tỷ lệ: SV/d:341
- SVC O(n^2) đến O(n^3), LinearSVC: SV/d:343
- KNN lời nguyền số chiều, PCA/UMAP trước: KN/d:163
- cây đơn phương sai cao, các rừng: DT/d:135
- độ chệch MDI, độ quan trọng hoán vị: DT/d:171-173
- xác suất bằng không, làm trơn Laplace alpha 1: NB/d:153-161
- các giá trị âm, GaussianNB hoặc dịch chuyển: NB/d:406

## Questions (qa)
- MSE không lồi với sigmoid, BCE lồi: LG/d:77, 89
- xếp hạng hơn hiệu chỉnh: NB/d:56, 62
- lấy trung bình các cây đã khử tương quan: DT/d:159
- chỉ các support vector, hinge bằng không ngoài biên: SV/d:117, 146
- bắt đầu với NB, chuyển sang LR: NB/d:207
- phương trình chuẩn nhỏ, gradient descent lớn: LR/d:105
- CalibratedClassifierCV cv=5: NB/d:392-397

## From-scratch classes (task-table)
- LinearRegressionNormal(): LRc:68
- gini_impurity(labels): DTc:5
- rbf_kernel(x, z, gamma=0.5): SVc:33
- hinge_loss(X, y, w, b): SVc:38
- MultinomialNB(alpha=1.0): NBc:4-5
