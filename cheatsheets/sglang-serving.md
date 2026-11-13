---
id: sglang-serving
title: LLM Serving with SGLang
code: LS
subtitle: Khởi động, định cỡ, đo và sửa một máy chủ SGLang. SGLang 0.5.22.
hue: 200
sources: manuals/sglang-101
source_hash: d7a954f07c2cb645
---

## Start a server
type: annotated-code
lang: bash
from: manuals/sglang-101/capture/gpu/out-l4/server-default.command.txt, manuals/sglang-101/capture/README.md, manuals/sglang-101/sections/1-1-install-sglang-and-serve-your-first-model.md

```bash
export HF_HUB_OFFLINE=1   # no Hub contact once the models are cached
sglang serve --model-path <model> --host 127.0.0.1 --port 30000 --enable-cache-report --enable-metrics --mem-fraction-static 0.85   # the L4 flags
curl http://127.0.0.1:30000/ready   # 200 when the server accepts requests
```

## Three processes
type: architecture
from: manuals/sglang-101/sections/2-1-sglang-serve-and-the-three-processes.md, manuals/sglang-101/sections/3-1-kv-bytes-per-token-and-the-kv-pool.md

```arch
node | client | 1,1 | Client | POST /generate | client
node | tok | 2,1 | TokenizerManager | text to token ids | process
node | sched | 3,1 | Scheduler | batches and KV pool | process
node | detok | 4,1 | Detokenizer | ids to text | process
node | gpu | 3,2 | Model on GPU | forward pass | model
node | kv | 3,3 | KV pool | slots per token | store
edge | client | tok | HTTP
edge | tok | sched | ZMQ
edge | sched | gpu | batch
edge | sched | kv | slots
edge | sched | detok | ids
edge | detok | client | text
```

## Requests and checks
type: task-table
from: manuals/sglang-101/sections/1-1-install-sglang-and-serve-your-first-model.md, manuals/sglang-101/sections/2-5-streaming-stop-strings-and-the-openai-api.md, manuals/sglang-101/sections/5-1-sglang-benchmark-serving.md, manuals/sglang-101/sections/4-6-deterministic-inference-and-logprobs.md, manuals/sglang-101/sections/7-1-operating-sglang.md

| Tác vụ | Mã |
|---|---|
| Gửi một yêu cầu native | `POST /generate` |
| Hỏi theo định dạng chat OpenAI | `POST /v1/chat/completions` |
| Đọc các cache hit của một yêu cầu | Trường `meta_info` `cached_tokens` |
| Thăm dò tính sẵn sàng | `/ready` |
| Cố định độ phân tán độ dài của một benchmark | `--random-range-ratio 1.0` |
| Quét một giới hạn đồng thời | `--max-concurrency 8` |
| Gửi một tốc độ đến cố định | `--request-rate <rate>` |
| Kiểm thử độ ổn định đầu ra | `python3 -m sglang.test.test_deterministic --n-trials 50 --test-mode single` |

## Benchmark your server
type: command-table
from: manuals/sglang-101/sections/5-1-sglang-benchmark-serving.md

| Lệnh | Chức năng |
|---|---|
| `python -m sglang.benchmark.serving --backend sglang --port 30000 --dataset-name random --num-prompts 32 --max-concurrency 8 --seed 7` | Gửi 32 prompt ngẫu nhiên với tối đa 8 đang xử lý, rồi in báo cáo |
| `--random-input-len 512 --random-output-len 128` | Đặt độ dài prompt và câu trả lời |
| `--random-range-ratio 1.0` | Giữ mọi prompt tại độ dài bạn yêu cầu. Mặc định 0.0 làm trung bình khoảng một nửa |
| `--request-rate <rate>` | Gửi các yêu cầu theo lịch, để máy chủ có thể chậm lại như lưu lượng thực |

## Defaults that matter
type: defaults
from: manuals/sglang-101/sections/r-1-flags-and-defaults.md, manuals/sglang-101/sections/2-2-the-scheduler-loop-and-schedule-policy.md, manuals/sglang-101/sections/2-3-admission-and-retraction.md, manuals/sglang-101/sections/3-5-eviction-policies-and-hicache.md, manuals/sglang-101/sections/6-4-sgl-model-gateway.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `--schedule-policy` | `fcfs` | `lpm` là thứ tự của bài báo, không phải mặc định |
| `--schedule-conservativeness` | 1.0 | Tăng nó khi log hiển thị các lần rút lại |
| `--radix-eviction-policy` | `lru` | Chỉ thay đổi sau một tỷ lệ hit được đo |
| `--kv-cache-dtype` | `auto` | Giữ kiểu dữ liệu mô hình |
| `--stream-interval` | 1 | Stream sau mỗi bước |
| `--tp-size` | 1 | Một GPU trừ khi các trọng số cần nhiều hơn |
| `--cache-threshold` | 0.3 | Tỷ lệ khớp gateway cho tính gắn kết tiền tố |

## Fix these errors
type: troubleshooting
from: manuals/sglang-101/sections/3-2-mem-fraction-static-and-startup-sizing.md, manuals/sglang-101/sections/2-3-admission-and-retraction.md, manuals/sglang-101/sections/6-1-tp-size-dp-size-and-attn-dp-size.md, manuals/sglang-101/sections/4-1-forwardmode-and-cuda-graphs.md, manuals/sglang-101/sections/3-4-prefix-friendly-prompts.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `RuntimeError: [METAL] Command buffer execution failed` tại 32 yêu cầu | Pool được định cỡ tại 87 phần trăm bộ nhớ trống | Truyền `--mem-fraction-static 0.4` và khởi động lại |
| TTFT trung vị gần 28 s với bộ nhớ GPU trống | Admission xếp hàng các yêu cầu cho một pool đầy | Tăng `--schedule-conservativeness` hoặc giảm `--max-running-requests` |
| `KV cache pool is full. Retract requests.` trong một vòng lặp | Dự báo quá táo bạo | Tăng `--schedule-conservativeness` và gửi `max_new_tokens` thực tế |
| `RuntimeError: The memory capacity is unbalanced` | Một card TP chia sẻ bộ nhớ với các pod khác | Giải phóng card khác và khởi động lại. Không cờ nào tắt kiểm tra |
| `cuda graph: False` trên các dòng decode khi có tải | Batch decode trên giới hạn graph | Đặt `--cuda-graph-max-bs-decode` bằng mức đồng thời đỉnh |
| `ambiguous option: --cuda-graph-max-bs` | Cờ đã được tách tại v0.5.22 | Sử dụng `--cuda-graph-max-bs-decode` hoặc `--cuda-graph-max-bs-prefill` |
| `#cached-token: 0` trên mọi lần lặp | ID ngẫu nhiên tại đầu system prompt | Di chuyển ID đến cuối hoặc loại bỏ nó |

## Tune in this order
type: flow
from: manuals/sglang-101/sections/7-1-operating-sglang.md, manuals/sglang-101/sections/5-1-sglang-benchmark-serving.md, manuals/sglang-101/sections/6-1-tp-size-dp-size-and-attn-dp-size.md

1. **Đo**: chạy `sglang.benchmark.serving` tại ba giới hạn với `--random-range-ratio 1.0`.
2. **Bộ nhớ**: đặt `--mem-fraction-static` trên bất kỳ máy dùng chung nào.
3. **Các prompt**: đặt văn bản dùng chung trước và giữ các ID yêu cầu ngoài phần đầu.
4. **Giới hạn**: đặt `--max-running-requests` tại điểm gối bạn đã đo.
5. **Các kernel**: thay đổi các thiết lập graph và attention từng cái một.
6. **Song song hóa**: chỉ thêm `--tp-size` hoặc `--dp-size` khi một replica bão hòa.

## Numbers to watch
type: concepts
from: manuals/sglang-101/sections/5-2-the-metrics-endpoint.md, manuals/sglang-101/sections/1-3-what-the-server-does-with-your-request.md, manuals/sglang-101/sections/2-5-streaming-stop-strings-and-the-openai-api.md

- **sglang:token_usage**: gần 1.0 nghĩa là pool KV đầy.
- **sglang:num_queue_reqs**: trên 0 trong nhiều phút nghĩa là máy chủ đã qua điểm gối.
- **sglang:cache_hit_rate**: một gauge trên một khoảng. Tính tỷ lệ từ `sglang:prefill_effective_tokens_total`.
- **cached_tokens**: số token prompt được dùng lại từ cache.
- **Goodput**: các yêu cầu mỗi giây đáp ứng các mục tiêu TTFT và TPOT cùng nhau.

## Incidents on record
type: concepts
from: manuals/sglang-101/sections/2-2-the-scheduler-loop-and-schedule-policy.md, manuals/sglang-101/sections/4-2-attention-backend.md, manuals/sglang-101/sections/4-4-speculative-decoding.md, manuals/sglang-101/sections/3-4-prefix-friendly-prompts.md

- **Issue #36889**: một giới hạn Mamba đặt giới hạn yêu cầu thành 2, và chỉ một dòng info nói vậy.
- **Issue #17411**: một nâng cấp FlashInfer làm decode Hopper chậm hơn bảy lần.
- **Issue #5274**: EAGLE-3 tăng gấp đôi tốc độ batch-1 và giảm mức đồng thời 20 một phần tư.
- **Issue #35129**: loại bỏ một hash mỗi phiên tăng tỷ lệ hit từ 66.8 lên 94.4 phần trăm.

## Glossary
type: glossary
from: manuals/sglang-101/sections/1-3-what-the-server-does-with-your-request.md, manuals/sglang-101/sections/3-1-kv-bytes-per-token-and-the-kv-pool.md, manuals/sglang-101/sections/6-2-moe-serving-deepep-and-eplb.md, manuals/sglang-101/sections/6-3-prefill-decode-disaggregation.md

- **ITL**: độ trễ giữa các token, khoảng cách giữa các token.
- **MLA**: multi-head latent attention, một bố cục KV gọn được DeepSeek sử dụng.
- **MoE**: mixture of experts, nơi mỗi token sử dụng một vài expert.
- **EPLB**: cân bằng tải vị trí expert trên các GPU.
- **PD**: tách rời prefill-decode, với prefill và decode trên các máy chủ riêng.

## Questions
type: qa
from: manuals/sglang-101/sections/2-1-sglang-serve-and-the-three-processes.md, manuals/sglang-101/sections/3-2-mem-fraction-static-and-startup-sizing.md, manuals/sglang-101/sections/7-1-operating-sglang.md

- **Tôi xem ở đâu khi thời gian đến token đầu tiên cao và GPU nhàn rỗi?** Kiểm tra tiến trình tokenizer trước các kernel.
- **Tại sao một pool lớn hơn không thêm thông lượng?** Pool chưa bao giờ đầy tại 64 người dùng trong các lần chạy của chúng tôi.
- **Tôi có nên triển khai `latest` không?** Không. Ghim một tag như `v0.5.22`.

## Tips
type: tips
from: manuals/sglang-101/sections/2-5-streaming-stop-strings-and-the-openai-api.md, manuals/sglang-101/sections/2-1-sglang-serve-and-the-three-processes.md, manuals/sglang-101/sections/5-2-the-metrics-endpoint.md, manuals/sglang-101/sections/7-1-operating-sglang.md

- Khởi động các máy chủ với `--enable-cache-report` và `--enable-metrics`.
- Đọc kích thước pool trong log khởi động trước khi bạn định cỡ các client.
- Chỉ gửi SIGTERM đến tiến trình chính.
- Đặt `SGLANG_ENABLE_HEALTH_ENDPOINT_GENERATION=false` cho các phép thăm dò liveness.
