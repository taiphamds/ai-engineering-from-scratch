# Evidence: cheatsheets/inference-load-testing.md

Abbreviations: P17 = phases/17-infrastructure-and-production, L08 = P17/08-inference-metrics-goodput, L22 = P17/22-load-testing-llm-apis, d = docs/en.md, c = code/main.py, RS = projects/retry-storm-lab, HR = projects/hedged-request-lab, RS1 = projects/retry-storm-lab/stages/01-deterministic-service/docs/en.md, RS2 = projects/retry-storm-lab/stages/02-bounded-jitter/docs/en.md, RS3 = projects/retry-storm-lab/stages/03-shared-budget/docs/en.md, RS4 = projects/retry-storm-lab/stages/04-local-http-replay/docs/en.md, HR1 = projects/hedged-request-lab/stages/01-measure-safe-reads/docs/en.md, HR2 = projects/hedged-request-lab/stages/02-schedule-duplicate/docs/en.md, HR3 = projects/hedged-request-lab/stages/03-validate-and-account/docs/en.md, HR4 = projects/hedged-request-lab/stages/04-export-tradeoffs/docs/en.md.

## Symptoms, causes, fixes (troubleshooting)
- chịu được 500 người dùng, sụp ở 200, các prompt giống hệt và prefix caching: L22/d:19-21. Các cờ khắc phục: L22/d:3, 37
- bẫy GIL, backlog token hóa, LLM-Locust hoặc harness được biên dịch: L22/d:29-31
- TPOT GenAI-Perf 6 ms so với LLMPerf 11 ms: L22/d:103. Loại so với bao gồm TTFT: L08/d:78-79, 83
- thông lượng cao ở goodput thấp: L08/d:3, 55. Kiểm soát bằng goodput: L08/d:113
- TPOT trung bình 9 ms, P99 65 ms, báo cáo bộ ba: L08/d:61-63
- TPOT tăng vọt lên 50 ms khi không có prefill chia chunk: L08/d:37
- các khoảng chờ mũ đồng bộ, --jitter=true phân tán theo seed: RS/README.md:35. Ngân sách chung: RS3:13
- hủy không chứng minh tính toán được tiết kiệm: HR/README.md:30, HR4:17

## Metric formulas (annotated-code)
- TTFT: L08/d:27, chú thích L08/d:29
- TPOT: L08/d:35, giống ITL L08/d:33
- E2E: L08/d:41, bị TPOT chi phối trên 500 token L08/d:43
- thông lượng: L08/d:47, hiệu suất toàn cụm L08/d:49
- goodput: L08/d:53

## SLO profiles in main.py (comparison)
- TTFT ms lỏng 800, mục tiêu 500, chặt 300: L08/c:105-107
- TPOT ms lỏng 25, mục tiêu 15, chặt 10: L08/c:105-107
- E2E ms lỏng 3000, mục tiêu 2000, chặt 1500: L08/c:105-107
- Phán quyết SHIPPABLE >= 0.99, DEGRADED >= 0.95, nếu không FAILING: L08/c:113

## Four load patterns (comparison)
- Trạng thái ổn định RPS không đổi 30-60 phút, các hồi quy đường cơ sở: L22/d:41
- Tăng dần từ 0 đến mục tiêu qua 15 phút, điểm gãy và warmup: L22/d:42
- Đột biến 3-10x trong 2 phút, autoscaling, hàng đợi, khởi động lạnh: L22/d:43
- Ngâm tải 4-8 giờ, rò rỉ, drift connection-pool: L22/d:44

## Use each tool when (concepts)
- LLMPerf: L22/d:13, 48
- GenAI-Perf: L22/d:50
- LLM-Locust: L22/d:52
- guidellm: L22/d:54
- k6 v2026.1.0: L22/d:56-59
- k6 Operator các CRD TestRun / PrivateLoadZone: L22/d:58
- Vegeta: L22/d:61
- Locust 2.43.3 nguyên bản: L22/d:63

## Run the labs (annotated-code)
- project_test.py --init, --all --solution --strict: RS/README.md:15, 17
- cd solution, các lượt chạy jitter false và true: RS/README.md:25-27
- lượt chạy --local-http và cli.ts: RS/README.md:30-31
- hedge go run --samples 3 --delay-ms 10: HR/README.md:25-26. 80ms chính, 5ms phụ: HR/README.md:30

## Lab flag defaults (defaults)
- --clients 20, các client đồng thời: RS/solution/main.go:251
- --budget 12, các lần thử lại dùng chung: RS/solution/main.go:252
- --base-ms 10, backoff ban đầu: RS/solution/main.go:255
- --max-ms 80, chờ thử lại tối đa: RS/solution/main.go:256
- --attempts 4, các lần thử tối đa mỗi client: RS/solution/main.go:257
- --capacity 5, dung lượng mô phỏng mỗi mili giây chính xác: RS/solution/main.go:259
- --delay-ms 10, độ trễ hedge: HR/solution/main.go:243
- --samples 3, các mẫu mỗi chính sách: HR/solution/main.go:244
- cách viết các cờ: RS/README.md:26-35, HR/README.md:26

## Lab error strings (command-table)
- invalid bounded policy: RS/solution/main.go:43-44
- non-retryable HTTP status, 429/502/503/504: RS/solution/main.go:174-175
- server delay exceeds policy cap: RS/solution/main.go:181-182
- retry attempts or shared budget exhausted: RS/solution/main.go:198
- winner requires HTTP 200: HR/solution/main.go:73
- body exceeds 64 KiB: HR/solution/main.go:75-76
- no valid response: HR/solution/main.go:166
- samples must be 1..100: HR/solution/main.go:216

## One hedged read (flow)
1. chính và bộ hẹn giờ trì hoãn, chỉ GET: HR2:13
2. lần chính hợp lệ trước bộ hẹn giờ ngăn hedge: HR2:13
3. tối đa một lần phụ, trì hoãn từ 0 đến 1 giây: HR2:13, 25
4. HTTP 200 với giá trị JSON không rỗng: HR3:13
5. hủy, quan sát tối đa 100ms: HR3:13, HR/README.md:34
6. muộn, không được quan sát, độ trễ bên thắng: HR3:13, HR2:25, HR/README.md:34
7. công việc fixture sau khi hủy: HR4:13

## Worked numbers (qa)
- ITL = 700/99 = 7.07 ms và 1200/100 = 12.00 ms: L08/d:81
- 20 client, 4 lần thử, ngân sách 12, 32 lần gọi: RS3:17
- 10,20,25,25: RS2:17
- 3 so với 6 lần gọi, fixture ghi lại chín: HR4:17
- [2,4,10,20,80] P50=10, P95=80, tối đa=80: HR1:17
- HTTP 500 ở 1ms thua lần hợp lệ 15ms: HR3:17

## Reference numbers and gates (tips)
- 162 ms TTFT, 7.33 ms TPOT: L08/d:65-68
- SLO người tiêu dùng 800 ms, 25 ms, 99%: L08/d:89-92
- mức đồng thời đỉnh 2x, 30-50 lần lặp: L08/d:99-100
- Các cờ LLMPerf 800/300/150: L08/d:98
- Cổng CI TTFT P50/P95, 5xx < 5%, làm build thất bại: L22/d:69-71
- công bố tên công cụ và thiết lập: L08/d:101
