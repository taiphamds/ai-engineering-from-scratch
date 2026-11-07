# Evidence: cheatsheets/context-engineering.md

Abbreviations: L05 = phases/11-llm-engineering/05-context-engineering, L07 = phases/14-agent-engineering/07-memory-virtual-context-memgpt, L08 = phases/14-agent-engineering/08-memory-blocks-sleep-time-compute, L09 = phases/14-agent-engineering/09-hybrid-memory-mem0, L34 = phases/14-agent-engineering/34-repo-memory-and-state, MS = projects/memory-server. d = docs/en.md, c = code/main.py.

## The context window budget (architecture, 8 nodes, 6 edges)
- System prompt ~500 token: L05/d:40. Đi đầu: L05/d:67, 92
- Định nghĩa công cụ ~2K-8K token: L05/d:40
- Ngữ cảnh truy xuất ~2K-10K token: L05/d:41
- Lịch sử hội thoại ~2K-20K token: L05/d:42
- Ví dụ few-shot ~1K-3K token: L05/d:43
- Truy vấn người dùng ~100-500 token: L05/d:44. Đi cuối: L05/d:68
- Ngân sách sinh ~2K-8K token: L05/d:45
- Cửa sổ ngữ cảnh 128K token: L05/d:38. Các thành phần tranh chỗ: L05/d:57
- Cạnh theo chuỗi mermaid S đến G: L05/d:40-45

## Numbers that matter (concepts, 8)
- 85-90% đầu hoặc cuối, 60-70% tại vị trí 10 trong 20: L05/d:63
- Vị trí 40-70%, giảm 10-20%: L05/d:24
- 10K tuyển chọn thắng 100K đổ đống: L05/d:26
- 50-200 token mỗi công cụ, 50 công cụ ở 150 là 7,500: L05/d:94
- Cắt tỉa công cụ 60-80%: L05/d:94, 580
- 50 lượt ở 200 token là 10,000: L05/d:98
- 100 token thay 10 lượt gồm 2,000: L05/d:106
- count_tokens số từ nhân 1.3: L05/d:175-178, L05/c:9

## Assemble context per query (flow, 6 steps)
1. classify_intent đếm từ khóa, dự phòng ["code"]: L05/c:203, 221. Bước 1 của danh sách lắp ghép: L05/d:151
2. select_tools(query, token_budget=2000), khớp loại: L05/c:227-234, L05/d:152
3. score_relevance(query, documents) chồng lấp từ, bỏ theo ngưỡng: L05/d:259-269, L05/c:274-278, L05/d:153
4. reorder_lost_in_middle(items, scores), tốt nhất đầu và cuối: L05/d:243-257, L05/d:156
5. ConversationManager tóm tắt 2 lượt cũ nhất khi vượt giới hạn: L05/c:95, 110-111, L05/d:154
6. ContextBudget cắt theo giới hạn và chỗ còn lại: L05/d:196-215

## ContextEngine.assemble (annotated-code, 8 lines)
- ContextBudget(max_tokens=128000, generation_reserve=4000): L05/c:307
- cấp phát system_prompt max_tokens=1000: L05/c:267
- select_tools(query, token_budget=2000): L05/c:269
- cấp phát tools max_tokens=2000: L05/c:271
- cấp phát retrieved_context max_tokens=3000: L05/c:284
- cấp phát conversation_history max_tokens=5000: L05/c:288
- cấp phát user_query max_tokens=500: L05/c:290. Truy vấn cuối: L05/d:68
- print(budget.report()) với token và phần trăm mỗi thành phần: L05/c:52-66, 313

## Memory tool surface (command-table, 8)
- core_memory_append(section, text): L07/d:55, L07/c:91
- core_memory_replace(section, old, new): L07/d:56, L07/c:96
- archival_memory_insert(text): L07/d:57
- archival_memory_search(query, top_k), kết quả chèn vào lượt tiếp theo: L07/d:51, 58
- conversation_search(query) trên evicted + messages: L07/d:59, L07/c:113-118
- block_append(label, text): L08/d:50
- block_replace(label, old, new): L08/d:51
- block_summarize(label) gần giới hạn: L08/d:53

## Memory designs side by side (comparison, 6 rows)
- Kho: MemGPT chính + ngoài: L07/d:44-45. Letta core, recall, archival: L08/d:31-35. Mem0 vector, KV, đồ thị: L09/d:31-36. File JSON repo dưới schema: L34/d:21
- Ghi: lời gọi công cụ bộ nhớ L07/d:37. Công cụ khối và viết lại lúc ngủ L08/d:33, 48-53. add(text, user_id, metadata) L09/d:31-36. Xác thực rồi ghi nguyên tử L34/d:25-33, 61
- Đọc: archival_memory_search L07/d:58. Core luôn hiển thị L08/d:33. search(query, user_id) hợp nhất L09/d:38-43. Tải và xác thực L34/c:118-121
- Dữ kiện cũ: hợp nhất, vô hiệu hóa L07/d:73. Lúc ngủ vô hiệu hóa L08/d:57. Cạnh đánh dấu không hợp lệ không xóa L09/d:61. schema_version từ chối L34/d:65, 100
- Rủi ro: mục nát bộ nhớ, đầu độc L07/d:73-74. Phình khối, trôi âm thầm L08/d:73-74. Trôi embedding, bùng nổ đồ thị L09/d:87-89. Ghi một phần L34/d:61, 92
- Dùng khi: lớn hơn cửa sổ L07/d:19-23. Luôn trong prompt L08/d:23. Ba lớp truy vấn L09/d:19-25. Trạng thái bền vững L34/d:3, 21

## Tasks in code (task-table, 8)
- create(label, description, limit=300): L08/c:54
- block.near_limit(): L08/c:146
- sleep.run(contradictions=[...]): L08/c:221
- self.archival.invalidate(record.rid): L08/c:153
- mem.add(text, user_id=..., kv_triples=...): L09/c:113-117, 168-172
- mem.search(query, user_id=..., top_k=3): L09/c:134-135, 216
- atomic_write(path, content): L34/c:99
- mgr.commit(state) phát sinh SchemaError: L34/c:56, 123-125, 172-175

## Memory server project (command-table, 7)
- --init, starter mới thất bại: MS/README.md:9, 12
- --all --path --strict, bộ chấm tích lũy: MS/README.md:16, 19. Bốn giai đoạn: MS/README.md:62-65
- --put samples/memory.json, revision 1, id cache-policy: MS/README.md:21, 42, MS/solution/samples/memory.json:2
- --query "cache policy", namespace mặc định docs: MS/README.md:22, MS/solution/cli.ts:12
- --put samples/memory-updated.json --revision 1, xung đột revision 0: MS/README.md:42, 58, 91
- --history cache-policy --html history.html, bảng so sánh: MS/README.md:92, 95, MS/solution/cli.ts:43-79
- --serve --port 8788 với MEMORY_TOKEN: MS/README.md:48, 52-55, MS/solution/cli.ts:81-83

## Defaults (defaults, 8)
- max_tokens 128000, generation_reserve 4000: L05/c:17
- max_history_tokens 5000: L05/c:96
- token_budget 2000: L05/c:227
- threshold 0.05 trong mã, 0.1 trong tài liệu: L05/c:274, L05/d:453
- max_messages 4, danh sách evicted: L07/c:25-31
- Giới hạn khối 300 ký tự, ngưỡng near_limit 0.8: L08/c:18, 46-47, L08/d:125
- w_relevance 0.6, w_importance 0.2, w_recency 0.2: L09/c:99-101
- recency_halflife_s 86400.0, 0.5 mỗi chu kỳ bán rã: L09/c:102, 132

## Troubleshooting (troubleshooting, 8)
- Lạc ở giữa, đầu và cuối, lặp ở cuối: L05/d:61, 67-70
- Công cụ lấp cửa sổ, cắt tỉa theo ý định: L05/d:94, 110
- Mục nát bộ nhớ, hợp nhất và vô hiệu hóa: L07/d:73, L08/d:22, 63
- Đầu độc bộ nhớ, văn bản truy xuất được nạp lại: L07/d:74, 137-138
- Mất trích dẫn, lưu ID phiên và ID lượt: L07/d:75
- Phình khối, tóm tắt trước ghi: L08/d:73
- Trộn phạm vi, một phạm vi mỗi lần ghi: L09/d:83
- Ghi không nguyên tử, temp, fsync, os.replace: L34/d:61, 92

## Questions (qa, 5)
- Mức cơ sở 128k bỏ sót dữ kiện agent 4k có bộ nhớ bắt được: L07/d:25
- Lúc ngủ không chi phí độ trễ, mô hình mạnh hơn: L08/d:61-62
- Một kho không phù hợp cho hai trong ba: L09/d:25
- Tổng có trọng số, trọng số mỗi sản phẩm: L09/d:14, 47-57
- Nội dung bộ nhớ repo, không bản ghi thô: L34/d:37-43
