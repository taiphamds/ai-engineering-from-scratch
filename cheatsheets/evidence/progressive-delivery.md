# Evidence: cheatsheets/progressive-delivery.md

Abbreviations: P = phases/17-infrastructure-and-production. L20 = P/20-shadow-canary-progressive. L21 = P/21-ab-testing-llm-features. L24 = P/24-chaos-engineering-llm. CDE = projects/configuration-drift-explainer.

## Rollout sequence (flow)
- Shadow nhận cùng các yêu cầu, các đầu ra được ghi log không được trả về: L20/docs/en.md:27
- Log shadow: diff đầu ra, số token, độ trễ, từ chối và lỗi: L20/docs/en.md:29-32
- Tiến trình canary 1 đến 100 phần trăm: L20/docs/en.md:38, 88
- Năm chỉ số tại mỗi bước, mỗi 5-15 phút: L20/docs/en.md:38, 80
- A/B tùy chọn tại 50% cho mô hình khác biệt rõ rệt: L20/docs/en.md:84
- Chuyển đến 100% khi các gate canary đạt: L20/docs/en.md:84
- Rollback = hoàn nguyên cờ + digest được ghim về trước: L20/docs/en.md:64

## Canary gates in the simulator (defaults)
- STAGES 0.01 ... 1.00: L20/code/main.py:13
- latency_p99_ms gate 1.5, baseline 900: L20/code/main.py:16, 24
- cost_per_req gate 1.2, baseline 0.02, vi phạm >20%: L20/code/main.py:17, 25, L20/docs/en.md:41
- error_rate gate 2.0, 5xx cộng các lần từ chối: L20/code/main.py:26, L20/docs/en.md:42
- output_len_p99 gate 1.4, baseline 450: L20/code/main.py:19, 27
- thumbs_down_rate gate 1.5, baseline 0.03: L20/code/main.py:20, 28
- nhiễu rng.uniform(0.92, 1.08): L20/code/main.py:43

## Run the labs (task-table)
- Bộ mô phỏng canary code/main.py: L20/docs/en.md:100, L20/code/main.py:1
- Regression(cost_mult=1.25): L20/code/main.py:92
- Regression(latency_mult=1.80): L20/code/main.py:93
- check_gates(metrics): L20/code/main.py:53
- Bộ mô phỏng A/B tuần tự: L21/code/main.py:1
- fixed_sample_size(baseline, lift), power 80%: L21/code/main.py:21, 73
- simulate(0.03, 0.0315) mức tăng thực 5%: L21/code/main.py:79-80
- run_experiment(e): L24/code/main.py:30, 56

## Rollout and A/B terms (concepts)
- Shadow tác động bằng không, smoke test không phải kiểm thử chất lượng: L20/docs/en.md:27, 34
- Canary rollout dần tiếp xúc người dùng với các gate: L20/docs/en.md:119
- Tính không tất định lên đến 15%: L20/docs/en.md:54
- Cờ chính sách vài giây: L20/docs/en.md:62, 122
- Ghim mô hình, không tự động nâng cấp, tham chiếu bất biến: L20/docs/en.md:63, 123
- Các câu hỏi đánh giá so với A/B: L21/docs/en.md:12
- CUPED 30-70%: L21/docs/en.md:41
- SRM 50/50 cho 47/53: L21/docs/en.md:55

## Sequential stop rule (annotated-code)
- khoảng đệm required/adjusted 1.4: L21/code/main.py:73-74
- guard n_a > 100 và n_b > 100: L21/code/main.py:47
- lần gọi z_statistic: L21/code/main.py:48
- n_total, công thức ngưỡng, tăng với log(n): L21/code/main.py:49-52
- abs(z) > threshold, dừng: L21/code/main.py:53-54
- alpha 0.05, power 80%: L21/code/main.py:21

## Chaos planes (architecture)
- Bộ lập lịch thí nghiệm control plane: L24/docs/en.md:39
- Các dịch vụ, pod, kho dữ liệu target plane: L24/docs/en.md:41
- Công tắc ngắt safety plane, các gate ngân sách lỗi: L24/docs/en.md:43
- Tương quan trace-ID observability plane: L24/docs/en.md:45
- Vòng phản hồi SLO, runbook, các bản sửa mã: L24/docs/en.md:47
- cạnh tạm dừng burn-rate: L24/docs/en.md:51

## Chaos runner experiments (command-table)
- ERROR_BUDGET_PER_DAY 0.001, SLO 99.9%: L24/code/main.py:11
- EXPECTED_ERROR_RATE 0.0005: L24/code/main.py:12
- burn_rate > 2.0, nửa đầu của quy tắc hủy: L24/code/main.py:32
- e.blast_radius_pct > 0.2, nửa thứ hai của quy tắc hủy: L24/code/main.py:32
- pod kill 5 phút, phạm vi tác động 0.05: L24/code/main.py:24
- provider 429 5 phút, phạm vi tác động 0.30, hủy (0.015/0.0005 = 30 > 2.0 và 0.30 > 0.2): L24/code/main.py:25, 31-32, 40
- prompt sai định dạng 3 phút, phạm vi tác động 0.10, hoàn thành (phạm vi tác động 0.10 không > 0.2): L24/code/main.py:26, 32

## Drift explainer commands (command-table)
- go run . --input --out: CDE/README.md:26
- go build -o /tmp/drift-explainer .: CDE/README.md:28
- --check, trả về 2 khi có drift: CDE/README.md:29, 36
- --init: CDE/README.md:15
- --stage 1 --path --strict: CDE/README.md:16
- --all --solution --strict: CDE/README.md:17

## Drift report (concepts)
- layers, observed, sensitive tùy chọn, các lớp sau thắng: CDE/README.md:32
- equal loại mặc định: CDE/solution/main.go:135
- changed qua reflect.DeepEqual: CDE/solution/main.go:140-141
- missing: CDE/solution/main.go:138-139
- unexpected: CDE/solution/main.go:136-137
- Nối thêm lịch sử mỗi lớp, các giá trị bị che: CDE/solution/main.go:104, CDE/README.md:34
- Các tên che giấu và [REDACTED]: CDE/solution/main.go:111, 149-155, CDE/README.md:34
- schemaVersion 1, 0600 chỉ chủ sở hữu: CDE/solution/main.go:131, 180, CDE/README.md:36

## Troubleshooting (troubleshooting)
- Chi phí tăng 40% trong 24 giờ, shadow/canary tránh nó, gate chi phí 20%: L20/docs/en.md:19-21, 41
- Triển khai lại mất 3 giờ, sửa bằng cờ chính sách: L20/docs/en.md:19, 64, 66
- Các gate trên sàn nhiễu: L20/docs/en.md:54
- Lưu lượng 1% cho 50-150 điểm dữ liệu, tạm dừng đủ lâu: L20/docs/en.md:80
- SRM 47/53: L21/docs/en.md:55
- Tính không tất định, kích thước mẫu 1.3-1.5x: L21/docs/en.md:74
- OOM thử lại 429, chèn một 429 trong 5 phút: L24/docs/en.md:19, 85
- Giá trị được đặt tên vô hại: CDE/README.md:34

## Q&A (qa)
- Shadow chỉ phát hiện chi phí, độ dài, từ chối, các lỗi cứng: L20/docs/en.md:34
- Bỏ qua A/B cho phiên bản được cải thiện: L20/docs/en.md:84
- Ổn định trong phương sai dự kiến: L20/docs/en.md:54
- 20 kiểm định một dương tính giả, Bonferroni, BH: L21/docs/en.md:51
- Provider 429 hủy: L24/code/main.py:25, 32
- --check trả về 2: CDE/README.md:36

## Tips (tips)
- Sửa rollback triển khai lại trước khi rollout: L20/docs/en.md:66
- Mô hình tốt hơn 20% chi phí 3x: L20/docs/en.md:58
- Tạm dừng burn-rate 2x dự kiến: L24/docs/en.md:51
- Thí nghiệm đầu tiên pod-kill một replica decode: L24/docs/en.md:83
- Nhịp hằng tuần, hằng tháng, hằng quý: L24/docs/en.md:69-71, 91
- Các định danh nguồn được nêu tên trong tên lớp: CDE/README.md:32
