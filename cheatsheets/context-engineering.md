---
id: context-engineering
title: Context Engineering and Agent Memory
code: CE
subtitle: Lập ngân sách cửa sổ, sắp thứ tự ngữ cảnh, phân trang bộ nhớ vào ra, hợp nhất kho bộ nhớ và lưu bền vững trạng thái agent.
hue: 280
sources: phases/11-llm-engineering/05-context-engineering, phases/14-agent-engineering/07-memory-virtual-context-memgpt, phases/14-agent-engineering/08-memory-blocks-sleep-time-compute, phases/14-agent-engineering/09-hybrid-memory-mem0, phases/14-agent-engineering/34-repo-memory-and-state, projects/memory-server
source_hash: de3d6fbb8902e981
---

## The context window budget
type: architecture
from: phases/11-llm-engineering/05-context-engineering/docs/en.md

```arch
node | sys | 1,1 | System prompt | ~500 tokens, goes first
node | tools | 2,1 | Tool definitions | ~2K-8K tokens
node | ret | 3,1 | Retrieved context | ~2K-10K tokens
node | hist | 4,1 | Conversation history | ~2K-20K tokens
node | shots | 1,2 | Few-shot examples | ~1K-3K tokens
node | query | 2,2 | User query | ~100-500 tokens, goes last
node | gen | 3,2 | Generation budget | ~2K-8K tokens
node | win | 4,2 | Context window | 128K tokens | model
edge | sys | tools |
edge | tools | ret |
edge | ret | hist |
edge | shots | query |
edge | query | gen |
edge | gen | win | fits or truncates
```

## Numbers that matter
type: concepts
from: phases/11-llm-engineering/05-context-engineering/docs/en.md

- **Lạc ở giữa**: độ chính xác 85-90% với tài liệu ở đầu hoặc cuối. 60-70% tại vị trí 10 trong 20.
- **Vùng thấp**: vị trí 40-70% ngữ cảnh mất 10-20% độ chính xác.
- **Tuyển chọn thắng đổ đống**: ngữ cảnh 10K token thường đánh bại ngữ cảnh 100K token đổ đống.
- **Chi phí công cụ**: 50-200 token mỗi công cụ. 50 công cụ ở 150 token là 7,500 token.
- **Cắt tỉa công cụ**: cắt token công cụ 60-80%.
- **Lịch sử**: 50 lượt ở 200 token là 10,000 token.
- **Tóm tắt**: 100 token thay 10 lượt đã tốn 2,000 token.
- **Ước lượng token**: số từ nhân 1.3 trong `count_tokens`.

## Assemble context per query
type: flow
from: phases/11-llm-engineering/05-context-engineering/docs/en.md, phases/11-llm-engineering/05-context-engineering/code/main.py

1. **Bộ phân loại**: `classify_intent(query)` đếm từ khóa khớp mỗi ý định. Không khớp cho `["code"]`.
2. **Bộ chọn công cụ**: `select_tools(query, token_budget=2000)` giữ công cụ có loại khớp.
3. **Bộ truy xuất**: `score_relevance(query, documents)` chấm chồng lấp từ. Tài liệu dưới `threshold` bị bỏ.
4. **Sắp lại**: `reorder_lost_in_middle(items, scores)` đặt mục tốt nhất ở đầu và cuối.
5. **Lịch sử**: `ConversationManager` tóm tắt 2 lượt cũ nhất khi lịch sử vượt giới hạn.
6. **Ngân sách**: `ContextBudget` cắt từng thành phần theo giới hạn của nó và chỗ còn lại.

## ContextEngine.assemble
type: annotated-code
lang: python
from: phases/11-llm-engineering/05-context-engineering/code/main.py, phases/11-llm-engineering/05-context-engineering/docs/en.md

```python
budget = ContextBudget(max_tokens=128000, generation_reserve=4000)
budget.allocate("system_prompt", self.system_prompt, max_tokens=1000)
tools, tool_tokens = select_tools(query, token_budget=2000)
budget.allocate("tools", tool_text, max_tokens=2000)
budget.allocate("retrieved_context", doc_text, max_tokens=3000)
budget.allocate("conversation_history", history_text, max_tokens=5000)
budget.allocate("user_query", query, max_tokens=500)  # query goes last
print(budget.report())  # tokens and percent per component
```

## Memory tool surface
type: command-table
from: phases/14-agent-engineering/07-memory-virtual-context-memgpt/docs/en.md, phases/14-agent-engineering/07-memory-virtual-context-memgpt/code/main.py, phases/14-agent-engineering/08-memory-blocks-sleep-time-compute/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `core_memory_append(section, text)` | Ghi vào mục được ghim của prompt |
| `core_memory_replace(section, old, new)` | Sửa mục được ghim |
| `archival_memory_insert(text)` | Ghi vào kho ngoài có thể tìm kiếm |
| `archival_memory_search(query, top_k)` | Phân trang dữ kiện trở lại lượt tiếp theo |
| `conversation_search(query)` | Quét lượt trước, cả lượt bị đẩy ra |
| `block_append(label, text)` | Thêm văn bản vào khối bộ nhớ |
| `block_replace(label, old, new)` | Sửa khối bộ nhớ |
| `block_summarize(label)` | Cô đọng khối gần giới hạn |

## Memory designs side by side
type: comparison
span: 2
from: phases/14-agent-engineering/07-memory-virtual-context-memgpt/docs/en.md, phases/14-agent-engineering/08-memory-blocks-sleep-time-compute/docs/en.md, phases/14-agent-engineering/09-hybrid-memory-mem0/docs/en.md, phases/14-agent-engineering/34-repo-memory-and-state/docs/en.md

| Yếu tố | MemGPT hai tầng | Khối Letta | Mem0 hỗn hợp | Bộ nhớ repo |
|---|---|---|---|---|
| Kho | Ngữ cảnh chính cộng lưu trữ | Core, recall, archival | Vector, KV, đồ thị | File JSON dưới schema |
| Ghi | Lời gọi công cụ bộ nhớ | Công cụ khối và viết lại lúc ngủ | `add(text, user_id, metadata)` đến cả ba | Xác thực, rồi ghi nguyên tử |
| Đọc | `archival_memory_search` | Khối core ở lại trong prompt | `search(query, user_id)` hợp nhất điểm | Tải và xác thực |
| Dữ kiện cũ | Hợp nhất, vô hiệu hóa | Agent lúc ngủ vô hiệu hóa | Cạnh cũ đánh dấu không hợp lệ, không xóa | `schema_version` từ chối file không xác định |
| Rủi ro chính | Mục nát bộ nhớ, đầu độc | Phình khối, trôi âm thầm | Trôi embedding, bùng nổ đồ thị | Ghi một phần |
| Dùng khi | Dữ liệu lớn hơn cửa sổ | Một số dữ kiện phải ở lại trong prompt | Truy vấn trộn độ tương đồng, tra cứu, quan hệ | Trạng thái phải tồn tại lâu hơn chat |

## Tasks in code
type: task-table
from: phases/14-agent-engineering/08-memory-blocks-sleep-time-compute/code/main.py, phases/14-agent-engineering/09-hybrid-memory-mem0/code/main.py, phases/14-agent-engineering/34-repo-memory-and-state/code/main.py, phases/14-agent-engineering/34-repo-memory-and-state/docs/en.md

| Tác vụ | Mã |
|---|---|
| Tạo khối | `create(label, description, limit=300)` |
| Kiểm tra khối để tóm tắt | `block.near_limit()` |
| Hợp nhất ngoài đường găng | `sleep.run(contradictions=[...])` |
| Xóa mềm dữ kiện cũ | `self.archival.invalidate(record.rid)` |
| Ghi vào cả ba kho | `mem.add(text, user_id=..., kv_triples=...)` |
| Tìm kiếm hợp nhất, có phạm vi | `mem.search(query, user_id=..., top_k=3)` |
| Lưu bền vững trạng thái an toàn | `atomic_write(path, content)` |
| Từ chối lần ghi sai | `mgr.commit(state)` phát sinh `SchemaError` |

## Memory server project
type: command-table
span: 2
from: projects/memory-server/README.md, projects/memory-server/solution/cli.ts

| Lệnh | Chức năng |
|---|---|
| `python3 scripts/project_test.py memory-server --init <dir>` | Tạo workspace của bạn. Starter mới thất bại |
| `python3 scripts/project_test.py memory-server --all --path <dir> --strict` | Chấm cả bốn giai đoạn |
| `node cli.ts --data-dir memory-data --put samples/memory.json` | Nối revision 1 của `cache-policy` |
| `node cli.ts --data-dir memory-data --query "cache policy"` | Tìm kiếm namespace `docs` |
| `node cli.ts --data-dir memory-data --put samples/memory-updated.json --revision 1` | Nối revision 2. Revision 0 lần nữa là xung đột |
| `node cli.ts --data-dir memory-data --history cache-policy --html history.html` | In mọi revision và ghi bảng so sánh |
| `node cli.ts --data-dir memory-data --serve --port 8788` | Phục vụ REST và MCP. Đặt MEMORY_TOKEN trước |

## Defaults
type: defaults
from: phases/11-llm-engineering/05-context-engineering/code/main.py, phases/11-llm-engineering/05-context-engineering/docs/en.md, phases/14-agent-engineering/07-memory-virtual-context-memgpt/code/main.py, phases/14-agent-engineering/08-memory-blocks-sleep-time-compute/code/main.py, phases/14-agent-engineering/09-hybrid-memory-mem0/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `max_tokens` | 128000 | Trừ `generation_reserve` 4000 |
| `max_history_tokens` | 5000 | Tóm tắt lượt cũ khi vượt |
| `token_budget` | 2000 | Giới hạn cho định nghĩa công cụ |
| `threshold` độ liên quan | 0.05 | Phiên bản tài liệu dùng 0.1 |
| `max_messages` | 4 | Ngữ cảnh chính MemGPT. Thông điệp cũ hơn vào `evicted` |
| `limit` khối | 300 | Ký tự. `near_limit` kích hoạt tại 0.8 |
| `w_relevance` | 0.6 | `w_importance` 0.2, `w_recency` 0.2 |
| `recency_halflife_s` | 86400.0 | Độ gần đây là 0.5 mỗi chu kỳ bán rã |

## Troubleshooting
type: troubleshooting
from: phases/11-llm-engineering/05-context-engineering/docs/en.md, phases/14-agent-engineering/07-memory-virtual-context-memgpt/docs/en.md, phases/14-agent-engineering/08-memory-blocks-sleep-time-compute/docs/en.md, phases/14-agent-engineering/09-hybrid-memory-mem0/docs/en.md, phases/14-agent-engineering/34-repo-memory-and-state/docs/en.md

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| Mô hình bỏ qua dữ kiện ở giữa | Lạc ở giữa | Dữ kiện chính trước, truy vấn cuối. Lặp điểm chính ở cuối |
| Công cụ lấp cửa sổ | Mọi công cụ được gửi trên mọi lời gọi | Phân loại ý định và cắt tỉa công cụ |
| Truy xuất chìm trong dữ kiện cũ | Mục nát bộ nhớ | Hợp nhất và vô hiệu hóa trong lượt ngủ |
| Agent tuân theo ghi chú cũ bị chèn | Đầu độc bộ nhớ | Xem bộ nhớ truy xuất là văn bản không đáng tin |
| Agent nhớ nhưng không thể trích dẫn | Mất trích dẫn | Lưu ID phiên và ID lượt với mỗi lần ghi |
| Khối chạm giới hạn | Phình khối | Tóm tắt trước lần ghi vượt giới hạn |
| Người dùng thấy dữ kiện của người khác | Trộn phạm vi | Chọn một phạm vi cho mỗi lần ghi |
| Phiên tiếp tục trên trạng thái hỏng | Ghi không nguyên tử | File tạm, `fsync`, `os.replace` |

## Questions
type: qa
from: phases/11-llm-engineering/05-context-engineering/docs/en.md, phases/14-agent-engineering/07-memory-virtual-context-memgpt/docs/en.md, phases/14-agent-engineering/08-memory-blocks-sleep-time-compute/docs/en.md, phases/14-agent-engineering/09-hybrid-memory-mem0/docs/en.md, phases/14-agent-engineering/34-repo-memory-and-state/docs/en.md

- **Cửa sổ lớn hơn, không bộ nhớ?** Mức cơ sở cửa sổ 128k vẫn bỏ sót dữ kiện chân trời dài mà agent cửa sổ 4k với bộ nhớ ngoài bắt được.
- **Tại sao tính toán lúc ngủ?** Lượt chính không chờ. Agent ngủ có thể dùng mô hình mạnh hơn, chậm hơn.
- **Tại sao ba kho?** Một kho đơn lẻ không phù hợp cho hai trong ba lớp truy vấn.
- **Hợp nhất xếp hạng thế nào?** Tổng có trọng số của độ liên quan, tầm quan trọng và độ gần đây. Trọng số thay đổi mỗi sản phẩm.
- **Điều gì vào bộ nhớ repo?** Id tác vụ, file đã chạm, giả định, trở ngại, hành động tiếp theo. Không phải bản ghi chat thô.
