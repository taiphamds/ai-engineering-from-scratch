# Evidence: cheatsheets/fairness-privacy.md

Abbreviations: P18 = phases/18-ethics-safety-alignment. L20 = P18/20-bias-representational-harm, L21 = P18/21-fairness-criteria-group-individual-counterfactual, L22 = P18/22-differential-privacy-for-llms. d = docs/en.md, c = code/main.py.

## Three fairness families side by side (comparison, 5 rows)
- Quy tắc: các tỷ lệ bằng nhau giữa các nhóm, các cá nhân tương tự có các quyết định tương tự, không đổi dưới thay đổi thuộc tính phản thực: L21/d:3, 33, 39
- Nguồn: ngang bằng nhân khẩu học, equalized odds, sự bằng nhau về độ chính xác sử dụng có điều kiện; Dwork và cộng sự 2012; Kusner và cộng sự 2017: L21/d:25-27, 33, 39
- Cần: các nhãn nhóm (P(Y=1 | A=a)), thước đo d, DAG nhân quả: L21/d:25, 35, 41
- Kiểm thử hình thức: các tỷ lệ bằng nhau, hằng số Lipschitz L, thay đổi phản thực: L21/d:25-27, 33, 39
- Điểm yếu: ba tiêu chí không thể đồng thời đúng dưới các tỷ lệ cơ sở không bằng nhau, định nghĩa d là một câu hỏi chính sách, chỉ có cơ sở bằng mức DAG có cơ sở: L21/d:29, 35, 41

## Use each criterion when (tips, 6)
- Ngang bằng nhân khẩu học, các tỷ lệ chấp nhận bằng nhau: L21/d:25
- Equalized odds, TPR và FPR bằng nhau: L21/d:26
- Sự bằng nhau về độ chính xác sử dụng có điều kiện, giá trị dự đoán bằng nhau: L21/d:27
- Công bằng cá nhân cần một thước đo tương tự d riêng cho tác vụ: L21/d:33-35
- Công bằng phản thực cần một DAG nhân quả: L21/d:39-41
- Các phản thực truy ngược tránh phản đối pháp lý đối với việc can thiệp vào các thuộc tính được bảo vệ: L21/d:49-51

## Formulas (concepts, 7)
- Ngang bằng nhân khẩu học: L21/d:25
- Equalized odds: L21/d:26
- Sự bằng nhau về độ chính xác sử dụng có điều kiện: L21/d:27
- Lipschitz công bằng cá nhân: L21/d:33
- (ε, δ)-DP: L22/d:25-29
- WEAT s(w, X, Y): L20/c:8, 50-53
- Hiệu ứng WEAT mean_a(s) - mean_b(s): L20/c:9, 54-56

## DP-SGD recipe (flow, 6 steps)
1. Lấy mẫu một mini-batch: L22/d:36
2. Các gradient theo từng ví dụ: L22/d:37
3. Cắt đến ngưỡng C: L22/d:38
4. Cộng tổng và thêm nhiễu Gaussian với độ lệch chuẩn σ·C: L22/d:39
5. Cập nhật các tham số bằng tổng có nhiễu: L22/d:40
6. Bộ hạch toán, Moments Accountant hoặc bộ hạch toán Rényi DP: L22/d:42

## Where bias is measured (architecture, 5 nodes, 4 edges)
- Dựa trên embedding, WEAT trên các embedding trước RLHF, đo biểu diễn: L20/d:32
- Dựa trên xác suất, log-likelihood của các phần hoàn thành khuôn mẫu, nắm bắt một phần thiên lệch hành vi: L20/d:33
- Dựa trên văn bản được sinh, chấm điểm hồ sơ, viết đề xuất, hội thoại: L20/d:34
- Tác hại biểu đạt, các khuôn mẫu và sự xóa bỏ: L20/d:25
- Tác hại phân bổ, các kết quả vật chất không bằng nhau: L20/d:26
- Các đánh giá cần đo cả hai tác hại: L20/d:28

## Toy WEAT probe (annotated-code, 8 lines)
- Các danh sách A, B, X, Y: L20/c:77-80
- Các trục công nghệ / sự nghiệp và chăm sóc / gia đình: L20/c:31, 35
- pre = weat_score(A, B, X, Y), ý nghĩa dương: L20/c:82-84
- EMB = debias(EMB): L20/c:86
- gender_dir và trục 1 trừ trục 0: L20/c:60, 62
- post = weat_score, không giảm về không: L20/c:87, 92-93

## Group metrics and DP reweighting (annotated-code, 8 lines)
- gen(1000), gen(500): L21/c:106-107
- các tỷ lệ cơ sở 0.3 và 0.6: L21/c:24, 29
- các mặc định train steps 200, lr 0.1: L21/c:37
- predict trả về (pred, y, a): L21/c:56-62
- demographic_parity rate0, rate1: L21/c:65-68
- equalized_odds TPR, FPR: L21/c:71-77
- conditional_use PPV, NPV: L21/c:80-86
- các trọng số 2.0 và 0.5, huấn luyện với sample_weights: L21/c:114-122

## DP-SGD toy (annotated-code, 8 lines)
- clip(grad_w, C), clip đổi tỷ lệ về chuẩn C: L22/c:32-36, 49
- cắt grad_b: L22/c:50
- độ lệch chuẩn nhiễu sigma * C: L22/c:51-53
- b -= lr * (grad_b + noise_b): L22/c:55
- quét sigma (0.0, 0.5, 1.0, 2.0, 4.0): L22/c:87
- lần gọi dp_sgd và độ chính xác: L22/c:88-89
- lần gọi analytical_epsilon: L22/c:90

## Toy defaults (defaults, 7)
- C 1.0: L22/c:84
- delta 1e-5 mặc định của analytical_epsilon: L22/c:69, 85
- epochs 10, 500 hàng huấn luyện: L22/c:81, 83
- lr 0.05: L22/c:88
- sigma 0.0 là SGD tiêu chuẩn, epsilon vô hạn: L22/c:87, 94
- epsilon trong [1, 10]: L22/c:96, minh họa không phải các mặc định được khuyến nghị: L22/d:42
- train steps: int = 200, lr: float = 0.1: L21/c:37

## Troubleshooting (troubleshooting, 6)
- WEAT không giảm về không, khử thiên lệch làm giảm nhưng không loại bỏ, cần các thước đo xác suất và văn bản được sinh: L20/c:92-96
- Không thiên lệch về biểu đạt nhưng thiên lệch về phân bổ, đo cả hai: L20/d:28
- Một trục đơn bỏ sót thiên lệch (giới, chủng tộc): L20/d:38
- Tái trọng số DP đánh đổi EO và CUAE dưới các tỷ lệ cơ sở không bằng nhau, quyết định chính sách: L21/c:127-132
- Các canary báo cáo thiếu, dữ liệu "dễ trích xuất nhất" quan trọng: L22/d:52-55
- Các điểm độ tin cậy rò rỉ, không công khai hoặc cắt ngắn/lượng tử hóa: L22/d:68-70

## Call the toy code (task-table, 8)
- weat_score(identity_a, identity_b, ...): L20/c:48
- debias(emb): L20/c:59
- train(data, steps=200, lr=0.1, sample_weights=None): L21/c:37
- demographic_parity(preds): L21/c:65
- equalized_odds(preds): L21/c:71
- clip(g, C): L22/c:32
- dp_sgd(data, epochs, lr, sigma, C): L22/c:39
- analytical_epsilon(sigma, steps, delta=1e-5): L22/c:69

## Questions (qa, 5)
- Các tiêu chí nhóm bất khả thi dưới các tỷ lệ cơ sở không bằng nhau, Chouldechova / KMR 2017: L21/d:29, 97
- Các phản thực truy ngược suy luận từ các đặc trưng thực tế: L21/d:51, 96
- MIA so với trích xuất đo những thứ khác nhau: L22/d:55
- Các bảo đảm LoRA + DP-SGD áp dụng cho adapter, mô hình nền cố định: L22/d:46
- Sự không chắc chắn WinoIdentity thay đổi phân bổ hạ nguồn: L20/d:40
