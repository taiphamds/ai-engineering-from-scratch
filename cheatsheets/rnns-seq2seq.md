---
id: rnns-seq2seq
title: RNNs, Seq2Seq and N-gram Models
code: RS
subtitle: TextCNN, LSTM và GRU, encoder-decoder với teacher forcing, beam search, BLEU, Kneser-Ney và tại sao attention thắng.
hue: 330
sources: phases/05-nlp-foundations-to-advanced/08-cnns-rnns-for-text, phases/05-nlp-foundations-to-advanced/09-sequence-to-sequence, phases/05-nlp-foundations-to-advanced/11-machine-translation, phases/05-nlp-foundations-to-advanced/16-text-generation-pre-transformer, phases/07-transformers-deep-dive/01-why-transformers
source_hash: 534e047c38ab5109
---

## Seq2seq encoder-decoder
type: architecture
from: phases/05-nlp-foundations-to-advanced/09-sequence-to-sequence/docs/en.md

```arch
node | src | 1,1 | Source tokens | src ids | client
node | enc | 2,1 | Encoder GRU | outputs, hidden | model
node | ctx | 3,1 | Context vector | final hidden state | store
node | bos | 1,2 | bos_id token | then the last token | client
node | dec | 2,2 | Decoder GRU | one step at a time | model
node | out | 3,2 | Vocabulary logits | argmax or beam | process
edge | src | enc |
edge | enc | ctx | bottleneck
edge | ctx | dec | init hidden
edge | bos | dec | input_token
edge | dec | out |
edge | out | bos | feed back
```

## Core formulas
type: concepts
from: phases/05-nlp-foundations-to-advanced/08-cnns-rnns-for-text/docs/en.md, phases/05-nlp-foundations-to-advanced/16-text-generation-pre-transformer/docs/en.md, phases/05-nlp-foundations-to-advanced/11-machine-translation/docs/en.md, phases/07-transformers-deep-dive/01-why-transformers/docs/en.md

- **RNN**: $h_t = f(W x_t + U h_{t-1} + b)$. W, U và b được chia sẻ theo thời gian.
- **LSTM**: các gate input, forget và output cộng một trạng thái cell. Các gradient ổn định.
- **GRU**: hai gate. Độ chính xác tương tự, ít tham số hơn.
- **TextCNN**: một bộ lọc độ rộng k là một k-gram có thể học. Max-pool toàn cục mỗi bộ lọc.
- **N-gram**: $P(w \mid \mathrm{ctx}) = \mathrm{count}(\mathrm{ctx}, w) / \mathrm{count}(\mathrm{ctx})$
- **Perplexity**: $\exp(-\frac{1}{N} \sum_i \log P(w_i \mid \mathrm{ctx}_i))$. Thấp hơn tốt hơn.
- **Kneser-Ney**: chiết khấu tuyệt đối cộng xác suất tiếp diễn cho bậc thấp hơn.
- **BLEU**: precision n-gram cho n từ 1 đến 4, trung bình nhân, mức phạt ngắn gọn. 0 đến 100.

## Tasks in code
type: task-table
span: 2
from: phases/05-nlp-foundations-to-advanced/08-cnns-rnns-for-text/code/main.py, phases/05-nlp-foundations-to-advanced/09-sequence-to-sequence/docs/en.md, phases/05-nlp-foundations-to-advanced/11-machine-translation/code/main.py, phases/05-nlp-foundations-to-advanced/16-text-generation-pre-transformer/docs/en.md, phases/07-transformers-deep-dive/01-why-transformers/code/main.py

| Tác vụ | Mã |
|---|---|
| Gradient còn lại sau N bước | `vanishing_gradient_sim(seq_len, recurrent_weight=0.9)` |
| Giải mã không có giáo viên | `greedy_decode(encoder, decoder, src, bos_id, eos_id, max_len=50)` |
| BLEU đồ chơi | `simple_bleu(hypothesis, reference, max_n=4)` |
| F-score ký tự | `chrf(hypothesis, reference, n=6, beta=2)` |
| Đếm các trigram | `train_ngram(corpus_tokens, n=3)` |
| Mô hình bigram được làm trơn | `kneser_ney_bigram_model(corpus_tokens, discount=0.75)` |
| Chấm điểm văn bản giữ lại | `perplexity(prob_fn, sentences)` |
| Độ sâu tuần tự so với song song | `rnn_style(xs, decay=0.9)` so với `attention_style(xs)` |

## Train with teacher forcing
type: annotated-code
lang: python
from: phases/05-nlp-foundations-to-advanced/09-sequence-to-sequence/docs/en.md

```python
_, hidden = encoder(src)                        # context vector
input_token = torch.full((batch_size, 1), bos_id, dtype=torch.long)
loss_fn = nn.CrossEntropyLoss(ignore_index=0)   # skip padding
for t in range(tgt_len):
    logits, hidden = decoder(input_token, hidden)
    loss += loss_fn(logits.squeeze(1), tgt[:, t])
    use_teacher = torch.rand(1).item() < teacher_forcing_ratio
    if use_teacher:
        input_token = tgt[:, t].unsqueeze(1)    # ground truth at t-1
    else:
        input_token = logits.argmax(dim=-1)     # own prediction
loss.backward()
```

## TextCNN forward pass
type: annotated-code
lang: python
from: phases/05-nlp-foundations-to-advanced/08-cnns-rnns-for-text/docs/en.md

```python
x = self.embed(token_ids).transpose(1, 2)  # [batch, embed_dim, seq_len]
for conv in self.convs:                    # one per width in (2, 3, 4)
    c = F.relu(conv(x))
    p = F.max_pool1d(c, c.size(2)).squeeze(2)  # strongest activation
    pooled.append(p)
h = torch.cat(pooled, dim=1)               # fixed size for any length
out, _ = self.lstm(x)                      # LSTM classifier instead
pooled = out.max(dim=1).values             # max-pool beats last state
```

## Translate and score
type: annotated-code
lang: python
from: phases/05-nlp-foundations-to-advanced/11-machine-translation/docs/en.md

```python
model_id = "facebook/nllb-200-distilled-600M"
tok = AutoTokenizer.from_pretrained(model_id, src_lang="eng_Latn")
out = model.generate(**inputs,
    forced_bos_token_id=tok.convert_tokens_to_ids("fra_Latn"),  # target
    num_beams=5, length_penalty=1.0, max_new_tokens=64)
print(tok.batch_decode(out, skip_special_tokens=True)[0])
bleu = sacrebleu.corpus_bleu(hypotheses, references)
chrf = sacrebleu.corpus_chrf(hypotheses, references)
```

## Defaults and numbers
type: defaults
from: phases/05-nlp-foundations-to-advanced/09-sequence-to-sequence/docs/en.md, phases/05-nlp-foundations-to-advanced/08-cnns-rnns-for-text/docs/en.md, phases/05-nlp-foundations-to-advanced/11-machine-translation/docs/en.md, phases/05-nlp-foundations-to-advanced/16-text-generation-pre-transformer/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `teacher_forcing_ratio` | 0.9 | Bắt đầu tại 1.0, giảm dần về ~0.5 |
| Độ rộng beam | 3-5 | MT sử dụng 4-5 cho nội dung chung |
| KN `discount` | 0.75 | Trừ khỏi mọi số đếm bigram |
| Các bộ lọc TextCNN | 64 | Các độ rộng (2, 3, 4), dropout 0.3 |
| `0.9 ^ 100` | 2.7e-5 | Gradient còn lại sau 100 bước |
| Độ chính xác sao chép tại độ dài 40 | 23% | 98% tại độ dài 5. Nút thắt |
| Các dải BLEU | 30 | 40 là tốt, 50 xuất sắc, dưới 1 là nhiễu |
| Perplexity KN 4-gram, Brown | 140 | Một LM transformer đạt 15-30 |

## Troubleshooting
type: troubleshooting
from: phases/05-nlp-foundations-to-advanced/09-sequence-to-sequence/docs/en.md, phases/05-nlp-foundations-to-advanced/08-cnns-rnns-for-text/docs/en.md, phases/05-nlp-foundations-to-advanced/11-machine-translation/docs/en.md, phases/05-nlp-foundations-to-advanced/16-text-generation-pre-transformer/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Drift trên các đầu ra dài | Exposure bias | Scheduled sampling, giảm dần tỷ lệ |
| Các đầu vào dài mất chi tiết | Một vector ngữ cảnh cố định | Attention trên tất cả các trạng thái encoder |
| RNN đơn giản không học phạm vi dài | Tiêu biến gradient | Sử dụng một LSTM hoặc GRU |
| Đầu ra tham lam lặp lại và lặp vòng | Cam kết với mỗi token | Beam search, độ rộng 4-5 |
| Đầu ra sai ngôn ngữ | Sinh lệch mục tiêu | Kiểm tra `forced_bos_token_id`, chạy nhận dạng ngôn ngữ |
| Đầu vào ngắn cho đầu ra dài | Mức phạt độ dài dưới ~5 token | Giới hạn độ dài theo độ dài nguồn |
| Đầu ra trôi chảy với các sự kiện mới | Ảo giác | Giải mã có ràng buộc, đánh giá con người |
| N-gram cho xác suất 0 | N-gram chưa thấy | Làm trơn với Kneser-Ney |

## Use X when
type: qa
from: phases/05-nlp-foundations-to-advanced/08-cnns-rnns-for-text/docs/en.md, phases/05-nlp-foundations-to-advanced/09-sequence-to-sequence/docs/en.md, phases/05-nlp-foundations-to-advanced/16-text-generation-pre-transformer/docs/en.md, phases/07-transformers-deep-dive/01-why-transformers/docs/en.md, phases/05-nlp-foundations-to-advanced/11-machine-translation/docs/en.md

- **TextCNN?** Biên và trên thiết bị. Nó nhỏ hơn một transformer 10-100x.
- **LSTM?** Văn bản streaming, từng token một. BiLSTM-CRF cho 1k-10k câu được gán nhãn.
- **RNN seq2seq?** Gần như không bao giờ. Chỉ dịch streaming hoặc sinh trên thiết bị.
- **N-gram LM?** Tự hoàn thành trên thiết bị, chấm điểm lại, và một baseline trước bất kỳ LM neural nào.
- **Transformer?** Mọi thứ khác. Độ sâu tuần tự là 1, không phải N. Bộ nhớ là $O(N^2)$.
- **BLEU hay chrF?** Báo cáo cả hai. chrF đếm tốt hơn trên các ngôn ngữ giàu hình thái.

## Abbreviations
type: glossary
from: phases/05-nlp-foundations-to-advanced/08-cnns-rnns-for-text/docs/en.md, phases/05-nlp-foundations-to-advanced/09-sequence-to-sequence/docs/en.md, phases/05-nlp-foundations-to-advanced/11-machine-translation/docs/en.md, phases/07-transformers-deep-dive/01-why-transformers/docs/en.md

- **LSTM**: RNN có gate với các gate input, forget và output và một trạng thái cell.
- **GRU**: RNN có gate với hai gate.
- **NMT**: MT neural. Encoder-decoder transformer được huấn luyện trên văn bản song song.
- **NLLB**: No Language Left Behind. Một họ mô hình MT 200 ngôn ngữ.
- **chrF**: F-score cấp ký tự.
- **SSM**: mô hình không gian trạng thái. Phép truy hồi với huấn luyện song song.

## Tips
type: tips
from: phases/05-nlp-foundations-to-advanced/11-machine-translation/docs/en.md, phases/05-nlp-foundations-to-advanced/16-text-generation-pre-transformer/docs/en.md

- Luôn sử dụng `sacrebleu`. Mã BLEU của riêng bạn cho các điểm bạn không thể so sánh.
- Đưa ít nhất hai họ chỉ số vào sử dụng. COMET là mặc định nơi chất lượng quan trọng.
- Hiệu chuẩn mỗi chỉ số trên 50-100 ví dụ được con người gán nhãn.
- Chỉ so sánh perplexity dưới tokenization giống hệt.
- Một vài nghìn cặp song song sạch đánh bại một vài trăm nghìn cặp nhiễu.
