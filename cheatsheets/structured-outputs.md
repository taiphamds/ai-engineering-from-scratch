---
id: structured-outputs
title: Structured Outputs and Constrained Decoding
code: SO
subtitle: Nhận JSON hợp lệ mỗi lần. Các schema, chế độ strict, mask logit, bộ xác thực, các lần thử lại và dự án bảo vệ đầu ra.
hue: 215
sources: phases/05-nlp-foundations-to-advanced/20-structured-outputs-constrained-decoding, phases/11-llm-engineering/03-structured-outputs, phases/13-tools-and-protocols/04-structured-output, projects/json-schema-output-guard
source_hash: 85ee821939cf37d5
---

## Output guard pipeline
type: architecture
from: projects/json-schema-output-guard/solution/main.ts, projects/json-schema-output-guard/README.md

```arch
node | gen | 1,1 | generate | feedback, attempt | model
node | parse | 2,1 | parseJSON | 100_000 byte cap | process
node | check | 2,2 | checkSchema | preflight, depth 32 | process
node | val | 3,1 | validate | Issue[] with paths | process
node | ok | 4,1 | accepted | value plus trace | client
node | rep | 3,2 | repair | maxAttempts budget | queue
node | out | 4,2 | exhausted | every attempt in trace | client
edge | gen | parse | raw string
edge | check | val | schema
edge | parse | val | value
edge | val | ok | no issues
edge | val | rep | issues
edge | rep | gen | Issue[]
edge | rep | out | budget spent
```

## One constrained decoding step
type: flow
from: phases/05-nlp-foundations-to-advanced/20-structured-outputs-constrained-decoding/docs/en.md, phases/05-nlp-foundations-to-advanced/20-structured-outputs-constrained-decoding/code/main.py

1. **Mô hình**: xuất một vector logit trên toàn bộ từ vựng (~100k token).
2. **FSM**: `fsm.valid_tokens(state, tokenizer)` liệt kê các token giữ một đường chấp nhận.
3. **Mask**: `mask_logits` đặt mọi logit khác thành `float("-inf")`.
4. **Lấy mẫu**: softmax đặt tất cả xác suất trên các token hợp lệ. Chọn một.
5. **Tiến lên**: `fsm.transition(state, tok)`. Dừng khi `fsm.is_accept(state)`.

## Run the output guard project
type: command-table
span: 2
from: projects/json-schema-output-guard/README.md, projects/json-schema-output-guard/stages/04-bounded-repair/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `python3 scripts/project_test.py json-schema-output-guard --init <ws>` | Tạo workspace của bạn một lần. Một bộ khởi đầu mới thất bại |
| `python3 scripts/project_test.py json-schema-output-guard --stage 1 --path <ws> --strict` | Chấm một giai đoạn, 1 đến 4 |
| `python3 scripts/project_test.py json-schema-output-guard --all --solution --strict` | Chấm lời giải tham chiếu |
| `node cli.ts --schema samples/schema.json --attempts samples/attempts.json --output guard.json --html guard.html` | Sửa chữa được ghi lại. Lần thử 1 thất bại tại `$/confidence` |

## Tasks in code
type: task-table
span: 2
from: phases/05-nlp-foundations-to-advanced/20-structured-outputs-constrained-decoding/docs/en.md, phases/11-llm-engineering/03-structured-outputs/docs/en.md, phases/13-tools-and-protocols/04-structured-output/code/main.py, projects/json-schema-output-guard/solution/main.ts

| Tác vụ | Mã |
|---|---|
| JSON cục bộ với một FSM | `generator = outlines.generate.json(model, Review)` |
| Pydantic cộng các lần thử lại, bất kỳ provider nào | `client = instructor.from_anthropic(Anthropic())` |
| Chế độ schema nhà cung cấp | `client.beta.chat.completions.parse(..., response_format=Product)` |
| Xác thực một dict | `validate_schema(data, schema)` trả về một danh sách lỗi |
| Phân tích, xác thực, thử lại | `extract_with_retry(text, schema, max_retries=3)` |
| Bộ xử lý ba nhánh | `process_model_output(raw, INVOICE_SCHEMA)` |
| Bảo vệ một chuỗi thô | `guard(raw, schema)` trả về `ok`, `value`, `issues` |
| Sửa chữa có giới hạn | `await repair(generate, schema, maxAttempts)` |

## Questions
type: qa
from: phases/05-nlp-foundations-to-advanced/20-structured-outputs-constrained-decoding/docs/en.md, phases/13-tools-and-protocols/04-structured-output/docs/en.md, projects/json-schema-output-guard/README.md, projects/json-schema-output-guard/stages/04-bounded-repair/docs/en.md

- **Một lần từ chối có nên kích hoạt thử lại không?** Không. Ghi log nó và trả về một từ chối có kiểu.
- **Giải mã có ràng buộc có chậm hơn không?** Thường nhanh hơn. Các token bị buộc bỏ qua sinh.
- **Nó có cần một mô hình lớn không?** Không. Một mô hình 3B với ngữ pháp đánh bại một mô hình 70B với các prompt.
- **Chấp nhận có chứng minh câu trả lời không?** Không. Nó không thiết lập tính đúng đắn thực tế.
- **Tại sao gọi checkSchema trước?** Một schema bị hỏng khi đó không thể tiêu ngân sách provider.

## Tips
type: tips
from: phases/05-nlp-foundations-to-advanced/20-structured-outputs-constrained-decoding/docs/en.md, phases/11-llm-engineering/03-structured-outputs/docs/en.md, projects/json-schema-output-guard/README.md, projects/json-schema-output-guard/stages/04-bounded-repair/docs/en.md

- Mô hình cục bộ, schema phẳng: Outlines. Schema đệ quy: XGrammar hoặc llguidance.
- Máy chủ tự host: vLLM `guided_json`, `guided_regex`, `guided_choice`.
- Sử dụng tool use khi mô hình phải chọn một trong nhiều schema.
- Gửi `Issue[]` có cấu trúc trở lại mô hình, không phải văn bản tự do.
- Giữ mọi lần thử trong trace. Một thành công muộn không che giấu các thất bại trước.
- Guard từ chối `$ref`, format và các combinator.
- Trong các lệnh dự án, `<ws>` là `learning-artifacts/json-schema-output-guard`.

## Pydantic schema with Instructor
type: annotated-code
lang: python
from: phases/05-nlp-foundations-to-advanced/20-structured-outputs-constrained-decoding/docs/en.md

```python
class Invoice(BaseModel):
    vendor: str
    total_usd: float = Field(ge=0)       # numeric bound
    line_items: list[str]

client = instructor.from_anthropic(Anthropic())
invoice = client.messages.create(
    model="claude-opus-4-7",
    max_tokens=1024,
    response_model=Invoice,              # retries on validation failure
    messages=[{"role": "user", "content": "<text>"}],
)
```

## Bounded repair in TypeScript
type: annotated-code
lang: typescript
from: projects/json-schema-output-guard/solution/main.ts

```typescript
const schema: Schema = {
  type: "object",
  properties: {
    answer: { type: "string", minLength: 1 },
    confidence: { type: "number", minimum: 0, maximum: 1 },
  },
  required: ["answer", "confidence"],
  additionalProperties: false,         // unknown property is an issue
};
await repair(async (_, i) => outputs[i - 1], schema)  // status and trace
```

## Control levels
type: concepts
from: phases/11-llm-engineering/03-structured-outputs/docs/en.md, phases/05-nlp-foundations-to-advanced/20-structured-outputs-constrained-decoding/docs/en.md, phases/13-tools-and-protocols/04-structured-output/docs/en.md

- **Dựa trên prompt**: "Phản hồi bằng JSON hợp lệ". Khoảng 90% hợp lệ. Không áp đặt.
- **Chế độ JSON**: cú pháp JSON hợp lệ. Không đảm bảo schema.
- **Chế độ schema**: đầu ra khớp JSON Schema. Native trong mọi provider lớn.
- **Giải mã có ràng buộc**: mask các token không hợp lệ. Hợp lệ 100% theo cách xây dựng.
- **Instructor**: không chạm các logit. Nó phân tích, xác thực và thử lại.
- **Outlines**: biên dịch schema hoặc regex thành một FSM. Đệ quy cần làm phẳng.
- **XGrammar, llguidance**: các engine CFG. Chúng xử lý các schema đệ quy.
- **Chế độ strict**: tất cả các thuộc tính trong `required`, `additionalProperties: false`, không `$ref`.

## Defaults and numbers
type: defaults
from: phases/11-llm-engineering/03-structured-outputs/docs/en.md, phases/05-nlp-foundations-to-advanced/20-structured-outputs-constrained-decoding/docs/en.md, phases/13-tools-and-protocols/04-structured-output/docs/en.md, projects/json-schema-output-guard/solution/main.ts, projects/json-schema-output-guard/solution/cli.ts

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `max_retries` | 3 | Trong `extract_with_retry` |
| Các lần thử lại Instructor | 3 | Khi xác thực thất bại |
| Giới hạn thử lại | 3x | Nhiều lần thử lại hơn chỉ ra một schema không hợp lệ |
| `maxAttempts` | 3 | Ngân sách phải là 1..10 |
| Giới hạn độ sâu | 32 | `checkSchema` và `validate` |
| Giới hạn kích thước đầu ra | 100_000 | Byte, được kiểm tra trước `JSON.parse` |
| Mã thoát CLI | 2 | Kết quả bị từ chối hoặc cạn |
| JSON chỉ prompt | 85 đến 95 phần trăm | Tỷ lệ thành công trên các mô hình hàng đầu |

## Troubleshooting
type: troubleshooting
from: phases/05-nlp-foundations-to-advanced/20-structured-outputs-constrained-decoding/docs/en.md, phases/11-llm-engineering/03-structured-outputs/docs/en.md, phases/13-tools-and-protocols/04-structured-output/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| JSON hợp lệ, câu trả lời sai | `answer` trước `reasoning` | Đặt các trường suy luận trước |
| Mô hình bịa một ngày | Ngữ pháp quá nghiêm ngặt | Cho phép `null` hoặc một sentinel |
| Enum 10,000 lựa chọn hết thời gian chờ | Enum khổng lồ | Truy xuất top-k, ràng buộc vào chúng |
| Đầu ra cây thất bại trong Outlines | FSM làm phẳng đệ quy | Sử dụng XGrammar hoặc llguidance |
| JSON hợp lệ, shape sai | Chế độ JSON không có schema | Luôn gửi một schema đầy đủ |
| API trả về 400 | Quy tắc chế độ strict bị phá | Sửa `required`, các phần bổ sung, `$ref` |
| Đúng kiểu, giá trị bịa | Giá trị ảo giác | Schema không thể phát hiện nó. Kiểm tra các giá trị |
| Trường tùy chọn bị bỏ đi | Trường không bắt buộc | Làm nó bắt buộc, cho phép `null` |

## Abbreviations
type: glossary
from: phases/05-nlp-foundations-to-advanced/20-structured-outputs-constrained-decoding/docs/en.md, phases/13-tools-and-protocols/04-structured-output/docs/en.md, projects/json-schema-output-guard/solution/main.ts

- **FSM**: máy trạng thái hữu hạn. Tra cứu token tiếp theo hợp lệ $O(1)$.
- **CFG**: ngữ pháp phi ngữ cảnh. Xử lý đệ quy.
- **Bộ xử lý logit**: `(logits, state) -> masked_logits`.
- **Giải mã có hướng dẫn**: cùng ý tưởng bên trong một máy chủ suy luận.
- **Từ chối**: một kết quả có kiểu khi đầu vào không thể khớp schema.
- **Lỗi phân tích**: đầu ra không phải JSON. Không thể dưới chế độ strict.
- **Vi phạm schema**: đầu ra phân tích được nhưng phá schema.
- **Issue**: `{ path: string; message: string }` trong dự án guard.
