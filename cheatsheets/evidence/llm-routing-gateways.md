# Evidence: cheatsheets/llm-routing-gateways.md

Abbreviations: R = phases/13-tools-and-protocols/21-llm-routing-layer, M = phases/17-infrastructure-and-production/16-model-routing, G = phases/17-infrastructure-and-production/19-ai-gateways, H = projects/hedged-request-lab. d = docs/en.md, py = code/main.py, ts = code/main.ts.

## AI gateways side by side (comparison)
- Mã: LiteLLM OSS MIT Python G/d:35, Portkey OSS Apache 2.0 tháng Ba năm 2026 G/d:44, Kong xây trên Kong Gateway G/d:51, Cloudflare/Vercel được quản lý không vận hành G/d:64
- Chi phí phụ: 5-15 ms, 20-40 ms, 3-8 ms, 1-3 ms (lợi thế edge): G/d:74-77
- Quy mô: LiteLLM hỏng ~2000 RPS, 8 GB G/d:38, 91; control plane Portkey G/d:42; Kong nhanh hơn Portkey 228% G/d:52; lợi thế edge G/d:77
- Giới hạn tốc độ: token-bucket, phân tầng, sliding-window G/d:83; Cloudflare hạn chế về các giới hạn tốc độ G/d:66
- Guardrail: LiteLLM tùy chọn, Portkey và Kong các guardrail có quan điểm định sẵn R/d:66; Portkey che PII G/d:44; Cloudflare hạn chế G/d:66
- Giá: $0 cho OSS G/d:40, $49/tháng gói production G/d:46, $100/mô hình/tháng tối đa 5 trên Plus G/d:53, chỉ được quản lý G/outputs/skill-gateway-picker.md:24
- Phù hợp nhất: Python <500 RPS phát triển G/d:39, các ngành được quản lý G/d:47, đã dùng Kong >1000 RPS G/d:54, các ứng dụng JavaScript edge G/d:65

## Use X when (concepts)
- LiteLLM: nhóm SRE, chủ quyền dữ liệu R/d:83; <500 RPS G/d:39
- OpenRouter: SaaS được quản lý, 300+ nhà cung cấp, tín dụng R/d:76-79; không hạ tầng R/d:83
- Portkey: các guardrail và tuân thủ sẵn có R/d:83
- Kong: đã dùng Kong, >1000 RPS G/d:54
- Cloudflare/Vercel: phục vụ JavaScript tại edge, không vận hành G/d:64-65
- Tự host: lưu trú dữ liệu, y tế và tài chính mặc định tự host G/d:70
- Không gateway: nguyên mẫu một mô hình, các lần gọi API trực tiếp đơn giản hơn R/outputs/skill-routing-config-designer.md:26

## Routing patterns (comparison)
- Cách: bộ phân loại phía trước, giá rẻ trước chuyển cấp, song song cho một mẫu M/d:37-41
- Độ trễ: ~5-10ms, nhanh nhất tổng thể M/d:37; trung vị ~1.2x, chuyển cấp ~2x M/d:39; ensemble chạy song song M/d:41
- Chất lượng: định tuyến trước phụ thuộc vào bộ phân loại M/py:107; ngưỡng sàn chất lượng tốt nhất M/d:39; chất lượng cao nhất M/d:41
- Chi phí: định tuyến trước chỉ rẻ cho đơn giản M/py:67-73; cascade thêm chi phí frontier khi chuyển cấp M/py:75-81; chi phí cao nhất M/d:41
- Dùng khi: bộ phân loại chính xác M/py:107; ngưỡng sàn chất lượng M/py:108; chỉ A/B trọng yếu M/d:41

## Gateway request path (architecture)
- Client trình khóa, AIGateway.handle: G/ts:253-261
- AuthService, 401 invalid api key: G/ts:35, 261
- TokenBucketLimiter, 429 rate limit exceeded: G/ts:73, 262-263
- callWithFallback thử chuỗi theo thứ tự: G/ts:221-239
- callWithRetry, backoff khi có thể thử lại: G/ts:188-216
- Các nhà cung cấp openai, anthropic, tự host: G/ts:390-402

## One request: route() (flow)
1. redact_pii SSN và thẻ 16 chữ số thành [REDACTED]: R/py:54-66, 85-90
2. ROUTES.get(alias, [alias]): R/py:91
3. OUTAGE gây 5xx mô phỏng: R/py:33-34
4. RuntimeError, tiếp tục đến mô hình tiếp theo: R/py:92-106
5. công thức chi phí trên 1_000_000: R/py:101-103
6. lỗi "all providers failed": R/py:107

## Alias routing gateway in code (annotated-code)
- ROUTES smart và fast: R/py:48-51
- PRICES openai/gpt-4o (5.0, 15.0) mỗi 1M: R/py:20-22
- route("smart", ...): R/py:117
- inv.chosen_model, inv.attempts, các token đầu vào/đầu ra: R/py:118-120
- inv.cost_usd: R/py:121; công thức R/py:102
- inv.redacted: R/py:89, 135
- inv.error: R/py:107, 142
- OUTAGE.add("openai/gpt-4o"): R/py:125

## Tasks in code (task-table)
- route(alias, messages): R/py:82
- redact_pii(text): R/py:60
- simulate mẫu CASCADE: M/py:57, 74, 104-105
- router.pick(c.signals, c.policy): M/ts:407
- simulate_fallback(gateway, n=1000, seed=7): G/py:41
- callWithRetry(provider, prompt, cfg): G/ts:188-192
- callWithFallback(chain, prompt, cfg): G/ts:221-224
- Hedged(ctx, client, endpoints, delay): H/solution/main.go:112

## Run the labs (command-table)
- python code/main.py, bốn kịch bản: R/py:8, 116-142
- --init thư mục làm việc, bản khởi đầu thất bại: H/README.md:15, 20
- --stage 1 --path --strict: H/README.md:16
- --all --solution --strict: H/README.md:17
- go run . --samples 3 --delay-ms 10 --out /tmp/hedge-report.json trong solution: H/README.md:25-26, 30
- --primary URL --secondary URL: H/README.md:32
- --all --path --strict --report bằng chứng hoàn tất: H/README.md:38-41

## Defaults and limits (defaults)
- hardSetThreshold 0.88 ghim frontier: M/ts:125, 155-161
- maxAttempts 2: G/ts:405
- capacity miễn phí 2, refillPerSec 0.5, lần gọi thứ ba 429: G/ts:384, 425
- --delay-ms 10, trì hoãn 0..1s: H/solution/main.go:243, 114
- --samples 3, 1..100: H/solution/main.go:244, 215
- --out /tmp/aiefs-hedge-report.json: H/solution/main.go:247
- hai lần thử GET, 64KiB, trần hai giây, 100ms: H/README.md:34

## Troubleshooting (troubleshooting)
- LiteLLM >2000 RPS các thất bại dây chuyền, chuyển trước: G/outputs/skill-gateway-picker.md:22; G/d:38
- Portkey tại TTFT P99 < 100 ms, Kong hoặc Cloudflare: G/outputs/skill-gateway-picker.md:23; G/d:75, 79
- Tỷ lệ chuyển cấp >30%, mô hình giá rẻ được định tuyến quá nhiều: M/d:66
- Chất lượng giảm âm thầm, drift, các thước đo chất lượng trực tuyến: M/d:58-62
- Chuỗi một nhà cung cấp, một miền lỗi: R/outputs/skill-routing-config-designer.md:22
- Các lần thử lại tính vào một ngân sách: R/d:52
- Lỗi nhanh không thể thắng: H/project.json:64; HTTP 200 và value không rỗng H/solution/main.go:72, 81
- Hủy không chứng minh công việc được tiết kiệm, fixtureWork: H/README.md:30; H/solution/main.go:190

## Numbers and questions (qa)
- 97%, 99.94%, 99.997%: G/py:89-91
- 20-60% ở cùng chất lượng: M/d:71
- phân chia 70/30, hóa đơn giảm ~65%: M/d:19-21
- caching ngữ nghĩa 30 đến 60 phần trăm: R/d:56
- các cổng trực tuyến: lượt thích/không thích, giám khảo LLM 5%, chuyển cấp, tỷ lệ từ chối: M/d:64-67
- cảnh báo đầu tiên tỷ lệ dùng dự phòng R/outputs/skill-routing-config-designer.md:30; độ trễ gateway P99 G/outputs/skill-gateway-picker.md:31
