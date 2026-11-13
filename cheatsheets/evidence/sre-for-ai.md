# Evidence: cheatsheets/sre-for-ai.md

Abbreviations: L23 = phases/17-infrastructure-and-production/23-sre-for-ai. L24 = phases/17-infrastructure-and-production/24-chaos-engineering-llm. C06 = phases/19-capstone-projects/06-devops-troubleshooting-agent. PMW = projects/postmortem-writer. LVR = projects/log-volume-reduction-lab.

## Incident symptoms (troubleshooting)
- Tỷ lệ lỗi checkout, OOM vLLM từ đột biến KV cache, khởi động lại pod, --gpu-memory-utilization 0.85: L23/code/main.py:25, 48, 78; L23/docs/en.md:19
- Bộ nhớ GPU 98% trước đột biến, RB-017 OOM KV cache dưới mức đồng thời tăng đột biến: L23/code/main.py:36, 46-48
- Bất đồng chuyển cấp với cả hai giả thuyết: L23/docs/en.md:62
- OOMKilled hai lần trong 10m, 256Mi, 512Mi, 1Gi: C06/code/ts/src/agent.ts:16, 21
- CrashLoopBackOff auth-svc, /ready so với /healthz: C06/code/ts/src/agent.ts:38-43
- checkout-api:v2.41 thất bại /healthz, rollout 14m trước, rollback về v2.40 với phê duyệt: C06/docs/en.md:97-102
- "blocked: no slack approval": C06/code/main.py:179
- Ngân sách đồng đều 8 bỏ lỡ dòng disk-full, rarity giữ nó: LVR/README.md:34

## Multi-agent triage (flow)
- Supervisor các truy vấn phụ: L23/docs/en.md:50
- Agent log, tìm kiếm log, token lỗi phổ biến nhất: L23/docs/en.md:50, L23/code/main.py:20-21
- Agent chỉ số PromQL, bộ nhớ GPU 98% 4 phút trước: L23/code/main.py:32-36
- Agent runbook truy xuất tài liệu, khớp runbook: L23/docs/en.md:50, L23/code/main.py:42-46
- Supervisor nhóm các nguyên nhân gốc, đồng thuận >= 2: L23/code/main.py:53-61
- Con người phê duyệt hoặc chuyển hướng: L23/docs/en.md:50
- Hành động an toàn hẹp: L23/docs/en.md:47, 54, L23/code/main.py:96

## K8s troubleshooting agent (architecture)
- Webhook cảnh báo, PagerDuty hoặc Alertmanager: C06/docs/en.md:28, 75
- Bộ nhận FastAPI, đối tượng bị ảnh hưởng và vi phạm SLO: C06/docs/en.md:31, 75
- Các nút agent nguyên nhân gốc sample, walk, hypothesize: C06/docs/en.md:79
- Đồ thị kiến thức K8s quyền sở hữu + lập lịch: C06/docs/en.md:39-41
- Các lát telemetry Prometheus, Loki, Tempo, 15m gần nhất: C06/docs/en.md:39-41, 21
- Bản tóm lược Slack top-3 với các nút phê duyệt: C06/docs/en.md:21, 47
- Hook rollback ArgoCD sau phê duyệt: C06/docs/en.md:49-50
- Log kiểm toán cân nhắc so với thực thi: C06/docs/en.md:53

## Remediation scope (comparison)
- Khởi động lại pod so với triển khai mã mới: L23/docs/en.md:54, 56
- Hoàn nguyên triển khai cụ thể so với thay đổi cấu trúc liên kết: L23/docs/en.md:54, 56
- Scale trong các giới hạn so với sửa các giới hạn tài nguyên: L23/docs/en.md:54, 56
- Feature flag phê duyệt trước so với IAM, các cơ sở dữ liệu: L23/docs/en.md:54, 56
- Các động từ RBAC get, list, describe so với delete, exec, scale: C06/docs/en.md:77
- các tên read_only_tools và destructive_tools: C06/code/main.py:164-165
- Phá hủy cần phê duyệt Slack: C06/docs/en.md:85, C06/code/main.py:169-179

## Hypothesis score (annotated-code)
- hàm score và các trọng số 0.35, 0.35, 0.2, 0.1: C06/code/main.py:89-95
- specificity 0..1: C06/code/main.py:86

## Run the labs (task-table)
- code/main.py bộ mô phỏng triage: L23/docs/en.md:99
- python main.py: C06/code/main.py:9
- npm start, npm test: C06/code/ts/README.md:32-33
- npm run serve: C06/code/ts/README.md:34
- go run . với các file ví dụ: PMW/README.md:33
- rustc --edition 2021: LVR/README.md:26
- /tmp/log-context ... 8 rarity: LVR/README.md:27
- python3 main.py ... --out /tmp/coverage.json: LVR/README.md:28

## Limits in the code (defaults)
- REPLAY_WINDOW_SECONDS 60 * 5, lỗi thời: C06/code/ts/src/slack_verify.ts:5, 18-19
- SIGNATURE_VERSION v0, HMAC sha256 trên v0:ts:body: C06/code/ts/src/slack_verify.ts:4, 21-24
- rare_max 2: LVR/solution/main.py:7
- 1_048_576 byte: LVR/solution/main.rs:35
- 10_000 bản ghi: LVR/solution/main.rs:40
- 4096 byte mỗi dòng: LVR/solution/main.rs:43
- 2<<20 JSONL sự kiện: PMW/solution/integration.go:57
- 100 tuyên bố và hành động: PMW/solution/integration.go:110

## Postmortem packet rules (concepts)
- JSONL id, second, kind, message: PMW/solution/integration.go:66-71
- Sắp xếp theo giây, bằng nhau theo ID: PMW/solution/stage2.go:15-20
- Tuyên bố văn bản không trống, các ID đã biết riêng biệt: PMW/solution/stage3.go:6-21
- Trích dẫn chuỗi con chính xác: PMW/solution/integration.go:137-141
- approved cần sourceSHA256 khớp và người đánh giá: PMW/solution/integration.go:131-132
- Các trạng thái hành động open/doing/done, không open cần người phụ trách: PMW/solution/integration.go:148-149
- index.html, packet.json, packet.txt, 0600: PMW/solution/main.go:39, 45, 49, PMW/README.md:33

## Error strings (command-table)
- review source changed: PMW/solution/integration.go:107-108
- approval requires matching source and reviewer: PMW/solution/integration.go:131-132
- quote for id: PMW/solution/integration.go:139-140
- budget exceeded là ErrLimit: PMW/solution/types.go:6, PMW/solution/integration.go:57-58, 80-81, 98-99
- conflict là ErrConflict, các ID trùng lặp: PMW/solution/types.go:7, PMW/solution/stage1.go:23-24, PMW/solution/stage3.go:18-19
- expected LEVEL<TAB>message: LVR/solution/main.rs:46
- group count mismatch: LVR/solution/main.py:23-24
- invalid locator, firstLine/lastLine: LVR/solution/main.py:25-26

## Q&A (qa)
- Log kiểm toán cân nhắc, thực thi, phê duyệt, ai: C06/docs/en.md:64, 87, 136
- >= 80% nguyên nhân gốc đúng trên 20 sự cố: C06/docs/en.md:111
- p50 dưới 5 phút: C06/docs/en.md:113
- Các dự đoán không có hành động là các dashboard: L23/docs/en.md:72
- Nguồn gốc được kiểm tra, quan hệ nhân quả yêu cầu đánh giá: PMW/solution/stage4.go:22
- Ngân sách đồng đều 8 bỏ lỡ dòng 138: LVR/README.md:34

## Tips (tips)
- Các phần runbook triệu chứng, giả thuyết, xác minh, hành động: L23/docs/en.md:84
- Các runbook + postmortem trong DB vector: L23/docs/en.md:66
- Năm điều kiện tiên quyết chaos: L24/docs/en.md:29-33
- Game day hằng tháng với postmortem: L24/docs/en.md:70
- Che giấu trước các đầu vào: LVR/README.md:34
