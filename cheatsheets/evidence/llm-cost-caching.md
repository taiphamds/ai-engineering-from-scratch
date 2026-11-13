# Evidence: cheatsheets/llm-cost-caching.md

Abbreviations: L11 = phases/11-llm-engineering/11-caching-cost, L15 = phases/11-llm-engineering/15-prompt-caching, L14 = phases/17-infrastructure-and-production/14-prompt-semantic-caching, B15 = phases/17-infrastructure-and-production/15-batch-apis, F27 = phases/17-infrastructure-and-production/27-finops-llms, TC = projects/token-counter-and-cost-meter, BP = projects/agent-budget-planner. d = docs/en.md.

## Tasks (task-table, 8 rows)
- calculate_cost(model, input_tokens, output_tokens, cached_input_tokens=0): L11/code/caching_cost.py:25, L11/d:239
- "cache_control": {"type": "ephemeral"}: L15/d:68
- "cache_control": {"type": "ephemeral", "ttl": "1h"}: L15/d:108
- response.usage.cache_read_input_tokens: L11/d:779
- resp.usage.prompt_tokens_details.cached_tokens: L15/d:128
- client.caches.create(model=..., config=...): L15/d:143-150
- config=types.GenerateContentConfig(cached_content=cache.name): L15/d:156
- route_model(query, tier="pro"): L11/code/caching_cost.py:320, L11/d:559

## Cache the stable prefix (annotated-code, 12 lines)
- danh sách SYSTEM với "type": "text", "text", "cache_control": {"type": "ephemeral"}: L15/d:64-70
- TTL 5 phút: L15/d:81
- client.messages.create, max_tokens=1024, system=SYSTEM, nội dung user messages: L15/d:73-78
- ổn định trước, biến đổi cuối: L15/d:32
- response.usage.cache_creation_input_tokens, response.usage.cache_read_input_tokens: L11/d:778-779
- được trả ở 1.25x, được trả ở 0.1x: L15/d:90, L15/d:98

## Two cache layers (architecture, 6 nodes, 5 edges)
- Truy vấn người dùng: L14/d:43
- Cache ngữ nghĩa L1, embedding và cosine 0.95+: L14/d:43
- Prefix cache L2, tái sử dụng KV nhà cung cấp: L14/d:31
- Mô hình, giá đầy đủ khi trượt: L14/d:43 (khi trượt, gọi LLM)
- Phản hồi được cache, không có lần gọi LLM: L14/d:43 (khi trúng, trả về phản hồi được cache)
- Bộ theo dõi chi phí, các token, chi phí, user_id: L11/d:137-147, L11/d:470

## Provider prompt caching (comparison, 6 rows)
- Hàng kiểu API: L15/d:28-30
- Hàng giá trúng: L15/d:28-30
- Hàng chi phí ghi: L15/d:28-30
- Hàng TTL mặc định: L15/d:28-30
- Hàng tiền tố tối thiểu: L15/d:28-30
- Hàng dùng khi: L15/d:180, 182, 183

## Defaults in the code (defaults, 8 rows)
- similarity_threshold 0.85: L11/code/caching_cost.py:116. Minh họa 0.75: dòng 368
- ttl_seconds 3600 trong cả hai cache: L11/code/caching_cost.py:47, 116
- max_size 1000 trong ExactCache: L11/code/caching_cost.py:46-47. Trục xuất dấu thời gian cũ nhất: L11/d:295-297
- temperature 0.0, bỏ qua trên 0: L11/code/caching_cost.py:58, L11/d:277-280
- monthly_budget 1000.0: L11/code/caching_cost.py:231
- spend_cap_multiplier 2.0, giới hạn là hợp đồng nhân nó: F27/code/main.py:20, 49
- kill_z_score 4.0, tạm dừng: F27/code/main.py:21, 57-58
- TTL Anthropic 5 phút, "ttl": "1h": L15/d:28, 108

## Submit a batch (annotated-code, 10 lines)
- requests.append với custom_id, method POST, url /v1/chat/completions, nội dung model và messages: L11/d:815-824
- client.files.create(file=open("batch_input.jsonl", "rb"), purpose="batch"): L11/d:830
- client.batches.create(input_file_id=batch_file.id, endpoint=..., completion_window="24h"): L11/d:831
- giảm 50%, các kết quả trong 24 giờ: L11/d:835

## Numbers that matter (concepts, 8)
- Ghi cache 1.25x ở 5 phút, 2x ở 1 giờ: L14/d:92
- Đọc cache $0.30/M so với $3.00/M, rẻ hơn mười lần: L14/d:33, 91
- Hòa vốn 0.675x và 0.205x: L15/d:49
- Tái sử dụng 3 lần trong TTL: L15/d:49
- Batch giảm 50% đầu vào và đầu ra, đảm bảo 24 giờ, thông thường 2 đến 6 giờ: B15/d:77-78
- Batch cộng cache khoảng 10%: B15/d:79
- Định tuyến tiết kiệm 40 đến 70%: L11/d:133
- Xếp chồng khoảng 5 đến 10% đường cơ sở: F27/d:106

## Budget guards in order (flow, 6 steps)
1. Giới hạn tốc độ 2 đến 3x đỉnh, 429 với Retry-After: F27/d:52
2. Giới hạn chi tiêu hằng ngày 1.5 đến 3x, siết và cảnh báo: F27/d:54
3. Công tắc ngắt z-score trên 4, tự tạm dừng, báo người trực: F27/d:56
4. 70% cảnh báo: L11/d:168, L11/code/caching_cost.py:260-261
5. 85% tiết lưu, chỉ các mô hình rẻ hơn: L11/d:169, L11/code/caching_cost.py:258
6. 95% dừng, chỉ các phản hồi được cache: L11/d:170, L11/code/caching_cost.py:256

## Troubleshooting (troubleshooting, 6 rows)
- Tỷ lệ trúng 7% do thời gian và ID yêu cầu trong prompt, chuyển văn bản động sau ranh giới: L14/d:21, 71, 81
- Các lần gọi song song cho N lần ghi, các lần gọi đến trước lần ghi đầu, gửi riêng yêu cầu 1: L14/d:56, 58
- cache_read_input_tokens giữ ở 0, các khóa trôi, kiểm tra trong CI: L15/d:101
- Dưới 1,024 token, 2,048 trên Haiku, không được cache: L15/d:171
- Trường user OpenAI và sắp xếp lại công cụ, tuần tự hóa các công cụ: L15/d:131, 169
- "cached exceeds input", cached là một tập con của input: TC/solution/stage2.rs:15, TC/solution/stage3.rs:4, TC/project.json:65

## Run the code (command-table, 5 rows)
- python main.py: L15/code/main.py:11
- --stage 1 --path <workspace>: TC/README.md:15, BP/README.md:13
- --all --solution --strict: BP/README.md:31, TC/README.md:40
- usage.py <file> --out usage-ledger.json: TC/README.md:30
- python3 cli.py samples/input.json --mode execute --output budget.json: BP/README.md:21, 33

## Project ledgers (concepts, 7)
- Các mức giá nano-dollar nguyên mỗi token, các đầu vào fixture: TC/README.md:37
- estimate: text.chars().count() trên chars_per_token, làm tròn lên, tỷ lệ 0 lỗi: TC/solution/stage1.rs:2-7
- cost: usage.input - usage.cached ở mức giá đầu vào cộng cached và đầu ra, checked_mul: TC/solution/stage3.rs:6-13
- reserve: spent + sum(holds) + amount > limit gây "budget exceeded": BP/solution/main.py:26-27
- settle: "actual cost exceeds reservation": BP/solution/main.py:39-40
- Các trạng thái completed, rejected, needs_reconciliation: BP/solution/cli.py:25, 40, 50, BP/API.md:7
- Lượt chạy mẫu 190 đơn vị so với 100, hai job đạt, 95 được quyết toán: BP/README.md:38

## Q&A (qa, 3)
- Cache prompt cùng các token, cache ngữ nghĩa cùng ý nghĩa: L15/d:186
- Ngưỡng 0.92 đến 0.95: L11/d:81. Các câu trả lời sai ở 0.85: L14/d:115
- Chi phí mỗi truy vấn được giải quyết, không phải $/M token: F27/d:113

## Tips (tips, 3)
- Đóng dấu user_id, task_id, route, tenant_id: F27/d:31-37
- Bốn lớp token prompt, công cụ, bộ nhớ, phản hồi: F27/d:41-48
- Cổng tỷ phần đọc trên 80%: L15/d:164
