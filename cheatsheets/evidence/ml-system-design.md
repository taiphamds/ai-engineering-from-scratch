# Evidence: cheatsheets/ml-system-design.md

Abbreviations: P2 = phases/02-ml-fundamentals. L01 = P2/01-what-is-machine-learning, L19 = P2/19-ml-system-design, L20 = P2/20-model-monitoring-and-drift, L21 = P2/21-feature-stores-and-training-serving-skew. d = docs/en.md, c = code/main.py.

## One definition, two readers (architecture, 8 nodes, 8 edges)
- Các sự kiện thô đến các định nghĩa đặc trưng trong registry: L21/d:45
- Kho offline, lịch sử với dấu thời gian: L21/d:46, 39
- Phép nối đúng thời điểm với các nhãn thành tập huấn luyện: L21/d:47-48
- Kho online, giá trị mới nhất mỗi thực thể, materialize: L21/d:49-50, 41
- Yêu cầu serving, vài mili giây: L21/d:51, 38
- Các đặc trưng được ghi log tại thời điểm serving: L21/d:52, 120
- Kiểm tra skew, tỷ lệ không khớp mỗi đặc trưng: L21/d:53-54, 120
- backfill ghi vào kho offline: L21/d:114

## From goal to safe launch (flow, 8 steps)
1. dự đoán, thực thể, khoảng thời gian, quyết định: L19/d:33-36, 45
2. các chỉ số offline, online, kinh doanh, guardrail trước: L19/d:62-69, 81
3. đơn giản, heuristic, hệ thống hiện tại, mức cải thiện tối thiểu: L19/d:85-91
4. nguồn nhãn, độ trễ, tính sẵn có tại thời điểm dự đoán: L19/d:97-100
5. độ trễ, thông lượng đỉnh, chi phí, độ cũ: L19/d:106-110, 177
6. shadow: L19/d:137
7. canary 1 đến 5 phần trăm, rollback khi chạm guardrail: L19/d:138
8. kiểm thử A/B, chỉ số kinh doanh, kiểm định thống kê: L19/d:139

## Toolkit calls (task-table, 8)
- choose_serving(workload, costs): L19/c:86
- compare_to_baselines(..., min_lift=0.02): L19/c:155, 162
- review_design_doc(doc, ready_score=0.85): L19/c:355
- psi(reference, current, bins=10): L20/c:40
- ks_statistic(sample_a, sample_b): L20/c:45
- chi_square_test(reference_counts, current_counts): L20/c:124
- point_in_time_join(labels, rows, ttl_days): L21/c:121
- detect_skew(training, serving, features): L21/c:230-233

## Price batch and online serving (annotated-code, 11 lines)
- refresh_hours và kế hoạch batch không khả thi: L19/c:51-56
- runs_per_day, các dự đoán, đô la: L19/c:57-62
- các replica với min_replicas và replica_qps: L19/c:74
- đô la online mỗi ngày: L19/c:75, trả tiền cho các replica nhàn rỗi: L19/d:129
- kiểm tra độ trễ khả thi: L19/c:76

## Commands (command-table, 8)
- python3 code/main.py: L19/d:297, L20/d:263, L21/d:277, thư viện chuẩn: L19/d:189
- python3 code/main.py my_design_doc.json: L19/d:324
- stats.ks_2samp(reference_amounts, current_amounts): L20/d:292
- stats.chi2_contingency(table), statistic, pvalue, dof: L20/d:296-297
- DummyClassifier(strategy="most_frequent"): L19/d:337
- feast apply: L21/d:308
- feast materialize-incremental <end time>: L21/d:311
- store.get_historical_features(entity_df=...): L21/d:310

## Drift and skew formulas (concepts, 8)
- covariate drift P(x), các bộ giám sát đầu vào: L20/d:54
- prior drift P(y), các bộ giám sát dự đoán và kết quả: L20/d:55
- concept drift P(y | x), chỉ các bộ giám sát kết quả: L20/d:56
- công thức PSI: L20/d:90-92
- KS D, 0 giống hệt, 1 không chồng lấp: L20/d:100-106
- V của Cramér cho hai hàng: L20/d:121
- Định luật Little, 400 mỗi giây tại 50 ms là 20: L19/d:112
- mức cải thiện: L19/d:91

## Defaults and numbers (defaults, 8)
- family_alpha 0.01, 0.005 mỗi kiểm định: L20/c:193, L20/d:129
- psi_warn 0.10, dưới 0.1 ổn định: L20/c:194, L20/d:96
- psi_drift 0.25: L20/c:195, L20/d:96
- ks_drift 0.10, với p dưới alpha: L20/c:196, 205-210
- min_cramers_v 0.10: L20/c:197
- patience 2: L20/c:198, L20/d:131
- window_size 500, step 250, label_delay 500: L20/c:295-297
- chặn tỷ phần 0.0001: L20/d:94

## Failures and fixes (troubleshooting, 8)
- dịch vụ hết thời gian chờ, baseline heuristic: L19/d:159
- tác vụ batch thất bại, các điểm số tốt gần nhất rồi quy tắc: L19/d:160
- phân phối điểm số thay đổi đột ngột, tạm dừng và cảnh báo: L19/d:163
- covariate drift với độ chính xác ổn định, thường không có: L20/d:148
- concept drift, thu thập các nhãn mới trước: L20/d:151, các bộ giám sát đầu vào yên lặng: L20/d:283
- phép nối ngây thơ 0.948 offline, tệ hơn khi chạy thực tế, snapshot tương lai: L21/d:21-23, 215-221
- mặc định -1 so với 365, hai đường dẫn mã: L21/d:23, 96-98, một định nghĩa: L21/d:101
- 60 cảnh báo sai mỗi ngày, 50 đặc trưng mỗi giờ tại 0.05: L20/d:125, các quy tắc: L20/d:129-131

## Abbreviations (glossary, 6)
- PSI từ chấm điểm tín dụng: L20/d:88
- KS, không cần các bin: L20/d:100, 106
- TTL: L21/d:64
- QPS, định cỡ cho phút bận nhất: L19/d:109
- p99: L19/d:108
- CBPE, không xử lý được concept drift: L20/d:307

## Questions (qa, 6)
- khi nào không sử dụng ML: L19/d:51-55, L01/d:266-268
- AUC lấy trung bình trên các ngưỡng không sử dụng: L19/d:81
- 60-80%, 10-20%, 10-20%, giai đoạn mới nhất: L01/d:173-175, L19/d:102
- holdout ngẫu nhiên cho các vòng phản hồi: L19/d:151
- ba phép so sánh skew: L21/d:122-126
- sau huấn luyện lại, các nhãn gần đây, shadow, canary, đặt lại tham chiếu: L20/d:153
