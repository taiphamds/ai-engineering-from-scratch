---
id: tokenization
title: Tokenization and BPE
code: TB
subtitle: Huấn luyện, encode và decode một tokenizer BPE cấp byte, rồi cắt luồng id thành các cửa sổ huấn luyện.
hue: 45
sources: phases/05-nlp-foundations-to-advanced/19-subword-tokenization, phases/10-llms-from-scratch/01-tokenizers, phases/10-llms-from-scratch/02-building-a-tokenizer, phases/19-capstone-projects/30-bpe-tokenizer-from-scratch, phases/19-capstone-projects/31-tokenized-dataset-sliding-window
source_hash: 61eb8b567821c32e
---

## Tasks
type: task-table
from: phases/19-capstone-projects/30-bpe-tokenizer-from-scratch/code/main.py, phases/10-llms-from-scratch/01-tokenizers/docs/en.md, phases/10-llms-from-scratch/02-building-a-tokenizer/docs/en.md, phases/05-nlp-foundations-to-advanced/19-subword-tokenization/docs/en.md

| Tác vụ | Mã |
|---|---|
| Huấn luyện BPE cấp byte | `train(tokenizer, <corpus>, target_vocab_size=320)` |
| Encode với các token đặc biệt | `encode(tokenizer, text, allow_special=True)` |
| Decode các id thành văn bản | `decode(tokenizer, ids)` |
| Chuẩn hóa Unicode trước | `unicodedata.normalize("NFKC", text)` |
| Encode với tiktoken | `enc = tiktoken.get_encoding("cl100k_base")` rồi `enc.encode(text)` |
| Huấn luyện với HF tokenizers | `tokenizer.train(["corpus.txt"], trainer)` |
| Huấn luyện SentencePiece | `spm.SentencePieceTrainer.train(input="corpus.txt", vocab_size=8000)` |
| Tải một tokenizer mô hình | `AutoTokenizer.from_pretrained("meta-llama/Llama-3.1-8B")` |

## Tokenizer and data pipeline
type: architecture
from: phases/10-llms-from-scratch/02-building-a-tokenizer/docs/en.md, phases/19-capstone-projects/31-tokenized-dataset-sliding-window/docs/en.md

```arch
node | raw | 1,1 | Raw Text |
node | norm | 2,1 | Normalize | NFKC
node | pre | 3,1 | Pre-Tokenize | split into chunks
node | bpe | 4,1 | BPE Merge | merge table
node | spec | 4,2 | Special Tokens | fixed IDs
node | ids | 3,2 | Token IDs | flat list of ids
node | ds | 2,2 | PyTorch Dataset | windows of T+1 ids
node | dl | 1,2 | DataLoader | seeded shuffle, B x T
edge | raw | norm |
edge | norm | pre |
edge | pre | bpe |
edge | bpe | spec |
edge | spec | ids |
edge | ids | ds | slice
edge | ds | dl | batch
```

## Train BPE merges
type: annotated-code
lang: python
from: phases/19-capstone-projects/30-bpe-tokenizer-from-scratch/code/main.py

```python
tokenizer.initialize(specials)                 # 256 bytes, then specials
units = _build_initial_units(corpus)           # byte tuple -> word count
while tokenizer.vocab_size < target_vocab_size:
    pairs = _count_pairs(units)                # weighted by word count
    max_count = max(pairs.values())
    candidates = sorted(p for p, c in pairs.items() if c == max_count)
    best = candidates[0]                       # tie break on the pair
    if pairs[best] < 2:
        break                                  # no pair repeats
    new_id = tokenizer._add_token(
        tokenizer.vocab[best[0]] + tokenizer.vocab[best[1]]
    )                                          # next free id
    tokenizer.merges[best] = new_id            # order is the rank
    units = _apply_merge_to_corpus(units, best, new_id)
```

## Encode fresh text
type: flow
from: phases/19-capstone-projects/30-bpe-tokenizer-from-scratch/docs/en.md, phases/19-capstone-projects/30-bpe-tokenizer-from-scratch/code/main.py

1. **Các token đặc biệt**: với `allow_special=True`, các chuỗi đặc biệt nguyên văn nhận các id dành riêng.
2. **Pre-tokenize**: `_pretokenize` tách văn bản thành các dãy khoảng trắng và từ.
3. **Các byte**: mỗi chunk trở thành các id byte UTF-8 của nó.
4. **Thứ hạng**: tìm phép gộp có thứ hạng thấp nhất áp dụng cho chunk.
5. **Gộp**: thay cặp đó bằng id đã gộp của nó.
6. **Lặp lại**: dừng khi không phép gộp nào trong bảng áp dụng.
7. **Nối**: nối các id của tất cả các chunk theo thứ tự.

## Sliding window dataset
type: annotated-code
lang: python
from: phases/19-capstone-projects/31-tokenized-dataset-sliding-window/code/main.py

```python
usable = num_ids - (context_length + 1)        # count_windows
return 1 + usable // stride                    # 0 when usable < 0
start = index * self.stride                    # __getitem__
end = start + self.context_length + 1          # T+1 ids
window = self.ids[start:end]
return window[:-1].clone(), window[1:].clone()  # input, target
generator = torch.Generator()
generator.manual_seed(base_seed + epoch)       # same order on rerun
inputs, targets = next(iter(loader))           # (B, T) and (B, T)
```

## Algorithms and formulas
type: concepts
from: phases/10-llms-from-scratch/01-tokenizers/docs/en.md, phases/05-nlp-foundations-to-advanced/19-subword-tokenization/docs/en.md, phases/19-capstone-projects/31-tokenized-dataset-sliding-window/docs/en.md

- **BPE**: gộp cặp liền kề thường gặp nhất cho đến kích thước từ vựng mục tiêu.
- **BPE cấp byte**: từ vựng cơ sở đúng 256 byte. Không có token chưa biết.
- **WordPiece**: gộp theo `count(AB) / (count(A) * count(B))`. Các mảnh tiếp diễn nhận `##`.
- **Unigram**: bắt đầu lớn, cắt tỉa các token mà việc loại bỏ tăng log-likelihood corpus ít nhất.
- **SentencePiece**: huấn luyện BPE hoặc Unigram trên Unicode thô. Khoảng trắng là `▁`.
- **tiktoken**: bộ encode nhanh cho các từ vựng được xây dựng trước. Nó không huấn luyện.
- **Chi phí encode ngây thơ**: $O(n \cdot \lvert \text{merges} \rvert)$ cho một từ.
- **Số cửa sổ**: `max(0, 1 + (N - (T + 1)) // S)` cho N id, ngữ cảnh T, stride S.

## Defaults and numbers
type: defaults
from: phases/19-capstone-projects/30-bpe-tokenizer-from-scratch/docs/en.md, phases/05-nlp-foundations-to-advanced/19-subword-tokenization/docs/en.md, phases/10-llms-from-scratch/01-tokenizers/docs/en.md, phases/19-capstone-projects/31-tokenized-dataset-sliding-window/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Bảng chữ cái byte | 256 | Các id cho các byte 0x00 đến 0xFF |
| Từ vựng GPT-2 | 50,257 | 256 byte, 50,000 phép gộp, 1 token đặc biệt |
| Từ vựng BERT WordPiece | 30,522 | Tiền tố tiếp diễn `##` |
| Từ vựng Llama 3 | 128,256 | BPE cấp byte |
| Từ vựng GPT-4o | 200,019 | Encoding `o200k_base` |
| SentencePiece character_coverage | 0.9995 | 0.995 cho tiếng Nhật |
| SlidingWindowDataset stride | context_length | sử dụng khi stride là None |
| make_dataloader num_workers | 0 | cắt một tensor trong bộ nhớ |

## Troubleshooting
type: troubleshooting
from: phases/05-nlp-foundations-to-advanced/19-subword-tokenization/docs/en.md, phases/10-llms-from-scratch/02-building-a-tokenizer/docs/en.md, phases/19-capstone-projects/30-bpe-tokenizer-from-scratch/docs/en.md, phases/19-capstone-projects/30-bpe-tokenizer-from-scratch/code/main.py, phases/19-capstone-projects/31-tokenized-dataset-sliding-window/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Mô hình xuất rác sau triển khai | huấn luyện trên từ vựng A, triển khai với từ vựng B | kiểm tra hash file tokenizer trong CI |
| "hello" và " hello" nhận các id khác nhau | nhập nhằng khoảng trắng | đặt `add_special_tokens` và `add_prefix_space` rõ ràng |
| Mô hình chat cho rác | template chat khác huấn luyện | khớp định dạng huấn luyện chính xác |
| Văn bản phi Latin tốn nhiều token hơn 5-10x | Từ vựng nặng tiếng Anh | huấn luyện một từ vựng đa ngôn ngữ lớn hơn |
| Mẫu `\p{L}` thất bại | stdlib `re` không có escape thuộc tính Unicode | cài `regex` |
| Token đặc biệt encode thành các byte | `allow_special` tắt | truyền `allow_special=True` |
| `KeyError` id token chưa biết | id không có trong từ vựng | chỉ decode các id tokenizer này tạo |
| Cửa sổ cuối bị thiếu | đuôi ngắn hơn T+1 id | được dự kiến. Bộ cắt lát loại bỏ nó |

## Terms
type: glossary
from: phases/10-llms-from-scratch/01-tokenizers/docs/en.md, phases/10-llms-from-scratch/02-building-a-tokenizer/docs/en.md, phases/05-nlp-foundations-to-advanced/19-subword-tokenization/docs/en.md

- **BPE**: Byte Pair Encoding. Gộp lặp cặp thường gặp nhất.
- **NFKC**: chuẩn hóa Unicode. Chữ ghép "fi" trở thành "fi".
- **Bảng gộp**: danh sách có thứ tự các phép gộp cặp. Nó là tokenizer.
- **Pre-tokenization**: các quy tắc tách trước BPE, để các phép gộp ở trong các từ.
- **Fertility**: số token trung bình mỗi từ. 1.0 là hoàn hảo.
- **Tỷ lệ nén**: số token được tạo chia cho các byte đầu vào. Thấp hơn tốt hơn.
- **Template chat**: định dạng riêng theo mô hình từ các thông điệp đến một chuỗi token phẳng.
- **Các token đặc biệt**: các id dành riêng bỏ qua BPE, như [BOS], [EOS], [PAD].

## Questions
type: qa
from: phases/19-capstone-projects/30-bpe-tokenizer-from-scratch/docs/en.md, phases/10-llms-from-scratch/01-tokenizers/docs/en.md, phases/19-capstone-projects/31-tokenized-dataset-sliding-window/docs/en.md

- **Tại sao một bảng chữ cái byte?** Mọi đầu vào UTF-8 vừa từ vựng trước bất kỳ phép gộp nào. Không có token chưa biết.
- **Tại sao pre-tokenize?** Không có nó, các phép gộp vượt các ranh giới từ và lấp đầy từ vựng bằng các cụm từ.
- **Tại sao áp dụng các phép gộp theo thứ tự thứ hạng?** Encoding khi đó tất định và khớp huấn luyện.
- **Từ vựng lớn hay nhỏ?** Lớn cho các chuỗi ngắn hơn nhưng một ma trận embedding lớn hơn.
- **Tại sao seed việc xáo trộn?** Hai lần chạy khác nhau một siêu tham số khi đó thấy cùng thứ tự dữ liệu.

## Tips
type: tips
from: phases/19-capstone-projects/30-bpe-tokenizer-from-scratch/docs/en.md, phases/10-llms-from-scratch/01-tokenizers/docs/en.md, phases/19-capstone-projects/31-tokenized-dataset-sliding-window/docs/en.md, phases/05-nlp-foundations-to-advanced/19-subword-tokenization/docs/en.md

- Kiểm thử lượt đi-về trên văn bản chưa thấy, một emoji và một <|endoftext|> nguyên văn.
- Đo tỷ lệ nén trên văn bản giữ lại, không trên corpus huấn luyện.
- Encode corpus một lần tại thời điểm build, rồi cắt luồng id.
- Chèn các id <|endoftext|> giữa các tài liệu.
- Sử dụng một stride bằng độ dài ngữ cảnh cho một corpus lớn.
- Định cỡ từ vựng theo mô hình: 32k cho dưới 1B tham số, 50-100k cho 1-10B.
