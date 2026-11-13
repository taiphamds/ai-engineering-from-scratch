# Evidence: cheatsheets/probability-statistics.md

Abbreviations: P = phases/01-math-foundations. L06 = P/06-probability-and-distributions, L07 = P/07-bayes-theorem, L15 = P/15-statistics-for-ml, L16 = P/16-sampling-methods, L22 = P/22-stochastic-processes. d = docs/en.md. L06/c = code/probability.py, L07/c = code/bayes.py, L15/c = code/statistics.py, L16/c = code/sampling.py.

## Logits to a token (architecture, 6 nodes, 5 edges)
- Các logit, một mỗi token: L16/d:244
- Temperature chia các logit cho T: L16/d:247, L16/d:544-546
- Softmax trừ giá trị tối đa trước: L16/d:538-542
- Top-k giữ k và chuẩn hóa lại: L16/d:272-277
- Top-p tập nhỏ nhất với cumsum >= p: L16/d:288, 571
- Lấy mẫu với sample_from_probs: L16/c:216, L16/d:547
- Top-k trước, rồi top-p: L16/d:310

## Bayesian A/B test (flow, 6 steps)
1. Prior Beta(1, 1) cho cả hai: L07/d:413, 356
2. A 50 trong 1000, B 65 trong 1000: L07/d:414
3. beta_update(alpha, beta_param, successes, failures): L07/c:213-214
4. Beta(51, 951) trung bình 0.051, Beta(66, 936) trung bình 0.066: L07/d:416-417
5. 100,000 mẫu mỗi bên, tỷ phần nơi B > A: L07/d:423-425
6. Đưa B vào sử dụng trên 0.95, A dưới 0.05, nếu không thu thập dữ liệu: L07/d:428

## Tasks in code (task-table, 8 rows)
- bayes(prior=0.0001, likelihood=0.99, false_positive_rate=0.01): L07/d:210
- sequential_bayes(prior, likelihood, false_positive_rate, num_tests): L07/c:11
- NaiveBayes(smoothing=1.0), classifier.train(train_docs, train_labels): L07/d:221, 281
- cross_entropy_loss(logits, target_index): L06/c:104
- bootstrap_statistic(data, stat_func, n_bootstrap=5000, ci=95): L15/c:298
- two_sample_ttest(data1, data2) sử dụng welch_df, paired_ttest(data1, data2): L15/c:227-236
- cohens_d(data1, data2), interpret_cohens_d(d): L15/c:343, 356
- bonferroni_correction(p_values, alpha=0.05): L15/c:367

## Sample from scratch (annotated-code, 8 lines)
- sample_exponential_inverse_cdf(lam), -log(u) / lam: L16/d:455-457
- rejection_sample(target_pdf, proposal_sample, proposal_pdf, M), chấp nhận 1/M: L16/d:120, 465
- importance_sampling_estimate(f, target_pdf, proposal_pdf, proposal_sample, n): L16/d:478
- temperature_sample(logits, temperature): L16/d:544-547
- top_k_sample(logits, k): L16/d:555
- top_p_sample(logits, p), dừng khi cumsum >= p: L16/d:563-572
- reparam_sample(mu, sigma) trả về mu + sigma * epsilon: L16/d:583-585
- gumbel_softmax_sample(log_probs, temperature), one-hot mềm: L16/c:336, L16/d:376

## Library calls (annotated-code, 10 lines)
- stats.norm(loc=0, scale=1), normal.rvs(size=10000), normal.cdf(1.96): L06/d:426-429
- normal.ppf(0.975) CDF nghịch đảo: L16/d:626
- softmax từ scipy.special: L06/d:432-433
- np.random.default_rng(42), rng.choice(len(logits), p=probs): L16/d:618, 632
- distribution = distribution @ P trong 100 bước, phương pháp lũy thừa: L22/d:360-361, 366
- np.linalg.eigvals(P), spectral_gap, thời gian trộn 1/spectral_gap: L22/d:381-385

## Key formulas (concepts, 8 bullets)
- Định lý Bayes và hệ số chuẩn hóa: L07/d:49, 64
- Var(X) = E[X^2] - (E[X])^2: L06/d:164; n-1 phương sai mẫu: L15/d:78-83
- Softmax với temperature: L16/d:247
- công thức làm trơn Laplace: L07/d:143-146
- Beta(a + s, b + f): L07/d:362-367
- Các trọng số importance và bộ ước lượng: L16/d:140-143
- MH chấp nhận min(1, a), tỷ lệ đối xứng p(x')/p(x): L22/d:204-208
- Cập nhật Langevin: L22/d:163

## Distributions (command-table, 8 rows)
- Bernoulli trung bình p, phương sai p(1-p): L06/d:101-107
- Categorical cộng thành 1, đầu ra softmax: L06/d:111-115
- Poisson trung bình và phương sai lambda: L06/d:140-145
- Uniform E[U] = 0.5, Var(U) = 1/12, khởi đầu của mọi phương pháp: L16/d:45, 53-54
- Normal 68%, 95%, 99.7%: L06/d:134-137
- Beta trung bình a/(a+b), liên hợp cho Bernoulli: L07/d:346, 353
- Exponential x = -ln(u) / lambda: L16/d:95-98
- Chuyển động Brown trung bình 0 phương sai t: L22/d:60

## Pick a test (command-table, 8 rows)
- Kiểm định t một mẫu, df n - 1: L15/d:208-213
- Kiểm định t Welch, không có phương sai bằng nhau: L15/d:217-223
- Kiểm định t ghép cặp trên d_i đối chiếu với mu_0 = 0: L15/d:226-233
- Chi bình phương quan sát đối chiếu với kỳ vọng: L15/d:237-240
- Mann-Whitney U: L15/d:401
- Wilcoxon signed-rank, 5 hoặc 10 fold: L15/d:402, 424
- Spearman rho, các thứ hạng, các ngoại lệ: L15/d:107-127, 403
- Bootstrap bất kỳ thống kê nào, các phân vị thứ 2.5 và 97.5: L15/d:358, 368

## Numbers and defaults (defaults, 8 rows)
- alpha 0.05: L15/d:182
- z = 1.96 cho 95%: L15/d:193-195
- n_bootstrap=5000: L15/c:298; B = 1000 đến 10000: L15/d:349
- n >= 30, n >= 100 cho lệch: L15/d:435-436
- d của Cohen 0.2, 0.5, 0.8: L15/d:306-308
- Chấp nhận MH tối ưu 0.234: L16/d:216
- k = 40 điển hình: L16/d:281
- Temperature 0.7 + top-p 0.9: L16/d:306

## Troubleshooting (troubleshooting, 8 rows)
- exp(102) tràn, trừ giá trị tối đa: L06/d:251-260
- Underflow sau khoảng 30 số hạng, sử dụng log: L06/d:211-221
- Từ chưa thấy cho giá trị không, làm trơn Laplace: L07/d:140-146
- Xét nghiệm 99%, bệnh hiếm, posterior 0.98%: L07/d:72-90
- 20 kiểm định, 0.64 khả năng dương tính giả, Bonferroni: L15/d:316-332
- Cải thiện 0.03% có ý nghĩa với n = 1,000,000: L15/d:289-299, 312
- Tỷ lệ đề xuất và 23% chấp nhận: L16/d:215, L22/d:218
- Importance sampling tự chuẩn hóa: L16/d:148-151

## Questions (qa, 6 bullets)
- p-value không phải P(H0 đúng): L15/d:177, 180
- diễn giải CI 95%: L15/d:197-199
- Thủ thuật tái tham số hóa: L16/d:314-335
- Top-p thích nghi tập ứng viên: L16/d:284, 303
- Spectral gap 0.2 khoảng 5 bước, 0.01 khoảng 100: L22/d:388
- Prior Gaussian L2, prior Laplace L1: L07/d:188

## Tips (tips, 6 bullets)
- Cùng tập kiểm thử và cùng các fold: L15/d:259-260, 276
- Báo cáo p-value và kích thước hiệu ứng: L15/d:312
- Sai số Monte Carlo O(1 / sqrt(N)): L16/d:165, 168
- Burn-in và nhiều chuỗi: L22/d:215-217
- Khoảng cách bước đi ngẫu nhiên tăng như sqrt(n): L22/d:41-43
- T = 0.0 tham lam cho hỏi đáp thực tế và các tác vụ tất định: L16/d:259, 307
