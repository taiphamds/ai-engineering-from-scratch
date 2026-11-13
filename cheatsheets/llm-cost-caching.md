---
id: llm-cost-caching
title: LLM Cost, Caching and Batch APIs
code: LC
subtitle: Tính giá từng lần gọi, cache các tiền tố và ý nghĩa, batch công việc ngoại tuyến và giới hạn chi tiêu. Python và Rust từ các bài học.
hue: 40
sources: phases/11-llm-engineering/11-caching-cost, phases/11-llm-engineering/15-prompt-caching, phases/17-infrastructure-and-production/14-prompt-semantic-caching, phases/17-infrastructure-and-production/15-batch-apis, phases/17-infrastructure-and-production/27-finops-llms, projects/token-counter-and-cost-meter, projects/agent-budget-planner
source_hash: 379e5b3c4af278f4
---

## Tasks
type: task-table
span: 2
from: phases/11-llm-engineering/11-caching-cost/docs/en.md, phases/11-llm-engineering/11-caching-cost/code/caching_cost.py, phases/11-llm-engineering/15-prompt-caching/docs/en.md

| Tác vụ | Mã |
|---|---|
| Tính giá một lần gọi | `calculate_cost(model, input_tokens, output_tokens, cached_input_tokens=0)` |
| Đánh dấu một block có thể cache | `"cache_control": {"type": "ephemeral"}` |
| Giữ block trong một giờ | `"cache_control": {"type": "ephemeral", "ttl": "1h"}` |
| Đọc các lần trúng cache Anthropic | `response.usage.cache_read_input_tokens` |
| Đọc các lần trúng cache OpenAI | `resp.usage.prompt_tokens_details.cached_tokens` |
| Tạo một cache Gemini | `client.caches.create(model=<model>, config=...)` |
| Dùng cache Gemini | `config=types.GenerateContentConfig(cached_content=cache.name)` |
| Định tuyến một truy vấn đến mô hình rẻ nhất | `route_model(query, tier="pro")` |

## Cache the stable prefix
type: annotated-code
lang: python
from: phases/11-llm-engineering/15-prompt-caching/docs/en.md, phases/11-llm-engineering/11-caching-cost/docs/en.md

```python
SYSTEM = [{
    "type": "text",
    "text": RUBRIC,  # stable text first
    "cache_control": {"type": "ephemeral"},  # 5 min TTL
}]
response = client.messages.create(
    model="<model>", max_tokens=1024,
    system=SYSTEM,
    messages=[{"role": "user", "content": code}],  # variable text last
)
response.usage.cache_creation_input_tokens  # paid at 1.25x
response.usage.cache_read_input_tokens  # paid at 0.1x
```

## Numbers that matter
type: concepts
from: phases/11-llm-engineering/15-prompt-caching/docs/en.md, phases/17-infrastructure-and-production/14-prompt-semantic-caching/docs/en.md, phases/17-infrastructure-and-production/15-batch-apis/docs/en.md, phases/17-infrastructure-and-production/27-finops-llms/docs/en.md, phases/11-llm-engineering/11-caching-cost/docs/en.md

- **Ghi cache**: 1.25x giá cơ sở cho TTL 5 phút. 2x giá cơ sở cho TTL 1 giờ.
- **Đọc cache**: $0.30/M so với $3.00/M mới. Rẻ hơn mười lần.
- **Hòa vốn**: 1 lần ghi và 1 lần đọc là 0.675x. 1 lần ghi và 10 lần đọc là 0.205x.
- **Quy tắc tái sử dụng**: cache một block mà bạn đọc 3 lần trở lên trong TTL.
- **Batch**: giảm 50% đầu vào và đầu ra. Đảm bảo 24 giờ, thông thường 2 đến 6 giờ.
- **Batch cộng cache**: khoảng 10% hóa đơn đồng bộ không cache.
- **Định tuyến mô hình**: tiết kiệm 40 đến 70% chi phí mô hình.
- **Mọi đòn bẩy xếp chồng**: khoảng 5 đến 10% đường cơ sở ngây thơ.

## Budget guards in order
type: flow
from: phases/17-infrastructure-and-production/27-finops-llms/docs/en.md, phases/11-llm-engineering/11-caching-cost/docs/en.md, phases/11-llm-engineering/11-caching-cost/code/caching_cost.py

1. **Giới hạn tốc độ**: theo tenant ở 2 đến 3x đỉnh dự kiến. Trả về 429 với `Retry-After`.
2. **Giới hạn chi tiêu hằng ngày**: 1.5 đến 3x trần hợp đồng. Siết tốc độ và cảnh báo.
3. **Công tắc ngắt**: z-score chi tiêu trên 4 so với đường cơ sở tenant. Tự tạm dừng và báo người trực.
4. **70% ngân sách**: `CostTracker` thêm một cảnh báo.
5. **85% ngân sách**: tiết lưu. Chỉ định tuyến đến các mô hình rẻ hơn.
6. **95% ngân sách**: dừng. Chỉ phục vụ các phản hồi được cache.

## Two cache layers
type: architecture
from: phases/17-infrastructure-and-production/14-prompt-semantic-caching/docs/en.md, phases/11-llm-engineering/11-caching-cost/docs/en.md

```arch
node | query | 1,1 | User query | | client
node | l1 | 2,1 | L1 semantic cache | embed, cosine 0.95+ | store
node | l2 | 3,1 | L2 prefix cache | provider KV reuse | store
node | llm | 4,1 | Model | full price on a miss | model
node | hit | 2,2 | Cached response | no LLM call |
node | track | 4,2 | Cost tracker | tokens, cost, user_id | process
edge | query | l1 | embed
edge | l1 | hit | hit
edge | l1 | l2 | miss
edge | l2 | llm | prefix
edge | llm | track | usage
```

## Provider prompt caching
type: comparison
from: phases/11-llm-engineering/15-prompt-caching/docs/en.md

| Yếu tố | Anthropic | OpenAI | Gemini |
|---|---|---|---|
| Kiểu API | các dấu `cache_control` | Tiền tố tự động | API `CachedContent` |
| Giá trúng | Giảm 90% đầu vào | Giảm 50% đầu vào | Khoảng 25% thông thường |
| Chi phí ghi | Phụ phí 25% | Không có | Lưu trữ mỗi token·giờ |
| TTL mặc định | 5 phút, tùy chọn 1 giờ | Tối đa 1 giờ | Do người dùng đặt, 1 giờ |
| Tiền tố tối thiểu | 1,024 token, 2,048 Haiku | 1,024 token | 4,096 Flash, 32,768 Pro |
| Dùng khi | Prompt ổn định 10k+, nhiều lượt | Serverless, không hạ tầng tùy chỉnh | Tái sử dụng corpus nhiều ngày |

## Defaults in the code
type: defaults
from: phases/11-llm-engineering/11-caching-cost/code/caching_cost.py, phases/17-infrastructure-and-production/27-finops-llms/code/main.py, phases/11-llm-engineering/15-prompt-caching/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `similarity_threshold` | 0.85 | `SemanticCache`. Bản minh họa dùng 0.75 |
| `ttl_seconds` | 3600 | Các cache chính xác và ngữ nghĩa |
| `max_size` | 1000 | `ExactCache`. Trục xuất mục cũ nhất |
| `temperature` | 0.0 | Trên 0 cache chính xác bỏ qua |
| `monthly_budget` | 1000.0 | Cơ sở cảnh báo `CostTracker` |
| `spend_cap_multiplier` | 2.0 | Giới hạn là hợp đồng nhân mức này |
| `kill_z_score` | 4.0 | Tạm dừng tenant trên mức đó |
| TTL Anthropic | 5 phút | `"ttl": "1h"` cho một giờ |

## Submit a batch
type: annotated-code
lang: python
from: phases/11-llm-engineering/11-caching-cost/docs/en.md

```python
requests.append({
    "custom_id": f"request-{i}",  # match results to inputs
    "method": "POST", "url": "/v1/chat/completions",
    "body": {"model": "<model>", "messages": [{"role": "user", "content": query}]},
})
batch_file = client.files.create(file=open("batch_input.jsonl", "rb"), purpose="batch")
batch = client.batches.create(
    input_file_id=batch_file.id,
    endpoint="/v1/chat/completions",
    completion_window="24h",  # 50% off, results in 24 hours
)
```

## Troubleshooting
type: troubleshooting
from: phases/17-infrastructure-and-production/14-prompt-semantic-caching/docs/en.md, phases/11-llm-engineering/15-prompt-caching/docs/en.md, phases/11-llm-engineering/11-caching-cost/docs/en.md, projects/token-counter-and-cost-meter/solution

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Tỷ lệ trúng gần 7% | Thời gian hoặc ID yêu cầu trong tiền tố | Đặt văn bản động sau ranh giới |
| Các lần gọi song song: N lần ghi | Các lần gọi đến trước lần ghi đầu | Gửi riêng yêu cầu 1, rồi phần còn lại |
| `cache_read_input_tokens` giữ ở 0 | Các khóa cache trôi | Kiểm tra cả hai trường usage trong CI |
| Block không được cache | Dưới 1,024 token (2,048 Haiku) | Làm block được cache lớn hơn |
| Các lần trúng OpenAI dừng khi triển khai | Sắp xếp lại công cụ hoặc trường `user` mới | Tuần tự hóa các công cụ theo một thứ tự ổn định |
| `cached exceeds input` | Cached được tính là các token bổ sung | Cached là một tập con của input |

## Run the code
type: command-table
span: 2
from: phases/11-llm-engineering/15-prompt-caching/code/main.py, projects/token-counter-and-cost-meter/README.md, projects/agent-budget-planner/README.md, projects/agent-budget-planner/solution/cli.py

| Lệnh | Chức năng |
|---|---|
| `python main.py` | Chạy bộ mô phỏng bài học trong `code/` |
| `python3 scripts/project_test.py <project> --stage 1 --path <workspace>` | Chấm điểm một giai đoạn |
| `python3 scripts/project_test.py <project> --all --solution --strict` | Chấm điểm lời giải tham chiếu |
| `python3 <workspace>/usage.py <usage-file> --out usage-ledger.json` | Phát lại usage đã ghi vào một sổ |
| `python3 cli.py samples/input.json --mode execute --output budget.json` | Chạy các job lập kế hoạch ngân sách |

## Project ledgers
type: concepts
span: 2
from: projects/token-counter-and-cost-meter/solution, projects/token-counter-and-cost-meter/README.md, projects/agent-budget-planner/solution/main.py, projects/agent-budget-planner/solution/cli.py, projects/agent-budget-planner/README.md

- **Các mức giá**: nano-dollar nguyên mỗi token. Các đầu vào fixture, không phải giá nhà cung cấp.
- **estimate**: `text.chars().count()` trên `chars_per_token`, làm tròn lên. Tỷ lệ 0 là một lỗi.
- **cost**: `usage.input - usage.cached` ở mức giá đầu vào, cộng cached và đầu ra. Mỗi phần dùng `checked_mul`.
- **reserve**: `spent + sum(holds) + amount > limit` gây `budget exceeded`.
- **settle**: thực tế trên khoản giữ gây `actual cost exceeds reservation`.
- **Các trạng thái**: `completed`, `rejected`, `needs_reconciliation`.
- **Lượt chạy mẫu**: 190 đơn vị so với một giới hạn 100 đơn vị. Hai job đạt. 95 đơn vị được quyết toán.

## Q&A
type: qa
from: phases/11-llm-engineering/15-prompt-caching/docs/en.md, phases/11-llm-engineering/11-caching-cost/docs/en.md, phases/17-infrastructure-and-production/14-prompt-semantic-caching/docs/en.md, phases/17-infrastructure-and-production/15-batch-apis/docs/en.md, phases/17-infrastructure-and-production/27-finops-llms/docs/en.md

- **Cache prompt hay ngữ nghĩa?** Prompt: cùng các token. Ngữ nghĩa: cùng ý nghĩa.
- **Ngưỡng ngữ nghĩa nào?** 0.92 đến 0.95. Ở 0.85 các câu trả lời sai xuất hiện.
- **Thước đo đơn vị nào?** Chi phí mỗi truy vấn được giải quyết, không phải $/M token.

## Tips
type: tips
from: phases/17-infrastructure-and-production/27-finops-llms/docs/en.md, phases/11-llm-engineering/15-prompt-caching/docs/en.md

- Đóng dấu `user_id`, `task_id`, `route` và `tenant_id` trên mọi lần gọi.
- Chia các token: prompt, công cụ, bộ nhớ, phản hồi.
- Kiểm soát triển khai bằng tỷ phần đọc trên 80%.
