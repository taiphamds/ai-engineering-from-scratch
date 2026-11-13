# Evidence: cheatsheets/rnns-seq2seq.md

Abbreviations: R08 = phases/05-nlp-foundations-to-advanced/08-cnns-rnns-for-text, S09 = phases/05-nlp-foundations-to-advanced/09-sequence-to-sequence, M11 = phases/05-nlp-foundations-to-advanced/11-machine-translation, G16 = phases/05-nlp-foundations-to-advanced/16-text-generation-pre-transformer, W07 = phases/07-transformers-deep-dive/01-why-transformers. d = docs/en.md, c = code/main.py.

## Seq2seq encoder-decoder (architecture, 6 nodes, 6 edges)
- Các token nguồn là các id src được embed: S09/d:51-52
- Encoder GRU trả về outputs, hidden: S09/d:45-54, 57
- Vector ngữ cảnh là trạng thái ẩn cuối cùng, nút thắt: S09/d:20, 28, 207
- Decoder được khởi tạo từ vector ngữ cảnh, từng bước một: S09/d:22, 76
- input_token bắt đầu là bos_id, rồi đưa lại token được chọn: S09/d:85, 113, 117-119
- Các logit từ vựng, argmax hoặc beam: S09/d:22, 72, 125

## Core formulas (concepts, 8)
- RNN h_t = f(W * x_t + U * h_{t-1} + b), W, U, b dùng chung: R08/d:28
- Các gate LSTM và trạng thái cell: R08/d:30, 192
- GRU hai gate, ít tham số hơn: R08/d:30, 193
- Bộ lọc TextCNN như n-gram có thể học, max-pool toàn cục: R08/d:24, 26
- Tỷ lệ số đếm N-gram: G16/d:42-46
- Công thức perplexity, thấp hơn tốt hơn: G16/d:61-65
- Kneser-Ney chiết khấu tuyệt đối cộng xác suất tiếp diễn: G16/d:57, 246
- BLEU các kích thước n-gram 1-4, trung bình nhân, mức phạt ngắn gọn, [0, 100]: M11/d:66

## Tasks in code (task-table, 8)
- vanishing_gradient_sim(seq_len, recurrent_weight=0.9): R08/c:4
- greedy_decode(encoder, decoder, src, bos_id, eos_id, max_len=50): S09/d:110
- simple_bleu(hypothesis, reference, max_n=4): M11/c:34
- chrf(hypothesis, reference, n=6, beta=2): M11/c:53
- train_ngram(corpus_tokens, n=3): G16/d:79
- kneser_ney_bigram_model(corpus_tokens, discount=0.75): G16/d:116
- perplexity(prob_fn, sentences): G16/d:189
- rnn_style(xs, decay=0.9), attention_style(xs): W07/c:11, 19

## Train with teacher forcing (annotated-code, 12 lines)
- _, hidden = encoder(src): S09/d:83
- input_token = torch.full((batch_size, 1), bos_id, dtype=torch.long): S09/d:85
- nn.CrossEntropyLoss(ignore_index=0), bỏ qua padding: S09/d:87, 104
- vòng lặp decoder và loss bước: S09/d:89-92
- use_teacher từ torch.rand(1).item() < teacher_forcing_ratio: S09/d:93
- ground truth tgt[:, t].unsqueeze(1) hoặc logits.argmax(dim=-1): S09/d:94-97, 26
- loss.backward(): S09/d:99

## TextCNN forward pass (annotated-code, 9 lines)
- self.embed(token_ids).transpose(1, 2), [batch, embed_dim, seq_len]: R08/d:60, 70
- lặp qua self.convs, các độ rộng (2, 3, 4): R08/d:49, 62
- F.relu(conv(x)), F.max_pool1d(c, c.size(2)).squeeze(2): R08/d:63-65
- torch.cat(pooled, dim=1), kích thước cố định: R08/d:66, 70
- out, _ = self.lstm(x), out.max(dim=1).values: R08/d:86-87
- max-pool đánh bại trạng thái cuối: R08/d:91

## Translate and score (annotated-code, 8 lines)
- model_id facebook/nllb-200-distilled-600M, src_lang="eng_Latn": M11/d:41-42
- model.generate với forced_bos_token_id fra_Latn, num_beams=5, length_penalty=1.0, max_new_tokens=64: M11/d:48-54
- forced_bos_token_id đặt ngôn ngữ đích: M11/d:62
- tok.batch_decode: M11/d:55
- sacrebleu.corpus_bleu và corpus_chrf: M11/d:76-77

## Defaults and numbers (defaults, 8)
- chữ ký teacher_forcing_ratio=0.9: S09/d:81, bắt đầu 1.0 giảm dần ~0.5: S09/d:104
- Độ rộng beam 3-5: S09/d:125, MT 4-5: M11/d:28
- KN discount=0.75: G16/d:116, 148
- n_filters=64, filter_widths=(2, 3, 4), dropout=0.3: R08/d:49
- 0.9 ^ 100 ≈ 2.7e-5: R08/d:103-104
- Độ chính xác sao chép 98% tại 5, 23% tại 40: S09/d:132-135
- BLEU 30 dùng được, 40 tốt, 50 xuất sắc, dưới 1 nhiễu: M11/d:66
- Perplexity KN 4-gram ~140 trên Brown, transformer 15-30: G16/d:201

## Troubleshooting (troubleshooting, 8)
- Exposure bias: S09/d:26, drift trên các đầu ra dài hơn: S09/d:190, scheduled sampling: S09/d:167
- Vector ngữ cảnh cố định mất chi tiết trên các đầu vào dài: S09/d:28, sửa bằng attention: S09/d:30
- Tiêu biến gradient trong các RNN đơn giản, sửa bằng LSTM và GRU: R08/d:95, 108
- Tham lam lặp lại và lặp vòng: S09/d:192, độ rộng beam 4-5: S09/d:189
- Sinh lệch mục tiêu, kiểm tra forced_bos_token_id và nhận dạng ngôn ngữ: M11/d:100
- Bùng nổ độ dài dưới ~5 token, giới hạn theo độ dài nguồn: M11/d:103
- Ảo giác, giải mã có ràng buộc, đánh giá con người: M11/d:99
- Các n-gram chưa thấy nhận xác suất bằng không: G16/d:16, 48, Kneser-Ney: G16/d:16, 57

## Use X when (qa, 6)
- TextCNN biên, nhỏ hơn 10-100x: R08/d:151
- LSTM streaming: R08/d:152, BiLSTM-CRF cho 1k-10k câu: R08/d:154
- RNN seq2seq gần như không bao giờ, streaming hoặc trên thiết bị: S09/d:159-162
- N-gram tự hoàn thành, chấm điểm lại, baseline: G16/d:206-208
- Mọi thứ khác một transformer: R08/d:156, W07/d:80, độ sâu 1 so với N: W07/d:65, bộ nhớ O(N^2): W07/d:34
- chrF nhạy với các ngôn ngữ giàu hình thái, được báo cáo cùng BLEU: M11/d:68

## Abbreviations (glossary, 6)
- LSTM: R08/d:192
- GRU: R08/d:193
- NMT: M11/d:188
- NLLB: M11/d:189
- chrF: M11/d:187
- SSM: W07/d:82, 103

## Tips (tips, 5)
- Luôn sử dụng sacrebleu: M11/d:81
- Ít nhất hai họ chỉ số, COMET mặc định: M11/d:85, 88
- Hiệu chuẩn trên 50-100 ví dụ được con người gán nhãn: M11/d:91
- Perplexity chỉ dưới tokenization giống hệt: G16/d:229
- Một vài nghìn cặp sạch đánh bại các cặp nhiễu: M11/d:136
