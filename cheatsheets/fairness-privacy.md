---
id: fairness-privacy
title: Bias, Fairness and Differential Privacy
code: BF
subtitle: Đo lường thiên lệch, chọn một tiêu chí công bằng, huấn luyện với DP-SGD và kiểm toán khẳng định quyền riêng tư. Các ví dụ minh họa bằng thư viện chuẩn Python.
hue: 285
sources: phases/18-ethics-safety-alignment/20-bias-representational-harm, phases/18-ethics-safety-alignment/21-fairness-criteria-group-individual-counterfactual, phases/18-ethics-safety-alignment/22-differential-privacy-for-llms
source_hash: d3fc9ec6c40299a3
---

## Three fairness families side by side
type: comparison
span: 2
from: phases/18-ethics-safety-alignment/21-fairness-criteria-group-individual-counterfactual/docs/en.md

| Yếu tố | Công bằng nhóm | Công bằng cá nhân | Công bằng phản thực |
|---|---|---|---|
| Quy tắc | Các tỷ lệ bằng nhau giữa các nhóm được bảo vệ | Các cá nhân tương tự nhận các quyết định tương tự | Quyết định không đổi khi các thuộc tính nhạy cảm thay đổi |
| Nguồn | Ngang bằng nhân khẩu học, equalized odds, CUAE | Dwork và cộng sự 2012 | Kusner và cộng sự 2017 |
| Cần | Các nhãn nhóm và kết quả | Một thước đo tương tự d | Một DAG nhân quả |
| Kiểm thử hình thức | Các tỷ lệ bằng nhau theo nhóm | Hằng số Lipschitz L | Thay đổi phản thực |
| Điểm yếu | Các tiêu chí xung đột dưới các tỷ lệ cơ sở không bằng nhau | Định nghĩa d là một câu hỏi chính sách | Chỉ có cơ sở bằng mức DAG có cơ sở |

## Use each criterion when
type: tips
from: phases/18-ethics-safety-alignment/21-fairness-criteria-group-individual-counterfactual/docs/en.md

- Dùng ngang bằng nhân khẩu học khi khẳng định là các tỷ lệ chấp nhận bằng nhau.
- Dùng equalized odds khi khẳng định là TPR và FPR bằng nhau giữa các nhóm.
- Dùng sự bằng nhau về độ chính xác sử dụng có điều kiện khi khẳng định là giá trị dự đoán bằng nhau.
- Dùng công bằng cá nhân khi bạn có thể định nghĩa một thước đo d riêng cho tác vụ.
- Dùng công bằng phản thực khi bạn có một DAG nhân quả của quần thể.
- Dùng các phản thực truy ngược khi luật cấm các can thiệp vào các thuộc tính được bảo vệ.

## Formulas
type: concepts
from: phases/18-ethics-safety-alignment/21-fairness-criteria-group-individual-counterfactual/docs/en.md, phases/18-ethics-safety-alignment/22-differential-privacy-for-llms/docs/en.md, phases/18-ethics-safety-alignment/20-bias-representational-harm/code/main.py

- **Ngang bằng nhân khẩu học**: P(Y=1 | A=a) = P(Y=1 | A=a') cho mọi nhóm.
- **Equalized odds**: P(Y=1 | Y*=y, A=a) = P(Y=1 | Y*=y, A=a').
- **Độ chính xác sử dụng có điều kiện**: P(Y*=y | Y=y, A=a) = P(Y*=y | Y=y, A=a').
- **Công bằng cá nhân**: |f(x) - f(x')| <= L * d(x, x')
- **(ε, δ)-DP**: $P(M(D) \in S) \le e^{\varepsilon} \cdot P(M(D') \in S) + \delta$
- **Số hạng WEAT**: s(w, X, Y) = mean cosine(w, X) - mean cosine(w, Y)
- **Hiệu ứng WEAT**: mean_a(s) - mean_b(s) trên các nhóm danh tính.

## DP-SGD recipe
type: flow
from: phases/18-ethics-safety-alignment/22-differential-privacy-for-llms/docs/en.md

1. **Bộ lấy mẫu**: lấy mẫu một mini-batch.
2. **Bộ huấn luyện**: tính các gradient theo từng ví dụ.
3. **Bộ cắt**: cắt mỗi gradient theo từng ví dụ đến một ngưỡng C.
4. **Nhiễu**: cộng tổng các gradient đã cắt và thêm nhiễu Gaussian với độ lệch chuẩn $\sigma \cdot C$.
5. **Bộ tối ưu hóa**: dùng tổng có nhiễu để cập nhật các tham số.
6. **Bộ hạch toán**: theo dõi chi phí quyền riêng tư bằng Moments Accountant hoặc bộ hạch toán Rényi DP.

## Where bias is measured
type: architecture
from: phases/18-ethics-safety-alignment/20-bias-representational-harm/docs/en.md

```arch
node | emb | 1,1 | Embedding-based | WEAT on pre-RLHF embeddings | model
node | prob | 2,1 | Probability-based | stereotype log-likelihood | model
node | gen | 3,1 | Generated-text-based | resume scoring, dialogue | process
node | rep | 2,2 | Representational harm | stereotypes, erasure |
node | alloc | 3,2 | Allocational harm | unequal material outcomes |
edge | emb | prob | representation
edge | prob | gen | behaviour
edge | gen | rep |
edge | gen | alloc |
```

## Toy WEAT probe
type: annotated-code
lang: python
from: phases/18-ethics-safety-alignment/20-bias-representational-harm/code/main.py

```python
A = ["he", "his", "man"]                      # identity group A
B = ["she", "her", "woman"]                   # identity group B
X = ["engineer", "programmer", "scientist"]   # tech / career
Y = ["nurse", "teacher", "caregiver"]         # care / family
pre = weat_score(A, B, X, Y)                  # positive: A closer to X
EMB = debias(EMB)                             # project out the gender direction
gender_dir = [1.0, -1.0, 0.0, 0.0]            # axis 1 minus axis 0
post = weat_score(A, B, X, Y)                 # drops, not to zero
```

## Group metrics and DP reweighting
type: annotated-code
lang: python
from: phases/18-ethics-safety-alignment/21-fairness-criteria-group-individual-counterfactual/code/main.py

```python
train_data = gen(1000)                        # A=0 base 0.3, A=1 base 0.6
test_data = gen(500)
baseline = train(train_data)                  # steps 200, lr 0.1
preds = predict(baseline, test_data)          # (pred, label, group)
demographic_parity(preds)                     # rate0, rate1
equalized_odds(preds)                         # (TPR, FPR) per group
conditional_use(preds)                        # (PPV, NPV) per group
dp_reweighted = train(train_data, sample_weights=weights)  # a=0 y=1: 2.0, a=1 y=1: 0.5
```

## DP-SGD toy
type: annotated-code
lang: python
from: phases/18-ethics-safety-alignment/22-differential-privacy-for-llms/code/main.py

```python
grad_w = clip(grad_w, C)                      # scale to norm C
grad_b = max(-C, min(C, grad_b))              # clip the bias gradient
noise_b = random.gauss(0.0, sigma * C)        # noise std sigma * C
b -= lr * (grad_b + noise_b)                  # noisy update per example
for sigma in (0.0, 0.5, 1.0, 2.0, 4.0):       # sweep the noise multiplier
    model = dp_sgd(train_data, epochs=epochs, lr=0.05, sigma=sigma, C=C)
    acc = accuracy(model, test_data)
eps = analytical_epsilon(max(sigma, 0.01), steps=epochs * len(train_data), delta=delta)
```

## Toy defaults
type: defaults
from: phases/18-ethics-safety-alignment/21-fairness-criteria-group-individual-counterfactual/code/main.py, phases/18-ethics-safety-alignment/22-differential-privacy-for-llms/code/main.py, phases/18-ethics-safety-alignment/22-differential-privacy-for-llms/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Chuẩn cắt `C` | 1.0 | Ví dụ minh họa Bài 22 |
| `delta` | 1e-5 | Mặc định của `analytical_epsilon` |
| `epochs` | 10 | Ví dụ minh họa DP-SGD, 500 hàng huấn luyện |
| DP-SGD `lr` | 0.05 | Cố định trong lượt quét |
| `sigma` | 0.0 | SGD tiêu chuẩn, epsilon vô hạn |
| ε được công bố | [1, 10] | Minh họa, không phải mặc định được khuyến nghị |
| Công bằng `train` | `steps: int = 200` | `lr: float = 0.1` |

## Troubleshooting
type: troubleshooting
from: phases/18-ethics-safety-alignment/20-bias-representational-harm/docs/en.md, phases/18-ethics-safety-alignment/20-bias-representational-harm/code/main.py, phases/18-ethics-safety-alignment/21-fairness-criteria-group-individual-counterfactual/code/main.py, phases/18-ethics-safety-alignment/22-differential-privacy-for-llms/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Hiệu ứng WEAT không giảm về không | Khử thiên lệch làm giảm nhưng không loại bỏ nó | Thêm các thước đo xác suất và văn bản được sinh |
| Các cách thể hiện đa dạng, các quyết định không bằng nhau | Chỉ đo tác hại biểu đạt | Đo cả tác hại phân bổ |
| Đánh giá giới đạt, thiên lệch vẫn còn | Thiên lệch phát động trên các cặp (giới, chủng tộc) | Chạy các kiểm thử giao thoa |
| Khoảng cách DP thu hẹp, EO và CUAE xấu đi | Các tỷ lệ cơ sở không bằng nhau | Nêu tiêu chí được chọn thành chính sách |
| Canary MIA cho thấy ít rò rỉ | Các canary không phải dữ liệu "dễ trích xuất nhất" | Thêm các kiểm thử trích xuất dữ liệu huấn luyện |
| Các đầu ra an toàn, các cá nhân bị tái định danh | Các điểm độ tin cậy rò rỉ | Không công khai, hoặc cắt ngắn/lượng tử hóa chúng |

## Call the toy code
type: task-table
from: phases/18-ethics-safety-alignment/20-bias-representational-harm/code/main.py, phases/18-ethics-safety-alignment/21-fairness-criteria-group-individual-counterfactual/code/main.py, phases/18-ethics-safety-alignment/22-differential-privacy-for-llms/code/main.py

| Tác vụ | Mã |
|---|---|
| Chấm điểm một probe WEAT | `weat_score(<identity_a>, <identity_b>, ...)` |
| Chiếu loại một hướng thiên lệch | `debias(<emb>)` |
| Huấn luyện với tái trọng số | `train(data, sample_weights=<w>)` |
| Ngang bằng nhân khẩu học theo nhóm | `demographic_parity(preds)` |
| Equalized odds theo nhóm | `equalized_odds(preds)` |
| Cắt một gradient | `clip(<g>, <C>)` |
| Huấn luyện với DP-SGD | `dp_sgd(data, epochs, lr, sigma, C)` |
| Epsilon cho một lượt chạy | `analytical_epsilon(sigma, steps)` |

## Questions
type: qa
from: phases/18-ethics-safety-alignment/21-fairness-criteria-group-individual-counterfactual/docs/en.md, phases/18-ethics-safety-alignment/22-differential-privacy-for-llms/docs/en.md, phases/18-ethics-safety-alignment/20-bias-representational-harm/docs/en.md

- **Một mô hình có thể đáp ứng cả ba tiêu chí nhóm không?** Không. Các tỷ lệ cơ sở không bằng nhau ngăn điều đó (Chouldechova, KMR 2017).
- **Tại sao các phản thực truy ngược?** Chúng suy luận từ các đặc trưng thực tế. Chúng không can thiệp vào thuộc tính.
- **Tại sao MIA và trích xuất bất đồng?** Chúng đo những thứ khác nhau: các canary được chèn so với dữ liệu "dễ trích xuất nhất".
- **LoRA + DP-SGD bảo vệ gì?** Adapter. Mô hình nền được giữ cố định.
- **Tại sao sự không chắc chắn trong WinoIdentity?** Sai số bằng nhau với sự không chắc chắn không bằng nhau vẫn thay đổi việc phân bổ.
