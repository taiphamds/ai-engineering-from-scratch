# Evidence: cheatsheets/graphs-knowledge-graphs.md

Abbreviations: G = phases/01-math-foundations/21-graph-theory, EL = phases/05-nlp-foundations-to-advanced/25-entity-linking, RE = phases/05-nlp-foundations-to-advanced/26-relation-extraction-kg, M = phases/14-agent-engineering/09-hybrid-memory-mem0. d = docs/en.md. Gc = G/code/graph_theory.py, ELc = EL/code/main.py, REc = RE/code/main.py, Mc = M/code/main.py.

## Graph matrices (concepts)
- Định nghĩa kề, đối xứng khi vô hướng: G/d:54-58
- Ma trận bậc đường chéo, tam giác diag(2, 2, 2): G/d:77-86
- L = D - A, nửa xác định dương: G/d:136, 146
- số trị riêng bằng không đếm các thành phần: G/d:148
- giá trị Fiedler, nút thắt: G/d:150
- dạng ma trận truyền thông điệp, các hàng có tổng bằng 1: G/d:201-205
- GCN với các self-loop A + I: G/d:464-470
- công thức PageRank, d=0.85: G/d:474

## Graph tasks in code (task-table)
- Graph(n_nodes, directed=False): Gc:5-6
- add_edge(u, v, weight=1.0): Gc:11
- bfs(graph, start) trả về order, distances: Gc:56, G/d:295-309
- connected_components(graph): Gc:89
- spectral_clustering(graph, k=2): Gc:100
- message_passing(graph, features, weight_matrix): Gc:142
- pagerank(graph, damping=0.85, max_iter=100, tol=1e-6): Gc:153
- np.linalg.eigvalsh(L), tăng dần: G/d:347, 351

## Spectral split with numpy (annotated-code)
- D = np.diag(A.sum(axis=1)), L = D - A: G/d:429-430
- np.linalg.eigh(L): G/d:432
- eigenvalues[1] giá trị Fiedler: G/d:434
- fiedler, group_a, group_b: G/d:437-439
- nx.karate_club_graph(): G/d:397, 34 node và 78 cạnh: G/d:482
- nx.number_connected_components(G): G/d:404
- nx.pagerank(G): G/d:409

## Text to knowledge graph (flow)
1. NER trước: RE/d:165, EL/d:141
2. coref trước RE, "Anh ấy thành lập Apple": RE/d:145
3. liên kết thực thể: RE/d:146, 165
4. các bộ ba với các span: RE/d:19, 89-90
5. xác minh từng phần tử so với nguồn: RE/d:39, 103
6. các id chuẩn, P108 bên sử dụng lao động: RE/d:107-113, 165
7. nguồn gốc id tài liệu + char-span: RE/d:185, 207

## Link one mention (flow)
1. tra cứu chỉ mục bí danh, 10-30 ứng viên: EL/d:31, ELc:44
2. None, 0.0 khi không có ứng viên: ELc:45-46
3. chồng lấp Jaccard: ELc:54-56
4. jac + 0.1 * prior, PRIORS: ELc:30, 57-58
5. các dấu [MENTION], cosine lớn nhất: EL/d:36, 94, 101
6. NIL, ngưỡng trên điểm cao nhất: EL/d:122, 162
7. một id KB mỗi cụm: EL/d:141

## Extract, verify, build (annotated-code)
- thân hàm verify: REc:36-45
- extract(doc), PATTERNS với các id P: REc:5-12, 79
- build_graph(verified): REc:48-52, 84
- graph.get("Tim Cook", []) và rel == "P169": REc:89-90
- P169 = CEO của: REc:18

## Hybrid memory: Mem0 (architecture)
- add(text, user_id, metadata): M/d:31
- VectorStore tìm kiếm ngữ nghĩa: M/d:34, 99
- KVStore có khóa theo user_id, fact_type, entity: M/d:35, 100, Mc:50-53
- GraphStore các cạnh có kiểu với cờ valid: M/d:101, Mc:71-75
- hợp nhất độ liên quan, độ quan trọng, độ gần đây: M/d:47-55
- search trả về top_k theo cosine, các lần trúng trực tiếp, đồ thị con: M/d:38-43, Mc:134-158

## Mem0Config and defaults (defaults)
- w_relevance 0.6, các agent truy xuất: Mc:99, M/d:57
- w_importance 0.2, các agent tuân thủ: Mc:100, M/d:57
- w_recency 0.2, các agent trò chuyện: Mc:101, M/d:57
- recency_halflife_s 86400.0, 0.5 ** (elapsed / half): Mc:102, 132
- importance 0.5: Mc:21, 114
- scope "user", user / session / agent: Mc:114, M/d:79-81
- top_k 5, vector lấy top_k * 3: Mc:135, 137
- độ liên quan KV 0.4: Mc:153

## Failures and fixes (troubleshooting)
- thiên lệch phổ biến, fine-tuning miền: EL/d:124, 165
- ngưỡng sàn recall đề cập, recall @ 30: EL/d:43, 163
- NIL cho các đề cập không có trong KB: EL/d:122
- coref trước RE: RE/d:145
- các bộ ba ảo giác, xác minh span: RE/d:147
- drift chuẩn hóa quan hệ về dạng chuẩn: RE/d:148
- drift embedding, embedding lại top-N được dùng: M/d:87
- bùng nổ đồ thị, 50 cạnh, giới hạn các lần ghi mỗi add: M/d:89

## Abbreviations (glossary)
- BFS hàng đợi, DFS stack, O(V + E): G/d:94, 110, 328
- GCN chuẩn hóa đối xứng: G/d:464, 470
- EL: EL/d:20, 178
- KB: EL/d:183
- NIL: EL/d:182
- các bộ ba RE: RE/d:19
- AEVS: RE/d:35-40, 206
- Open IE recall cao precision thấp: RE/d:47, 203
- Mem0g các cạnh có kiểu với hiệu lực theo thời gian: M/d:140

## Questions (qa)
- mức BFS = đường đi ngắn nhất trong đồ thị không trọng số: G/d:108
- phân chia theo dấu Fiedler: G/d:152, 444
- K vòng cho lân cận K-hop: G/d:207
- 99% trên recall 80% là pipeline 80%: EL/d:46
- không hợp lệ không phải bị xóa, đồ thị con hợp lệ tại thời điểm: M/d:61
- kho duy nhất sai cho hai trong ba: M/d:19, 25

## Tips (tips)
- networkx trong production: G/d:414
- nguồn gốc char-span + id tài liệu: RE/d:185
- chuẩn hóa lên ontology đóng trước khi gộp: RE/d:49
- chuẩn hóa về dạng chuẩn chiếm 60-80% kỹ thuật: RE/d:123
- P580 bắt đầu, P582 kết thúc: RE/d:149
- P@1 và phát hiện NIL trên AIDA-CoNLL: EL/d:118
- một phạm vi mỗi lần ghi: M/d:83
