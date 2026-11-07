---
id: dialogue-systems
title: Chatbots and Dialogue State Tracking
code: CS
subtitle: Định tuyến các lượt, chạy vòng lặp agent, theo dõi các slot qua các lượt và phân bổ ngân sách cửa sổ ngữ cảnh. Python từ các bài học.
hue: 170
sources: phases/05-nlp-foundations-to-advanced/17-chatbots-rule-to-neural, phases/05-nlp-foundations-to-advanced/29-dialogue-state-tracking, phases/11-llm-engineering/05-context-engineering
source_hash: e4e39898a4e411b5
---

## Hybrid routing
type: architecture
from: phases/05-nlp-foundations-to-advanced/17-chatbots-rule-to-neural/docs/en.md

```arch
node | in | 1,1 | User input | | client
node | rule | 2,1 | Destructive check | danger words | process
node | flow | 3,1 | Structured flow | confirm first | process
node | faq | 2,2 | FAQ retrieval | threshold 0.6 | store
node | agent | 3,2 | LLM agent loop | RAG and tool calls | model
node | tools | 4,2 | Tools | callable functions | process
node | out | 4,1 | Reply | | client
edge | in | rule |
edge | rule | flow | destructive
edge | rule | faq | else
edge | faq | out | match
edge | faq | agent | None
edge | agent | tools | tool_call
edge | flow | out |
```

## The agent loop
type: flow
from: phases/05-nlp-foundations-to-advanced/17-chatbots-rule-to-neural/docs/en.md

1. **Bắt đầu**: `history` chứa một tin nhắn người dùng. Vòng lặp chạy tối đa `max_steps` lần.
2. **LLM**: `llm(history, tools=tools)` trả về nội dung hoặc một `tool_call`.
3. **Kiểm tra**: tên công cụ không rõ hoặc các đối số không phải dict thêm một thông báo lỗi. Vòng lặp tiếp tục.
4. **Công cụ**: `fn(**args)` chạy. Lần gọi và kết quả của nó đi vào `history`.
5. **Dừng**: một phản hồi không có `tool_call` là câu trả lời cuối cùng.
6. **Ngân sách**: sau `max_steps`, trả về "Tôi không thể hoàn thành tác vụ trong ngân sách bước."

## Tasks in code
type: task-table
span: 2
from: phases/05-nlp-foundations-to-advanced/17-chatbots-rule-to-neural/docs/en.md, phases/05-nlp-foundations-to-advanced/29-dialogue-state-tracking/docs/en.md, phases/11-llm-engineering/05-context-engineering/code/main.py

| Tác vụ | Mã |
|---|---|
| Câu trả lời FAQ hoặc `None` | `faq_respond(user_input, threshold=0.5)` |
| Phát hiện một yêu cầu phá hủy | `is_destructive_action(text)` |
| Agent với một ngân sách bước | `agent_loop(user_message, tools, llm, max_steps=5)` |
| Chấm điểm một bộ theo dõi | `joint_goal_accuracy(predicted_states, gold_states)` |
| Phân bổ ngân sách cửa sổ | `ContextBudget(max_tokens=128000, generation_reserve=4000)` |
| Thêm một thành phần với một giới hạn | `budget.allocate("tools", tool_text, max_tokens=2000)` |
| Cắt tỉa các công cụ theo ý định | `select_tools(query, token_budget=2000)` |
| Các tài liệu tốt nhất ở đầu và cuối | `reorder_lost_in_middle(items, scores)` |

## Rule-based state update
type: annotated-code
lang: python
from: phases/05-nlp-foundations-to-advanced/29-dialogue-state-tracking/code/main.py

```python
SLOT_EXTRACTORS = {"cuisine": extract_cuisine, "area": extract_area,
                   "price": extract_price, "people": extract_people}

def update_state(state, utterance):
    new_state = dict(state)                    # never reset untouched slots
    for slot, extractor in SLOT_EXTRACTORS.items():
        value = extractor(utterance)
        if value is not None:
            new_state[slot] = value            # a correction overwrites
            continue
        if is_negation(utterance, slot):
            new_state[slot] = None             # "never mind the cuisine"
    return new_state
```

## LLM tracker with a schema
type: annotated-code
lang: python
from: phases/05-nlp-foundations-to-advanced/29-dialogue-state-tracking/docs/en.md

```python
class RestaurantState(BaseModel):
    cuisine: Optional[Literal["italian", "chinese", "indian", "thai", "any"]] = None
    area: Optional[Literal["north", "south", "east", "west", "center"]] = None
    price: Optional[Literal["cheap", "moderate", "expensive"]] = None
    people: Optional[int] = None
    day: Optional[str] = None                  # free-form slot

def llm_dst(history, llm):
    prompt = f"""...{render(history)}...Output only the JSON state."""
    return llm(prompt, response_model=RestaurantState)  # whole state each turn
```

## Assemble context per query
type: flow
from: phases/11-llm-engineering/05-context-engineering/docs/en.md, phases/11-llm-engineering/05-context-engineering/code/main.py

1. **System prompt**: đi trước. Giới hạn `max_tokens=1000`.
2. **Các công cụ**: `classify_intent` rồi `select_tools`. Giới hạn 2000.
3. **Truy xuất**: `score_relevance` loại các tài liệu dưới ngưỡng. Giới hạn 3000.
4. **Sắp xếp lại**: `reorder_lost_in_middle` đặt các tài liệu tốt nhất ở đầu và cuối.
5. **Lịch sử**: các bản tóm tắt cộng các lượt gần đây. Giới hạn 5000.
6. **Truy vấn**: đi cuối. Giới hạn 500. Phần còn lại là dự trữ sinh.

## Paradigms and DST terms
type: concepts
from: phases/05-nlp-foundations-to-advanced/17-chatbots-rule-to-neural/docs/en.md, phases/05-nlp-foundations-to-advanced/29-dialogue-state-tracking/docs/en.md

- **Dựa trên quy tắc**: các mẫu, ý định và điền slot. Thất bại ngoài phạm vi của nó.
- **Dựa trên truy xuất**: phản hồi lưu trữ gần nhất. Không sinh, nên không ảo giác.
- **Seq2seq neural**: trôi chảy, nhưng các phản hồi chung chung và trôi sự thật.
- **Agent LLM**: lập kế hoạch, gọi công cụ, quan sát kết quả, quyết định bước tiếp theo.
- **Slot**: một tham số có tên mà backend cần, chẳng hạn ẩm thực hoặc ngày tháng.
- **DST phân loại**: có hoặc không cho mỗi slot và giá trị ứng viên. Từ vựng đóng.
- **DST sinh**: sinh các giá trị slot dưới dạng văn bản. Từ vựng mở. Mặc định hiện đại.
- **JGA**: tỷ phần các lượt mà mọi slot đều đúng. Tất cả hoặc không có gì.

## Defaults and numbers
type: defaults
from: phases/11-llm-engineering/05-context-engineering/code/main.py, phases/11-llm-engineering/05-context-engineering/docs/en.md, phases/05-nlp-foundations-to-advanced/17-chatbots-rule-to-neural/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `max_tokens` | 128000 | Kích thước cửa sổ của `ContextBudget` |
| `generation_reserve` | 4000 | Dự trữ 2,000-4,000 cho câu trả lời |
| `max_history_tokens` | 5000 | Trên mức đó, tóm tắt 2 lượt cũ nhất |
| `token_budget` | 2000 | Các định nghĩa công cụ cho một truy vấn |
| Ngưỡng liên quan | 0.05 | Văn bản bài học dùng 0.1 |
| Ước tính token | 1.3 | Token cho mỗi từ phân tách bằng khoảng trắng |
| `max_steps` | 5 | Ngân sách bước agent |
| FAQ `threshold` | 0.5 | Tuyến kết hợp dùng 0.6 |

## Troubleshooting
type: troubleshooting
from: phases/05-nlp-foundations-to-advanced/17-chatbots-rule-to-neural/docs/en.md, phases/05-nlp-foundations-to-advanced/29-dialogue-state-tracking/docs/en.md, phases/11-llm-engineering/05-context-engineering/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Agent khẳng định một hành động nó không làm | Bịa đặt tự tin | Chỉ tin một kết quả trả về công cụ thành công |
| Đầu vào ghi đè system prompt | Prompt injection | Đầu vào không đáng tin cậy, PVE, xác nhận hành động phá hủy |
| Cùng một công cụ được gọi đi gọi lại | Vòng lặp vô hạn | Ngân sách bước, khử trùng lặp các lần gọi công cụ |
| Các lượt sớm nhất bị mất | Cửa sổ ngữ cảnh đầy | Tóm tắt hoặc truy xuất các lượt cũ |
| Sự thật ở giữa bị bỏ qua | Lost in the middle | Các sự thật chính ở đầu hoặc cuối |
| Chỉnh sửa xóa các slot khác | Đặt lại các slot không bị đụng tới | Chỉ ghi đè slot được chỉnh sửa |
| "Italian" và "italian" khác nhau | Chữ hoa/thường | Chuẩn hóa ở mọi nơi |
| Dữ liệu huấn luyện cũ hỏng | Các slot mới được thêm sau | Đánh phiên bản lược đồ |

## Abbreviations
type: glossary
from: phases/05-nlp-foundations-to-advanced/17-chatbots-rule-to-neural/docs/en.md, phases/05-nlp-foundations-to-advanced/29-dialogue-state-tracking/docs/en.md, phases/11-llm-engineering/05-context-engineering/docs/en.md

- **DST**: Theo dõi trạng thái hội thoại. Giữ dict slot-giá trị qua các lượt.
- **JGA**: Độ chính xác mục tiêu chung. Các hệ thống hàng đầu MultiWOZ 2.4 đạt 80-83%.
- **MultiWOZ**: Tập dữ liệu WOZ đa miền. Benchmark DST tiêu chuẩn.
- **LDST**: LLaMA cộng LoRA, được tinh chỉnh chỉ dẫn với các prompt miền-slot.
- **TripPy**: DST dựa trên sao chép với mã hóa BERT. Tiêu chuẩn trước LLM.
- **PVE**: Lập kế hoạch-Xác minh-Thực thi. Kiểm tra từng hành động so với kế hoạch trước.
- **RAG**: truy xuất các tài liệu liên quan, rồi đặt cơ sở cho phản hồi trong chúng.
- **Lost-in-the-middle**: độ chính xác 85-90% ở hai đầu, 60-70% ở giữa.

## Questions
type: qa
from: phases/05-nlp-foundations-to-advanced/17-chatbots-rule-to-neural/docs/en.md, phases/05-nlp-foundations-to-advanced/29-dialogue-state-tracking/docs/en.md, phases/11-llm-engineering/05-context-engineering/docs/en.md

- **Tại sao định tuyến thay vì một mô hình?** Không một kiến trúc đơn lẻ nào xử lý tốt mọi yêu cầu.
- **Tại sao các quy tắc cho thanh toán?** Các hành động phá hủy cần các luồng tất định, đã xác nhận.
- **Cập nhật tăng dần hay tái sinh?** Tái sinh toàn bộ trạng thái từ lịch sử. Nó xử lý các chỉnh sửa.
- **Tái sinh tốn gì?** Tổng token $O(n^2)$. Giới hạn hoặc tóm tắt các lượt cũ.
- **Một cửa sổ lớn hơn có đủ không?** Không. Một ngữ cảnh 10K được tuyển chọn thường thắng một ngữ cảnh 100K đổ vào.

## Tips
type: tips
from: phases/05-nlp-foundations-to-advanced/17-chatbots-rule-to-neural/docs/en.md, phases/05-nlp-foundations-to-advanced/29-dialogue-state-tracking/docs/en.md, phases/11-llm-engineering/05-context-engineering/docs/en.md

- Dưới ngưỡng FAQ, trả về `None` và chuyển cấp.
- Ghi nhật ký mọi bước agent. Đo tỷ lệ lạc tác vụ.
- Kết hợp các slot tự do (tên, thời gian) với các slot đóng (ẩm thực, khu vực).
- Luôn truyền toàn bộ lịch sử để các slot trước đó được giữ thiết lập.
- Cắt tỉa công cụ giảm số token công cụ 60-80%.
- Hai hoặc ba ví dụ few-shot tốt thường thắng các chỉ dẫn dài.
