---
id: tool-calling
title: Tool Calling and Structured Outputs
code: TC
subtitle: Khai báo các công cụ, đọc các lần gọi, trả về các kết quả, chạy các lần gọi song song, stream các đối số, và buộc JSON xác thực được.
hue: 30
sources: phases/11-llm-engineering/03-structured-outputs, phases/11-llm-engineering/09-function-calling, phases/13-tools-and-protocols/01-the-tool-interface, phases/13-tools-and-protocols/02-function-calling-deep-dive, phases/13-tools-and-protocols/03-parallel-and-streaming-tool-calls, phases/13-tools-and-protocols/04-structured-output, phases/13-tools-and-protocols/05-tool-schema-design, phases/19-capstone-projects/21-tool-registry-schema-validation, phases/19-capstone-projects/23-function-call-dispatcher
source_hash: ba9bf49229d13a30
---

## Function call tasks
type: task-table
from: phases/11-llm-engineering/09-function-calling/docs/en.md

| Tác vụ | Mã |
|---|---|
| Khai báo một công cụ, OpenAI | `{"type": "function", "function": {...}}` |
| Khai báo một công cụ, Anthropic | `{"name": ..., "input_schema": {...}}` |
| Để mô hình quyết định | `tool_choice="auto"` |
| Yêu cầu một lần gọi công cụ | `tool_choice="required"` |
| Buộc một công cụ | `tool_choice={"type":"function", ...}` |
| Đọc các lần gọi OpenAI | `message.tool_calls` |
| Tìm một lần gọi Anthropic | `b.type == "tool_use"` |
| Trả về một kết quả Anthropic | `{"type": "tool_result", "tool_use_id": ...}` |

## Structured output tasks
type: task-table
from: phases/11-llm-engineering/03-structured-outputs/docs/en.md, phases/13-tools-and-protocols/04-structured-output/docs/en.md

| Tác vụ | Mã |
|---|---|
| JSON hợp lệ, không schema | `{ type: "json_object" }` |
| JSON khớp một schema | `{type: "json_schema", strict: true}` |
| Phân tích thành một mô hình Pydantic | `response_format=Product` |
| Đọc kết quả có kiểu | `message.parsed` |
| Thử lại khi có các lỗi xác thực | `instructor.from_openai(OpenAI())` |

## The tool loop
type: architecture
from: phases/13-tools-and-protocols/01-the-tool-interface/docs/en.md, phases/11-llm-engineering/09-function-calling/docs/en.md

```arch
node | user | 1,1 | User | message
node | host | 2,1 | Host | registry, loop bound
node | model | 3,1 | Model | text, call or refuse
node | result | 1,2 | Tool result | tool message, same id
node | exec | 2,2 | Executor | your code runs it
node | valid | 3,2 | Validator | JSON Schema 2020-12
edge | user | host | message
edge | host | model | tools
edge | model | valid | tool call
edge | valid | exec | valid args
edge | exec | result | result
edge | result | host | observe
```

## One tool call
type: flow
from: phases/13-tools-and-protocols/01-the-tool-interface/docs/en.md, phases/13-tools-and-protocols/01-the-tool-interface/code/main.py, phases/11-llm-engineering/09-function-calling/docs/en.md

1. **Host**: khai báo tên, mô tả và schema đầu vào.
2. **Mô hình**: trả lời, gọi các công cụ, hoặc từ chối.
3. **Mô hình**: mỗi lần gọi có `id`, `name`, `arguments`.
4. **Host**: xác thực các đối số đối chiếu với schema.
5. **Bộ thực thi**: chạy mã, trả về một kết quả có thể tuần tự hóa.
6. **Host**: nối thêm một thông điệp `tool` với cùng id.
7. **Host**: lặp lại cho đến không có lần gọi hoặc `MAX_TURNS`.

## OpenAI round trip
type: annotated-code
lang: python
from: phases/11-llm-engineering/09-function-calling/docs/en.md

```python
response = client.chat.completions.create(
    model="gpt-4o", messages=messages,
    tools=tools, tool_choice="auto",           # model picks tool or text
)
tool_call = response.choices[0].message.tool_calls[0]
args = json.loads(tool_call.function.arguments)  # arguments are a string
result = get_weather(**args)                   # your code executes
messages += [
    response.choices[0].message,               # keep the assistant turn
    {"role": "tool", "tool_call_id": tool_call.id,  # same id as the call
     "content": json.dumps(result)},
]
final = client.chat.completions.create(model="gpt-4o", messages=messages)
```

## Validate, then repair or refuse
type: annotated-code
lang: python
from: phases/13-tools-and-protocols/04-structured-output/code/main.py, phases/13-tools-and-protocols/04-structured-output/docs/en.md

```python
def process_model_output(raw: str, schema: dict) -> ParsedResult:
    if raw.startswith("__REFUSAL__"):            # model declined: no retry
        return ParsedResult("refusal", raw.removeprefix("__REFUSAL__").strip(), [])
    try:
        parsed = json.loads(raw)
    except json.JSONDecodeError as e:            # failure 1: not JSON
        return ParsedResult("parse_error", None, [ValidationError("$", str(e))])
    errs = validate(schema, parsed)              # list of path and message
    if errs:
        return ParsedResult("violation", parsed, errs)  # inject errs, retry
    return ParsedResult("ok", parsed, [])
```

## Shapes by provider
type: concepts
from: phases/13-tools-and-protocols/02-function-calling-deep-dive/docs/en.md

- **Trường schema**: `parameters`, `input_schema`, Gemini `parameters`.
- **Lần gọi**: `tool_calls[]`, một khối `tool_use`, một phần `functionCall`.
- **Các đối số**: OpenAI gửi một chuỗi. Các bên khác gửi một đối tượng.
- **Liên kết kết quả**: `tool_call_id`, `tool_use_id`, id `functionResponse`.
- **Cấm các công cụ**: `tool_choice: "none"`, `{type: "none"}`, `mode: "NONE"`.
- **Strict**: `strict: true`, luôn bật, `responseSchema`.

## Parallel and streaming calls
type: concepts
from: phases/13-tools-and-protocols/03-parallel-and-streaming-tool-calls/docs/en.md, phases/13-tools-and-protocols/03-parallel-and-streaming-tool-calls/code/main.py

- **Bật**: `parallel_tool_calls: true` là mặc định OpenAI.
- **Tuần tự**: Tắt nó khi các lần gọi phụ thuộc nhau.
- **Tương ứng**: Mỗi kết quả mang id lần gọi của nó. Thứ tự tự do.
- **Luồng OpenAI**: Nối các chunk theo `index` cho đến `finish_reason = "tool_calls"`.
- **Luồng Anthropic**: các chunk `input_json_delta` cho đến `content_block_stop`.
- **Phân tích muộn**: JSON một phần gây lỗi. Phân tích tại tín hiệu kết thúc.
- **Độ trễ**: 400, 600, 800 ms: 1800 ms tuần tự, 800 ms song song.

## Schema design rules
type: concepts
from: phases/13-tools-and-protocols/05-tool-schema-design/docs/en.md, phases/13-tools-and-protocols/04-structured-output/docs/en.md

- **Tên**: `snake_case`, động từ rồi danh từ: `get_weather`. Không có đối số trong tên.
- **Mô tả**: "Sử dụng khi {condition}. Không sử dụng cho {close-but-wrong-cases}."
- **Các enum**: Đặt mọi tập đóng trong một `enum`.
- **Các công cụ nguyên tử**: Tách một công cụ khi `action` có hơn ba giá trị.
- **Chế độ strict**: Mọi thuộc tính trong `required`, `additionalProperties: false`, không `$ref`.

## Limits and defaults
type: defaults
from: phases/13-tools-and-protocols/02-function-calling-deep-dive/docs/en.md, phases/13-tools-and-protocols/05-tool-schema-design/docs/en.md, phases/13-tools-and-protocols/01-the-tool-interface/code/main.py, phases/13-tools-and-protocols/04-structured-output/docs/en.md, phases/19-capstone-projects/21-tool-registry-schema-validation/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Các công cụ OpenAI mỗi yêu cầu | 128 | Giới hạn cứng |
| Các công cụ Anthropic mỗi yêu cầu | 64 | Giới hạn cứng |
| Độ sâu schema OpenAI | 5 | Chế độ strict |
| Chuỗi đối số OpenAI | 8192 byte | Kích thước tối đa |
| Độ dài mô tả | 1024 ký tự | Văn bản dài hơn bị cắt ngắn |
| `MAX_TURNS` | 5 | Giới hạn vòng lặp bài học |
| Các lần thử lại sửa chữa | 3x | Nhiều hơn nghĩa là một schema không hợp lệ |
| `timeout_ms` | 30_000 | Mỗi bản ghi công cụ |

## Troubleshooting
type: troubleshooting
from: phases/13-tools-and-protocols/03-parallel-and-streaming-tool-calls/docs/en.md, phases/13-tools-and-protocols/04-structured-output/docs/en.md, phases/13-tools-and-protocols/05-tool-schema-design/docs/en.md, phases/13-tools-and-protocols/02-function-calling-deep-dive/docs/en.md, phases/11-llm-engineering/03-structured-outputs/docs/en.md, phases/19-capstone-projects/23-function-call-dispatcher/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `json.loads` gây lỗi giữa luồng | Các đối số là JSON một phần | Phân tích sau tín hiệu kết thúc lần gọi |
| 400 tại thời điểm yêu cầu, chế độ strict | Quy tắc schema strict bị phá | Tất cả trong `required`, không `$ref` |
| Chọn sai công cụ | Hai mô tả chồng lấp | Thêm một dòng "Không sử dụng cho" |
| Giá trị ngoài `enum` | Đầu ra dựa trên prompt | Sử dụng giải mã có ràng buộc |
| `refusal` trong phản hồi | Đầu vào không khớp schema | Xử lý nó như một kết quả có kiểu |
| Các trường bổ sung trong `input` | Schema Anthropic mang tính tư vấn | Xác thực trên máy chủ |
| Các lỗi schema được thử lại | Các lỗi tất định | Sửa các đối số, không thử lại |
| Các kết quả trên lần gọi sai | Khớp theo tên, không id | Trả về mỗi kết quả với id của nó |

## Questions and answers
type: qa
from: phases/11-llm-engineering/09-function-calling/docs/en.md, phases/13-tools-and-protocols/01-the-tool-interface/docs/en.md, phases/13-tools-and-protocols/04-structured-output/docs/en.md, phases/11-llm-engineering/03-structured-outputs/docs/en.md

- **Đầu ra có cấu trúc hay lần gọi?** Đầu ra là dữ liệu cuối cùng. Một lần gọi yêu cầu hành động.
- **Tại sao không prompt cho JSON?** Nó thất bại 5 đến 15 phần trăm số lần.
- **Tại sao một id lần gọi?** Các kết quả song song trả về không đúng thứ tự.
- **Một schema có thể phát hiện một giá trị sai không?** Không. Kiểu đúng, giá trị bịa.

## Tips
type: tips
from: phases/11-llm-engineering/09-function-calling/docs/en.md, phases/13-tools-and-protocols/05-tool-schema-design/docs/en.md, phases/11-llm-engineering/03-structured-outputs/docs/en.md, phases/19-capstone-projects/21-tool-registry-schema-validation/docs/en.md

- Trả về các lỗi như các kết quả: `{"error": true, "code": "CITY_NOT_FOUND"}`.
- Viết các lỗi cho mô hình: "'city' là bắt buộc."
- Báo cáo các lỗi như các đường dẫn JSON pointer: `/user/email`.
- Làm các trường chính bắt buộc. Mô hình ghi `null`.
- Chỉ cung cấp các hàm người dùng cần.
