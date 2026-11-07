# Evidence: cheatsheets/gpu-kubernetes.md

Abbreviations: P17 = phases/17-infrastructure-and-production, L03 = P17/03-gpu-autoscaling-kubernetes, L10 = P17/10-cold-start-mitigation, L11 = P17/11-multi-region-kv-locality, d = docs/en.md, c = code/main.py, KES = projects/kubernetes-event-storyboard, S1 = projects/kubernetes-event-storyboard/stages/01-parse-snapshots, S2 = projects/kubernetes-event-storyboard/stages/02-group-occurrences, S3 = projects/kubernetes-event-storyboard/stages/03-connect-revisions, S4 = projects/kubernetes-event-storyboard/stages/04-export-storyboard.

## Tasks (task-table)
- consolidationPolicy: WhenEmpty: L03/d:39
- consolidateAfter: 1h: L03/d:40, 43
- WhenEmptyOrUnderutilized trục xuất: L03/d:33
- DCGM_FI_DEV_GPU_UTIL là tín hiệu sai: L03/d:59, 94
- min_workers=1 pool ấm: L03/d:88, L10/d:46
- ID snapshot trong EC2NodeClass: L10/d:34
- định tuyến kv.cache.block_added: L11/d:33
- simulate(strategy, reqs): L03/c:55

## Safe disruption for GPU pools (annotated-code)
- disruption, consolidationPolicy: WhenEmpty, consolidateAfter: 1h: L03/d:37-41
- không bao giờ trục xuất một job đang chạy, các node trống sau một giờ: L03/d:43

## Three autoscaling layers (architecture, 7 nodes, 7 edges)
- Các pod Pending, 8 H100, Karpenter NodePool: L03/d:31
- ~45-60s: L03/d:31, 92
- KAI Scheduler gang, topology, các hàng đợi: L03/d:47-53, 123
- miền NVLink: L03/d:51
- Dynamo Planner, llm-d WVA scale các replica: L03/d:70, 78
- Các tín hiệu độ sâu hàng đợi, mức sử dụng KV cache: L03/d:63-66
- Các replica vLLM phục vụ các yêu cầu: L03/d:61, 13

## Scaling strategies in main.py (comparison)
- DUTY_CYCLE util > TARGET_GPU_UTIL, replicas_target += 1, util < 20: L03/c:90-101
- QUEUE_DEPTH qd > 5, max(1, qd // 5), qd == 0: L03/c:102-107
- KAI_GANG qd > 3, max(2, qd // 3), qd == 0: L03/c:108-113
- len(queue): L03/c:103, 109
- Các kết quả: L03/c:172-174

## Simulator constants (defaults)
- NODE_PROVISION_SEC 50: L03/c:18
- CLUSTER_AUTOSCALER_SEC 110: L03/c:19
- MODEL_LOAD_SEC 45: L03/c:20
- HPA_TICK_SEC 15: L03/c:26
- TARGET_GPU_UTIL 70: L03/c:27
- MAX_REPLICAS 16: L03/c:24
- CACHE_HIT_MS 80: L11/c:21
- CACHE_MISS_MS 800: L11/c:22

## Cache-aware routing (flow)
1. băm tiền tố, 512 token đầu tiên: L11/d:31
2. các replica công bố các sự kiện KV-cache: L11/d:31
3. chỉ mục kv.cache.block_added của vLLM Router: L11/d:33
4. chọn replica có khớp: L11/d:31
5. chuyển tiếp đến độ sâu hàng đợi nhỏ nhất: L11/d:33
6. GLOBAL thêm rtt, chuyển sang dự phòng trên CACHE_MISS_MS: L11/c:90-100
7. phân vùng theo ranh giới lưu trú: L11/d:81

## Troubleshooting (troubleshooting)
- HPA không bao giờ scale ở 100%, 10 hoặc 100 yêu cầu: L03/d:19, 59
- HPA bộ nhớ không bao giờ giảm quy mô, KV được cấp phát trước: L03/d:61
- 7 trong 8 pod chờ, gang scheduling: L03/d:23, 49
- WhenEmptyOrUnderutilized trục xuất các yêu cầu đang chạy: L03/d:33, 95
- hết thời gian chờ lúc 2 giờ sáng, cấp phát 3 phút: L03/d:21. Pool ấm: L03/d:88
- tỷ lệ trúng 8% với round-robin: L11/d:19
- replica từ chối khởi động, thiếu tokenizer và cấu hình lượng tử hóa: L11/d:23, 64-69. Manifest ba tệp: L11/d:71-75
- Các Services riêng biệt với HPA theo vai trò: L03/d:84

## Event storyboard project (annotated-code)
- project_test.py --init, --stage 1 --strict, --all --solution --strict: KES/README.md:15-17
- cd solution, go run . --input fixtures/rollout.json --out /tmp/context-pack.json: KES/README.md:25-26
- node --experimental-strip-types cli.ts /tmp/context-pack.json /tmp/timeline.html: KES/README.md:27
- kubectl get events -A -o json: S1/docs/en.md:40

## Storyboard stages (flow)
1. Parse([]byte)(Bundle,error), observedAt, các mảng items: S1/docs/en.md:25, KES/solution/main.go:93-98
2. Group(Bundle)([]Row,error), số đếm lớn nhất rồi cộng tổng: S2/docs/en.md:13, 25, KES/solution/main.go:142-167
3. ownerReferences, deployment.kubernetes.io/revision: S3/docs/en.md:13, 25, KES/solution/main.go:213
4. Export(Bundle)(Pack,error), schemaVersion 1, các thông tin được che: S4/docs/en.md:13, 25, KES/solution/main.go:238
5. các phép kiểm tra parsePack(text): S4/docs/en.md:25, KES/solution/main.ts:1-28
6. timeline(pack) HTML được escape, bộ lọc Warning: S4/docs/en.md:13, 25, KES/solution/main.ts:37-45

## Storyboard errors (command-table)
- bundle exceeds one MiB, 1<<20: KES/solution/main.go:82-83
- trailing JSON: KES/solution/main.go:91
- observedAt must be RFC3339: KES/solution/main.go:94
- invalid occurrence range or count: KES/solution/main.go:122-123
- event UID changed identity: KES/solution/main.go:139-140
- invalid or duplicate workload UID: KES/solution/main.go:128-129
- invalid context pack: KES/solution/main.ts:10

## Q&A (qa)
- Karpenter ~45-60s so với Cluster Autoscaler ~90-120s: L03/d:92
- prefill theo độ sâu hàng đợi, decode theo áp lực KV: L03/d:84
- Khứ hồi 440 ms so với 800 xuống 80 ms, giữ theo vùng: L11/d:54
- 80 so với 800 ms, 10x: L11/d:42-45
- các số đếm 2 và 4 cho 4, không phải 6: S2/docs/en.md:17
- các phiên bản xung đột vẫn không rõ, không theo tên: S3/docs/en.md:13, 17

## Tips (tips)
- tokenizer.json, tokenizer.model: L11/d:66
- quantize_config.json, vllm_config.yaml: L11/d:67, 69
- diễn tập DR hằng quý: L11/d:77
- KAI scheduler thứ cấp, chú thích các workload: L03/d:55
- song song tensor trên một miền NVLink: L03/d:51
- min_workers=1-2 cho trò chuyện trực tiếp, agent giọng nói: L10/d:62
