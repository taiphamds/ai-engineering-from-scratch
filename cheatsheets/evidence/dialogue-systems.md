# Evidence: cheatsheets/dialogue-systems.md

Abbreviations: P05 = phases/05-nlp-foundations-to-advanced. CB = P05/17-chatbots-rule-to-neural, DST = P05/29-dialogue-state-tracking, CE = phases/11-llm-engineering/05-context-engineering. d = docs/en.md, c = code/main.py.

## Hybrid routing (architecture, 7 nodes, 7 edges)
- Đầu vào người dùng vào hybrid_chat: CB/d:168
- Kiểm tra phá hủy bằng các từ nguy hiểm: CB/d:169, 179-181
- Luồng có cấu trúc, xác nhận cho các hành động phá hủy: CB/d:170, 207, 235
- Truy xuất FAQ với threshold=0.6: CB/d:172-174
- FAQ trả về None dưới ngưỡng, chuyển cấp: CB/d:111-116
- Vòng lặp agent LLM với RAG và các lần gọi công cụ: CB/d:50, 176, 194
- Các công cụ là các hàm gọi được: CB/d:161
- Phản hồi: CB/d:157, 174

## The agent loop (flow, 6 steps)
1. history bắt đầu bằng tin nhắn người dùng, range(max_steps): CB/d:136-138
2. llm(history, tools=tools), response.get("tool_call"): CB/d:139-140
3. tên công cụ không rõ hoặc args không phải dict nối thêm một lỗi và tiếp tục: CB/d:144-151
4. fn(**args) chạy, lần gọi và kết quả được nối vào history: CB/d:152-155
5. không có tool_call trả về response["content"]: CB/d:156-157, 161
6. thông báo ngân sách bước: CB/d:158, 161

## Tasks in code (task-table, 8 rows)
- faq_respond(user_input, threshold=0.5), trả về None: CB/d:107-113
- is_destructive_action(text): CB/d:179
- agent_loop(user_message, tools, llm, max_steps=5): CB/d:136
- joint_goal_accuracy(predicted_states, gold_states): DST/d:129-131
- ContextBudget(max_tokens=128000, generation_reserve=4000): CE/c:17, 307
- budget.allocate("tools", tool_text, max_tokens=2000): CE/c:271
- select_tools(query, token_budget=2000): CE/c:227
- reorder_lost_in_middle(items, scores): CE/c:68-79

## Rule-based state update (annotated-code, 13 lines)
- dict SLOT_EXTRACTORS với bốn bộ trích xuất: DST/c:56-61
- update_state sao chép trạng thái: DST/c:73-74; không bao giờ đặt lại các slot không bị đụng tới: DST/d:96
- giá trị extractor ghi đè slot: DST/c:75-79; chỉnh sửa phải ghi đè: DST/d:98
- is_negation xóa slot: DST/c:80-81, 68-70; phủ định phải xóa: DST/d:97
- return new_state: DST/c:82

## LLM tracker with a schema (annotated-code, 10 lines)
- các trường RestaurantState và các tập Literal: DST/d:107-112
- slot day tự do: DST/d:112, 154
- prompt llm_dst với render(history), "Chỉ xuất trạng thái JSON.": DST/d:115-120
- llm(prompt, response_model=RestaurantState): DST/d:121
- tái sinh toàn bộ trạng thái từ lịch sử: DST/d:146

## Assemble context per query (flow, 6 steps)
1. system_prompt đầu tiên, max_tokens=1000: CE/c:267, CE/d:67
2. classify_intent rồi select_tools, max_tokens=2000: CE/c:228, 269-271, CE/d:151-152
3. score_relevance, lọc theo ngưỡng, max_tokens=3000: CE/c:273-284
4. reorder_lost_in_middle, tốt nhất ở đầu và cuối: CE/c:282, CE/d:243
5. history từ get_context, các bản tóm tắt cộng các lượt gần đây, max_tokens=5000: CE/c:126-136, 286-288
6. user_query cuối cùng, max_tokens=500, dự trữ sinh: CE/c:290, 20, CE/d:68

## Paradigms and DST terms (concepts, 8 bullets)
- Dựa trên quy tắc với các mẫu, ý định, điền slot, thất bại ngoài phạm vi: CB/d:44
- Dựa trên truy xuất với phản hồi lưu trữ gần nhất, không ảo giác: CB/d:46
- Seq2seq neural với các đầu ra chung chung, trôi sự thật: CB/d:48
- Agent LLM lập kế hoạch, gọi công cụ, quan sát, quyết định: CB/d:50
- Slot là tham số có tên (ẩm thực, ngày tháng): DST/d:205, CB/d:249
- DST phân loại có/không theo (slot, candidate_value), từ vựng đóng: DST/d:32
- DST sinh văn bản tự do, từ vựng mở, mặc định hiện đại: DST/d:33
- JGA mọi slot đúng, tất cả hoặc không có gì: DST/d:35, 207

## Defaults and numbers (defaults, 8 rows)
- max_tokens 128000: CE/c:17
- generation_reserve 4000, dự trữ 2,000-4,000: CE/c:17, CE/d:102
- max_history_tokens 5000, đưa hai lượt cũ nhất vào một bản tóm tắt: CE/c:96, 110-114
- token_budget 2000: CE/c:227
- ngưỡng liên quan 0.05 trong mã, 0.1 trong tài liệu: CE/c:274, CE/d:453
- 1.3 token mỗi từ: CE/c:9
- max_steps 5: CB/d:136
- FAQ threshold 0.5, kết hợp dùng 0.6: CB/d:107, 172

## Troubleshooting (troubleshooting, 8 rows)
- Bịa đặt tự tin, không bao giờ khẳng định nếu không có kết quả trả về công cụ thành công: CB/d:202
- Prompt injection, đầu vào không đáng tin cậy, PVE, xác nhận: CB/d:203, 207
- Các vòng lặp vô hạn, ngân sách bước, khử trùng lặp: CB/d:211
- Cạn cửa sổ ngữ cảnh, tóm tắt hoặc truy xuất các lượt cũ: CB/d:212
- Lost in the middle, quan trọng đầu tiên, truy vấn cuối cùng: CE/d:61-69
- Chỉnh sửa không được xóa các slot khác: DST/d:50, 96
- Phân biệt chữ hoa/thường, chuẩn hóa ở mọi nơi: DST/d:152
- Trôi lược đồ, đánh phiên bản lược đồ: DST/d:151

## Abbreviations (glossary, 8 bullets)
- DST duy trì dict slot-giá trị: DST/d:204
- JGA, MultiWOZ 2.4 hàng đầu 80-83%: DST/d:134, 207
- MultiWOZ tập dữ liệu WOZ đa miền: DST/d:208
- LDST LLaMA + LoRA, nhắc bằng miền-slot: DST/d:41
- TripPy dựa trên sao chép với BERT, tiêu chuẩn trước LLM: DST/d:40
- PVE Lập kế hoạch-Xác minh-Thực thi: CB/d:207
- RAG truy xuất các tài liệu rồi đặt cơ sở: CB/d:250
- Lost-in-the-middle 85-90% ở hai đầu, 60-70% ở giữa: CE/d:63

## Questions (qa, 5 bullets)
- Không một kiến trúc đơn lẻ nào xử lý tốt mọi yêu cầu: CB/d:198
- Dựa trên quy tắc cho các hành động phá hủy: CB/d:184, 235
- Tái sinh toàn bộ trạng thái xử lý các chỉnh sửa: DST/d:146
- Tổng token O(n^2), giới hạn hoặc tóm tắt: DST/d:150
- 10K được tuyển chọn thường thắng 100K đổ vào: CE/d:26

## Tips (tips, 6 bullets)
- Trả về None và chuyển cấp: CB/d:116
- Ghi nhật ký mọi bước (khả năng quan sát), đánh giá tỷ lệ lạc tác vụ: CB/d:163, 210
- Các slot tự do so với tập đóng: DST/d:154
- Luôn truyền toàn bộ lịch sử: DST/d:153
- Cắt tỉa công cụ 60-80%: CE/d:94, 580
- Hai đến ba ví dụ few-shot: CE/d:100
