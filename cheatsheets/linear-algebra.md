---
id: linear-algebra
title: Linear Algebra for ML
code: LA
subtitle: Các vector, phép biến đổi, trị riêng, SVD và các bộ giải Ax = b. Python tự xây dựng và NumPy từ các bài học.
hue: 230
sources: phases/01-math-foundations/01-linear-algebra-intuition, phases/01-math-foundations/02-vectors-matrices-operations, phases/01-math-foundations/03-matrix-transformations, phases/01-math-foundations/11-singular-value-decomposition, phases/01-math-foundations/17-linear-systems
source_hash: d0fc32de779910f0
---

## SVD: rotate, scale, rotate
type: architecture
from: phases/01-math-foundations/11-singular-value-decomposition/docs/en.md

```arch
node | x | 1,1 | Input space | n-dim
node | vt | 2,1 | V^T | rotate
node | sig | 3,1 | Sigma | scale by sigma_i
node | u | 4,1 | U | rotate
node | ata | 2,2 | A^T A | eigenvectors are V
node | aat | 3,2 | A A^T | eigenvectors are U
node | y | 4,2 | Output space | m-dim
edge | x | vt |
edge | vt | sig |
edge | sig | u |
edge | u | y |
edge | ata | vt | V
edge | aat | u | U
```

## Gaussian elimination with partial pivoting
type: flow
from: phases/01-math-foundations/17-linear-systems/docs/en.md, phases/01-math-foundations/17-linear-systems/code/linear_systems.py

1. **Pivot**: trong cột k, tìm phần tử lớn nhất tại hoặc dưới hàng k.
2. **Hoán đổi**: hoán đổi hàng đó với hàng k. Một pivot nhỏ khuếch đại các lỗi làm tròn.
3. **Kiểm tra**: một pivot dưới `1e-12` gây `ValueError`.
4. **Khử**: với mỗi hàng i dưới k, tính m = A[i][k] / A[k][k]. Trừ m lần hàng k.
5. **Thế ngược**: giải phương trình cuối trước, rồi đi lên.
6. **Tái sử dụng**: L lưu các hệ số nhân. U là ma trận đã khử. PA = LU.

## Tasks in NumPy
type: task-table
from: phases/01-math-foundations/01-linear-algebra-intuition/docs/en.md, phases/01-math-foundations/02-vectors-matrices-operations/docs/en.md, phases/01-math-foundations/03-matrix-transformations/docs/en.md, phases/01-math-foundations/11-singular-value-decomposition/docs/en.md, phases/01-math-foundations/17-linear-systems/docs/en.md

| Tác vụ | Mã |
|---|---|
| Tích vô hướng và độ dài | `np.dot(a, b)`, `np.linalg.norm(a)` |
| Nhân ma trận | `A @ B` |
| Nhân theo từng phần tử | `A * B` |
| Hạng | `np.linalg.matrix_rank(A)` |
| Các trị riêng và vector riêng | `np.linalg.eig(A)` |
| SVD mỏng | `np.linalg.svd(A, full_matrices=False)` |
| Bình phương tối thiểu | `np.linalg.lstsq(A, b, rcond=None)[0]` |
| QR, kiểm tra Q | `np.allclose(Q @ Q.T, np.eye(3))` |

## Truncate, compress and invert with SVD
type: annotated-code
lang: python
from: phases/01-math-foundations/11-singular-value-decomposition/docs/en.md, phases/01-math-foundations/11-singular-value-decomposition/code/svd.py

```python
U, S, Vt = np.linalg.svd(A, full_matrices=False)  # S sorted in decreasing order
A_k = U[:, :k] @ np.diag(S[:k]) @ Vt[:k, :]  # best rank-k approximation
compressed_size = k * (rows + cols + 1)  # storage for rank k
A_pinv = Vt.T @ np.diag(1.0 / S) @ U.T  # pseudoinverse, nonzero S only
x_svd = A_pinv @ b  # least-squares solution
x_pinv = np.linalg.pinv(A) @ b  # same result from NumPy
U, S, V = svd_from_scratch(A)  # power iteration and deflation
A_pinv = pseudoinverse_via_svd(A, tol=1e-10)  # 1/s only for s above tol
```

## Solve Ax = b from scratch
type: annotated-code
lang: python
from: phases/01-math-foundations/17-linear-systems/docs/en.md, phases/01-math-foundations/17-linear-systems/code/linear_systems.py

```python
x = gaussian_elimination(A, b)  # partial pivoting, O(n^3)
P, L, U = lu_decompose(A)  # PA = LU, pay O(n^3) one time
x = lu_solve(P, L, U, b)  # O(n^2) for each new b
L = cholesky(A)  # A = L L^T, symmetric positive definite only
x = cholesky_solve(L, b)  # forward, then back substitution
w_ols = least_squares_normal(X, y)  # solves A^T A x = A^T b
w_ridge = ridge_regression(X, y, lam=1.0)  # adds lam * np.eye(n)
x, iters = conjugate_gradient(A, b)  # SPD, at most n iterations
kappa = condition_number(A)  # S[0] / S[-1], inf if singular
```

## Transformation matrices
type: command-table
from: phases/01-math-foundations/03-matrix-transformations/docs/en.md, phases/01-math-foundations/03-matrix-transformations/code/transformations.py

| Lệnh | Chức năng |
|---|---|
| `rotation_2d(theta)` | [[c, -s], [s, c]]. Giữ các khoảng cách. det 1 |
| `scaling_2d(sx, sy)` | [[sx, 0], [0, sy]]. det là sx * sy |
| `shearing_2d(kx, ky)` | [[1, kx], [ky, 1]]. Các hình chữ nhật trở thành các hình bình hành |
| `reflection_y()` | [[-1, 0], [0, 1]]. Đảo hướng. det -1 |
| `reflection_x()` | [[1, 0], [0, -1]]. det -1 |
| `mat_mul(S, R)` | Xoay trước, rồi đổi tỷ lệ. Thứ tự quan trọng |
| `eigenvalues_2x2(matrix)` | Các nghiệm của phương trình đặc trưng. Phức nếu biệt thức < 0 |
| `eigenvector_2x2(matrix, eigenvalue)` | Vector riêng đơn vị cho một trị riêng |

## Key formulas
type: concepts
from: phases/01-math-foundations/01-linear-algebra-intuition/docs/en.md, phases/01-math-foundations/02-vectors-matrices-operations/docs/en.md, phases/01-math-foundations/03-matrix-transformations/docs/en.md, phases/01-math-foundations/11-singular-value-decomposition/docs/en.md, phases/01-math-foundations/17-linear-systems/docs/en.md

- **Các kích thước**: (m x n) @ (n x p) = (m x p). Các chiều bên trong phải khớp.
- **Cosine**: $\cos\theta = \frac{a \cdot b}{\lvert a\rvert \lvert b\rvert}$. 1 là cùng hướng, 0 là trực giao.
- **Phép chiếu**: $\text{proj}_b a = \frac{a \cdot b}{b \cdot b} b$. Phần dư vuông góc với $b$.
- **Riêng**: $Av = \lambda v$. Các trị riêng là các nghiệm của $\det(A - \lambda I) = 0$.
- **Các trị riêng 2x2**: $\lambda^2 - (a+d)\lambda + (ad - bc) = 0$.
- **SVD**: $A = U \Sigma V^T$ và $A v_i = \sigma_i u_i$. Hạng là số lượng $\sigma_i$ khác không.
- **Các phương trình chuẩn**: $A^T A x = A^T b$. Ridge thêm $\lambda I$ vào $A^T A$.
- **Số điều kiện**: $\kappa = \sigma_{\max} / \sigma_{\min}$.

## Pick a solver
type: command-table
from: phases/01-math-foundations/17-linear-systems/docs/en.md

| Lệnh | Chức năng |
|---|---|
| Khử Gaussian | A vuông, không suy biến. O(n^3). Một lần giải |
| Phân rã LU | Nhiều lần giải với cùng A. O(n^2) cho mỗi lần giải |
| Phân rã QR | Bình phương tối thiểu với m >= n. Ổn định về số |
| Cholesky | A đối xứng xác định dương. Nhanh gấp đôi LU |
| Các phương trình chuẩn | Thừa phương trình, n nhỏ. Hồi quy tuyến tính |
| SVD / nghịch đảo giả | A thiếu hạng. Nghiệm chuẩn nhỏ nhất |
| Gradient liên hợp | A SPD thưa lớn. Lặp |

## Numbers and defaults
type: defaults
from: phases/01-math-foundations/01-linear-algebra-intuition/docs/en.md, phases/01-math-foundations/01-linear-algebra-intuition/code/vectors.py, phases/01-math-foundations/11-singular-value-decomposition/docs/en.md, phases/01-math-foundations/11-singular-value-decomposition/code/svd.py, phases/01-math-foundations/17-linear-systems/docs/en.md, phases/01-math-foundations/17-linear-systems/code/linear_systems.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Kiểm tra bằng không trong `rank()` | 1e-10 | Các phần tử nhỏ hơn được tính là không |
| Kiểm tra pivot trong khử | 1e-12 | Pivot nhỏ hơn gây ValueError |
| `power_iteration` `num_iters` | 200 | Dừng sớm tại `tol=1e-10` |
| `conjugate_gradient` `tol` | 1e-10 | `max_iter` mặc định là n |
| Số điều kiện an toàn | < 100 | Nghiệm chính xác |
| Vô nghĩa đối với float64 | 10^{16} | Ma trận thực tế là suy biến |
| Ảnh ở hạng k=50 | 14.6% | Của 800 x 600 giá trị |
| Hạng LoRA | 16 | 131K tham số, không phải 16M |

## Troubleshooting
type: troubleshooting
from: phases/01-math-foundations/01-linear-algebra-intuition/docs/en.md, phases/01-math-foundations/02-vectors-matrices-operations/docs/en.md, phases/01-math-foundations/03-matrix-transformations/docs/en.md, phases/01-math-foundations/11-singular-value-decomposition/docs/en.md, phases/01-math-foundations/17-linear-systems/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Lỗi kích thước không khớp | Các chiều bên trong khác nhau | Viết từng kích thước trước khi bạn nhân |
| `inverse_2x2` gây ValueError | Định thức là 0 | Dùng nghịch đảo giả |
| "Matrix is not positive definite" | A không phải SPD | Thêm lambda I, hoặc dùng LU |
| Các trọng số dao động khi đầu vào thay đổi nhỏ | Các đặc trưng cộng tuyến, thiếu hạng | Loại các đặc trưng hoặc thêm regularization |
| Câu trả lời mất các chữ số | Kappa gần 10^k mất k chữ số | Regularization, hoặc dùng QR hay SVD |
| `np.linalg.eig(A.T @ A)` không chính xác | Nó bình phương số điều kiện | Dùng `np.linalg.svd(A)` |
| Phép hợp thành cho điểm sai | B @ A áp dụng A trước | Nhân theo thứ tự ngược với thứ tự áp dụng |
| Các tích vô hướng Gram-Schmidt không chính xác bằng 0 | Số dấu phẩy động | So sánh với một dung sai như 1e-9 |

## Questions
type: qa
from: phases/01-math-foundations/03-matrix-transformations/docs/en.md, phases/01-math-foundations/11-singular-value-decomposition/docs/en.md, phases/01-math-foundations/17-linear-systems/docs/en.md

- **Tại sao phân tích bằng LU?** Chi phí O(n^3) được trả một lần. Mỗi b mới tốn O(n^2).
- **Khi nào Cholesky hoạt động?** A đối xứng xác định dương. $X^T X + \lambda I$ là SPD với $\lambda > 0$.
- **Định thức cho bạn biết gì?** Thang diện tích. 0 ép sập một chiều. -1 đảo hướng.
- **Tại sao SVD cắt ngắn là hạng k tốt nhất?** Eckart-Young. Sai số phổ là $\sigma_{k+1}$.
- **Các trị riêng nói gì về độ ổn định?** Độ lớn trên 1 bùng nổ. Dưới 1 biến mất.

## Tips
type: tips
from: phases/01-math-foundations/01-linear-algebra-intuition/docs/en.md, phases/01-math-foundations/11-singular-value-decomposition/docs/en.md, phases/01-math-foundations/17-linear-systems/docs/en.md

- PCA là SVD trên dữ liệu đã định tâm. Các thành phần là các vector kỳ dị phải V.
- Phương sai được giải thích cho từng thành phần là sigma_i^2 / (n-1).
- Tìm một khoảng cách rõ ràng trong các giá trị kỳ dị. Giữ các giá trị trên nó để khử nhiễu.
- Ridge cải thiện số điều kiện thành $(\sigma_{\max} + \lambda) / (\sigma_{\min} + \lambda)$.
- Nghịch đảo giả cho nghiệm có chuẩn nhỏ nhất khi tồn tại nhiều nghiệm.
- Khởi tạo trực giao dùng QR để tạo các cột trọng số trực chuẩn.
