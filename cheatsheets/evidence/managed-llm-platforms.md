# Evidence: cheatsheets/managed-llm-platforms.md

Abbreviations: P17 = phases/17-infrastructure-and-production. L01 = P17/01-managed-llm-platforms, L02 = P17/02-inference-platform-economics, L10 = P17/10-cold-start-mitigation, L28 = P17/28-self-hosted-serving-selection. d = docs/en.md, c = code/main.py.

## Three hyperscalers side by side (comparison)
- Chiến lược chợ, OpenAI độc quyền, Gemini trước: L01/d:29, 31, 33
- Danh mục Claude, Llama, Titan, Mistral, Cohere: L01/d:29. GPT, o-series, DALL·E, Whisper: L01/d:31. Gemini cộng Model Garden: L01/d:33
- TTFT trung vị ~75 ms theo nhu cầu, ~50 ms với các PTU: L01/d:75-76. Vertex 60 ms trong main.py: L01/c:31
- Provisioned Throughput $21-$50/giờ: L01/d:45. PTU tiết kiệm tới 70%: L01/d:43, 79. Theo SKU Gemini: L01/d:47
- Hòa vốn khoảng một nửa đỉnh: L01/d:45. Duy trì ~40-60%: L01/d:43, 78. Ít được quảng cáo công khai hơn: L01/d:47
- Application Inference Profiles: L01/d:51. Các phạm vi, thẻ, đặt trước PTU: L01/d:55. Dự án theo nhóm, BigQuery Billing Export: L01/d:53
- Các hàng tuân thủ: L01/d:67-69

## Inference platforms side by side (comparison)
- Tối ưu hóa độ trễ, độ rộng danh mục, mức hoàn thiện cho doanh nghiệp, DX native Python: L02/d:3
- Tính phí mỗi token, mỗi phút, mỗi giây: L02/d:19, 59
- Các mức giá 0.90, 0.88, 0.55, 0.48: L02/c:27-30
- Ngưỡng sàn đặt trước 1440 và 60: L02/c:29-30. Định nghĩa trường: L02/c:23
- Khởi động lạnh 1.5, 2.0, 5.0, 2.5 giây: L02/c:27-30
- Tầng batch ~50%: L02/d:38. 200+ mô hình: L02/d:45. Truss, SOC 2 Type II: L02/d:51, 53. @modal.function(gpu="A100"): L02/d:58

## Use a hyperscaler when (concepts)
- Bedrock một API, một bề mặt IAM: L01/d:29
- Chi phí theo nhóm, sản phẩm, tính năng không hậu xử lý: L01/d:51
- TTFT Azure < 100 ms tại P99 với các PTU: L01/d:39
- Vertex ngữ cảnh Gemini 1M token, đa phương thức: L01/d:33
- Tối thiểu hai nhà cung cấp: L01/d:63, 111
- Claude từ Bedrock, GPT từ Azure, cùng gateway: L01/d:63

## Use a platform or self-host when (concepts)
- Groq cho các agent giọng nói: L02/d:29
- Fireworks độ trễ, fine-tuning ở mức giá cơ sở: L02/d:37, 39
- Together phát hành trong vài ngày: L02/d:45
- Baseten Truss, các GPU chuyên dụng, SOC 2 Type II, HIPAA: L02/d:21, 51-53
- Modal Python, tính phí theo giây: L02/d:58-59
- Replicate trả theo dự đoán, ảnh video âm thanh: L02/d:64
- Anyscale một node trong một đồ thị lớn hơn: L02/d:71
- Các lý do tự host: L28/d:85

## Pick a self-hosted engine (flow)
1. CPU llama.cpp: L28/d:37
2. AMD vLLM ROCm, TRT-LLM bị khóa vào NVIDIA: L28/d:39
3. Blackwell TRT-LLM trên B200/GB200: L28/d:43, L28/c:40
4. 1 người dùng Ollama: L28/d:49
5. 10-100 người dùng vLLM một GPU: L28/d:51
6. 100-10k người dùng production-stack hoặc SGLang: L28/d:53
7. Agent RadixAttention: L28/d:61
8. Pipeline và GGUF so với safetensors: L28/d:77

## Cold start of a 70B model (comparison)
- cấp phát node 50.0, 50.0, 50.0, 0.5: L10/c:28
- kéo image 180.0, 0.0, 180.0, 0.0: L10/c:29
- các trọng số vào HBM 75.0, 75.0, 35.0, 0.0: L10/c:30
- khởi tạo engine 20.0, 20.0, 20.0, 2.0: L10/c:31
- lan truyền xuôi đầu 3.0, 3.0, 3.0, 0.5: L10/c:32
- Hàng công cụ, Bottlerocket với EC2NodeClass, Run:ai Model Streamer, các checkpoint Modal: L10/d:34, 40, 44
- Hàng mức tăng, tổng 328s: L10/d:77. Tiết kiệm 2-4 phút: L10/d:34. Tăng tốc ~2x: L10/d:85. Nhanh hơn 10x: L10/d:44

## Run the models in code (task-table)
- simulate(tokens_in_per_day, tokens_out_per_day, sla_ttft_ms, use_ptu): L01/c:35
- break_even_demo(): L01/c:65
- lock_in_cost(): L01/c:80
- cost_per_day(v, tokens_per_day, predictions_per_day): L02/c:36
- utilization_breakeven(): L02/c:74
- total_for_stack, pre_seeded, streamer: L10/c:36, 88
- warm_pool_break_even(gpu_hourly=4.50, cold_seconds=328, sla_tolerated_drops_per_day=5): L10/c:93
- pick_engine(hardware, scale, workload): L28/c:9

## Troubleshooting (troubleshooting)
- TTFT < 100 ms cần các PTU hoặc Provisioned Throughput: L01/d:39
- Trả cho phần đặt trước khi nhàn rỗi, hòa vốn 40-60%: L01/d:43
- Hóa đơn Bedrock tăng 4x: L01/d:98. Các profile: L01/d:51
- Các thẻ từ các nhóm tài nguyên, Application Insights hoặc header gateway: L01/d:55
- Tối thiểu hai nhà cung cấp, các gián đoạn: L01/d:63
- 3-8 phút thô: L10/d:26. Stack các biện pháp giảm thiểu: L10/d:12, 32-56
- Các snapshot theo topology GPU, checkpoint lại: L10/d:44
- TGI chế độ bảo trì tháng Mười Hai ngày 11, 2025, vLLM hoặc SGLang: L28/d:71-73

## Q&A (qa)
- Chậm hơn ~25 ms, dùng chung so với chuyên dụng: L01/d:13, 37
- ~30% trong tài liệu: L02/d:78. ~60-70% trong main.py: L02/c:113-114
- TTFT P99 < 60s trên 70B+: L10/d:48
- 3,600 GPU-giờ/tháng: L10/d:26
- Đầu vào KB, KV GB, tính lại rẻ hơn: L10/d:56
- Ollama chậm hơn 15-30%, khoảng cách 3x: L28/d:30, 92

## Glossary (glossary)
- PTU: L01/d:108
- BAA: L01/d:112
- Application Inference Profile, CloudWatch: L01/d:51, 109
- Truss: L02/d:119
- FireAttention: L02/d:118
- RayTurbo: L02/d:123
- min_workers, min_workers=1: L10/d:3, 120
- GGUF các biến thể K-quant: L28/d:124
