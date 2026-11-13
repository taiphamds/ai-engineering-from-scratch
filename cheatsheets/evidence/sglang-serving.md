# Evidence: cheatsheets/sglang-serving.md

Abbreviations: S = manuals/sglang-101/sections, R = manuals/sglang-101, C = manuals/sglang-101/capture, O = manuals/sglang-101/capture/gpu/out-l4.

## Start a server (annotated-code, 3 lines)
- HF_HUB_OFFLINE=1 cho các lần chạy offline: C/README.md:40
- các cờ sglang serve --model-path, --host, --port: O/server-default.command.txt:1
- --enable-cache-report, --enable-metrics, --mem-fraction-static 0.85: O/server-default.command.txt:1
- /ready trả về 200 khi sẵn sàng: S/7-1-operating-sglang.md:12

## Three processes (architecture, 6 nodes)
- Client gửi POST /generate: S/1-1-install-sglang-and-serve-your-first-model.md:135
- TokenizerManager chuyển văn bản thành các id token: S/2-1-sglang-serve-and-the-three-processes.md:18
- Scheduler chạy các batch trên pool KV: S/2-1-sglang-serve-and-the-three-processes.md:22
- Detokenizer chuyển các id trở lại văn bản: S/2-1-sglang-serve-and-the-three-processes.md:24
- Mô hình trên GPU chạy lượt truyền xuôi: S/2-1-sglang-serve-and-the-three-processes.md:26
- Pool KV lưu các slot mỗi token: S/3-1-kv-bytes-per-token-and-the-kv-pool.md:30

## Requests and checks (task-table, 8 rows)
- POST /generate yêu cầu native: S/1-1-install-sglang-and-serve-your-first-model.md:135
- POST /v1/chat/completions định dạng OpenAI: S/2-5-streaming-stop-strings-and-the-openai-api.md:20
- trường meta_info cached_tokens: S/2-5-streaming-stop-strings-and-the-openai-api.md:30
- /ready phép thăm dò tính sẵn sàng: S/7-1-operating-sglang.md:12
- --random-range-ratio 1.0: S/5-1-sglang-benchmark-serving.md:40
- --max-concurrency 8: S/5-1-sglang-benchmark-serving.md:44
- --request-rate cho các lần đến cố định: S/5-1-sglang-benchmark-serving.md:70
- test_deterministic với --n-trials và --test-mode: S/4-6-deterministic-inference-and-logprobs.md:50

## Benchmark your server (command-table, 4 rows)
- python -m sglang.benchmark.serving --backend sglang --port 30000 --dataset-name random --num-prompts 32 --max-concurrency 8 --seed 7: S/5-1-sglang-benchmark-serving.md:27-29
- --random-input-len 512 --random-output-len 128: S/5-1-sglang-benchmark-serving.md:28
- --random-range-ratio mặc định 0.0 giảm một nửa prompt trung bình: S/5-1-sglang-benchmark-serving.md:40,45
- --request-rate gửi theo lịch, một giới hạn là một vòng lặp kín: S/5-1-sglang-benchmark-serving.md:42,235

## Defaults that matter (defaults, 7 rows)
- --schedule-policy fcfs: S/2-2-the-scheduler-loop-and-schedule-policy.md:60
- --schedule-conservativeness 1.0: S/2-3-admission-and-retraction.md:22
- --radix-eviction-policy lru: S/3-5-eviction-policies-and-hicache.md:18
- --kv-cache-dtype auto: S/3-1-kv-bytes-per-token-and-the-kv-pool.md:70
- --stream-interval 1: S/2-5-streaming-stop-strings-and-the-openai-api.md:60
- --tp-size 1: S/6-1-tp-size-dp-size-and-attn-dp-size.md:20
- --cache-threshold 0.3: S/6-4-sgl-model-gateway.md:50

## Fix these errors (troubleshooting, 7 rows)
- [METAL] Command buffer execution failed, pool 87 phần trăm, sửa bằng 0.4: S/3-2-mem-fraction-static-and-startup-sizing.md:20, 60
- TTFT trung vị gần 28 s, hàng đợi admission: S/2-3-admission-and-retraction.md:70
- KV cache pool is full. Retract requests. với max_new_tokens: S/2-3-admission-and-retraction.md:95
- The memory capacity is unbalanced, không cờ nào tắt nó: S/6-1-tp-size-dp-size-and-attn-dp-size.md:150
- cuda graph: False khi có tải, --cuda-graph-max-bs-decode: S/4-1-forwardmode-and-cuda-graphs.md:70
- ambiguous option --cuda-graph-max-bs, các cờ được tách: S/4-1-forwardmode-and-cuda-graphs.md:160
- #cached-token: 0 với ID ngẫu nhiên ở đầu: S/3-4-prefix-friendly-prompts.md:10

## Tune in this order (flow, 6 steps)
- Đo tại ba giới hạn với --random-range-ratio 1.0: S/7-1-operating-sglang.md:80, S/5-1-sglang-benchmark-serving.md:40
- Đặt --mem-fraction-static trên các máy dùng chung: S/7-1-operating-sglang.md:82
- Văn bản dùng chung trước, không có ID yêu cầu ở đầu: S/7-1-operating-sglang.md:84
- Giới hạn --max-running-requests tại điểm gối: S/7-1-operating-sglang.md:86
- Thay đổi từng kernel một, graph và attention: S/7-1-operating-sglang.md:88
- Thêm --tp-size hoặc --dp-size khi một replica bão hòa: S/6-1-tp-size-dp-size-and-attn-dp-size.md:20

## Numbers to watch (concepts, 5 bullets)
- sglang:token_usage gần 1.0: S/5-2-the-metrics-endpoint.md:40
- sglang:num_queue_reqs trên 0 trong nhiều phút: S/5-2-the-metrics-endpoint.md:60
- sglang:cache_hit_rate và sglang:prefill_effective_tokens_total: S/5-2-the-metrics-endpoint.md:30, 50
- cached_tokens các token prompt được dùng lại: S/2-5-streaming-stop-strings-and-the-openai-api.md:30
- Goodput đáp ứng TTFT và TPOT cùng nhau: S/1-3-what-the-server-does-with-your-request.md:48

## Incidents on record (concepts, 4 bullets)
- Issue #36889 giới hạn Mamba đến 2: S/2-2-the-scheduler-loop-and-schedule-policy.md:150
- Issue #17411 FlashInfer Hopper chậm hơn bảy lần: S/4-2-attention-backend.md:10
- Issue #5274 EAGLE-3 mức đồng thời 20: S/4-4-speculative-decoding.md:10
- Issue #35129 loại bỏ hash 66.8 đến 94.4 phần trăm: S/3-4-prefix-friendly-prompts.md:60

## Glossary (glossary, 5 bullets)
- ITL độ trễ giữa các token: S/1-3-what-the-server-does-with-your-request.md:46
- MLA multi-head latent attention: S/3-1-kv-bytes-per-token-and-the-kv-pool.md:50
- MoE mixture of experts: S/6-2-moe-serving-deepep-and-eplb.md:10
- EPLB cân bằng tải vị trí expert: S/6-2-moe-serving-deepep-and-eplb.md:60
- PD tách rời prefill-decode: S/6-3-prefill-decode-disaggregation.md:10

## Questions (qa, 3 bullets)
- Tiến trình tokenizer trước khi GPU nhàn rỗi: S/2-1-sglang-serve-and-the-three-processes.md:70
- Pool không bao giờ đầy tại 64 người dùng: S/3-2-mem-fraction-static-and-startup-sizing.md:180
- Ghim một tag như v0.5.22, không phải latest: S/7-1-operating-sglang.md:10

## Tips (tips, 4 bullets)
- --enable-cache-report và --enable-metrics lúc bắt đầu: S/2-5-streaming-stop-strings-and-the-openai-api.md:30, S/5-2-the-metrics-endpoint.md:10
- Kích thước pool trong log khởi động: S/2-1-sglang-serve-and-the-three-processes.md:40
- SIGTERM chỉ đến tiến trình chính: S/7-1-operating-sglang.md:120
- SGLANG_ENABLE_HEALTH_ENDPOINT_GENERATION=false: S/7-1-operating-sglang.md:14
