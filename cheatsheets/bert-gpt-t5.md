---
id: bert-gpt-t5
title: BERT, GPT and T5 Compared
code: BG
subtitle: Chỉ encoder, chỉ decoder và encoder-decoder đặt cạnh nhau. Mục tiêu, mask, khối, giải mã và khi nào chọn mỗi loại.
hue: 32
sources: phases/07-transformers-deep-dive/05-full-transformer, phases/07-transformers-deep-dive/06-bert-masked-language-modeling, phases/07-transformers-deep-dive/07-gpt-causal-language-modeling, phases/07-transformers-deep-dive/08-t5-bart-encoder-decoder
source_hash: 074f078a03208c41
---

## Three families side by side
type: comparison
from: phases/07-transformers-deep-dive/05-full-transformer/docs/en.md, phases/07-transformers-deep-dive/06-bert-masked-language-modeling/docs/en.md, phases/07-transformers-deep-dive/07-gpt-causal-language-modeling/docs/en.md, phases/07-transformers-deep-dive/08-t5-bart-encoder-decoder/docs/en.md

| Yếu tố | BERT | GPT | T5 / BART |
|---|---|---|---|
| Chồng | Chỉ encoder | Chỉ decoder | Encoder và decoder |
| Attention | Hai chiều, không mask | Mask tam giác nhân quả | Encoder hai chiều, decoder nhân quả |
| Cross-attention | Không | Không | Q từ decoder, K/V từ encoder |
| Mục tiêu | MLM trên 15% token | Token tiếp theo, dịch một vị trí | Làm hỏng span hoặc khử nhiễu |
| Dự đoán | $P(x_{\text{masked}} \mid x_{\text{unmasked}})$ | $P(x_t \mid x_{<t})$ | Span mục tiêu hoặc chuỗi sạch |
| Sinh văn bản | Không | Có, từng token | Có, từ đầu ra encoder |
| Tốt nhất cho | Phân loại, truy xuất, NER | Chat, mã, suy luận | Dịch, giọng nói thành văn bản |
| Ví dụ | BERT, DeBERTa, ModernBERT | GPT, Llama, Qwen | T5, BART, Whisper |

## Block wiring
type: architecture
from: phases/07-transformers-deep-dive/05-full-transformer/docs/en.md, phases/07-transformers-deep-dive/08-t5-bart-encoder-decoder/docs/en.md

```arch
node | src | 1,1 | Source tokens | embed + position | client
node | enc | 2,1 | Encoder block | LN, self MHA, LN, FFN | process
node | encout | 3,1 | Encoder output | (N_src, d_model), runs once | store
node | tgt | 1,2 | Target tokens | shift by one | client
node | self | 2,2 | Masked self-attention | sublayer 1 | process
node | cross | 3,2 | Cross-attention | sublayer 2 | process
node | ffn | 4,2 | FFN | sublayer 3 | process
node | logits | 4,1 | Next-token logits | final LN + projection | model
edge | src | enc |
edge | enc | encout |
edge | tgt | self |
edge | self | cross |
edge | encout | cross | K, V
edge | cross | ffn |
edge | ffn | logits |
```

## One encoder-decoder forward pass
type: flow
from: phases/07-transformers-deep-dive/05-full-transformer/docs/en.md, phases/07-transformers-deep-dive/05-full-transformer/code/main.py, phases/07-transformers-deep-dive/08-t5-bart-encoder-decoder/docs/en.md

1. **Embedding**: token trở thành vector. Thêm RoPE hoặc tín hiệu vị trí hình sin.
2. **Encoder**: mỗi khối chạy self-attention pre-norm, rồi FFN pre-norm, mỗi cái với residual.
3. **Đầu ra encoder**: encoder chạy một lần mỗi đầu vào. Cache nó cho đầu vào dài.
4. **Self-attention decoder**: có mask, nên vị trí `i` chỉ thấy các vị trí đến `i`.
5. **Cross-attention decoder**: nơi duy nhất thông tin encoder đi vào decoder.
6. **FFN decoder**: rồi LN cuối trước phép chiếu đầu ra.
7. **Kiểm tra**: nguồn 6 token và mục tiêu 5 token cho hình dạng đầu ra `(5, vocab)`.

## Tasks in the lesson code
type: task-table
from: phases/07-transformers-deep-dive/05-full-transformer/code/main.py, phases/07-transformers-deep-dive/06-bert-masked-language-modeling/code/main.py, phases/07-transformers-deep-dive/07-gpt-causal-language-modeling/code/main.py, phases/07-transformers-deep-dive/08-t5-bart-encoder-decoder/code/main.py

| Tác vụ | Mã |
|---|---|
| Masking BERT 80/10/10 | `create_mlm_batch(tokens, vocab_size)` |
| Che toàn bộ từ | `whole_word_mlm(tokens, spans, vocab_size)` |
| Causal mask GPT | `causal_mask(n)` |
| Next-token loss | `cross_entropy_shifted(logits, target_ids)` |
| Làm hỏng span T5 | `corrupt_spans(tokens, mask_rate=0.15)` |
| Dựng lại bản gốc | `round_trip(source, target)` |
| Một khối encoder | `encoder_block(x, p)` |
| Một khối decoder | `decoder_block(x, enc_out, p)` |

## Load each family
type: annotated-code
lang: python
from: phases/07-transformers-deep-dive/06-bert-masked-language-modeling/docs/en.md, phases/07-transformers-deep-dive/07-gpt-causal-language-modeling/docs/en.md, phases/07-transformers-deep-dive/08-t5-bart-encoder-decoder/docs/en.md

```python
tok = AutoTokenizer.from_pretrained("answerdotai/ModernBERT-base")
model = AutoModel.from_pretrained("answerdotai/ModernBERT-base")
out = model(**inputs).last_hidden_state   # (1, N, 768), embeddings only
model = AutoModelForCausalLM.from_pretrained("<model>")
out = model.generate(**inputs, max_new_tokens=64,
    temperature=0.7, top_p=0.9, do_sample=True)   # sample a reply
model = T5ForConditionalGeneration.from_pretrained("google/flan-t5-base")
inputs = tok("translate English to French: <text>", return_tensors="pt")   # task name in the input
out = model.generate(**inputs, max_new_tokens=32)
print(tok.decode(out[0], skip_special_tokens=True))
```

## Pretraining objectives
type: concepts
from: phases/07-transformers-deep-dive/06-bert-masked-language-modeling/docs/en.md, phases/07-transformers-deep-dive/07-gpt-causal-language-modeling/docs/en.md, phases/07-transformers-deep-dive/08-t5-bart-encoder-decoder/docs/en.md

- **MLM**: chọn 15% token. 80% thành `[MASK]`, 10% ngẫu nhiên, 10% không đổi.
- **Nhãn**: token gốc tại vị trí được chọn. -100 tại mọi vị trí khác.
- **NSP**: dự đoán câu B có theo sau A không. RoBERTa cho thấy nó gây hại. Encoder hiện đại bỏ nó.
- **LM nhân quả**: đầu vào `[t1, t2, t3]`, mục tiêu `[t2, t3, t4]`. Cộng $-\log P$ trên các vị trí.
- **Causal mask**: $M_{ij} = 0$ nếu $j \le i$, nếu không $-\infty$. Cộng nó trước softmax.
- **Làm hỏng span**: span có độ dài trung bình 3, tổng cộng 15%, mỗi span thay bằng `<extra_id_0>`, `<extra_id_1>`.
- **Mục tiêu T5**: chỉ các span bị làm hỏng, mỗi span sau sentinel của nó.
- **BART**: năm hàm nhiễu. Decoder dựng lại toàn bộ chuỗi gốc.

## Decoding strategies
type: command-table
from: phases/07-transformers-deep-dive/07-gpt-causal-language-modeling/docs/en.md, phases/07-transformers-deep-dive/07-gpt-causal-language-modeling/code/main.py, phases/07-transformers-deep-dive/08-t5-bart-encoder-decoder/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `sample_greedy(probs)` | Argmax mỗi bước. Hoàn thành mã, tác vụ xác định |
| `sample_temperature(logits, t, rng)` | Chia logits cho T. T cao hơn cho đa dạng hơn |
| `sample_top_k(logits, k, rng)` | Chỉ lấy mẫu từ k token hàng đầu |
| `sample_top_p(logits, p, rng)` | Tập nhỏ nhất có xác suất tích lũy ít nhất p |
| `sample_min_p(logits, min_p, rng)` | Giữ token có `p >= min_p * max_p` |
| Beam search | Chiều rộng 4 đến 5 cho dịch và tóm tắt |
| Speculative decoding | Mô hình nháp đề xuất N token. Mô hình lớn xác minh |

## Block: 2017 against 2026
type: comparison
from: phases/07-transformers-deep-dive/05-full-transformer/docs/en.md

| Thành phần | Khối 2017 | Khối 2026 |
|---|---|---|
| Chuẩn hóa | LayerNorm, post-norm | RMSNorm, pre-norm |
| Hàm kích hoạt FFN | ReLU | SwiGLU |
| Hệ số mở rộng FFN | 4× | 2.6× (ba ma trận) |
| Vị trí | Tuyệt đối hình sin | RoPE |
| Attention | MHA đầy đủ | GQA (hoặc MLA) |
| Số hạng bias | Có | Không |

## Defaults in the code
type: defaults
from: phases/07-transformers-deep-dive/05-full-transformer/code/main.py, phases/07-transformers-deep-dive/06-bert-masked-language-modeling/code/main.py, phases/07-transformers-deep-dive/07-gpt-causal-language-modeling/code/main.py, phases/07-transformers-deep-dive/08-t5-bart-encoder-decoder/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `mask_prob` | 0.15 | Tỷ lệ chọn BERT |
| `IGNORE_INDEX` | -100 | Nhãn tại vị trí không được chọn |
| `mask_rate` | 0.15 | Tỷ lệ token T5 trong span |
| `mean_span` | 3.0 | Độ dài span trung bình T5 |
| `mask_token` | `<mask>` | Token che và điền BART |
| `layer_norm` eps | 1e-5 | Trừ trung bình |
| `rms_norm` eps | 1e-6 | Không trừ trung bình |
| `temperature` | 1.0 | `softmax`, top-k, top-p, min-p |

## Use each family when
type: tips
from: phases/07-transformers-deep-dive/05-full-transformer/docs/en.md, phases/07-transformers-deep-dive/06-bert-masked-language-modeling/docs/en.md, phases/07-transformers-deep-dive/07-gpt-causal-language-modeling/docs/en.md, phases/07-transformers-deep-dive/08-t5-bart-encoder-decoder/docs/en.md

- Dùng BERT cho phân loại, embedding, NER, NLI và reranker RAG. Nó chạy nhanh hơn decoder 5 đến 10× trên mỗi token.
- Không dùng BERT để sinh. Encoder không thể tạo token tự hồi quy.
- Dùng GPT để sinh, chat, mã và suy luận. Chỉ decoder mở rộng quy mô thuận lợi nhất.
- Dùng min-p + temperature 0.7 làm mặc định cho mô hình trọng số mở.
- Dùng T5 hoặc BART khi đầu vào là chuỗi nguồn rõ ràng: dịch, giọng nói, tác vụ có cấu trúc.
- Dùng beam search với encoder-decoder. Phân phối đầu ra hẹp hơn chat.
- Tóm tắt và trích xuất hoạt động với encoder-decoder hoặc chỉ decoder.

## Troubleshooting
type: troubleshooting
from: phases/07-transformers-deep-dive/05-full-transformer/docs/en.md, phases/07-transformers-deep-dive/06-bert-masked-language-modeling/docs/en.md, phases/07-transformers-deep-dive/07-gpt-causal-language-modeling/docs/en.md, phases/07-transformers-deep-dive/08-t5-bart-encoder-decoder/docs/en.md

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| Mô hình thất bại khi không có `[MASK]` lúc fine-tune | Huấn luyện trên 100% `[MASK]` | Dùng quy tắc 80/10/10 |
| Mô hình gian lận bằng cách nhìn câu trả lời | Không causal mask | Thêm tam giác `-inf` trước softmax |
| Trọng số tương lai không đúng bằng không | Softmax không bao giờ xuất ra giá trị đúng bằng không | Đặt `-inf` vào điểm số tương lai |
| Gradient biến mất trong chồng sâu | Không kết nối residual | Dùng `x + sublayer(x)` |
| Activation bùng nổ sau 12 lớp | Post-norm | Chuyển sang pre-norm |
| Span bị làm hỏng không dựng lại | Lệch một vị trí trong quản lý span | Chạy kiểm tra đi về |
| Decode chậm trên đầu vào dài | Encoder chạy lại mỗi bước | Cache đầu ra encoder |

## Questions
type: qa
from: phases/07-transformers-deep-dive/05-full-transformer/docs/en.md, phases/07-transformers-deep-dive/06-bert-masked-language-modeling/docs/en.md, phases/07-transformers-deep-dive/07-gpt-causal-language-modeling/docs/en.md, phases/07-transformers-deep-dive/08-t5-bart-encoder-decoder/docs/en.md

- **Tại sao BERT dùng được ngữ cảnh bên phải?** Encoder không có causal mask.
- **Tại sao huấn luyện GPT song song?** Một lượt cho N next-token loss. Suy luận vẫn tuần tự.
- **Bao nhiêu tham số trong một khối?** MHA là `4 · d²`. FFN SwiGLU khoảng `3rd²`.
- **Tại sao pretraining T5 rẻ hơn BART?** T5 chỉ decode các span. BART decode toàn bộ chuỗi.
- **Mô hình embedding có phải BERT không?** Có. Cùng encoder, contrastive loss.
