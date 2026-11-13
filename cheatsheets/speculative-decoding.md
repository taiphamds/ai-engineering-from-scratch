---
id: speculative-decoding
title: Speculative Decoding: Draft, EAGLE, MTP
code: SD
subtitle: Soạn nháp và xác minh không mất chất lượng. Các bản nháp Vanilla, Medusa, EAGLE-3 và MTP, toán tăng tốc, cấu hình vLLM, các gate.
hue: 252
sources: phases/07-transformers-deep-dive/16-speculative-decoding, phases/10-llms-from-scratch/15-speculative-decoding-eagle3, phases/10-llms-from-scratch/18-multi-token-prediction, phases/10-llms-from-scratch/25-speculative-decoding, phases/17-infrastructure-and-production/05-eagle3-speculative-decoding, phases/19-capstone-projects/14-speculative-decoding-server
source_hash: defbe2502f92af6a
---

## Draft types side by side
type: comparison
from: phases/10-llms-from-scratch/15-speculative-decoding-eagle3/docs/en.md, phases/10-llms-from-scratch/18-multi-token-prediction/docs/en.md, phases/07-transformers-deep-dive/16-speculative-decoding/docs/en.md

| Yếu tố | Bản nháp vanilla | Medusa | EAGLE-3 | MTP (DeepSeek-V3) |
|---|---|---|---|---|
| Bản nháp | LLM nhỏ riêng | Các LM head bổ sung trên bộ xác minh | Hợp nhất đặc trưng nhiều lớp + TTT | 1 khối transformer + phép chiếu |
| Huấn luyện khi nào | Dùng lại một mô hình hiện có | Giai đoạn SFT trên bộ xác minh | Sau pre-training | Trong pre-training |
| Chi phí huấn luyện | Không có | ~1B token SFT | ~60-200B token | Pre-training chậm hơn khoảng 10% |
| `α` | 0.55-0.70 | 0.65-0.75 | 0.88-0.92 | 0.80+ tại độ sâu 1 |
| Tăng tốc | 1.8-2.3× | 2-3× | 3.5-6.5× | 1.8× |
| Mô hình thứ hai | Có | Không | Head nháp tí hon | Không, phần của mô hình |
| Các trọng số hiện có | Có | Cần fine-tune | Có | Không, huấn luyện lại |

## One speculative step
type: flow
from: phases/07-transformers-deep-dive/16-speculative-decoding/docs/en.md, phases/10-llms-from-scratch/15-speculative-decoding-eagle3/docs/en.md

1. **Soạn nháp**: mô hình rẻ $M_p$ đề xuất $N$ token với các xác suất $p_1 \ldots p_N$.
2. **Xác minh**: bộ xác minh $M_q$ chạy một lần trên tiền tố cộng các bản nháp. Nó trả về $q_1 \ldots q_{N+1}$.
3. **Chấp nhận**: đi từ trái sang phải. Chấp nhận với xác suất $\min(1, q_i(d_i) / p_i(d_i))$.
4. **Từ chối**: tại lần từ chối đầu tiên, lấy mẫu từ $(q_j - p_j)_+$ được chuẩn hóa. Loại bỏ các bản nháp sau đó.
5. **Thưởng**: khi tất cả $N$ được chấp nhận, lấy mẫu thêm một token từ $q_{N+1}$.
6. **Quay lui**: đặt KV cache về độ dài tiền tố được chấp nhận.
7. **Kết quả**: đầu ra có phân phối giống hệt bộ xác minh đơn lẻ.

## The loop in code
type: annotated-code
lang: python
from: phases/10-llms-from-scratch/15-speculative-decoding-eagle3/code/main.py

```python
for i, d in enumerate(drafts):
    u = rng.random()
    ratio = q_prob / p_prob if p_prob > 0 else float("inf")   # q verifier, p draft
    if u < min(1.0, ratio):
        emitted.append(d)
        kv.extend(1)   # accepted: cache grows by one
    else:
        correction = sample(residual(q, p), rng)   # (q - p)+ renormalized
        emitted.append(correction)
        kv.truncate_to(prefix_len + len(emitted))   # KV rollback
        return emitted, 1   # one verifier forward
bonus = sample(q, rng)   # all N accepted: free token
emitted.append(bonus)
```

## Serving stack
type: architecture
from: phases/19-capstone-projects/14-speculative-decoding-server/docs/en.md

```arch
node | client | 1,1 | Request ingress | chat completions | client
node | server | 2,1 | vLLM or SGLang | one replica per GPU | process
node | draft | 3,1 | Draft | EAGLE-3 heads or ngram | model
node | target | 4,1 | Target | FP8 or INT4 quantized | gpu
node | verify | 4,2 | Verify pass | k draft tokens in one pass | process
node | stream | 3,2 | Token stream | accepted prefix to client | client
node | metrics | 2,2 | Prometheus metrics | acceptance, queue wait, p99 | store
node | hpa | 1,2 | HPA | scales on queue wait | queue
edge | client | server |
edge | server | draft |
edge | draft | target | k tokens
edge | target | verify |
edge | verify | stream | accept, resample
edge | stream | metrics |
edge | metrics | hpa |
```

## Commands
type: command-table
span: 2
from: phases/07-transformers-deep-dive/16-speculative-decoding/docs/en.md, phases/10-llms-from-scratch/15-speculative-decoding-eagle3/docs/en.md, phases/10-llms-from-scratch/25-speculative-decoding/code/main.py

| Lệnh | Chức năng |
|---|---|
| `vllm serve <model> --speculative-config '{"method": "eagle", "model": "<draft>", "num_speculative_tokens": 5}'` | Head nháp EAGLE |
| `--speculative-config '{"method": "draft_model", "model": "meta-llama/Llama-3.2-1B-Instruct", "num_speculative_tokens": 5}'` | Mô hình nháp vanilla |
| `--speculative-config '{"model": "<draft>", "num_speculative_tokens": 5, "method": "eagle3"}'` | Bản nháp EAGLE-3 |
| `python main.py --vocab 64 --alpha 0.75 --k 4 --samples 50000` | Quy tắc từ chối, quét alpha, demo mask cây |

## Functions in the lessons
type: task-table
from: phases/07-transformers-deep-dive/16-speculative-decoding/code/main.py, phases/10-llms-from-scratch/15-speculative-decoding-eagle3/code/main.py, phases/10-llms-from-scratch/18-multi-token-prediction/code/main.py, phases/10-llms-from-scratch/25-speculative-decoding/code/main.py, phases/17-infrastructure-and-production/05-eagle3-speculative-decoding/code/main.py, phases/19-capstone-projects/14-speculative-decoding-server/code/main.py

| Tác vụ | Mã |
|---|---|
| Phần dư khi từ chối | `residual(q, p)` |
| Một bước với rollback KV | `spec_step(q, p, N, kv, rng)` |
| Token mỗi lần xác minh | `expected_tokens_per_verify(alpha, N)` |
| Thời gian thực mỗi token | `wall_time_per_token(alpha, N, c)` |
| Tăng tốc cho một cấu hình | `expected_speedup(p)` |
| Mask xác minh cây | `tree_attention_mask(tree)` |
| Kiểm tra phân phối | `chi_square(observed, expected)` |
| Mức chấp nhận được đo | `m.acceptance_rate(k)` |

## Speedup math
type: concepts
from: phases/10-llms-from-scratch/15-speculative-decoding-eagle3/docs/en.md, phases/10-llms-from-scratch/25-speculative-decoding/docs/en.md, phases/17-infrastructure-and-production/05-eagle3-speculative-decoding/docs/en.md, phases/10-llms-from-scratch/18-multi-token-prediction/docs/en.md

- **Token mỗi lần xác minh**: $\mathbb{E}[\text{accepted}] = \frac{1 - \alpha^{N+1}}{1 - \alpha}$
- **Ví dụ**: `α = 0.8, K = 4` cho 3.36 token mỗi lượt truyền xuôi.
- **Thời gian thực mỗi token**: `(N * c + 1) / E[accepted]`, với `c = cost(draft) / cost(verifier)`.
- **Đòn bẩy lớn nhất**: tỷ lệ chấp nhận `α` dịch chuyển tăng tốc nhiều hơn độ dài nháp `N`.
- **Dạng production**: `S(alpha, K) = (1 + K*alpha) / (1 + verify_overhead)`
- **Hòa vốn**: `alpha_breakeven = verify_overhead / K`. Nó tăng theo mức đồng thời.
- **MTP loss**: $L_{\text{MTP}} = \frac{\lambda}{D} \sum_{k=1}^{D} L_k$, `lambda` 0.3 rồi 0.1.

## Script defaults
type: defaults
from: phases/10-llms-from-scratch/25-speculative-decoding/code/main.py, phases/17-infrastructure-and-production/05-eagle3-speculative-decoding/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `--vocab` | 32 | Kích thước từ vựng, ít nhất 2 |
| `--alpha` | 0.75 | Tỷ lệ chấp nhận mục tiêu trong (0, 1] |
| `--k` | 4 | Độ dài nháp, ít nhất 1 |
| `--samples` | 20000 | Số mẫu |
| `--seed` | 0 | Seed ngẫu nhiên |
| `n_tokens` | 1000 | Các token `simulate_tail` mỗi lần chạy |

## Troubleshooting
type: troubleshooting
from: phases/17-infrastructure-and-production/05-eagle3-speculative-decoding/docs/en.md, phases/07-transformers-deep-dive/16-speculative-decoding/docs/en.md, phases/10-llms-from-scratch/15-speculative-decoding-eagle3/docs/en.md, phases/10-llms-from-scratch/25-speculative-decoding/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Không tăng tốc sau triển khai | Spec decode là chủ động chọn | Đặt `speculative_config` rõ ràng |
| ITL trung bình giảm, ITL P99 tăng | Các bản nháp bị từ chối mất hai lượt | Theo dõi ITL P99, tinh chỉnh trước đưa vào sử dụng |
| `α` dưới 0.55 trên lưu lượng | Bản nháp được huấn luyện trên dữ liệu chung | Huấn luyện một bản nháp miền hoặc tắt |
| `α` sụp đổ | Lấy mẫu sáng tạo temperature cao | Quay về decode thông thường |
| Không có mức tăng tại mức đồng thời cao | Batching đã lấp đầy FLOP | Đo hòa vốn tại mức đồng thời đó |
| Cache sai sau một lần từ chối | Các mục sau `j-1` vẫn được ghi | Cắt về tiền tố được chấp nhận |
| Mức tăng nhỏ trên một mô hình tí hon | Bản nháp không rẻ hơn nhiều | Bỏ qua spec decode dưới 3B |

## Use each draft when
type: tips
from: phases/07-transformers-deep-dive/16-speculative-decoding/docs/en.md, phases/10-llms-from-scratch/18-multi-token-prediction/docs/en.md, phases/17-infrastructure-and-production/05-eagle3-speculative-decoding/docs/en.md, phases/10-llms-from-scratch/15-speculative-decoding-eagle3/docs/en.md

- Sử dụng một bản nháp vanilla cho một prototype nhanh không huấn luyện.
- Sử dụng các head Medusa khi bạn có thể fine-tune bộ xác minh.
- Sử dụng EAGLE-2 hoặc EAGLE-3 trong production để có tốc độ tối đa.
- Sử dụng lookahead khi bạn muốn không bản nháp, không huấn luyện và không tham số bổ sung. Dự kiến 1.3 đến 1.6×.
- Sử dụng MTP khi bạn kiểm soát pre-training và hidden size ít nhất 4096.
- Sử dụng spec decode cho độ trễ chat, đầu ra mã và JSON, và các lần sinh dài.
- Bỏ qua nó cho các đầu ra dưới 50 token và các công việc offline batch-1.

## Abbreviations
type: glossary
from: phases/10-llms-from-scratch/15-speculative-decoding-eagle3/docs/en.md, phases/17-infrastructure-and-production/05-eagle3-speculative-decoding/docs/en.md, phases/10-llms-from-scratch/18-multi-token-prediction/docs/en.md, phases/19-capstone-projects/14-speculative-decoding-server/docs/en.md

- **α**: tỷ lệ chấp nhận. Khả năng mỗi token bộ xác minh chấp nhận một bản nháp.
- **K hoặc N**: độ dài nháp. Điển hình 4-8 token mỗi lượt truyền xuôi mục tiêu.
- **EAGLE**: bản nháp tí hon có điều kiện theo các trạng thái ẩn của bộ xác minh.
- **TTT**: training-time test. Bản nháp thấy các đầu ra của chính nó trong huấn luyện.
- **MTP**: dự đoán nhiều token. Một mô-đun dự đoán một token trước `k` vị trí.
- **P99 ITL**: chỉ số đuôi cần theo dõi sau khi bạn bật spec decode. Không phải P50.
- **HPA**: tự động scale máy chủ theo thời gian chờ hàng đợi, không phải CPU.

## Questions
type: qa
from: phases/07-transformers-deep-dive/16-speculative-decoding/docs/en.md, phases/10-llms-from-scratch/15-speculative-decoding-eagle3/docs/en.md, phases/10-llms-from-scratch/18-multi-token-prediction/docs/en.md, phases/17-infrastructure-and-production/05-eagle3-speculative-decoding/docs/en.md

- **Spec decode có thay đổi chất lượng đầu ra không?** Không. Đầu ra khớp phân phối bộ xác minh chính xác.
- **Tại sao decode để chỗ cho điều này?** Decode phụ thuộc bộ nhớ. Tính toán nhàn rỗi.
- **Tôi đọc alpha trong vLLM V1 thế nào?** Chia `spec_decode_metrics.accepted_tokens_per_request` cho độ dài nháp.
- **EAGLE-3 thay đổi gì?** Nó loại bỏ feature loss và huấn luyện với training-time test.
- **Tại sao MTP là một bản nháp tốt?** Các mô-đun tuần tự giữ chuỗi nhân quả, như một decoder.
