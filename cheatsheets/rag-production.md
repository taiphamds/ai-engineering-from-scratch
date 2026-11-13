---
id: rag-production
title: Production RAG Chatbots and Freshness
code: PC
subtitle: Lọc, hợp nhất, cache, bảo vệ và trích dẫn. Giữ chỉ mục mới và chấm mọi thay đổi xếp hạng.
hue: 160
sources: phases/19-capstone-projects/02-rag-over-codebase, phases/19-capstone-projects/08-production-rag-chatbot, projects/doc-qa-with-citations, projects/rag-freshness-pipeline, projects/semantic-notes-search, projects/retrieval-evaluation-lab
source_hash: ce31382d60cbd54a
---

## One regulated chat turn
type: architecture
from: phases/19-capstone-projects/08-production-rag-chatbot/code/main.py, phases/19-capstone-projects/08-production-rag-chatbot/docs/en.md

```arch
node | q | 1,1 | Query | role + jurisdiction | client
node | guard | 2,1 | Input guard | BLOCKED_PATTERNS | process
node | filter | 3,1 | Access filter | role or public, tag or any | process
node | fuse | 4,1 | Hybrid retrieve | dense + BM25, RRF 60 | store
node | layout | 4,2 | PromptLayout | system, policy, context | process
node | cache | 3,2 | PromptCache | cache_key hit or miss | store
node | synth | 2,2 | Synthesize | cite or say unsure | model
node | scrub | 1,2 | PII scrub | email and ssn redacted | process
edge | q | guard |
edge | guard | filter | ok
edge | filter | fuse | eligible
edge | fuse | layout | top 3
edge | layout | cache | sha256 prefix
edge | cache | synth |
edge | synth | scrub | answer
```

## Run, grade and inspect
type: command-table
span: 2
from: projects/doc-qa-with-citations/README.md, projects/rag-freshness-pipeline/README.md, projects/semantic-notes-search/README.md, projects/retrieval-evaluation-lab/README.md, phases/19-capstone-projects/02-rag-over-codebase/code/main.py, phases/19-capstone-projects/02-rag-over-codebase/code/ts/README.md

| Lệnh | Chức năng |
|---|---|
| `python3 scripts/project_test.py <project> --init learning-artifacts/<project>` | Tạo workspace của bạn. Một bộ khởi đầu mới thất bại |
| `python3 scripts/project_test.py <project> --stage 1 --path learning-artifacts/<project>` | Chấm một giai đoạn mã của bạn |
| `python3 scripts/project_test.py <project> --all --solution --strict` | Kiểm tra lời giải tham chiếu |
| `python3 cli.py samples/docs "When does cache expire?" --output answer.json --html answer.html` | Ghi một biên nhận trích dẫn dưới dạng JSON và HTML |
| `cli.py query orchard-index.json tokens --now 210 --max-age 60` | Truy vấn snapshot độ mới |
| `cli.py <notes> "release replicas" --aliases <aliases.json> --out matches.json` | Tìm kiếm một thư mục markdown |
| `cli.py <baseline> <candidate> <judgments> --out retrieval-diff.json` | Diff hai lần chạy xếp hạng mỗi truy vấn |
| `python main.py` | Chạy một khung capstone offline |

## Cache-aware chat turn
type: annotated-code
lang: python
from: phases/19-capstone-projects/08-production-rag-chatbot/code/main.py

```python
ok, reason = llama_guard_input(query)          # regex block list first
hits = retrieve(query, role, jurisdiction, corpus, k=3)
context = [f"[{c.anchor()}] {c.text}" for c, _ in hits]
layout = PromptLayout(system=SYSTEM_PROMPT,   # very stable
    policy=f"role={role} jurisdiction={jurisdiction}",
    context=context, question=query)          # question is not cached
cache_hit = cache.check(layout.cache_key())   # sha256 of prefix, 16 hex
answer = presidio_scrub(answer)               # redacts [email] and [ssn]
cache.hit_rate()                              # hits / (hits + misses)
```

## Codebase hybrid retrieval
type: annotated-code
lang: python
from: phases/19-capstone-projects/02-rag-over-codebase/code/main.py

```python
tokens = (tokenize(chunk.symbol) * 4 +        # symbol weight 4
          tokenize(chunk.summary) * 2 +       # summary weight 2
          tokenize(chunk.body))               # body weight 1
dense_hits = dense.search(query, k=10)
sparse_hits = bm25.search(query, k=10)
fused = rrf(dense_hits, sparse_hits)          # k_rrf: int = 60
top = rerank(query, fused, top_k=5)           # 0.3 symbol, 0.1 summary
citations = [c.anchor() for c, _ in top]      # repo/path:start-end
```

## Project functions
type: task-table
from: projects/doc-qa-with-citations/API.md, projects/doc-qa-with-citations/solution, projects/rag-freshness-pipeline/solution, projects/semantic-notes-search/solution/main.py, projects/retrieval-evaluation-lab/solution/main.py

| Tác vụ | Mã |
|---|---|
| Tải các file văn bản với SHA-256 | `load_documents(root)` |
| Chia chunk với các offset | `chunk_document(doc, size=200, overlap=30)` |
| Gate một trích dẫn mô hình | `answer(question, chunks, model)` |
| Lập kế hoạch thay đổi chỉ mục | `diff(previous, incoming)` |
| Commit một snapshot | `commit(path, documents, expected_version)` |
| Loại bỏ bằng chứng đã hết hạn | `retrieve(documents, query, now, max_age=3600, k=3)` |
| Xây dựng một chỉ mục TF-IDF | `build_index(documents, aliases=None)` |
| Chấm điểm hai hệ thống | `compare_systems(systems, judgments, k)` |

## Freshness ingest and query
type: flow
from: projects/rag-freshness-pipeline/solution, projects/rag-freshness-pipeline/README.md

1. **normalize**: văn bản NFC, CRLF thành LF, strip, rồi SHA-256 của body.
2. **diff**: một id mới đi đến `insert`.
3. **diff**: một hash thay đổi đi đến `update`. Chỉ một thời gian `updated` mới đi đến `refresh`.
4. **diff**: một id không có trong corpus đầy đủ đi đến `delete`.
5. **commit**: flock, so sánh `expected_version`, ghi một file tạm, fsync, `os.replace`.
6. **retrieve**: bỏ qua một tài liệu khi tuổi dưới 0 hoặc trên `max_age`.
7. **retrieve**: điểm số là các từ khớp trên các từ truy vấn. Sắp xếp theo điểm số, tuổi, id.

## Project inputs, outputs and checks
type: comparison
from: projects/doc-qa-with-citations/README.md, projects/doc-qa-with-citations/solution/cli.py, projects/rag-freshness-pipeline/README.md, projects/rag-freshness-pipeline/solution/cli.py, projects/semantic-notes-search/README.md, projects/semantic-notes-search/solution/cli.py, projects/retrieval-evaluation-lab/README.md, projects/retrieval-evaluation-lab/solution/cli.py

| Yếu tố | QA tài liệu | Độ mới | Tìm kiếm ghi chú | Lab đánh giá |
|---|---|---|---|---|
| Xây dựng | Biên nhận trích dẫn | Chỉ mục mới | Tìm kiếm TF-IDF từ vựng | Diff hồi quy |
| Đầu vào | Thư mục .txt | JSON corpus đầy đủ | Thư mục .md | 3 file JSON |
| Đầu ra | answer.json, answer.html | Snapshot, các thay đổi | matches.json | retrieval-diff.json |
| Các trường chính | start, end, sha256 | version, age, hash | score, matched | delta_ndcg |
| Các trạng thái | answered, abstained | insert đến delete | top k kết quả khớp | số hồi quy |
| Bảo vệ | needs_review | lỗi phiên bản lỗi thời | k phải dương | `--fail-on-regression` |

## Defaults and numbers
type: defaults
from: projects/doc-qa-with-citations/API.md, projects/rag-freshness-pipeline/solution/cli.py, projects/semantic-notes-search/solution/cli.py, projects/retrieval-evaluation-lab/solution/main.py, phases/19-capstone-projects/08-production-rag-chatbot/docs/en.md, phases/19-capstone-projects/02-rag-over-codebase/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Chunk QA tài liệu `size` | 200 | `overlap` là 30 |
| `--max-age` | 3600 | Bằng chứng cũ hơn bị bỏ qua |
| `--k` | 3 | Các CLI độ mới, ghi chú và đánh giá |
| Giới hạn kích thước ghi chú | 100 KB | Các ghi chú lớn hơn gây một lỗi |
| Các mức độ liên quan | 0..3 | Chỉ số nguyên |
| Pool rerank | top-20 | Top-5 đi đến synth |
| Mục tiêu cache hit | 60-80% | Các tiền tố ổn định trước |
| Cảnh báo drift | 5% | Sụt giảm chất lượng truy xuất hằng tuần |

## Troubleshooting
type: troubleshooting
from: projects/doc-qa-with-citations/solution, projects/doc-qa-with-citations/README.md, projects/rag-freshness-pipeline/solution, projects/rag-freshness-pipeline/README.md, projects/semantic-notes-search/solution/cli.py, phases/19-capstone-projects/08-production-rag-chatbot/docs/en.md, phases/19-capstone-projects/02-rag-over-codebase/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| "unsupported model answer" | Trích dẫn không nằm trong chunk được trích dẫn | Trả về một đoạn chính xác và id chunk của nó |
| `state` là needs_review | Trích dẫn không có từ truy vấn | Đánh giá độ liên quan thủ công |
| `state` là abstained | Truy xuất không tìm thấy chunk nào | Được dự kiến cho một truy vấn ngoài chủ đề |
| "stale index version" | Một bộ ghi khác commit trước | Đọc snapshot, truyền phiên bản của nó |
| "duplicate document id" | Hai tài liệu đến chia sẻ một id | Làm các id duy nhất |
| Chính sách đã sửa vẫn được trích dẫn | Chỉ mục chậm hơn nguồn | Nạp lại corpus đầy đủ |
| "symlink notes are not supported" | Ghi chú là một liên kết | Sử dụng một file thông thường trong thư mục |
| Mã được sinh đầu độc các kết quả | Boilerplate trong corpus | Gắn cờ nó "generated" và giảm trọng số |

## Ranking metrics in code
type: concepts
from: projects/retrieval-evaluation-lab/solution/main.py, projects/semantic-notes-search/solution/main.py, projects/doc-qa-with-citations/solution/retrieval.py

- **Precision@k**: các kết quả liên quan trong top k, chia cho k.
- **Recall@k**: các kết quả liên quan chia cho tất cả các tài liệu có mức trên 0.
- **RR**: 1 trên thứ hạng của tài liệu liên quan đầu tiên, nếu không 0.
- **nDCG**: DCG với gain `2 ** grade - 1` trên DCG lý tưởng.
- **Chưa được đánh giá**: các tài liệu trong top k không có nhãn. Chúng nhận gain bằng không.
- **IDF ghi chú**: `math.log((1 + len(terms)) / (1 + count)) + 1`.
- **Điểm QA tài liệu**: tổng của `(1 + math.log(bag[t]))` nhân một số hạng IDF.

## Questions
type: qa
from: phases/19-capstone-projects/08-production-rag-chatbot/docs/en.md, phases/19-capstone-projects/02-rag-over-codebase/docs/en.md, projects/doc-qa-with-citations/README.md, projects/rag-freshness-pipeline/README.md

- **Tại sao lọc theo vai trò trước?** Chính sách truy cập phải đúng trước bất kỳ điểm số nào.
- **Tại sao đặt câu hỏi cuối?** System prompt và ngữ cảnh tạo thành tiền tố được cache.
- **Lập lại chỉ mục chạm đến gì?** Chỉ các chunk có văn bản thay đổi. Các cạnh thay đổi khi các import thay đổi.
- **Một trích dẫn hợp lệ có chứng minh một câu trả lời không?** Không. Nó vẫn có thể không liên quan hoặc lỗi thời.
- **Một refresh có phải ghi lại không?** Không. Cùng nội dung với một thời gian muộn hơn chỉ cập nhật thời gian.

## Tips
type: tips
from: phases/19-capstone-projects/08-production-rag-chatbot/docs/en.md, phases/19-capstone-projects/02-rag-over-codebase/docs/en.md

- Gán nhãn 100 câu hỏi xuyên repo với các câu trả lời file:line chuẩn.
- Giữ một tập chuẩn 200 Q/A và 50 prompt đối kháng.
- Bác bỏ bất kỳ tuyên bố nào không có một anchor `(repo/path:start-end)`.
- Lập lại chỉ mục một lần push 50 file trong dưới 60 giây.
