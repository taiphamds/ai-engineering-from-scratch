# Evidence: cheatsheets/linear-algebra.md

Abbreviations: P = phases/01-math-foundations. L01 = P/01-linear-algebra-intuition, L02 = P/02-vectors-matrices-operations, L03 = P/03-matrix-transformations, L11 = P/11-singular-value-decomposition, L17 = P/17-linear-systems. d = docs/en.md. L01/v = code/vectors.py, L03/t = code/transformations.py, L11/s = code/svd.py, L17/c = code/linear_systems.py.

## SVD: rotate, scale, rotate (architecture, 7 nodes, 6 edges)
- Không gian đầu vào n chiều: L11/d:34, 40
- V^T xoay: L11/d:34, 40
- Sigma đổi tỷ lệ dọc từng trục, các giá trị kỳ dị sigma_i: L11/d:35, 57, 77-80
- U xoay: L11/d:36, 41
- Không gian đầu ra m chiều: L11/d:36, 41
- Các vector riêng A^T A là V: L11/d:121
- Các vector riêng A A^T là U: L11/d:129
- Các cạnh theo thứ tự V^T, Sigma, U: L11/d:27, 44

## Gaussian elimination with partial pivoting (flow, 6 steps)
1. Phần tử lớn nhất trong cột k tại hoặc dưới hàng k: L17/d:88
2. Hoán đổi với hàng k, pivot nhỏ khuếch đại các lỗi làm tròn: L17/d:89, 118
3. Pivot dưới 1e-12 gây ValueError: L17/c:12-13
4. m = A[i][k] / A[k][k], trừ m lần hàng k: L17/d:90-92
5. Thế ngược từ phương trình cuối lên trên: L17/d:93
6. L lưu các hệ số nhân, U là ma trận đã khử, PA = LU: L17/d:139, 163

## Tasks in NumPy (task-table, 8 rows)
- np.dot(a, b), np.linalg.norm(a): L01/d:374-375
- A @ B: L02/d:284
- A * B theo từng phần tử: L02/d:283
- np.linalg.matrix_rank(A): L01/d:389
- np.linalg.eig(A): L03/d:386
- np.linalg.svd(A, full_matrices=False): L11/d:426
- np.linalg.lstsq(A, b, rcond=None)[0]: L11/d:484
- np.allclose(Q @ Q.T, np.eye(3)): L01/d:396-397

## Truncate, compress and invert with SVD (annotated-code, 8 lines)
- np.linalg.svd(A, full_matrices=False), được sắp xếp theo thứ tự giảm dần: L11/d:62, 479
- U[:, :k] @ np.diag(S[:k]) @ Vt[:k, :], hạng-k tốt nhất (Eckart-Young): L11/d:140, 440
- compressed_size = k * (rows + cols + 1): L11/d:451
- A_pinv = Vt.T @ S_inv @ U.T với S_inv = np.diag(1.0 / S): L11/d:480-481
- x_svd = A_pinv @ b, bình phương tối thiểu: L11/d:299, 483
- x_pinv = np.linalg.pinv(A) @ b: L11/d:485
- svd_from_scratch(A) trả về U, S, V với lặp lũy thừa và deflation: L11/d:368, L11/s:24, 59
- pseudoinverse_via_svd(A, tol=1e-10), 1/s nếu s > tol: L11/s:77-80

## Solve Ax = b from scratch (annotated-code, 9 lines)
- gaussian_elimination(A, b), O(n^3): L17/c:4, L17/d:114
- lu_decompose(A) trả về P, L, U, PA = LU: L17/c:26, L17/d:163, 450
- lu_solve(P, L, U, b), O(n^2) mỗi b mới: L17/c:47, L17/d:149, 161
- cholesky(A), A = L L^T, chỉ SPD: L17/c:62, L17/d:203
- cholesky_solve(L, b), thế xuôi rồi thế ngược: L17/c:79-90
- w_ols = least_squares_normal(X, y), các phương trình chuẩn: L17/d:490-493, 529
- w_ridge = ridge_regression(X, y, lam=1.0), lam * np.eye(n): L17/d:497, 536
- conjugate_gradient(A, b) trả về x và k + 1, tối đa n lần lặp: L17/c:114-137, L17/d:343
- condition_number(A) trả về S[0] / S[-1], inf khi S[-1] < 1e-15: L17/c:107-111

## Transformation matrices (command-table, 8 rows)
- rotation_2d(theta) [[c, -s], [s, c]], bảo toàn các khoảng cách, det 1: L03/d:240-242, 452
- scaling_2d(sx, sy), det sx * sy: L03/d:244-245, 224
- shearing_2d(kx, ky) [[1, kx], [ky, 1]], các hình bình hành: L03/d:100, 247-248
- reflection_y() [[-1, 0], [0, 1]], det -1: L03/d:221, 253-254
- reflection_x() [[1, 0], [0, -1]]: L03/d:250-251, 455
- mat_mul(S, R) là xoay rồi đổi tỷ lệ: L03/d:292
- eigenvalues_2x2(matrix), phức khi biệt thức < 0: L03/d:306-318
- eigenvector_2x2(matrix, eigenvalue), được chuẩn hóa: L03/d:322-335

## Key formulas (concepts, 8 bullets)
- (m x n) @ (n x p) = (m x p): L02/d:56
- Công thức cosine, 1 cùng hướng, 0 trực giao: L01/d:485
- Phép chiếu, phần dư vuông góc: L01/d:129, 488
- Av = lambda v, det(A - lambda I) = 0: L03/d:174, 461
- phương trình đặc trưng 2x2: L03/d:306
- A = U Sigma V^T, A v_i = sigma_i u_i, hạng = số giá trị kỳ dị khác không: L11/d:52, 77, 544
- Các phương trình chuẩn, ridge thêm lambda I: L17/d:238, 276
- kappa = sigma_max / sigma_min: L17/d:318

## Pick a solver (command-table, 7 rows)
- Khử Gaussian: L17/d:372
- Phân rã LU: L17/d:373
- Phân rã QR: L17/d:374
- Cholesky, nhanh gấp đôi LU: L17/d:215, 375
- Các phương trình chuẩn: L17/d:376
- SVD / nghịch đảo giả: L17/d:377
- Gradient liên hợp: L17/d:378

## Numbers and defaults (defaults, 8 rows)
- rank() kiểm tra bằng không 1e-10: L01/v:109-116
- Kiểm tra pivot 1e-12 gây ValueError: L17/c:12-13
- power_iteration num_iters=200, tol=1e-10: L11/s:4, 15-17
- conjugate_gradient tol=1e-10, max_iter = n: L17/c:114-117
- kappa < 100 an toàn: L17/d:333
- kappa gần 10^{16} cho float64 vô nghĩa: L17/d:335
- k=50 cho 14.6% của 800 x 600: L11/d:176, 185
- Hạng LoRA 16, 131K so với 16M tham số: L01/d:441

## Troubleshooting (troubleshooting, 8 rows)
- Kích thước không khớp do các chiều bên trong: L02/d:56-65, L02/d:331
- inverse_2x2 gây ValueError khi định thức là 0: L02/d:215-216, 327
- "Matrix is not positive definite", thêm lambda I: L17/d:281, 479
- Các đặc trưng cộng tuyến gây các trọng số không ổn định: L01/d:89, L17/d:394
- kappa gần 10^k mất k chữ số, QR hoặc SVD: L17/d:334, 384
- eig(A.T @ A) bình phương số điều kiện, dùng np.linalg.svd(A): L11/d:317, 332
- B @ A áp dụng A trước: L03/d:147, 456
- Dung sai như 1e-9 cho các phép kiểm tra Gram-Schmidt: L01/d:460

## Questions (qa, 5 bullets)
- LU: O(n^3) một lần, O(n^2) mỗi lần giải: L17/d:161
- Cholesky cho SPD, X^T X + lambda I là SPD với lambda > 0: L17/d:203, 281
- Định thức: thang diện tích, 0 ép sập, -1 đảo: L03/d:215-221
- Eckart-Young, sai số phổ sigma_{k+1}: L11/d:140, 149
- Độ lớn trị riêng trên 1 bùng nổ, dưới 1 biến mất: L03/d:209

## Tips (tips, 6 bullets)
- PCA là SVD trên dữ liệu đã định tâm, các thành phần là V: L11/d:336, 351
- Phương sai được giải thích sigma_i^2 / (n-1): L11/d:352
- Khoảng cách trong các giá trị kỳ dị, giữ trên nó: L11/d:273-276
- Công thức số điều kiện Ridge: L17/d:337
- Nghịch đảo giả cho nghiệm chuẩn nhỏ nhất: L17/d:306-309
- Khởi tạo trực giao bằng QR: L17/d:390
