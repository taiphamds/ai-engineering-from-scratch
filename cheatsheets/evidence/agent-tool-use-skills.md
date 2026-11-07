# Evidence: cheatsheets/agent-tool-use-skills.md

Abbreviations: A = phases/14-agent-engineering/06-tool-use-and-function-calling, V = phases/14-agent-engineering/10-skill-libraries-voyager, F = phases/11-llm-engineering/09-function-calling. d = docs/en.md, c = code/main.py, fc = code/function_calling.py.

## The function calling loop (architecture, 5 nodes, 6 edges)
- Người dùng gửi thông điệp: F/d:45, 55
- Ứng dụng thực thi công cụ: F/d:48, 57
- Mô hình quyết định lời gọi: F/d:47, 57
- Công cụ get_weather("Tokyo"): F/d:48
- Định nghĩa công cụ dưới dạng JSON Schema: F/d:46, 55, 61
- các cạnh message, messages + định nghĩa công cụ, tool_call, execute, result: F/d:45-50

## Tool schema (annotated-code, 8 lines)
- "type": "function", "function", "name": "get_weather": F/d:65-67
- mô tả "Lấy thời tiết hiện tại cho một thành phố.": F/d:68. Mô tả là prompt để lựa chọn công cụ: F/d:88
- "parameters", "type": "object": F/d:69-70. Anthropic dùng input_schema: F/d:662, A/d:57
- properties city string, units enum celsius/fahrenheit: F/d:71-80
- "required": ["city"]: F/d:82. Thiếu trường cho quan sát lỗi: A/d:65

## Providers side by side (comparison, 5 rows)
- tools / tools / function_declarations: F/d:96-98
- tool_calls[].function / content[].type="tool_use" / functionCall: F/d:96-98
- function.parameters / input_schema: A/d:57, F/d:662. Google JSON Schema: F/d:101
- tool_choice="required" / tool_choice={"type":"any"} / function_calling_config: F/d:96-98
- {"role": "tool", "tool_call_id": ...}: F/d:614. "tool_result" trong thông điệp người dùng: F/d:657, 662

## Tasks in code (task-table, 8)
- reg.register(ToolDef(...)): A/c:113, 160
- reg.catalog(): A/c:116, 193
- reg.dispatch_many(calls): A/c:138, 204
- validate(args, schema): A/c:75
- run_function_calling_loop(user_message, max_iterations=5): F/fc:322
- lib.search("I need a pickaxe"): V/c:202
- lib.execute("craft_iron_pickaxe"): V/c:206
- python3 code/main.py: A/d:101, V/d:106

## Registry with structured errors (annotated-code, 10 lines)
- ToolRegistry(), đăng ký ToolDef classify với enum open/closed/pending, status bắt buộc: A/c:159, 180-190
- timeout_s mặc định 5.0: A/c:19
- ToolCall("u02", "multiply", {"a": "4", "b": 5}) ép kiểu: A/c:41-43, 198
- ToolCall("u03", "classify", {"status": "in_progress"}) không trong enum: A/c:94-95, 199
- vòng lặp dispatch_many, result.ok, result.content: A/c:204-206
- lỗi là chuỗi, không bao giờ được phát sinh: A/c:209-210

## Skill library loop (annotated-code, 10 lines)
- SkillLibrary(), đăng ký craft_iron_pickaxe v1 với code, fn, tags, depends_on: V/c:166, 192-199
- tìm kiếm độ chồng lấp token, top_k=3: V/c:43, 53-56
- execute chạy dependency trước theo topo_order: V/c:64, 89
- ctx["failed"] True, cần 2 stick, có 0: V/c:105, 132-133, 205
- đăng ký lại cùng tên cho v2 với _craft_iron_pick_v2: V/c:30-39, 212-219

## Voyager refinement loop (flow, 6 steps)
1. Chương trình học đề xuất tác vụ nhỉnh hơn khả năng hiện tại: V/d:33, 81
2. Thư viện truy xuất top-k skill theo độ tương đồng truy vấn-mô tả: V/d:34, 61
3. Agent viết hoặc kết hợp skill dưới dạng mã thực thi được: V/d:41, 63, 71
4. Môi trường trả về success, error, self-verification failure: V/d:72-73
5. Agent viết lại skill với tín hiệu làm ngữ cảnh: V/d:74
6. Phiên bản mới được lưu, lặp đến thành công hoặc số vòng tối đa: V/d:75, V/c:38

## Validation failures and fixes (troubleshooting, 6)
- error: unknown tool 'subtract': A/c:127, 201. Công cụ no-op để từ chối: A/d:116
- missing required: A/c:83. Gửi lại lỗi, mô hình thử lại: A/d:65, 68
- 'in_progress' not in [...]: A/c:95. Từ chối với lỗi có mô tả: A/d:64
- Chọn sai công cụ do mô tả kém: A/d:57. Nói làm gì và khi nào: A/d:53
- tool_use_id bị đổi chỗ định tuyến sai kết quả: A/d:76-78
- Truy xuất suy giảm khi vượt vài trăm skill, bộ lọc tag và ràng buộc cứng: V/d:89

## Defaults in the lesson code (defaults, 6)
- timeout_s 5.0: A/c:19
- version 1: V/c:19
- dedup True: V/c:29-39
- top_k 3: V/c:43
- tag_filter None: V/c:44, 48
- max_iterations 5: F/fc:322

## Numbers that matter (concepts, 6)
- BFCL V4 40/30/10/10/10: A/d:3, 37-41
- lượt đi về 2 xuống 1: F/d:124
- độ trễ 60-80% cho 5-10 lời gọi công cụ mỗi truy vấn: F/d:124
- 10-20 lời gọi mỗi hội thoại: F/d:148
- Voyager 3.3x, 8.5x, 6.4x: V/d:37
- Toolformer giữ các lời gọi giảm next-token loss: A/d:12, 27, 127

## Security rules (tips, 6)
- Không bao giờ truyền SQL do mô hình sinh vào cơ sở dữ liệu, tham số hóa: F/d:140
- Đưa hàm vào allowlist, chỉ công khai những gì người dùng cần: F/d:142
- Xác thực kiểu, khoảng, định dạng: F/d:144
- Làm sạch kết quả, khóa API, PII, lỗi nội bộ: F/d:146
- run_code dùng ast.parse, chặn import và truy cập dunder: F/fc:105-118, F/d:315
- Mã không đáng tin cậy trong tiến trình hoặc container riêng: F/d:315

## Questions (qa, 5)
- Mô hình không bao giờ thực thi, mã của bạn thực thi: F/d:57
- Structured output để trích xuất, function calling cho hệ thống bên ngoài: F/d:134
- Mô hình tự sửa từ lỗi có cấu trúc, thất bại với lỗi rỗng hoặc chung chung: F/d:164
- Skill là khối mã có tên cộng mô tả, truy xuất được theo độ tương đồng: V/d:134
- Cha ghim ở v1 không nhận v3: V/d:88
