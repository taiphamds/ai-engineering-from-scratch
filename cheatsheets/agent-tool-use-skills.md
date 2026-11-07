---
id: agent-tool-use-skills
title: Agent Tool Use and Skill Libraries
code: AT
subtitle: Định nghĩa, xác thực, điều phối và bảo mật lời gọi công cụ. Lưu skill dưới dạng mã, truy xuất, kết hợp và tinh chỉnh chúng.
hue: 160
sources: phases/14-agent-engineering/06-tool-use-and-function-calling, phases/14-agent-engineering/10-skill-libraries-voyager, phases/11-llm-engineering/09-function-calling
source_hash: 38005f151c51ea9a
---

## The function calling loop
type: architecture
from: phases/11-llm-engineering/09-function-calling/docs/en.md

```arch
node | user | 1,1 | User | sends a message | client
node | app | 2,1 | Application | executes tools | process
node | model | 3,1 | Model | decides the call | model
node | tool | 2,2 | Tool | get_weather("Tokyo") | process
node | reg | 3,2 | Tool definitions | JSON Schema | store
edge | user | app | message
edge | app | model | messages + tool definitions
edge | model | app | tool_call
edge | app | tool | execute
edge | tool | app | result
edge | reg | model | schemas
```

## Tool schema
type: annotated-code
lang: json
from: phases/11-llm-engineering/09-function-calling/docs/en.md

```json
{"type": "function", "function": {
  "name": "get_weather",
  "description": "Get current weather for a city.",  # a prompt for tool selection
  "parameters": {"type": "object",  # Anthropic: input_schema
    "properties": {"city": {"type": "string"},
      "units": {"enum": ["celsius", "fahrenheit"]}},
    "required": ["city"]}}}  # missing field: error observation
```

## Providers side by side
type: comparison
span: 2
from: phases/11-llm-engineering/09-function-calling/docs/en.md, phases/14-agent-engineering/06-tool-use-and-function-calling/docs/en.md

| Yếu tố | OpenAI | Anthropic | Google |
|---|---|---|---|
| Tham số công cụ | `tools` | `tools` | `function_declarations` |
| Định dạng lời gọi | `tool_calls[].function` | `content[].type="tool_use"` | `functionCall` |
| Trường schema | `function.parameters` | `input_schema` | JSON Schema |
| Lời gọi bắt buộc | `tool_choice="required"` | `tool_choice={"type":"any"}` | `function_calling_config` |
| Kết quả được gửi lại dưới dạng | `{"role": "tool", "tool_call_id": ...}` | `type: "tool_result"` trong thông điệp người dùng | Không có trong bảng bài học |

## Tasks in code
type: task-table
from: phases/14-agent-engineering/06-tool-use-and-function-calling/code/main.py, phases/14-agent-engineering/10-skill-libraries-voyager/code/main.py, phases/11-llm-engineering/09-function-calling/code/function_calling.py, phases/14-agent-engineering/06-tool-use-and-function-calling/docs/en.md, phases/14-agent-engineering/10-skill-libraries-voyager/docs/en.md

| Tác vụ | Mã |
|---|---|
| Đăng ký công cụ | `reg.register(ToolDef(...))` |
| Hiển thị catalog cho mô hình | `reg.catalog()` |
| Chạy các lời gọi của một lượt | `reg.dispatch_many(calls)` |
| Kiểm tra đối số theo schema | `validate(args, schema)` |
| Chạy vòng lặp có giới hạn | `run_function_calling_loop(user_message, max_iterations=5)` |
| Tìm skill cho tác vụ | `lib.search("I need a pickaxe")` |
| Chạy skill với các dependency | `lib.execute("craft_iron_pickaxe")` |
| Chạy demo | `python3 code/main.py` |

## Registry with structured errors
type: annotated-code
lang: python
from: phases/14-agent-engineering/06-tool-use-and-function-calling/code/main.py

```python
reg = ToolRegistry()
reg.register(ToolDef(name="classify", description="<when to use>",
    input_schema={"type": "object", "required": ["status"],
        "properties": {"status": {"type": "string",
            "enum": ["open", "closed", "pending"]}}},
    executor=classify))   # timeout_s defaults to 5.0
calls = [ToolCall("u02", "multiply", {"a": "4", "b": 5}),  # "4" coerces
         ToolCall("u03", "classify", {"status": "in_progress"})]  # not in enum
for result in reg.dispatch_many(calls):
    result.ok, result.content  # errors are strings, never raised
```

## Skill library loop
type: annotated-code
lang: python
from: phases/14-agent-engineering/10-skill-libraries-voyager/code/main.py

```python
lib = SkillLibrary()
lib.register(Skill(name="craft_iron_pickaxe", description="<what it does>",
    code="mine_ore(); place_table(); craft('iron_pickaxe')",
    fn=_craft_iron_pick_v1, tags=("craft", "tool"),
    depends_on=("mine_ore", "place_crafting_table")))  # v1
lib.search("I need a pickaxe")           # token overlap, top_k=3
ctx = lib.execute("craft_iron_pickaxe")  # deps first, topo_order
ctx["failed"]                            # True: need 2 stick, have 0
lib.register(Skill(..., fn=_craft_iron_pick_v2))  # same name: v2
```

## Voyager refinement loop
type: flow
from: phases/14-agent-engineering/10-skill-libraries-voyager/docs/en.md

1. **Chương trình học**: đề xuất tác vụ nhỉnh hơn khả năng hiện tại.
2. **Thư viện**: trả về top-k skill theo độ tương đồng truy vấn-mô tả.
3. **Agent**: viết hoặc kết hợp skill dưới dạng mã thực thi được.
4. **Môi trường**: chạy skill và trả về `success`, `error` hoặc `self-verification failure`.
5. **Agent**: viết lại skill với tín hiệu làm ngữ cảnh.
6. **Thư viện**: lưu phiên bản mới. Vòng lặp dừng khi thành công hoặc đạt số vòng tối đa.

## Validation failures and fixes
type: troubleshooting
from: phases/14-agent-engineering/06-tool-use-and-function-calling/code/main.py, phases/14-agent-engineering/06-tool-use-and-function-calling/docs/en.md, phases/14-agent-engineering/10-skill-libraries-voyager/docs/en.md, phases/11-llm-engineering/09-function-calling/docs/en.md

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| `error: unknown tool 'subtract'` | Mô hình gọi công cụ không tồn tại | Trả về lỗi. Thêm công cụ no-op để từ chối |
| `missing required: <name>` | Thiếu trường bắt buộc | Gửi lại lỗi. Mô hình thử lại |
| `'in_progress' not in [...]` | Giá trị ngoài enum | Từ chối với lỗi có mô tả |
| Chọn sai công cụ | Mô tả công cụ kém | Nói công cụ làm gì và khi nào dùng nó |
| Kết quả định tuyến đến lời gọi sai | Các giá trị `tool_use_id` bị đổi chỗ | Tương quan từng kết quả theo ID của nó |
| Truy xuất kém đi | Thư viện vượt vài trăm skill | Thêm bộ lọc tag và ràng buộc cứng |

## Defaults in the lesson code
type: defaults
from: phases/14-agent-engineering/06-tool-use-and-function-calling/code/main.py, phases/14-agent-engineering/10-skill-libraries-voyager/code/main.py, phases/11-llm-engineering/09-function-calling/code/function_calling.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `timeout_s` | `5.0` | Mỗi công cụ trong `ToolDef` |
| `version` | `1` | `Skill` mới |
| `dedup` | `True` | Cùng tên tinh chỉnh skill |
| `top_k` | `3` | Kết quả tìm kiếm skill |
| `tag_filter` | `None` | Đặt để giới hạn tìm kiếm vào một tag |
| `max_iterations` | `5` | `run_function_calling_loop` |

## Numbers that matter
type: concepts
from: phases/14-agent-engineering/06-tool-use-and-function-calling/docs/en.md, phases/14-agent-engineering/10-skill-libraries-voyager/docs/en.md, phases/11-llm-engineering/09-function-calling/docs/en.md

- **BFCL V4**: 40% agentic, 30% nhiều lượt, 10% trực tiếp, 10% không trực tiếp, 10% ảo giác.
- **Lời gọi song song**: giảm lượt đi về từ 2 xuống 1.
- **Độ trễ song song**: ít hơn 60-80% cho 5-10 lời gọi công cụ mỗi truy vấn.
- **Ngân sách lời gọi**: 10-20 lời gọi mỗi hội thoại là hợp lý.
- **Voyager**: nhiều hơn 3.3x vật phẩm duy nhất, công cụ đá nhanh hơn 8.5x, công cụ sắt nhanh hơn 6.4x.
- **Toolformer**: chỉ giữ lời gọi công cụ khi kết quả của nó giảm next-token loss.

## Security rules
type: tips
from: phases/11-llm-engineering/09-function-calling/docs/en.md, phases/11-llm-engineering/09-function-calling/code/function_calling.py, phases/14-agent-engineering/06-tool-use-and-function-calling/docs/en.md

- Không bao giờ truyền SQL do mô hình sinh trực tiếp vào cơ sở dữ liệu. Tham số hóa nó.
- Đưa hàm vào allowlist. Chỉ công khai công cụ người dùng cần.
- Xác thực mọi đối số về kiểu, khoảng và định dạng.
- Làm sạch kết quả công cụ. Loại bỏ khóa API, PII và lỗi nội bộ.
- `run_code` phân tích mã bằng `ast.parse` và chặn import cùng truy cập dunder.
- Chạy mã không đáng tin cậy trong tiến trình hoặc container riêng.

## Questions
type: qa
from: phases/11-llm-engineering/09-function-calling/docs/en.md, phases/14-agent-engineering/06-tool-use-and-function-calling/docs/en.md, phases/14-agent-engineering/10-skill-libraries-voyager/docs/en.md

- **Ai thực thi công cụ?** Mã của bạn. Mô hình chỉ quyết định gọi gì.
- **Structured output hay function calling?** Structured output để trích xuất dữ liệu. Function calling để tác động lên hệ thống bên ngoài.
- **Tại sao trả lỗi dưới dạng kết quả?** Mô hình tự sửa từ lỗi có cấu trúc. Chúng thất bại với lỗi rỗng hoặc chung chung.
- **Skill là gì?** Một khối mã có tên cộng mô tả, có thể truy xuất theo độ tương đồng.
- **Tại sao đặt phiên bản cho skill?** Cha ghim ở v1 không nhận v3 của con.
