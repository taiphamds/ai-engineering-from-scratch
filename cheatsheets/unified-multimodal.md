---
id: unified-multimodal
title: Unified Multimodal Models
code: UM
subtitle: Chọn một thiết kế thống nhất. NTP rời rạc, diffusion hai loss, masked diffusion, các encoder tách rời, next-scale, any-to-any.
hue: 290
sources: phases/08-generative-ai/19-visual-autoregressive-var, phases/12-multimodal-ai/11-chameleon-early-fusion-tokens, phases/12-multimodal-ai/12-emu3-next-token-for-generation, phases/12-multimodal-ai/13-transfusion-autoregressive-diffusion, phases/12-multimodal-ai/14-show-o-discrete-diffusion-unified, phases/12-multimodal-ai/15-janus-pro-decoupled-encoders, phases/12-multimodal-ai/16-mio-any-to-any-streaming
source_hash: 7f3e1ab854d2d772
---

## Four unified designs side by side
type: comparison
span: 2
from: phases/12-multimodal-ai/11-chameleon-early-fusion-tokens/docs/en.md, phases/12-multimodal-ai/12-emu3-next-token-for-generation/docs/en.md, phases/12-multimodal-ai/13-transfusion-autoregressive-diffusion/docs/en.md, phases/12-multimodal-ai/14-show-o-discrete-diffusion-unified/docs/en.md, phases/12-multimodal-ai/15-janus-pro-decoupled-encoders/docs/en.md

| Yếu tố | Chameleon, Emu3 | Transfusion | Show-o | Janus-Pro |
|---|---|---|---|---|
| Dạng hình ảnh | Các token VQ rời rạc | Các patch 16x16 liên tục | Các token VQ rời rạc | SigLIP vào, các token VQ ra |
| Loss hình ảnh | Cross-entropy token tiếp theo | MSE flow matching | Cross-entropy trên các token bị mask | Token tiếp theo trên các token VQ |
| Attention hình ảnh | Nhân quả | Hai chiều trong khối hình ảnh | Hai chiều trong khối hình ảnh | Body dùng chung kiểu văn bản |
| Decode hình ảnh | 1024-4096 lượt, từng token một | 10-30 bước diffusion | ~16 bước song song | Từng token một |
| Các encoder thị giác | Một tokenizer VQ | Phép chiếu patch tuyến tính | Một tokenizer VQ | SigLIP cộng tokenizer VQ |
| Điểm yếu | Trần tokenizer, suy luận chậm | Các trọng số loss cần tinh chỉnh | Mất mát do tokenizer | Hai tokenizer cần huấn luyện |
| Con số chính | Emu3 FID 5.4 so với SDXL 5.6 | Hơn kiểu Chameleon 3-5 điểm FID tại 7B | ~16 bước so với ~1000 | GenEval 0.80 so với DALL-E 3 0.67 |

## Use X when
type: tips
from: phases/12-multimodal-ai/11-chameleon-early-fusion-tokens/docs/en.md, phases/12-multimodal-ai/14-show-o-discrete-diffusion-unified/docs/en.md, phases/12-multimodal-ai/15-janus-pro-decoupled-encoders/docs/en.md, phases/12-multimodal-ai/12-emu3-next-token-for-generation/docs/en.md, phases/08-generative-ai/19-visual-autoregressive-var/docs/en.md, phases/12-multimodal-ai/16-mio-any-to-any-streaming/docs/en.md

- Họ Chameleon: bạn cần sinh hình ảnh và đầu ra phương thức hỗn hợp từ một decoder.
- VLM adapter (họ LLaVA): bạn chỉ cần hiểu. Nó dùng lại nhiều tính toán pretrained hơn.
- Emu3: bạn muốn sinh hình ảnh, nhận thức và video từ một checkpoint với các template prompt.
- Transfusion: chất lượng đến trước và bạn có thể chi trả hệ thống hai loss.
- Show-o: bạn muốn T2I, inpainting và VQA trong một mô hình mở với tốc độ hợp lý.
- Janus-Pro: bạn cần cả hiểu và sinh. Chọn SD3 hoặc Flux cho chỉ sinh.
- VAR: bạn muốn các hình ảnh có điều kiện theo lớp trong khoảng 10 lượt, đối chiếu 28-50 cho DiT.
- MIO: bạn cần lời nói vào và lời nói ra từ một mô hình, dưới TTFAB 500ms.

## Janus-Pro decoupled routing
type: architecture
from: phases/12-multimodal-ai/15-janus-pro-decoupled-encoders/docs/en.md, phases/12-multimodal-ai/15-janus-pro-decoupled-encoders/code/main.py

```arch
node | img | 1,1 | Input image | | client
node | prompt | 1,2 | Text prompt | task tag picks the path | client
node | siglip | 2,1 | SigLIP-SO400m | then 2-layer MLP
node | vqin | 2,2 | VQ tokenizer | optional image condition
node | body | 3,1 | Shared body | init DeepSeek-MoE-7B | model
node | vqout | 3,2 | Image VQ tokens | predicted by the body
node | text | 4,1 | Text out | autoregressive
node | dec | 4,2 | VQ decoder | pixels
edge | img | siglip | understand
edge | img | vqin | generate
edge | prompt | body | text tokens
edge | siglip | body |
edge | vqin | body |
edge | body | text |
edge | body | vqout |
edge | vqout | dec |
```

## Show-o masked sampling loop
type: flow
from: phases/12-multimodal-ai/14-show-o-discrete-diffusion-unified/code/main.py, phases/12-multimodal-ai/14-show-o-discrete-diffusion-unified/docs/en.md

1. **Bắt đầu**: mọi token hình ảnh là `MASK`. Bản đồ chơi sử dụng `SEQ_LEN` 16 và `VOCAB` 8.
2. **Lịch**: `cosine_schedule(T)` cho một tỷ lệ mask cho mỗi bước trong T=8 bước.
3. **Dự đoán**: transformer dự đoán tất cả các token bị mask song song.
4. **Chốt**: giữ các token tự tin nhất. `keep_ratio = max(0.15, 1 - ratios[step])`.
5. **Lặp lại**: các token khác giữ bị mask cho bước tiếp theo.
6. **Kết thúc**: `step_unmask(tokens, prompt_seed, 1.0)` điền bất kỳ token nào vẫn bị mask.

## Residual multi-scale tokenizer (VAR)
type: annotated-code
lang: python
from: phases/08-generative-ai/19-visual-autoregressive-var/code/main.py

```python
SCALES = (1, 2, 4, 8)                       # 4 scales over an 8x8 image
CODEBOOK = 16                               # entries per scale
residual = img.copy()
for scale, book in zip(SCALES, codebooks):
    coarse = downsample(residual, scale)    # pool to scale x scale
    tok = encode(coarse, book)              # nearest code index
    recon = book[tok]
    residual = residual - upsample(recon, IMG)  # what is still missed
    tokens.append(tok)
out = out + upsample(book[tok], IMG)        # decoder sums every scale
```

## Two-loss step (Transfusion)
type: annotated-code
lang: python
from: phases/12-multimodal-ai/13-transfusion-autoregressive-diffusion/code/main.py

```python
weights = {"text_scale": 0, "img_scale": 0, "text_w": 1.0, "img_w": 0.1}
mask = build_mask(tokens)                   # causal text, bidirectional image
text_loss = sum(cross_entropy_toy(p) for p in text_probs) / len(text_probs)
t = random.random()                         # one timestep per image
xt = (1 - t) * x + t * n                    # noisy patch
target_vel = n - x                          # velocity target
img_loss = mse(pred_flat, tgt_flat)         # flow matching MSE
total = weights["text_w"] * text_loss + weights["img_w"] * img_loss
```

## Tasks in code
type: task-table
from: phases/08-generative-ai/19-visual-autoregressive-var/code/main.py, phases/12-multimodal-ai/11-chameleon-early-fusion-tokens/code/main.py, phases/12-multimodal-ai/12-emu3-next-token-for-generation/code/main.py, phases/12-multimodal-ai/15-janus-pro-decoupled-encoders/code/main.py, phases/12-multimodal-ai/16-mio-any-to-any-streaming/code/main.py

| Tác vụ | Mã |
|---|---|
| Các token residual VQ mỗi scale | `tokenize_multiscale(img, codebooks)` |
| Hình ảnh 8x8 thành 4 id token | `image_to_tokens(img)` |
| Đếm các token hình ảnh | `TokCost("image 512x512", 512, 8).tokens()` |
| Trộn các logit được hướng dẫn | `cfg_mix(cond_logits, uncond_logits, gamma)` |
| Lấy mẫu với CFG tại temp 0.8 | `sample_tokens(cond, uncond, gamma=3.0)` |
| Chọn hiểu hoặc sinh | `route(prompt)` |
| Bố trí một từ vựng 4 phương thức | `build_vocab()` |
| Theo dấu ngân sách TTFAB | `streaming_decode_latency(model_size_b=8)` |

## Key formulas
type: concepts
from: phases/08-generative-ai/19-visual-autoregressive-var/docs/en.md, phases/12-multimodal-ai/13-transfusion-autoregressive-diffusion/docs/en.md, phases/12-multimodal-ai/12-emu3-next-token-for-generation/code/main.py, phases/12-multimodal-ai/14-show-o-discrete-diffusion-unified/docs/en.md, phases/12-multimodal-ai/11-chameleon-early-fusion-tokens/docs/en.md, phases/12-multimodal-ai/12-emu3-next-token-for-generation/docs/en.md

- **Residual VQ**: $f \approx \sum_k \mathrm{upsample}(\mathrm{embed}(z_k))$. Scale k giữ những gì các scale 1 đến k-1 bỏ lỡ.
- **Flow matching**: $x_t = (1-t) x_0 + t \epsilon$. Loss là MSE của $v_\theta(x_t, t)$ đối chiếu với $\epsilon - x_0$.
- **CFG**: mixed = uncond + gamma nhân (cond trừ uncond).
- **Tỷ lệ mask cosine**: $\cos(\pi t / 2T)$. Tỷ lệ 1.0 tại bước 0, không mask tại bước T.
- **Show-o loss**: cross-entropy trên các token bị mask. NTP văn bản chỉ mask token cuối.
- **Từ vựng Chameleon**: 32000 văn bản cộng 8192 id hình ảnh cho 40192.
- **Video Emu3**: 32 * 32 * 8 = 8,192 token cho 4 s tại 8 FPS, 256x256.

## Numbers to keep
type: defaults
from: phases/12-multimodal-ai/11-chameleon-early-fusion-tokens/docs/en.md, phases/12-multimodal-ai/12-emu3-next-token-for-generation/docs/en.md, phases/12-multimodal-ai/13-transfusion-autoregressive-diffusion/docs/en.md, phases/12-multimodal-ai/14-show-o-discrete-diffusion-unified/docs/en.md, phases/08-generative-ai/19-visual-autoregressive-var/docs/en.md, phases/12-multimodal-ai/16-mio-any-to-any-streaming/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Codebook Chameleon K | 8192 | 1024 token mỗi hình ảnh 512x512 |
| Codebook Emu3 | 32768 | 4096 token mỗi 512x512, PSNR 30.5 dB |
| Trọng số hướng dẫn CFG | 3.0-7.0 | Sinh có và không có chú thích |
| Temperature Emu3 | 0.8 | 1.0 cho nhận thức |
| Các bước khử nhiễu Transfusion | 10-30 | Có điều kiện theo văn bản trước |
| Các vòng lặp MaskGIT | 8-16 | Lịch cosine hoạt động tốt |
| Các scale VAR K | 10 | 10 lượt cho một hình ảnh 256x256 |
| Mục tiêu TTFAB | <500ms | Cảm giác hội thoại |

## Troubleshooting
type: troubleshooting
from: phases/12-multimodal-ai/11-chameleon-early-fusion-tokens/docs/en.md, phases/12-multimodal-ai/12-emu3-next-token-for-generation/docs/en.md, phases/12-multimodal-ai/13-transfusion-autoregressive-diffusion/docs/en.md, phases/12-multimodal-ai/16-mio-any-to-any-streaming/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Lần chạy early-fusion 34B phân kỳ | Độ lớn logit bùng nổ theo độ sâu | QK-Norm, dropout sau mọi residual-add |
| PSNR hình ảnh giữ gần 26-28 dB | Trần tokenizer VQ-VAE | Tokenizer tốt hơn, hoặc các patch liên tục |
| Một head loss chi phối | Các lịch NTP và diffusion không khớp | Tinh chỉnh các trọng số loss |
| Các artifact hình ảnh | Temperature quá cao | Sử dụng 0.8 cho sinh hình ảnh |
| Mode collapse | Temperature quá thấp | Tăng temperature |
| ~2 phút mỗi hình ảnh 512x512 | 4096 token tại 30 tok/s | Speculative decoding, xử lý KV-cache |
| Không có ngữ cảnh xuyên phương thức | Giai đoạn 2 xen kẽ bị bỏ qua | Huấn luyện cả bốn giai đoạn curriculum |
| Lời nói kém | Giai đoạn 3 tăng cường lời nói bị bỏ qua | Thêm dữ liệu âm thanh giai đoạn 3 |

## Abbreviations
type: glossary
from: phases/08-generative-ai/19-visual-autoregressive-var/docs/en.md, phases/12-multimodal-ai/11-chameleon-early-fusion-tokens/docs/en.md, phases/12-multimodal-ai/12-emu3-next-token-for-generation/docs/en.md, phases/12-multimodal-ai/13-transfusion-autoregressive-diffusion/docs/en.md, phases/12-multimodal-ai/16-mio-any-to-any-streaming/docs/en.md

- **VAR**: Visual AutoRegressive. Dự đoán scale tiếp theo trên một kim tự tháp các lưới VQ.
- **VQ-VAE**: autoencoder biến phân lượng tử hóa vector. Ánh xạ các đặc trưng đến các chỉ số codebook.
- **NTP**: dự đoán token tiếp theo. Dự đoán token i+1 từ các token 0 đến i.
- **CFG**: classifier-free guidance. Trộn các logit có điều kiện và không điều kiện.
- **IBQ**: Inverse Bottleneck Quantizer. Lớp tokenizer Emu3, codebook 32768+.
- **MMDiT**: Multimodal DiT. Backbone SD3 với joint attention.
- **TTFAB**: thời gian đến byte âm thanh đầu tiên. Giọng người dùng đến đầu ra âm thanh đầu tiên.
- **Residual-VQ**: các codebook xếp chồng. Lớp cơ sở là nội dung, các lớp sau thêm ngữ điệu.

## Questions
type: qa
from: phases/12-multimodal-ai/15-janus-pro-decoupled-encoders/docs/en.md, phases/12-multimodal-ai/14-show-o-discrete-diffusion-unified/docs/en.md, phases/08-generative-ai/19-visual-autoregressive-var/docs/en.md, phases/12-multimodal-ai/13-transfusion-autoregressive-diffusion/docs/en.md, phases/12-multimodal-ai/16-mio-any-to-any-streaming/docs/en.md

- **Tại sao một encoder thị giác thất bại?** Các mã VQ có ngữ nghĩa yếu. Các đặc trưng SigLIP không tái tạo tốt.
- **Tại sao inpainting miễn phí trong Show-o?** Huấn luyện dự đoán các token bị mask. Mask một vùng và dự đoán nó.
- **Tại sao VAR nhanh?** Một lượt transformer dự đoán toàn bộ một scale song song.
- **Văn bản Transfusion attend đến gì?** Văn bản trước đó và các hình ảnh trước. Các hình ảnh thấy văn bản đi trước.
- **Tại sao Janus-Pro đánh bại Janus?** 7B đối chiếu với 1.3B tham số và 72M cặp giai đoạn 2 đối chiếu với 26M.
- **MIO giữ các ID tách nhau thế nào?** Mỗi phương thức nhận một khoảng ID rời nhau trong một từ vựng.
