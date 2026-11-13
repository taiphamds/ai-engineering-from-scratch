# Evidence: cheatsheets/tokenization.md

Abbreviations: N19 = phases/05-nlp-foundations-to-advanced/19-subword-tokenization, T1 = phases/10-llms-from-scratch/01-tokenizers, T2 = phases/10-llms-from-scratch/02-building-a-tokenizer, C30 = phases/19-capstone-projects/30-bpe-tokenizer-from-scratch, C31 = phases/19-capstone-projects/31-tokenized-dataset-sliding-window.

## Tasks (task-table, 8)
- train(tokenizer, <corpus>, target_vocab_size=320): C30/code/main.py:303,305
- encode(tokenizer, text, allow_special=True): C30/code/main.py:182-186,333
- decode(tokenizer, ids): C30/code/main.py:220,315
- unicodedata.normalize("NFKC", text): T2/docs/en.md:291
- tiktoken.get_encoding("cl100k_base"), enc.encode(text): T1/docs/en.md:389,392
- tokenizer.train(["corpus.txt"], trainer): T1/docs/en.md:411-412
- spm.SentencePieceTrainer.train(input="corpus.txt", vocab_size=8000): N19/docs/en.md:89-92 (các đối số khác được bỏ đi)
- AutoTokenizer.from_pretrained("meta-llama/Llama-3.1-8B"): T1/docs/en.md:426

## Tokenizer and data pipeline (architecture, 8 nodes, 7 edges)
- Văn bản thô: T2/docs/en.md:37
- Chuẩn hóa, NFKC: T2/docs/en.md:37, 55
- Pre-Tokenize, tách thành các chunk: T2/docs/en.md:38, 56
- Gộp BPE, bảng gộp: T2/docs/en.md:39, 57
- Các token đặc biệt, các ID cố định: T2/docs/en.md:40, 58
- Các ID token, danh sách phẳng các id: T2/docs/en.md:41; C31/docs/en.md:34
- Dataset PyTorch, các cửa sổ T+1 id: C31/docs/en.md:39, 68
- DataLoader xáo trộn có seed, B x T: C31/docs/en.md:42-43, 78

## Train BPE merges (annotated-code, 14 lines)
- initialize, _build_initial_units, vòng lặp while: C30/code/main.py:116-118
- _count_pairs được gán trọng số theo số đếm: C30/code/main.py:80-85,119
- max_count, candidates, best (phá hòa): C30/code/main.py:112-114,122-124
- pairs[best] < 2 break: C30/code/main.py:125-126
- _add_token, merges[best], _apply_merge_to_corpus: C30/code/main.py:127-131
- 256 byte rồi các token đặc biệt: C30/code/main.py:56-63. "if not pairs: break" (120-121) được lược bỏ vì độ dài.

## Encode fresh text (flow, 7)
1. allow_special ánh xạ các chuỗi nguyên văn đến các id: C30/docs/en.md:85, code/main.py:192-210
2. _pretokenize các dãy khoảng trắng và không phải khoảng trắng: C30/code/main.py:66-73
3. chunk thành các id byte UTF-8: C30/code/main.py:76-77,156
4. phép gộp có thứ hạng thấp nhất: C30/docs/en.md:74, code/main.py:160-174
5. thay cặp bằng id đã gộp: C30/code/main.py:177-178
6. dừng khi không phép gộp nào áp dụng: C30/docs/en.md:74, code/main.py:175-176
7. nối các id chunk: C30/code/main.py:213-217

## Sliding window dataset (annotated-code, 9 lines)
- usable, return 1 + usable // stride: C31/code/main.py:178-181
- start, end, window, trả về input/target: C31/code/main.py:191-194
- torch.Generator, manual_seed(base_seed + epoch): C31/code/main.py:206-207
- inputs, targets = next(iter(loader)), (B, T): C31/code/main.py:281,286-287

## Algorithms and formulas (concepts, 8)
- BPE: T1/docs/en.md:57
- Cấp byte 256, không có chưa biết: T1/docs/en.md:126
- Tiêu chí WordPiece, ##: T1/docs/en.md:139-140,145
- Unigram cắt tỉa: N19/docs/en.md:26
- SentencePiece Unicode thô, ▁: N19/docs/en.md:30
- tiktoken không huấn luyện: N19/docs/en.md:30
- O(n · |merges|): N19/docs/en.md:82
- công thức số cửa sổ: C31/docs/en.md:90

## Defaults and numbers (defaults, 8)
- 256, 0x00 đến 0xFF: C30/docs/en.md:27,49
- 50,257 = 256 + 50,000 + 1: N19/docs/en.md:24
- 30,522 WordPiece: T1/docs/en.md:152
- 128,256 Llama 3: T1/docs/en.md:162,196
- 200,019 o200k_base: T1/docs/en.md:132
- character_coverage 0.9995, 0.995 tiếng Nhật: N19/docs/en.md:94
- stride mặc định context_length: C31/code/main.py:168-169
- num_workers 0: C31/code/main.py:214, docs/en.md:86

## Troubleshooting (8)
- drift tokenizer, hash trong CI: N19/docs/en.md:118
- nhập nhằng khoảng trắng, add_special_tokens, add_prefix_space: N19/docs/en.md:119
- template chat không khớp: T2/docs/en.md:139
- huấn luyện thiếu đa ngôn ngữ 5-10x: N19/docs/en.md:120, T1/docs/en.md:203
- \p{L} cần mô-đun regex: T2/docs/en.md:207
- các token đặc biệt thành các byte khi cờ tắt: C30/docs/en.md:85
- KeyError id token chưa biết: C30/code/main.py:227-228
- cửa sổ cuối bị loại bỏ: C31/docs/en.md:47

## Terms (glossary, 8)
- BPE: T1/docs/en.md:463
- NFKC: T2/docs/en.md:55,434
- Bảng gộp: T1/docs/en.md:469
- Pre-tokenization: T2/docs/en.md:433, C30/docs/en.md:51
- Fertility 1.0 hoàn hảo: T1/docs/en.md:467
- Tỷ lệ nén: T1/docs/en.md:471
- Template chat: T2/docs/en.md:435
- Các token đặc biệt: T2/docs/en.md:436

## Questions (qa, 5)
- bảng chữ cái byte: C30/docs/en.md:27,49
- pre-tokenize: C30/docs/en.md:51
- thứ tự thứ hạng: C30/docs/en.md:76
- kích thước từ vựng: T1/docs/en.md:184-186, T2/docs/en.md:416
- xáo trộn có seed: C31/docs/en.md:78

## Tips (6)
- các kiểm thử lượt đi-về: C30/docs/en.md:91
- tỷ lệ nén trên văn bản giữ lại: T1/docs/en.md:320
- encode một lần tại thời điểm build: C31/docs/en.md:71
- <|endoftext|> giữa các tài liệu: C31/docs/en.md:96
- stride bằng độ dài ngữ cảnh: C31/docs/en.md:53
- heuristic kích thước từ vựng: N19/docs/en.md:135
