# Evidence: cheatsheets/tool-calling.md

Abbreviations: A = phases/11-llm-engineering/03-structured-outputs/docs/en.md, F = phases/11-llm-engineering/09-function-calling/docs/en.md, T1 = phases/13-tools-and-protocols/01-the-tool-interface, T2 = phases/13-tools-and-protocols/02-function-calling-deep-dive/docs/en.md, T3 = phases/13-tools-and-protocols/03-parallel-and-streaming-tool-calls, T4 = phases/13-tools-and-protocols/04-structured-output, T5 = phases/13-tools-and-protocols/05-tool-schema-design/docs/en.md, C21 = phases/19-capstone-projects/21-tool-registry-schema-validation, C23 = phases/19-capstone-projects/23-function-call-dispatcher.

## Function call tasks (task-table, 8)
- khai báo OpenAI {"type": "function", "function": {...}}: F:63-67, F:582-584
- khai báo Anthropic {"name", "input_schema"}: F:632-635, F:662
- tool_choice="auto": F:602, F:107
- tool_choice="required": F:96, F:109
- buộc một công cụ tool_choice={"type":"function", ...}: F:111
- message.tool_calls: F:605, F:620
- b.type == "tool_use": F:647
- tool_result với tool_use_id: F:657

## Structured output tasks (task-table, 5)
- { type: "json_object" } chế độ JSON, không đảm bảo schema: A:55
- {type: "json_schema", strict: true}: T4/docs/en.md:29
- response_format=Product với beta.chat.completions.parse: A:441-447
- message.parsed: A:450
- instructor.from_openai, thử lại với các lỗi xác thực: A:493, A:507

## The tool loop (architecture, 6 nodes, 6 edges)
- Người dùng, Host giữ registry, giới hạn vòng lặp: T1/docs/en.md:21, 57, 148; F:40-46
- Mô hình văn bản, gọi hoặc từ chối: T1/docs/en.md:41-45
- Bộ xác thực JSON Schema 2020-12: T1/docs/en.md:35, 51
- Bộ thực thi mã của bạn: T1/docs/en.md:53; F:57
- Kết quả công cụ như thông điệp tool với cùng id: T1/docs/en.md:57, 142
- các cạnh message, tools, tool call, valid args, result, observe: F:45-51; T1/docs/en.md:21, 51, 57

## One tool call (flow, 7)
1. khai báo tên, mô tả, schema đầu vào: T1/docs/en.md:31-35
2. trả lời, gọi, từ chối: T1/docs/en.md:41-45
3. id, name, arguments: T1/docs/en.md:47
4. xác thực các đối số: T1/docs/en.md:51
5. bộ thực thi, kết quả có thể tuần tự hóa: T1/docs/en.md:53
6. thông điệp tool với id khớp: T1/docs/en.md:57
7. lặp cho đến không có lần gọi hoặc MAX_TURNS: T1/docs/en.md:57; T1/code/main.py:28, 184

## OpenAI round trip (annotated-code, 13 lines)
- create với model, messages, tools, tool_choice="auto": F:598-603
- tool_calls[0]: F:605
- json.loads(tool_call.function.arguments), các đối số là một chuỗi: F:606; T2:50
- get_weather(**args): F:607
- thông điệp assistant, thông điệp tool với tool_call_id và json.dumps(result): F:611-615
- create cuối cùng: F:609-616 (danh sách messages được rút gọn thành một biến)

## Validate, then repair or refuse (annotated-code, 11 lines)
- thân process_model_output: T4/code/main.py:125-136 (dòng docstring 126 được bỏ đi)
- từ chối không thử lại: T4/docs/en.md:115
- chèn các lỗi và thử lại: T4/docs/en.md:95

## Shapes by provider (concepts, 6)
- trường schema: T2:48
- container lần gọi: T2:49
- các đối số chuỗi so với đối tượng: T2:50
- liên kết kết quả: T2:52
- cấm các công cụ: T2:54
- schema strict: T2:55

## Parallel and streaming calls (concepts, 7)
- parallel_tool_calls: true mặc định: T3/docs/en.md:51
- tuần tự khi phụ thuộc: T3/docs/en.md:55
- tương ứng theo id, thứ tự tự do: T3/docs/en.md:59, 101
- OpenAI theo từng index cho đến finish_reason = "tool_calls": T3/docs/en.md:77
- Anthropic input_json_delta, content_block_stop: T3/docs/en.md:78
- JSON một phần gây lỗi, phân tích tại tín hiệu kết thúc: T3/docs/en.md:83
- 400, 600, 800 ms: 1800 tuần tự, 800 song song: T3/docs/en.md:105; T3/code/main.py:25

## Schema design rules (concepts, 5)
- snake_case, động từ-danh từ, không đối số trong tên: T5:33-38
- Sử dụng khi ... Không sử dụng cho ...: T5:45
- enum mọi tập đóng: T5:86
- tách khi action có hơn ba giá trị: T5:82
- strict: required, additionalProperties: false, không $ref: T4/docs/en.md:51

## Limits and defaults (defaults, 8)
- OpenAI 128 công cụ mỗi yêu cầu: T2:59
- OpenAI độ sâu schema 5: T2:59
- OpenAI chuỗi đối số 8192 byte: T2:59
- Anthropic 64 công cụ: T2:60
- 1024 ký tự, bị cắt ngắn: T5:57
- MAX_TURNS 5: T1/code/main.py:28
- thử lại tối đa 3x, nhiều hơn nghĩa là schema không hợp lệ: T4/docs/en.md:95, 98
- timeout_ms 30_000: C21/code/main.py:58

## Troubleshooting (troubleshooting, 8)
- json.loads trên JSON một phần: T3/docs/en.md:83
- 400 tại thời điểm yêu cầu trong chế độ strict: T4/docs/en.md:51
- sai công cụ, các mô tả chồng lấp, Không sử dụng cho: T5:21, 55
- nhầm lẫn enum, giải mã có ràng buộc: A:128
- từ chối như kết quả có kiểu: T4/docs/en.md:72, 88
- các trường bổ sung, Anthropic tư vấn, xác thực phía máy chủ: T2:97
- các lỗi schema tất định, không thử lại: C23/docs/en.md:59
- khớp theo tên hỏng, trả về các id: T3/docs/en.md:63

## Questions and answers (qa, 4)
- đầu ra có cấu trúc so với lần gọi: F:130-134
- prompt JSON thất bại 5 đến 15 phần trăm: T1/docs/en.md:81
- id lần gọi cho các kết quả song song không theo thứ tự: T1/docs/en.md:47
- schema không thể phát hiện các giá trị bịa: A:126

## Tips (tips, 5)
- kết quả lỗi có cấu trúc với CITY_NOT_FOUND: F:156-162
- các lỗi cho mô hình, 'city' là bắt buộc: T5:98
- các đường dẫn JSON pointer /user/email: C21/docs/en.md:68
- làm các trường chính bắt buộc, null rõ ràng: A:134
- chỉ cung cấp các hàm cần thiết: F:142
