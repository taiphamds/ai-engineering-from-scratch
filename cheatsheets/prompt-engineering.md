---
id: prompt-engineering
title: Prompt Engineering
code: PE
subtitle: Viết prompt, thêm các ví dụ và suy luận, bỏ phiếu, và lập ngân sách cửa sổ ngữ cảnh. Python từ các bài học.
hue: 230
sources: phases/11-llm-engineering/01-prompt-engineering, phases/11-llm-engineering/02-few-shot-cot, phases/11-llm-engineering/05-context-engineering, phases/11-llm-engineering/15-prompt-caching
source_hash: 3156fd874b6b7119
---

## What goes in the window
type: architecture
from: phases/11-llm-engineering/05-context-engineering/docs/en.md

```arch
node | sys | 1,1 | System prompt | about 500 tokens
node | tools | 2,1 | Tool definitions | 2K to 8K tokens
node | ret | 3,1 | Retrieved context | 2K to 10K tokens
node | hist | 4,1 | Conversation history | 2K to 20K tokens
node | shots | 4,2 | Few-shot examples | 1K to 3K tokens
node | query | 3,2 | User query | 100 to 500 tokens
node | gen | 2,2 | Generation budget | 2K to 8K tokens
node | win | 1,2 | Context window | input plus output
edge | sys | tools |
edge | tools | ret |
edge | ret | hist |
edge | hist | shots |
edge | shots | query |
edge | query | gen |
edge | gen | win | total
```

## Assemble context per query
type: flow
from: phases/11-llm-engineering/05-context-engineering/code/main.py, phases/11-llm-engineering/05-context-engineering/docs/en.md

1. **ContextBudget**: các token sẵn có là `max_tokens` trừ `generation_reserve`.
2. **System prompt**: phân bổ nó trước, tối đa 1000 token.
3. **select_tools**: `classify_intent` chọn các ý định. Giữ các công cụ khớp trong 2000 token.
4. **score_relevance**: giữ các tài liệu có độ chồng lấp từ 0.05 hoặc hơn.
5. **reorder_lost_in_middle**: các tài liệu tốt nhất ở cả hai đầu. Phân bổ tối đa 3000.
6. **ConversationManager**: các lượt cũ đã tóm tắt cộng các lượt gần đây, tối đa 5000.
7. **Truy vấn người dùng**: phân bổ nó cuối cùng, tối đa 500 token.

## Tasks in code
type: task-table
from: phases/11-llm-engineering/01-prompt-engineering/code/prompt_engineering.py, phases/11-llm-engineering/02-few-shot-cot/code/advanced_prompting.py, phases/11-llm-engineering/05-context-engineering/code/main.py

| Tác vụ | Mã |
|---|---|
| Xây dựng một prompt từ một mẫu | `build_prompt("persona", <variables>)` |
| Xây dựng một danh sách thông điệp nhiều lượt | `build_multi_turn(<pattern>, <turns>)` |
| Chấm điểm một đầu ra | `score_response(<text>, <criteria>)` |
| Prompt CoT few-shot | `build_cot_prompt(question, examples, num_examples=3)` |
| Bỏ phiếu đa số trên các mẫu | `self_consistency_solve(question, examples, client, model, n_samples=5)` |
| CoT, rồi bỏ phiếu, rồi ToT | `solve_with_escalation(question, examples, client, model)` |
| Lập ngân sách cửa sổ | `ContextBudget(max_tokens=128000, generation_reserve=4000)` |
| Cắt tỉa các công cụ theo ý định | `select_tools(query, token_budget=2000)` |

## Self-consistency vote
type: annotated-code
lang: python
from: phases/11-llm-engineering/02-few-shot-cot/code/advanced_prompting.py

```python
system, user = build_cot_prompt(question, examples)  # 3 worked examples
answers = []
for _ in range(n_samples):                       # n_samples=5
    text = call_llm(client, model, system, user, temperature=0.7)
    answer = extract_answer(text)                # reads "The answer is <n>"
    if answer is not None:
        answers.append(answer)
vote_counts = Counter(answers)
best_answer = vote_counts.most_common(1)[0][0]   # majority answer
confidence = vote_counts[best_answer] / len(answers)
if confidence >= 0.8 and single_answer == sc_answer:
    ...                                          # accept the vote
tree_of_thought_solve(question, client, model, breadth=3, depth=2)  # else
```

## Pick a reasoning technique
type: command-table
from: phases/11-llm-engineering/02-few-shot-cot/docs/en.md

| Lệnh | Chức năng |
|---|---|
| Zero-shot | Các tác vụ đơn giản. 1 lần gọi, không chi phí phụ trội |
| Few-shot | Khớp định dạng. 200-500 token bổ sung |
| Zero-shot CoT | Thêm "Hãy suy nghĩ từng bước". 50-200 token |
| Few-shot CoT | Độ chính xác một lần gọi tốt nhất. 300-600 token |
| Self-consistency, N=5 | Suy luận có hệ quả lớn. Chi phí token 5x |
| Tree-of-Thought | Tìm kiếm và lập kế hoạch. 10-40+ lần gọi |
| ReAct | Suy luận dựa trên kiến thức. 3-10+ lần gọi |
| Nối chuỗi prompt | Các tác vụ nhiều bước phức tạp. 2-5 lần gọi |

## Prompt anatomy and patterns
type: concepts
from: phases/11-llm-engineering/01-prompt-engineering/docs/en.md, phases/11-llm-engineering/05-context-engineering/docs/en.md

- **Thông điệp system**: danh tính, các quy tắc và ràng buộc. Tồn tại qua các lượt.
- **Thông điệp user**: tác vụ. Thay đổi mỗi lượt.
- **Assistant prefill**: một phản hồi một phần như `{` đặt định dạng.
- **Vai trò**: một vai trò cụ thể thu hẹp phân phối đầu ra.
- **Các ràng buộc**: phủ định "KHÔNG được", khẳng định "Luôn luôn", có điều kiện "Nếu X thì Y".
- **Các dấu phân cách**: các thẻ XML như `<analysis>` giữ các phần tách nhau.
- **Độ rõ ràng**: nêu định dạng, độ dài, đối tượng, bao gồm và loại trừ, một ví dụ.
- **Mất ở giữa**: độ chính xác 85-90% đầu hoặc cuối, 60-70% ở giữa.

## Defaults and numbers
type: defaults
from: phases/11-llm-engineering/01-prompt-engineering/docs/en.md, phases/11-llm-engineering/02-few-shot-cot/docs/en.md, phases/11-llm-engineering/02-few-shot-cot/code/advanced_prompting.py, phases/11-llm-engineering/05-context-engineering/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Temperature, trích xuất và mã | 0.0 | Top-p 1.0. Cũng cho các kiểm thử prompt |
| Temperature, tóm tắt | 0.3 | Top-p 0.9 |
| Temperature, hỏi đáp chung | 0.7 | Top-p 0.95 |
| Các ví dụ few-shot | 3-5 | Một mỗi nhãn cho nhiều nhãn |
| `n_samples` | 5 | Tại temperature 0.7. N=3 là số phiếu tối thiểu |
| Độ tin cậy bỏ phiếu để chấp nhận | 0.8 | Dưới nó, chuyển cấp đến Tree-of-Thought |
| `generation_reserve` | 4000 | Các token giữ trống cho câu trả lời |
| Kích thước system prompt | dưới 500 token | Cho hầu hết các tác vụ |

## Troubleshooting
type: troubleshooting
from: phases/11-llm-engineering/01-prompt-engineering/docs/en.md, phases/11-llm-engineering/02-few-shot-cot/docs/en.md, phases/11-llm-engineering/05-context-engineering/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Đầu ra chung chung, chất lượng trung vị | Tác vụ mơ hồ, vai trò chung chung | Cung cấp một vai trò, định dạng, độ dài, đối tượng cụ thể |
| Vô nghĩa tự tin | Vai trò quá hiếm trong dữ liệu huấn luyện | Sử dụng một vai trò ít hẹp hơn |
| Mô hình tuân theo một quy tắc, bỏ một quy tắc khác | Các chỉ dẫn mâu thuẫn | Kiểm toán prompt tìm các xung đột |
| Chất lượng tác vụ giảm | 2,000 từ quy tắc | Giữ system prompt dưới 500 token |
| Văn bản người dùng ghi đè các quy tắc | Prompt injection | Xác thực đầu vào, sử dụng các dấu phân cách, lọc đầu ra |
| Tất cả các phiếu giống hệt | Các mẫu tại temperature 0.0 | Lấy mẫu tại 0.7 |
| Các phiếu không thể so sánh | Không có định dạng câu trả lời cố định | Kết thúc với "Câu trả lời là [số]" |
| Sự kiện chính bị bỏ qua | Sự kiện ở giữa một ngữ cảnh dài | Đặt nó đầu hoặc cuối, hoặc lặp lại nó ở cuối |

## Abbreviations
type: glossary
from: phases/11-llm-engineering/01-prompt-engineering/docs/en.md, phases/11-llm-engineering/02-few-shot-cot/docs/en.md, phases/11-llm-engineering/05-context-engineering/docs/en.md

- **CoT**: Chain-of-Thought. Các token suy luận trước câu trả lời cuối cùng.
- **ToT**: Tree-of-Thought. Sinh, chấm điểm và cắt tỉa các nhánh suy luận.
- **ReAct**: Vòng lặp Suy nghĩ, Hành động, Quan sát với các công cụ.
- **Self-consistency**: N mẫu tại temperature trên 0, bỏ phiếu đa số.
- **Top-p**: nucleus sampling. Tập token nhỏ nhất với xác suất tích lũy p.
- **Few-shot**: 2-10 ví dụ đầu vào và đầu ra trong prompt.
- **NIAH**: Needle in a Haystack. Kiểm thử khả năng nhớ lại theo vị trí trong ngữ cảnh dài.

## Questions
type: qa
from: phases/11-llm-engineering/01-prompt-engineering/docs/en.md, phases/11-llm-engineering/02-few-shot-cot/docs/en.md

- **Tại sao CoT giúp?** Mỗi token suy luận là ngữ cảnh cho token tiếp theo. Nó mở rộng độ sâu tính toán.
- **Khi nào CoT gây hại?** Nhớ lại đơn giản và phân loại một bước. Nó thêm 50-200 token.
- **CoT trên một mô hình suy luận?** Không. Nó suy luận nội bộ. Cụm từ là dư thừa.
- **Tại sao kiểm thử tại temperature 0 trước?** Nó tách chất lượng prompt khỏi nhiễu lấy mẫu.
- **Temperature và top-p cùng nhau?** Không. Sử dụng một. Chúng tương tác không thể dự đoán.

## Tips
type: tips
from: phases/11-llm-engineering/02-few-shot-cot/docs/en.md, phases/11-llm-engineering/05-context-engineering/docs/en.md, phases/11-llm-engineering/15-prompt-caching/docs/en.md

- Chọn các ví dụ tương tự đầu vào. Bao phủ mọi nhãn.
- Đặt các chỉ dẫn quan trọng trước và truy vấn cuối.
- Loại bỏ các chunk được truy xuất dưới một ngưỡng liên quan. Truy xuất tệ còn tệ hơn không có.
- Chỉ bao gồm các công cụ ý định cần. Các token công cụ giảm 60-80%.
- Tóm tắt lịch sử vượt một ngưỡng như 5,000 token.
- Đặt các phần ổn định ở trên và các phần biến đổi ở dưới để cache prompt.
