---
id: graphs-knowledge-graphs
title: Graphs and Knowledge Graphs
code: GK
subtitle: Các ma trận đồ thị, Laplacian và truyền thông điệp, liên kết thực thể, trích xuất quan hệ và bộ nhớ đồ thị kết hợp.
hue: 160
sources: phases/01-math-foundations/21-graph-theory, phases/05-nlp-foundations-to-advanced/25-entity-linking, phases/05-nlp-foundations-to-advanced/26-relation-extraction-kg, phases/14-agent-engineering/09-hybrid-memory-mem0
source_hash: 3bbbf6cfcfc85a68
---

## Graph matrices
type: concepts
from: phases/01-math-foundations/21-graph-theory/docs/en.md

- **Kề**: $A[i][j] = 1$ cho một cạnh. Nó đối xứng đối với một đồ thị vô hướng.
- **Ma trận bậc**: $D$ là đường chéo với bậc của từng node. Một tam giác cho diag(2, 2, 2).
- **Laplacian**: $L = D - A$. Nó là nửa xác định dương. Mọi trị riêng đều $\ge 0$.
- **Các trị riêng bằng không**: số lượng của chúng bằng số thành phần liên thông.
- **Giá trị Fiedler**: trị riêng khác không nhỏ nhất. Một giá trị nhỏ cho thấy một nút thắt.
- **Truyền thông điệp**: $H^{(k+1)} = \sigma(A_{\text{norm}} H^{(k)} W)$. Mỗi hàng của $A_{\text{norm}}$ có tổng bằng 1.
- **Lớp GCN**: $\sigma(\hat{D}^{-1/2} \hat{A} \hat{D}^{-1/2} H W)$ với các self-loop $\hat{A} = A + I$.
- **PageRank**: $(1-d)/n + d \sum \text{score}(u) / \text{out}(u)$ với d=0.85.

## Graph tasks in code
type: task-table
span: 2
from: phases/01-math-foundations/21-graph-theory/code/graph_theory.py, phases/01-math-foundations/21-graph-theory/docs/en.md

| Tác vụ | Mã |
|---|---|
| Xây dựng một đồ thị | `Graph(n_nodes, directed=False)` |
| Thêm một cạnh | `add_edge(u, v, weight=1.0)` |
| Các khoảng cách hop và thứ tự thăm | `bfs(graph, start)` trả về order, distances |
| Tìm các thành phần | `connected_components(graph)` |
| Chia thành hai cụm | `spectral_clustering(graph, k=2)` |
| Một vòng GNN | `message_passing(graph, features, weight_matrix)` |
| Xếp hạng các node | `pagerank(graph, damping=0.85, max_iter=100, tol=1e-6)` |
| Các trị riêng Laplacian, tăng dần | `np.linalg.eigvalsh(L)` |

## Spectral split with numpy
type: annotated-code
lang: python
from: phases/01-math-foundations/21-graph-theory/docs/en.md

```python
D = np.diag(A.sum(axis=1))                       # degree matrix
L = D - A                                        # Laplacian
eigenvalues, eigenvectors = np.linalg.eigh(L)    # ascending order
eigenvalues[1]                                   # Fiedler value
fiedler = eigenvectors[:, 1]                     # Fiedler vector
group_a = np.where(fiedler >= 0)[0]              # one cluster
group_b = np.where(fiedler < 0)[0]               # the other cluster
G = nx.karate_club_graph()                       # 34 nodes, 78 edges
nx.number_connected_components(G)
nx.pagerank(G)                                   # node importance
```

## Text to knowledge graph
type: flow
from: phases/05-nlp-foundations-to-advanced/26-relation-extraction-kg/docs/en.md, phases/05-nlp-foundations-to-advanced/25-entity-linking/docs/en.md

1. **NER**: tìm các đề cập thực thể trong văn bản.
2. **Coref**: phân giải "anh ấy" về đúng thực thể trước RE.
3. **Liên kết thực thể**: ánh xạ mỗi đề cập đến một id KB.
4. **Trích xuất quan hệ**: phát các bộ ba (chủ thể, quan hệ, đối tượng) với các span.
5. **Xác minh**: đối chiếu từng phần tử bộ ba với nguồn. Từ chối các bộ ba không được hỗ trợ.
6. **Ánh xạ ontology**: ánh xạ các quan hệ đến các id chuẩn, ví dụ `P108` bên sử dụng lao động.
7. **Nạp đồ thị**: lưu từng bộ ba với id tài liệu và char-span của nó.

## Link one mention
type: flow
from: phases/05-nlp-foundations-to-advanced/25-entity-linking/docs/en.md, phases/05-nlp-foundations-to-advanced/25-entity-linking/code/main.py

1. **Chỉ mục bí danh**: tra cứu đề cập đã chuyển về chữ thường. Một chỉ mục điển hình cho 10-30 ứng viên.
2. **Không có ứng viên**: `disambiguate` trả về `None, 0.0`.
3. **Điểm ngữ cảnh**: chồng lấp Jaccard của các token ngữ cảnh và token mô tả.
4. **Tiên nghiệm**: điểm là `jac + 0.1 * prior` từ `PRIORS`.
5. **Tùy chọn embedding**: đánh dấu span bằng các thẻ [MENTION]. Chọn cosine lớn nhất.
6. **NIL**: không có mục KB khớp. Dùng một ngưỡng trên điểm cao nhất.
7. **Gộp**: giữ một id KB cho mỗi cụm coref.

## Extract, verify, build
type: annotated-code
lang: python
from: phases/05-nlp-foundations-to-advanced/26-relation-extraction-kg/code/main.py

```python
def verify(triples, text):
    verified = []
    for t in triples:
        s, e = t["span"]
        if text[s:e] != t["evidence"]:          # span must match the source
            continue
        verified.append(t)
    return verified

triples = extract(doc)                          # regex PATTERNS, one P id each
graph = build_graph(verify(triples, doc))       # subject to relation, object
for rel, obj, ev in graph.get("Tim Cook", []):  # ev is the source sentence
    if rel == "P169":                           # CEO of
```

## Hybrid memory: Mem0
type: architecture
from: phases/14-agent-engineering/09-hybrid-memory-mem0/docs/en.md, phases/14-agent-engineering/09-hybrid-memory-mem0/code/main.py

```arch
node | add | 1,2 | add() | text, user_id, metadata | client
node | vec | 2,1 | VectorStore | semantic similarity | store
node | kv | 2,2 | KVStore | user_id, fact_type, entity | store
node | graph | 2,3 | GraphStore | typed edges, valid flag | store
node | fuse | 3,2 | Fusion score | relevance, importance, recency | process
node | out | 4,2 | search() | fused top_k |
edge | add | vec |
edge | add | kv |
edge | add | graph |
edge | vec | fuse | cosine
edge | kv | fuse | exact hit
edge | graph | fuse | subgraph
edge | fuse | out |
```

## Mem0Config and defaults
type: defaults
from: phases/14-agent-engineering/09-hybrid-memory-mem0/code/main.py, phases/14-agent-engineering/09-hybrid-memory-mem0/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `w_relevance` | 0.6 | Tăng nó cho các agent truy xuất |
| `w_importance` | 0.2 | Tăng nó cho các agent tuân thủ |
| `w_recency` | 0.2 | Tăng nó cho các agent trò chuyện |
| `recency_halflife_s` | 86400.0 | Độ gần đây giảm một nửa mỗi chu kỳ bán rã |
| `importance` | 0.5 | Đặt trên mỗi bản ghi tại thời điểm thêm |
| `scope` | user | Hoặc session hoặc agent |
| `top_k` | 5 | Tìm kiếm vector lấy nhiều hơn 3 lần trước |
| Độ liên quan trúng KV | 0.4 | Độ liên quan cố định cho các bản ghi chỉ có KV |

## Failures and fixes
type: troubleshooting
from: phases/05-nlp-foundations-to-advanced/25-entity-linking/docs/en.md, phases/05-nlp-foundations-to-advanced/26-relation-extraction-kg/docs/en.md, phases/14-agent-engineering/09-hybrid-memory-mem0/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Thực thể thường gặp luôn thắng | Thiên lệch phổ biến | Fine-tuning trên dữ liệu miền |
| Thực thể đúng không bao giờ được chấm điểm | Recall ứng viên thấp | Đo recall đề cập @ 30 trước |
| Thực thể sai cho một tên mới | Đề cập không có trong KB | Dự đoán NIL |
| "Anh ấy thành lập Apple" bị mất | Không có đồng tham chiếu trước RE | Chạy coref trước |
| Các bộ ba mà văn bản không hỗ trợ | Ảo giác LLM | Xác minh mọi span so với nguồn |
| Đồ thị không thể được truy vấn | Trôi quan hệ Open IE | Gộp về các id chuẩn |
| Recall vector suy giảm | Drift embedding khi corpus tăng | Embedding lại các bản ghi top-N được dùng |
| 50 cạnh mỗi tin nhắn | Bộ trích xuất nhiễu | Giới hạn các lần ghi đồ thị mỗi lần gọi `add` |

## Abbreviations
type: glossary
from: phases/01-math-foundations/21-graph-theory/docs/en.md, phases/05-nlp-foundations-to-advanced/25-entity-linking/docs/en.md, phases/05-nlp-foundations-to-advanced/26-relation-extraction-kg/docs/en.md, phases/14-agent-engineering/09-hybrid-memory-mem0/docs/en.md

- **BFS / DFS**: ưu tiên chiều rộng với một hàng đợi, ưu tiên chiều sâu với một stack. Cả hai $O(V + E)$.
- **GCN**: mạng tích chập đồ thị. Truyền thông điệp với chuẩn hóa đối xứng.
- **EL**: liên kết thực thể. Ánh xạ một đề cập đến một mục KB duy nhất.
- **KB**: cơ sở tri thức. Wikidata, Wikipedia, DBpedia hoặc một KB miền.
- **NIL**: dự đoán rằng không có mục KB khớp.
- **RE**: trích xuất quan hệ. Văn bản thành các bộ ba (chủ thể, quan hệ, đối tượng).
- **AEVS**: Neo-Trích xuất-Xác minh-Bổ sung. Trích xuất được xác minh span.
- **Open IE**: bất kỳ cụm động từ nào cũng là một quan hệ. Recall cao, precision thấp.
- **Mem0g**: các cạnh có kiểu với hiệu lực theo thời gian cho các truy vấn quan hệ.

## Questions
type: qa
from: phases/01-math-foundations/21-graph-theory/docs/en.md, phases/05-nlp-foundations-to-advanced/25-entity-linking/docs/en.md, phases/14-agent-engineering/09-hybrid-memory-mem0/docs/en.md

- **Tại sao BFS cho khoảng cách hop?** Mức BFS của một node là đường đi ngắn nhất của nó trong một đồ thị không trọng số.
- **Vector Fiedler phân chia như thế nào?** Các phần tử dương vào một cụm. Các phần tử âm vào cụm kia.
- **K vòng truyền thông điệp thấy gì?** Lân cận K-hop của mỗi node.
- **Tại sao báo cáo hai con số EL?** Phân giải nhập nhằng 99% trên recall ứng viên 80% là một pipeline 80%.
- **Tại sao đánh dấu một cạnh không hợp lệ?** Các truy vấn thời gian duyệt đồ thị con hợp lệ tại thời điểm.
- **Tại sao ba kho bộ nhớ?** Một kho là sai cho hai trong ba lớp truy vấn.

## Tips
type: tips
from: phases/01-math-foundations/21-graph-theory/docs/en.md, phases/05-nlp-foundations-to-advanced/26-relation-extraction-kg/docs/en.md, phases/05-nlp-foundations-to-advanced/25-entity-linking/docs/en.md, phases/14-agent-engineering/09-hybrid-memory-mem0/docs/en.md

- Dùng networkx trong production. Dùng mã tự xây dựng để học nó làm gì.
- Cấp cho mọi bộ ba một char-span nguồn và một id tài liệu.
- Ánh xạ các quan hệ open IE lên một ontology đóng trước khi bạn gộp chúng.
- Dành ngân sách 60-80% công việc kỹ thuật cho chuẩn hóa về dạng chuẩn.
- Thêm thời gian bắt đầu `P580` và thời gian kết thúc `P582` vào các quan hệ có giới hạn thời gian.
- Báo cáo độ chính xác trong KB (`P@1`) và tỷ lệ phát hiện NIL trên AIDA-CoNLL.
- Chọn một phạm vi cho mỗi lần ghi bộ nhớ: user, session hoặc agent.
