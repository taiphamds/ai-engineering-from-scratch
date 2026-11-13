# Evidence: cheatsheets/unified-multimodal.md

Abbreviations: P12 = phases/12-multimodal-ai. VAR = phases/08-generative-ai/19-visual-autoregressive-var. CH = P12/11-chameleon-early-fusion-tokens, EMU = P12/12-emu3-next-token-for-generation, TF = P12/13-transfusion-autoregressive-diffusion, SO = P12/14-show-o-discrete-diffusion-unified, JP = P12/15-janus-pro-decoupled-encoders, MIO = P12/16-mio-any-to-any-streaming. d = docs/en.md, c = code/main.py.

## Four unified designs side by side (comparison, 7 rows)
- Dạng hình ảnh: CH/d:36-42 VQ rời rạc, TF/d:34 các patch 16x16 liên tục, SO/d:21 rời rạc, JP/d:32-34 SigLIP vào, VQ ra
- Loss hình ảnh: CH/d:42 một loss, EMU/d:39 token tiếp theo, TF/d:40 và TF/d:66-67 MSE flow matching, SO/d:44 cross-entropy trên các token MASK, JP/d:68 xuất các token VQ tự hồi quy
- Attention hình ảnh: CH/d:27 một decoder tự hồi quy, TF/d:46 và TF/d:53 hai chiều trong hình ảnh, SO/d:36 hai chiều trong khối hình ảnh, JP/d:70 body transformer kiểu văn bản
- Decode hình ảnh: SO/d:51 1024-4096 lượt, TF/d:72 10-30 bước, SO/d:48 ~16 bước, JP/d:68 tự hồi quy
- Các encoder thị giác: CH/d:33-38 VQ-VAE, TF/d:91 phép chiếu tuyến tính, SO/d:21 các token rời rạc, JP/d:30-34 SigLIP và VQ
- Điểm yếu: CH/d:84-85 trần tokenizer, SO/d:86 suy luận chậm, TF/d:94 các trọng số loss cần tinh chỉnh, SO/d:87 mất mát do tokenizer, JP/d:86 hai tokenizer cần huấn luyện
- Con số chính: EMU/d:70 FID 5.4 so với 5.6, TF/d:90 3-5 điểm FID tại 7B, SO/d:48 ~16 so với ~1000, JP/d:57 GenEval 0.80 so với 0.67

## Use X when (tips, 8)
- Họ Chameleon cho sinh hình ảnh, đầu ra phương thức hỗn hợp: CH/d:59, CH/d:93
- VLM adapter chỉ cho hiểu, dùng lại tính toán pretrained: CH/d:93, họ LLaVA JP/d:86
- Emu3 một checkpoint, các template prompt, sinh + chat + video: EMU/d:58-64
- Transfusion khi chất lượng tối quan trọng, hệ thống hai loss: SO/d:91
- Show-o cho T2I + inpainting + VQA, tốc độ hợp lý: SO/d:91
- Janus-Pro cho cả hai, SD3 / Flux chỉ cho sinh: JP/d:88-90
- VAR khoảng 10 lượt so với DiT 28-50: VAR/d:69
- MIO lời nói vào và ra, <500ms TTFAB: MIO/d:26, MIO/d:151

## Janus-Pro decoupled routing (architecture, 8 nodes)
- Hình ảnh đầu vào, đường hiểu bắt đầu ở đây: JP/d:32
- SigLIP-SO400m rồi MLP 2 lớp: JP/d:32
- Đường sinh qua tokenizer VQ, hình ảnh điều kiện tùy chọn: JP/d:33, JP/c:79-80
- Prompt văn bản, thẻ tác vụ định tuyến: JP/d:38, JP/c:50-61
- Body dùng chung, khởi tạo DeepSeek-MoE-7B: JP/d:36, JP/d:72
- Các token VQ hình ảnh được body dự đoán: JP/d:34, JP/d:68
- Văn bản ra tự hồi quy: JP/d:67
- Decoder VQ thành các pixel: JP/d:34

## Show-o masked sampling loop (flow, 6 steps)
1. Tất cả các token MASK, SEQ_LEN 16, VOCAB 8: SO/c:14-16, SO/c:67
2. cosine_schedule(T), T=8: SO/c:19-21, SO/c:66, SO/c:92
3. dự đoán tất cả phần bị mask song song: SO/d:48, SO/c:46-53
4. giữ tự tin nhất, keep_ratio = max(0.15, 1 - ratios[step]): SO/c:57-62, SO/c:74
5. phần còn lại giữ bị mask cho bước tiếp theo: SO/c:60-63, SO/c:70-76
6. step_unmask(tokens, prompt_seed, 1.0) điền phần còn lại: SO/c:77-78

## Residual multi-scale tokenizer (annotated-code, 10 lines)
- SCALES = (1, 2, 4, 8), hình ảnh 8x8: VAR/c:35-36
- CODEBOOK = 16: VAR/c:37
- residual = img.copy() và lặp trên zip(SCALES, codebooks): VAR/c:109-111
- downsample, encode, recon = book[tok], cập nhật residual, tokens.append: VAR/c:112-116
- decoder out = out + upsample(book[tok], IMG): VAR/c:120-126

## Two-loss step (annotated-code, 8 lines)
- dict weights với text_w 1.0, img_w 0.1: TF/c:114
- build_mask(tokens), văn bản nhân quả, hình ảnh hai chiều: TF/c:44-45, TF/c:130
- dòng text_loss: TF/c:94
- t = random.random(): TF/c:97
- nội suy xt: TF/c:98
- target_vel = n - x: TF/c:103
- img_loss = mse(pred_flat, tgt_flat): TF/c:107
- dòng total: TF/c:109

## Tasks in code (task-table, 8)
- tokenize_multiscale(img, codebooks): VAR/c:106
- image_to_tokens(img), 8x8 thành 4 token: CH/c:44-58, CH/c:140
- TokCost("image 512x512", 512, 8) và tokens(): EMU/c:17-32, EMU/c:40
- cfg_mix(cond_logits, uncond_logits, gamma): EMU/c:61-64
- sample_tokens(cond, uncond, gamma=3.0, temp=0.8): EMU/c:92-93, EMU/c:111
- route(prompt): JP/c:50-61
- build_vocab(): MIO/c:23-42
- streaming_decode_latency(model_size_b=8): MIO/c:80-83, MIO/c:150

## Key formulas (concepts, 7)
- Tổng residual VQ: VAR/d:36-40
- Flow matching x_t và MSE đối chiếu với epsilon - x_0: TF/d:66-67
- CFG mixed = uncond + gamma * (cond - uncond): EMU/c:63
- Tỷ lệ mask cosine, 1.0 tại bước 0, không tại bước T: SO/d:72-76
- Show-o loss trên các token MASK, văn bản chỉ mask token cuối: SO/d:44
- 32000 + 8192 = 40192: CH/d:42
- 32 * 32 * 8 = 8,192 token video, 4 s tại 8 FPS, 256x256: EMU/d:33

## Numbers to keep (defaults, 8)
- 8192, 1024 token mỗi 512x512: CH/d:36, CH/d:42
- 32768, 4096 token, 30.5 dB: EMU/d:29, EMU/d:31
- CFG 3.0-7.0, có và không có chú thích: EMU/d:52
- temperature 0.8, 1.0 cho nhận thức: EMU/d:54
- 10-30 bước, có điều kiện theo văn bản trước: TF/d:72
- MaskGIT 8-16 vòng lặp, cosine hoạt động tốt: SO/d:27
- VAR K = 10, 10 lượt cho 256x256: VAR/d:69
- <500ms mang tính hội thoại: MIO/d:26, MIO/d:151

## Troubleshooting (troubleshooting, 8)
- 34B phân kỳ, bùng nổ độ lớn logit, QK-Norm và dropout sau mọi residual-add: CH/d:67-71
- Trần PSNR 26-28 dB, tokenizer tốt hơn: CH/d:75-77, các patch liên tục TF/d:19-25
- một head chi phối, lịch không khớp, tinh chỉnh các trọng số loss: TF/d:94
- các artifact hình ảnh khi temperature quá cao, 0.8 cho sinh hình ảnh: EMU/d:54
- mode collapse khi temperature quá thấp: EMU/d:54
- ~2 phút mỗi 512x512, 4096 token tại 30 tok/s, speculative decoding và KV-cache: EMU/d:80
- bỏ qua giai đoạn 2 mất ngữ cảnh xuyên phương thức: MIO/d:69, MIO/d:73
- bỏ qua giai đoạn 3 lời nói kém: MIO/d:70, MIO/d:73

## Abbreviations (glossary, 8)
- VAR: VAR/d:125
- VQ-VAE: CH/d:33, CH/d:137
- NTP: EMU/d:121
- CFG: EMU/d:124
- IBQ, 32768+: EMU/d:29, EMU/d:122
- MMDiT, joint attention: TF/d:140
- TTFAB: MIO/d:151
- Residual-VQ, nội dung cơ sở, ngữ điệu sau: MIO/d:148

## Questions (qa, 6)
- một encoder thất bại, VQ ngữ nghĩa yếu, SigLIP tái tạo kém: JP/d:21-22
- inpainting miễn phí từ dự đoán masked: SO/d:66
- VAR một lượt mỗi scale song song: VAR/d:69, VAR/d:75
- Văn bản Transfusion attend đến các hình ảnh trước, hình ảnh đến văn bản đi trước: TF/d:54-55
- Janus-Pro 7B so với 1.3B, 72M so với 26M giai đoạn 2: JP/d:50-54
- MIO các khoảng ID rời nhau: MIO/d:39
