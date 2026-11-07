# Evidence: cheatsheets/bert-gpt-t5.md

Abbreviations: P07 = phases/07-transformers-deep-dive. L05 = P07/05-full-transformer, L06 = P07/06-bert-masked-language-modeling, L07 = P07/07-gpt-causal-language-modeling, L08 = P07/08-t5-bart-encoder-decoder. d = docs/en.md, c = code/main.py.

## Three families side by side (comparison)
- Chồng: BERT chỉ encoder, GPT chỉ decoder, T5 encoder-decoder: L05/d:14, L05/d:139-141
- Attention: encoder hai chiều không masking: L05/d:46, L06/d:148. Causal mask: L07/d:16. T5 encoder hai chiều, decoder nhân quả: L08/d:153
- Cross-attention: Q từ decoder, K/V từ encoder; bị bỏ trong GPT: L05/d:29, L05/d:54, L08/d:154
- Mục tiêu: MLM 15%: L06/d:28, L06/d:147. Dịch một vị trí: L07/d:80-87. Làm hỏng span và khử nhiễu: L08/d:23-24
- Dự đoán: GPT $P(x_t \mid x_{<t})$, BERT $P(x_{masked} \mid x_{unmasked})$: L07/d:168. T5 xuất span, BART toàn bộ chuỗi: L08/d:56, L08/d:75
- Sinh: BERT không: L06/d:131. GPT từng token: L07/d:78. Encoder-decoder sinh từ đầu ra encoder: L08/d:19, L08/d:79
- Tốt nhất cho: L05/d:139-141, L06/d:68-74, L08/d:85-86
- Ví dụ: BERT, DeBERTa, ModernBERT / GPT, Llama, Qwen / T5, BART, Whisper: L05/d:139-141

## Block wiring (architecture, 8 nodes, 7 edges)
- Token nguồn, embedding + vị trí: L05/d:24, L05/d:104-105
- Khối encoder LN, MHA(self), LN, FFN: L05/d:40
- Đầu ra encoder (N_src, d_model), chạy một lần: L08/d:42, L08/d:52
- Token mục tiêu, dịch một vị trí: L08/d:19, L08/d:44
- Self-attention có mask, lớp con 1: L05/d:51, L08/d:45
- Cross-attention, lớp con 2: L05/d:54, L08/d:46
- FFN, lớp con 3: L05/d:51, L08/d:47
- K, V từ encoder vào cross-attention: L05/d:29
- Logits token tiếp theo, LN cuối trước phép chiếu đầu ra: L08/d:49, L05/d:101

## One encoder-decoder forward pass (flow, 7 steps)
1. Embedding + RoPE hoặc hình sin: L05/d:24
2. Self-attention pre-norm + residual, FFN pre-norm + residual: L05/c:187-195
3. Encoder chạy một lần, cache nó: L08/d:52
4. Self-attention có mask, vị trí i chỉ thấy vị trí <= i: L05/c:200-201, L07/d:184
5. Cross-attention là nơi duy nhất thông tin encoder đi vào: L05/d:54, L08/d:154
6. LN cuối trước phép chiếu đầu ra: L05/d:101
7. Nguồn 6 token, mục tiêu 5 token, hình dạng (5, vocab): L05/d:119, L05/c:218-219

## Tasks in the lesson code (task-table, 8)
- create_mlm_batch(tokens, vocab_size): L06/c:18
- whole_word_mlm(tokens, spans, vocab_size): L06/c:45, L06/c:139
- causal_mask(n): L07/c:20
- cross_entropy_shifted(logits, target_ids): L07/c:38, L07/c:160
- corrupt_spans(tokens, mask_rate=0.15): L08/c:14
- round_trip(source, target): L08/c:74
- encoder_block(x, p): L05/c:187
- decoder_block(x, enc_out, p): L05/c:198

## Load each family (annotated-code, 10 lines)
- Tokenizer và mô hình ModernBERT: L06/d:119-120
- last_hidden_state (1, N, 768): L06/d:124
- AutoModelForCausalLM.from_pretrained: L07/d:151
- generate với max_new_tokens=64, temperature=0.7, top_p=0.9, do_sample=True: L07/d:156-162
- T5ForConditionalGeneration google/flan-t5-base: L08/d:130
- đầu vào dịch tiếng Anh sang tiếng Pháp, return_tensors="pt": L08/d:132
- generate max_new_tokens=32: L08/d:133
- decode skip_special_tokens=True: L08/d:134
- tên tác vụ đi vào văn bản đầu vào: L08/d:137

## Pretraining objectives (concepts, 8)
- MLM 15%, 80/10/10: L06/d:28, L06/d:39-43
- nhãn -100 ở nơi khác: L06/d:84, L06/c:15, L06/c:27
- NSP gây hại trong RoBERTa, encoder hiện đại bỏ nó: L06/d:49
- Đầu vào [t1, t2, t3], mục tiêu [t2, t3, t4], cộng -log P: L07/d:82-87
- M_ij = 0 nếu j <= i, nếu không -inf, cộng trước softmax: L07/d:29, L07/d:32
- Độ dài span trung bình 3, tổng cộng 15%, sentinel <extra_id_0>, <extra_id_1>: L08/d:56
- Decoder chỉ xuất span bị làm hỏng với tiền tố sentinel: L08/d:56-60
- BART năm hàm gây nhiễu, decoder tái tạo toàn bộ bản gốc: L08/d:67-75

## Decoding strategies (command-table, 7)
- sample_greedy(probs), argmax, tác vụ xác định / hoàn thành mã: L07/c:50, L07/d:97
- sample_temperature(logits, t, rng), chia logits cho T: L07/c:54, L07/d:98
- sample_top_k(logits, k, rng): L07/c:69, L07/d:99
- sample_top_p(logits, p, rng), xác suất tích lũy >= p: L07/c:79, L07/d:100
- sample_min_p(logits, min_p, rng), p >= min_p * max_p: L07/c:101-104, L07/d:101
- Chiều rộng beam search 4 đến 5: L08/d:79
- Speculative decoding bản nháp đề xuất N, mô hình lớn xác minh: L07/d:102, L07/d:191

## Block: 2017 against 2026 (comparison, 6)
- Chuẩn hóa LayerNorm sang RMSNorm: L05/d:66. Post-norm sang mặc định pre-norm: L05/d:58
- Hàm kích hoạt FFN ReLU sang SwiGLU: L05/d:67
- Hệ số mở rộng FFN 4x sang 2.6x, ba ma trận: L05/d:68
- Vị trí tuyệt đối hình sin sang RoPE: L05/d:69
- Attention MHA đầy đủ sang GQA (hoặc MLA): L05/d:70
- Số hạng bias có sang không: L05/d:71

## Defaults in the code (defaults, 8)
- mask_prob 0.15: L06/c:18
- IGNORE_INDEX -100: L06/c:15
- mask_rate 0.15: L08/c:14
- mean_span 3.0: L08/c:14
- mask_token "<mask>": L08/c:98, L08/c:110
- layer_norm eps 1e-5, trừ trung bình: L05/c:86, L05/d:91
- rms_norm eps 1e-6, không trừ trung bình: L05/c:98, L05/d:92
- temperature 1.0 trong softmax, top_k, top_p, min_p: L07/c:11, L07/c:69, L07/c:79, L07/c:101

## Use each family when (tips, 7)
- BERT cho phân loại, truy xuất, NER, NLI, reranker RAG; nhanh hơn 5-10x mỗi token: L06/d:18, L06/d:68-74
- Không để sinh: L06/d:131
- GPT để sinh, chat, mã, suy luận; mở rộng quy mô thuận lợi nhất: L05/d:140, L05/d:143
- min-p + temperature 0.7 mặc định cho mô hình trọng số mở: L07/d:104
- Encoder-decoder cho chuỗi nguồn rõ ràng: dịch, giọng nói, tác vụ có cấu trúc: L05/d:143
- Beam search, phân phối đầu ra hẹp hơn chat: L08/d:79
- Tóm tắt và trích xuất có cấu trúc: cả hai: L08/d:89-90

## Troubleshooting (troubleshooting, 7)
- 100% [MASK] tạo dịch chuyển phân phối, quy tắc 80/10/10: L06/d:45
- Không có causal mask, mô hình gian lận bằng nhìn câu trả lời: L07/d:14-16
- Softmax không bao giờ xuất ra giá trị đúng bằng không, điểm số tương lai đi vào dưới dạng -inf: L07/d:52
- Gradient biến mất sau ~6 lớp khi không có residual x + sublayer(x): L05/d:27
- Activation post-norm bùng nổ sau 12 lớp, pre-norm vẫn có giới hạn: L05/d:152, L05/d:58
- Kiểm tra đi về bắt lỗi lệch một vị trí trong quản lý span: L08/d:117
- Cache đầu ra encoder là tăng tốc không tốn thêm cho đầu vào dài: L08/d:52

## Questions (qa, 5)
- Encoder hai chiều dùng ngữ cảnh phải, GPT không thể: L06/d:35, L06/d:148
- N dự đoán song song trong một lượt, suy luận tuần tự: L07/d:16, L07/d:76-78
- MHA 4 · d², FFN SwiGLU khoảng 3rd²: L05/d:79-80
- T5 chỉ decode span, BART toàn bộ chuỗi nên tính toán cao hơn: L08/d:56, L08/d:75
- Mô hình embedding là BERT fine-tune với contrastive loss: L06/d:127
