---
id: scaling-laws-pretraining
title: Scaling Laws and Pre-Training
code: SL
subtitle: Toán Chinchilla, huấn luyện vượt mức, pipeline dữ liệu từ văn bản thô đến các batch được đóng gói, và một vòng lặp huấn luyện GPT nhỏ.
hue: 12
sources: phases/07-transformers-deep-dive/13-scaling-laws, phases/10-llms-from-scratch/03-data-pipelines, phases/10-llms-from-scratch/04-pre-training-mini-gpt
source_hash: b09c039a81d2efa9
---

## Data pipeline
type: architecture
from: phases/10-llms-from-scratch/03-data-pipelines/docs/en.md

```arch
node | raw | 1,1 | Raw text | Common Crawl ~250 TB raw | store
node | html | 2,1 | HTML strip | visible text only | process
node | lang | 3,1 | Language detection | lid.176.bin, 0.8 confidence | process
node | qual | 4,1 | Quality filter | perplexity or heuristics | process
node | dedup | 4,2 | Deduplication | MinHash + LSH | process
node | pii | 3,2 | PII removal | regex and NER | process
node | pack | 2,2 | Tokenize + pack | EOS between docs | process
node | load | 1,2 | DataLoader | shuffled batches | queue
edge | raw | html |
edge | html | lang |
edge | lang | qual |
edge | qual | dedup |
edge | dedup | pii |
edge | pii | pack |
edge | pack | load | sequences, masks
```

## Formulas
type: concepts
from: phases/07-transformers-deep-dive/13-scaling-laws/docs/en.md, phases/10-llms-from-scratch/03-data-pipelines/docs/en.md, phases/10-llms-from-scratch/04-pre-training-mini-gpt/docs/en.md

- **Tính toán**: $C \approx 6 \times N \times D$ FLOP cho một transformer tiêu chuẩn.
- **Hoffmann loss**: $L(N, D) = \frac{A}{N^\alpha} + \frac{B}{D^\beta} + E$
- **Các hằng số được khớp**: $\alpha \approx 0.34$, $\beta \approx 0.28$, $E \approx 1.69$, $A \approx 406$, $B \approx 411$.
- **Tối ưu tính toán**: $N_{\text{opt}} \sim C^{0.5}$, $D_{\text{opt}} \sim C^{0.5}$, $D/N \approx 20$.
- **Jaccard**: các shingle chung trên tất cả các shingle. Loại bỏ một bản sao trên 0.8.
- **Tỷ lệ nén**: ký tự mỗi token. Tiếng Anh khoảng 3-4.
- **Loss bắt đầu**: khoảng $\ln(V)$. Một bộ từ vựng byte 256 token bắt đầu tại 5.55.
- **Tỷ lệ attention**: chia cho $\sqrt{d_k}$. Với 64 chiều đó là 8.

## Models against Chinchilla
type: comparison
from: phases/07-transformers-deep-dive/13-scaling-laws/docs/en.md, phases/10-llms-from-scratch/03-data-pipelines/docs/en.md

| Yếu tố | GPT-3 | Chinchilla | Llama 3 8B |
|---|---|---|---|
| Các tham số | 175B | 70B | 8B |
| Token | ~300B | 1.4T | 15T |
| Token mỗi tham số | Khoảng 1.7 | Khoảng 20 | 1,875 |
| Phán quyết | Huấn luyện thiếu | Tối ưu tính toán theo thiết kế | 94× vượt tối ưu |
| Tại sao | Các luật Kaplan: đẩy N mạnh | Tối thiểu hóa loss mỗi FLOP | Serve rẻ ở quy mô lớn |

## Compute-optimal against over-trained
type: comparison
from: phases/07-transformers-deep-dive/13-scaling-laws/docs/en.md, phases/07-transformers-deep-dive/13-scaling-laws/code/main.py

| Yếu tố | Tối ưu Chinchilla | Huấn luyện vượt mức |
|---|---|---|
| Tối thiểu hóa | Loss huấn luyện mỗi FLOP huấn luyện | Tổng chi phí với suy luận |
| Token mỗi tham số | Khoảng 20 | 100 đến 500, theo khối lượng serving |
| Chi phí trả | Một lần, khi huấn luyện | FLOP pretrain bổ sung một lần |
| Chi phí suy luận | Cao hơn, N lớn hơn | Thấp hơn, N nhỏ hơn |
| Kiểm tra mã | `compute_optimal(C)` | `chinchilla_loss(N_under, D_over)` |
| Ví dụ | Chinchilla 70B trên 1.4T | Llama 3 8B trên 15T |

## Run the data pipeline
type: annotated-code
lang: python
from: phases/10-llms-from-scratch/03-data-pipelines/code/main.py

```python
raw_docs = generate_sample_corpus()
cleaned_docs = [clean_text(doc) for doc in raw_docs]   # strip HTML, URLs, spaces
filtered_docs = [doc for doc in cleaned_docs if quality_filter(doc)]   # length, caps, symbols
deduped_docs, num_removed = deduplicate(filtered_docs, threshold=0.8)   # MinHash + LSH
tokenizer = SimpleTokenizer()
tokenizer.train_bpe(all_text, num_merges=100)
token_ids = tokenize_corpus(deduped_docs, tokenizer)   # adds eos_id after each doc
sequences, masks = pack_sequences(token_ids, seq_length, pad_id=0)   # seq_length 128
loader = PreTrainingDataLoader(sequences, masks, batch_size)   # batch_size 4, shuffled
stats = compute_statistics(deduped_docs, token_ids, sequences, tokenizer.vocab_size())
```

## One training step
type: flow
from: phases/10-llms-from-scratch/04-pre-training-mini-gpt/docs/en.md, phases/10-llms-from-scratch/04-pre-training-mini-gpt/code/main.py

1. **Batch**: lấy `seq_len + 1` token. Các đầu vào bỏ token cuối. Các mục tiêu bỏ token đầu.
2. **Mask**: `np.triu(np.full((seq_len, seq_len), -1e9), k=1)` chặn các vị trí tương lai.
3. **Truyền xuôi**: các embedding, tất cả các khối, LayerNorm cuối. Các logit sử dụng `token_embed.T`.
4. **Loss**: `cross_entropy_loss(logits, target_ids)` với một log-softmax đã trừ giá trị tối đa.
5. **Truyền ngược**: tính các gradient cho tất cả các tham số.
6. **Cập nhật**: `block.ffn.W1 -= lr * gW1` và tương tự cho mỗi tensor.
7. **Lịch**: GPT-2 warmup trong 2,000 bước, rồi giảm cosine.

## Functions in the lessons
type: task-table
from: phases/07-transformers-deep-dive/13-scaling-laws/code/main.py, phases/10-llms-from-scratch/03-data-pipelines/code/main.py, phases/10-llms-from-scratch/04-pre-training-mini-gpt/code/main.py, phases/10-llms-from-scratch/04-pre-training-mini-gpt/docs/en.md

| Tác vụ | Mã |
|---|---|
| Dự đoán loss | `chinchilla_loss(N, D)` |
| Tìm N và D tối ưu | `compute_optimal(C_flops, n_grid=200)` |
| Các shingle từ | `get_shingles(text, k=5)` |
| Đưa một chữ ký vào bucket | `lsh_buckets(signature, bands=16)` |
| Huấn luyện GPT tí hon | `train_mini_gpt(corpus, num_steps=200)` |
| Các số đếm họ GPT-2 | `parameter_breakdown()` |
| Bộ nhớ trọng số và KV | `memory_estimate()` |

## Defaults
type: defaults
from: phases/10-llms-from-scratch/03-data-pipelines/code/main.py, phases/10-llms-from-scratch/04-pre-training-mini-gpt/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `min_words` | 50 | Loại bỏ các trang sơ khai |
| `max_ratio_caps` | 0.3 | Loại bỏ spam TOÀN CHỮ HOA |
| `max_ratio_special` | 0.1 | Loại bỏ nhiễu ký hiệu |
| `num_hashes` | 128 | Độ dài chữ ký MinHash |
| `bands` | 16 | Nhiều band hơn cho recall cao hơn |
| `threshold` | 0.8 | Ngưỡng cắt Jaccard cho một bản trùng lặp |
| `vocab_size` | 50257 | `MiniGPT` với 768 chiều, 12 head, 12 lớp |
| `max_seq_len` | 1024 | Cửa sổ ngữ cảnh GPT-2 |

## Troubleshooting
type: troubleshooting
from: phases/10-llms-from-scratch/03-data-pipelines/docs/en.md, phases/10-llms-from-scratch/04-pre-training-mini-gpt/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Mô hình lặp các đoạn nguyên văn | Các bản trùng lặp trong dữ liệu | Khử trùng lặp MinHash, khoảng 38% dữ liệu web |
| Đầu ra có các thẻ HTML | Văn bản web thô | Loại bỏ HTML trước huấn luyện |
| Các tài liệu rò rỉ vào nhau | Các tài liệu được đóng gói chia sẻ attention | Sử dụng một mask chéo khối |
| Mức sử dụng chuỗi dưới 90% | Lãng phí padding | Đóng gói các tài liệu với EOS giữa chúng |
| Điểm tiếng Anh dưới độ tin cậy 0.8 | Không phải tiếng Anh sạch | Lọc bỏ tài liệu |
| Mô hình phân kỳ sớm | Learning rate cao lúc bắt đầu | Warmup learning rate |
| `exp` tràn đến vô cực | Các logit lớn | Trừ giá trị tối đa trước exp |
| Các gradient tiêu biến gần khối 1 | Không có đường residual | Thêm `x + sublayer(x)` |

## GPT-2 Small numbers
type: concepts
from: phases/10-llms-from-scratch/04-pre-training-mini-gpt/docs/en.md

- **Tổng**: 124,438,272 tham số với buộc trọng số.
- **Các embedding token**: (50257, 768) là 38,597,376.
- **Mỗi khối**: 7,080,960. Attention 2,359,296 và FFN 4,718,592.
- **Các head**: 12 head có 64 chiều. FFN đi từ 768 đến 3,072.
- **Buộc trọng số**: head dùng lại embedding token. Tiết kiệm 38M.
- **KV cache**: 18,432 giá trị mỗi token. Khoảng 75MB tại 1024 token trong FP32.
- **Khởi tạo**: các trọng số sử dụng độ lệch chuẩn 0.02.

## Use scaling laws to decide
type: tips
from: phases/07-transformers-deep-dive/13-scaling-laws/docs/en.md, phases/10-llms-from-scratch/03-data-pipelines/docs/en.md

- Dưới 20 token mỗi tham số mô hình nền, dự kiến một fine-tune bão hòa.
- Khi suy luận chiếm phần lớn ngân sách, chọn một mô hình nhỏ hơn được huấn luyện lâu hơn.
- Vượt 1000× tối ưu Chinchilla, các thay đổi log-loss trở thành nhiễu.
- Lập kế hoạch ngân sách đối chiếu với loss liên tục. Các bước nhảy benchmark thường là artifact của bộ chấm.
- Dữ liệu tốt hơn, Muon và MoE dịch chuyển các hằng số, không phải hình dạng.
- Dự kiến một trần dữ liệu: ~5 đến 10 nghìn tỷ token tiếng Anh chất lượng cao.
- Hỗn hợp Llama 3: 50% web, 25% mã, 13% sách và bài báo, 8% toán, 4% đa ngôn ngữ.

## Questions
type: qa
from: phases/07-transformers-deep-dive/13-scaling-laws/docs/en.md, phases/10-llms-from-scratch/03-data-pipelines/docs/en.md, phases/10-llms-from-scratch/04-pre-training-mini-gpt/docs/en.md

- **$E$ là gì?** Loss không thể giảm. Entropy của chính dữ liệu.
- **Tại sao huấn luyện vượt mức?** Bạn trả chi phí huấn luyện một lần và chi phí suy luận mãi mãi.
- **Tại sao không pad mỗi tài liệu?** Padding lãng phí tính toán. Đóng gói các tài liệu và mask.
- **Tại sao decode chậm?** Nó phụ thuộc bộ nhớ. Prefill phụ thuộc tính toán.
