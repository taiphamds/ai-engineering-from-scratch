---
id: probability-statistics
title: Probability and Statistics for ML
code: PS
subtitle: Các phân phối, Bayes, kiểm định, bootstrap, lấy mẫu từ logits và các chuỗi Markov. Python và SciPy từ đầu.
hue: 160
sources: phases/01-math-foundations/06-probability-and-distributions, phases/01-math-foundations/07-bayes-theorem, phases/01-math-foundations/15-statistics-for-ml, phases/01-math-foundations/16-sampling-methods, phases/01-math-foundations/22-stochastic-processes
source_hash: 229da09316216de4
---

## Logits to a token
type: architecture
from: phases/01-math-foundations/16-sampling-methods/docs/en.md, phases/01-math-foundations/16-sampling-methods/code/sampling.py

```arch
node | logits | 1,1 | Logits | one per token
node | temp | 2,1 | Temperature | divide by T
node | soft | 3,1 | Softmax | subtract max first
node | topk | 1,2 | Top-k | keep k, renormalize
node | topp | 2,2 | Top-p | smallest set with cumsum >= p
node | pick | 3,2 | Sample | sample_from_probs
edge | logits | temp |
edge | temp | soft |
edge | soft | topk | probs
edge | topk | topp | then
edge | topp | pick |
```

## Bayesian A/B test
type: flow
from: phases/01-math-foundations/07-bayes-theorem/docs/en.md, phases/01-math-foundations/07-bayes-theorem/code/bayes.py

1. **Prior**: bắt đầu mỗi biến thể tại Beta(1, 1). Nó đồng đều.
2. **Dữ liệu**: A nhận 50 lượt nhấp trong 1000 lượt xem. B nhận 65 lượt nhấp trong 1000 lượt xem.
3. **Cập nhật**: `beta_update(alpha, beta_param, successes, failures)` cộng các số đếm.
4. **Các posterior**: A là Beta(51, 951), trung bình 0.051. B là Beta(66, 936), trung bình 0.066.
5. **Monte Carlo**: lấy 100,000 mẫu từ mỗi bên. P(B > A) là tỷ phần nơi B thắng.
6. **Quyết định**: đưa B vào sử dụng trên 0.95. Đưa A vào sử dụng dưới 0.05. Nếu không thu thập thêm dữ liệu.

## Tasks in code
type: task-table
span: 2
from: phases/01-math-foundations/07-bayes-theorem/docs/en.md, phases/01-math-foundations/07-bayes-theorem/code/bayes.py, phases/01-math-foundations/15-statistics-for-ml/code/statistics.py, phases/01-math-foundations/06-probability-and-distributions/code/probability.py

| Tác vụ | Mã |
|---|---|
| Posterior từ một kiểm định | `bayes(prior=0.0001, likelihood=0.99, false_positive_rate=0.01)` |
| Lặp lại kiểm định | `sequential_bayes(prior, likelihood, false_positive_rate, num_tests)` |
| Bộ lọc spam với làm trơn cộng một | `NaiveBayes(smoothing=1.0)`, rồi `classifier.train(train_docs, train_labels)` |
| Loss từ logits | `cross_entropy_loss(logits, target_index)` |
| Khoảng tin cậy bootstrap | `bootstrap_statistic(data, stat_func, n_bootstrap=5000, ci=95)` |
| Kiểm định t Welch, kiểm định t ghép cặp | `two_sample_ttest(data1, data2)`, `paired_ttest(data1, data2)` |
| Kích thước hiệu ứng | `cohens_d(data1, data2)`, rồi `interpret_cohens_d(d)` |
| Hiệu chỉnh cho nhiều kiểm định | `bonferroni_correction(p_values, alpha=0.05)` |

## Sample from scratch
type: annotated-code
lang: python
from: phases/01-math-foundations/16-sampling-methods/docs/en.md, phases/01-math-foundations/16-sampling-methods/code/sampling.py

```python
x = sample_exponential_inverse_cdf(lam)  # -log(u) / lam
x = rejection_sample(target_pdf, proposal_sample, proposal_pdf, M)  # accept rate 1/M
est = importance_sampling_estimate(f, target_pdf, proposal_pdf, proposal_sample, n)
idx = temperature_sample(logits, temperature)  # z / T, then softmax
idx = top_k_sample(logits, k)  # keep the k largest logits
idx = top_p_sample(logits, p)  # stop when cumsum >= p
z = reparam_sample(mu, sigma)  # mu + sigma * epsilon
y = gumbel_softmax_sample(log_probs, temperature)  # soft one-hot
```

## Library calls
type: annotated-code
lang: python
from: phases/01-math-foundations/06-probability-and-distributions/docs/en.md, phases/01-math-foundations/16-sampling-methods/docs/en.md, phases/01-math-foundations/22-stochastic-processes/docs/en.md

```python
normal = stats.norm(loc=0, scale=1)
normal.cdf(1.96)  # P(X < 1.96)
normal.ppf(0.975)  # inverse CDF
samples = normal.rvs(size=10000)
probs = softmax(logits)  # from scipy.special
rng = np.random.default_rng(42)
token = rng.choice(len(logits), p=probs)
distribution = distribution @ P  # power method, repeat 100 times
eigenvalues = np.linalg.eigvals(P)
spectral_gap = 1 - sorted(np.abs(eigenvalues))[-2]  # mixing time near 1/gap
```

## Key formulas
type: concepts
from: phases/01-math-foundations/06-probability-and-distributions/docs/en.md, phases/01-math-foundations/07-bayes-theorem/docs/en.md, phases/01-math-foundations/15-statistics-for-ml/docs/en.md, phases/01-math-foundations/16-sampling-methods/docs/en.md, phases/01-math-foundations/22-stochastic-processes/docs/en.md

- **Bayes**: $P(A \mid B) = \frac{P(B \mid A) \cdot P(A)}{P(B)}$. $P(B)$ là hệ số chuẩn hóa.
- **Phương sai**: $\mathrm{Var}(X) = \mathbb{E}[X^2] - (\mathbb{E}[X])^2$. Phương sai mẫu chia cho $n-1$.
- **Softmax với T**: $p_i = \exp(z_i / T) / \sum_j \exp(z_j / T)$.
- **Làm trơn Laplace**: cộng 1 vào mỗi số đếm và kích thước từ vựng vào tổng.
- **Cập nhật Beta**: prior Beta(a, b) với s thành công và f thất bại cho Beta(a + s, b + f).
- **Trọng số importance**: $w(x) = p(x) / q(x)$. Lấy trung bình $f(x_i) \, w(x_i)$ trên $x_i \sim q$.
- **Metropolis-Hastings**: chấp nhận với $\min(1, a)$. Một đề xuất đối xứng cho $a = p(x') / p(x)$.
- **Langevin**: $x_{t+1} = x_t - dt \, \nabla U(x_t) + \sqrt{2 T \, dt} \, z_t$.

## Distributions
type: command-table
from: phases/01-math-foundations/06-probability-and-distributions/docs/en.md, phases/01-math-foundations/07-bayes-theorem/docs/en.md, phases/01-math-foundations/16-sampling-methods/docs/en.md, phases/01-math-foundations/22-stochastic-processes/docs/en.md

| Lệnh | Chức năng |
|---|---|
| Bernoulli | Trung bình p, phương sai p(1-p). Phân loại nhị phân |
| Categorical | Các xác suất cộng thành 1. Đầu ra softmax |
| Poisson | Trung bình và phương sai đều là lambda. Các số đếm sự kiện |
| Uniform(0, 1) | E[U] = 0.5, Var(U) = 1/12. Khởi đầu của mọi bộ lấy mẫu |
| Normal | 68%, 95%, 99.7% trong 1, 2, 3 sigma |
| Beta(a, b) | Trung bình a/(a+b). Prior liên hợp cho Bernoulli |
| Exponential | CDF nghịch đảo cho x = -ln(u) / lambda |
| Chuyển động Brown | B(t) là chuẩn với trung bình 0 và phương sai t |

## Pick a test
type: command-table
from: phases/01-math-foundations/15-statistics-for-ml/docs/en.md

| Lệnh | Chức năng |
|---|---|
| Kiểm định t một mẫu | Trung bình đối chiếu với mu_0. Bậc tự do n - 1 |
| Kiểm định t Welch | Hai nhóm độc lập. Không giả định phương sai bằng nhau |
| Kiểm định t ghép cặp | Cùng các fold cho cả hai mô hình. Kiểm định d_i đối chiếu với 0 |
| Chi bình phương | Tần suất quan sát đối chiếu với kỳ vọng |
| Mann-Whitney U | Hai nhóm không có giả định chuẩn |
| Wilcoxon signed-rank | Dữ liệu ghép cặp. Tốt cho 5 hoặc 10 fold |
| Spearman rho | Quan hệ đơn điệu trên các thứ hạng. Vững với các ngoại lệ |
| Bootstrap | Bất kỳ chỉ số nào. CI 95% từ các phân vị 2.5 và 97.5 |

## Numbers and defaults
type: defaults
from: phases/01-math-foundations/07-bayes-theorem/docs/en.md, phases/01-math-foundations/15-statistics-for-ml/docs/en.md, phases/01-math-foundations/15-statistics-for-ml/code/statistics.py, phases/01-math-foundations/16-sampling-methods/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Mức ý nghĩa alpha | 0.05 | Bác bỏ H0 khi p dưới nó |
| z cho một khoảng 95% | 1.96 | x_bar cộng hoặc trừ z nhân s / sqrt(n) |
| `n_bootstrap` | 5000 | Phạm vi bài học là 1000 đến 10000 |
| Kích thước mẫu CLT | n >= 30 | Sử dụng n >= 100 cho dữ liệu lệch |
| d của Cohen, hiệu ứng lớn | 0.8 | 0.2 nhỏ, 0.5 vừa |
| Chấp nhận MH, đề xuất Gaussian | 0.234 | Số chiều cao |
| Top-k `k` | 40 | Thiết lập điển hình |
| Temperature với top-p | 0.7 + top-p 0.9 | Mục đích chung |

## Troubleshooting
type: troubleshooting
from: phases/01-math-foundations/06-probability-and-distributions/docs/en.md, phases/01-math-foundations/07-bayes-theorem/docs/en.md, phases/01-math-foundations/15-statistics-for-ml/docs/en.md, phases/01-math-foundations/16-sampling-methods/docs/en.md, phases/01-math-foundations/22-stochastic-processes/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| exp(102) tràn trong softmax | Các logit lớn | Trừ logit tối đa trước |
| Xác suất chuỗi là 0.0 | Underflow sau khoảng 30 số hạng | Cộng các log xác suất |
| Điểm Naive Bayes là 0 | Từ chưa thấy có số đếm MLE 0 | Làm trơn Laplace cộng một |
| Xét nghiệm 99% cho khoảng 1% bị bệnh | Prior hiếm chi phối | Sử dụng tỷ lệ nền. Chạy một xét nghiệm thứ hai |
| Một trong 20 chỉ số có ý nghĩa | 64% khả năng dương tính giả | Bonferroni: alpha / m |
| p-value rất nhỏ trên mức tăng 0.03% | n rất lớn | Báo cáo cả kích thước hiệu ứng |
| Chuỗi MH kẹt hoặc chậm | Tỷ lệ đề xuất quá lớn hoặc quá nhỏ | Tinh chỉnh về khoảng 23% chấp nhận |
| Một vài mẫu chi phối ước lượng | Đề xuất q xa p | Tự chuẩn hóa các trọng số |

## Questions
type: qa
from: phases/01-math-foundations/15-statistics-for-ml/docs/en.md, phases/01-math-foundations/16-sampling-methods/docs/en.md, phases/01-math-foundations/22-stochastic-processes/docs/en.md, phases/01-math-foundations/07-bayes-theorem/docs/en.md

- **p-value có phải khả năng H0 đúng không?** Không. Nó là P(dữ liệu cực đoan như thế này khi cho H0).
- **Một CI 95% nghĩa là gì?** 95% các khoảng từ các thí nghiệm lặp lại chứa trung bình thực.
- **Tại sao thủ thuật tái tham số hóa?** Lấy mẫu chặn các gradient. z = mu + sigma * epsilon khả vi.
- **Tại sao top-p thay vì top-k?** Top-p thích nghi tập ứng viên theo độ tin cậy mô hình.
- **Một chuỗi trộn nhanh đến đâu?** Một spectral gap 0.2 cần khoảng 5 bước. 0.01 cần khoảng 100.
- **MAP liên quan thế nào đến regularization?** Một prior Gaussian là L2. Một prior Laplace là L1.

## Tips
type: tips
from: phases/01-math-foundations/15-statistics-for-ml/docs/en.md, phases/01-math-foundations/16-sampling-methods/docs/en.md, phases/01-math-foundations/22-stochastic-processes/docs/en.md

- Đánh giá cả hai mô hình trên cùng tập kiểm thử và cùng các fold.
- Báo cáo p-value và kích thước hiệu ứng cùng nhau.
- Sai số Monte Carlo là O(1 / sqrt(N)) trong bất kỳ số chiều nào.
- Loại bỏ các mẫu burn-in. Chạy nhiều chuỗi từ các điểm bắt đầu khác nhau.
- Một bước đi ngẫu nhiên trôi khoảng sqrt(n) từ gốc sau n bước.
- Sử dụng T = 0.0 (tham lam) cho các câu trả lời thực tế và các tác vụ tất định.
