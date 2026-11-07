---
id: generative-evaluation
title: Evaluating Generative Models
code: EG
subtitle: FID, điểm CLIP, CMMD, Elo, WER, MOS, SECS, EER và FAD. Mã, các kích thước mẫu và các cách mỗi con số thất bại.
hue: 45
sources: phases/08-generative-ai/14-evaluation-fid-clip-score, phases/06-speech-and-audio/17-audio-evaluation-metrics, phases/12-multimodal-ai/14-show-o-discrete-diffusion-unified
source_hash: 90f888ea41e1551e
---

## FID and CLIP score
type: architecture
from: phases/08-generative-ai/14-evaluation-fid-clip-score/docs/en.md

```arch
node | real | 1,1 | Real images | held-out set | store
node | gen | 1,2 | Generated images | 10k or more | store
node | inc | 2,1 | Inception-v3 | 2048-D features | model
node | gauss | 3,1 | Gaussian fit | mean and covariance | process
node | fid | 4,1 | FID | lower is better | client
node | prompt | 1,3 | Prompt | | client
node | clip | 2,3 | CLIP encoders | image and text | model
node | cos | 3,3 | Cosine | per image | process
node | score | 4,3 | CLIP score | higher is better | client
edge | real | inc |
edge | gen | inc |
edge | inc | gauss | two pools
edge | gauss | fid | Fréchet distance
edge | gen | clip |
edge | prompt | clip |
edge | clip | cos |
edge | cos | score | mean over 30k
```

## Production eval report
type: flow
from: phases/08-generative-ai/14-evaluation-fid-clip-score/docs/en.md

1. **Chất lượng mẫu**: FID trên 10-30k mẫu so với một tập thật giữ riêng.
2. **Tuân thủ**: điểm CLIP hoặc CMMD trên cùng các mẫu so với các prompt của chúng.
3. **Ưu tiên**: tỷ lệ thắng trong một đấu trường mù so với mô hình trước.
4. **Kiểm toán thất bại**: đánh dấu 50 đầu ra ngẫu nhiên về tay, văn bản và số đối tượng.
5. **Các seed**: chạy tối thiểu 3 seed. Báo cáo độ lệch chuẩn.
6. **Mỗi PR**: FID và điểm CLIP trên một tập con 500 mẫu, khoảng 30 phút.
7. **Hằng đêm**: FID 10k đầy đủ, HPSv2 và Elo.

## Formulas
type: concepts
from: phases/08-generative-ai/14-evaluation-fid-clip-score/docs/en.md, phases/06-speech-and-audio/17-audio-evaluation-metrics/docs/en.md, phases/12-multimodal-ai/14-show-o-discrete-diffusion-unified/docs/en.md

- **FID**: $\lVert \mu_r - \mu_g \rVert^2 + \mathrm{Tr}(\Sigma_r + \Sigma_g - 2 (\Sigma_r \Sigma_g)^{0.5})$
- **Điểm CLIP**: cosine của `CLIP_image(x_gen)` và `CLIP_text(prompt)`.
- **Elo kỳ vọng**: $E_a = 1 / (1 + 10^{(r_b - r_a)/400})$
- **Cập nhật Elo**: $r_a \leftarrow r_a + k (s_a - E_a)$. B di chuyển cùng một lượng theo hướng ngược lại.
- **WER**: $(S + D + I) / N$ sau chuẩn hóa. CER dùng các ký tự.
- **DER**: (FA + Miss + Confusion) / tổng thời gian người nói.
- **EER**: ngưỡng tại đó FAR bằng FRR.
- **Tỷ lệ mask Show-o**: $\cos\left(\frac{\pi t}{2T}\right)$, từ 1.0 ở bước 0 đến 0 ở bước T.

## Image metrics in code
type: annotated-code
lang: python
from: phases/08-generative-ai/14-evaluation-fid-clip-score/code/main.py

```python
mu_r = mean_vec(real_features)
mu_g = mean_vec(gen_features)
cov_r = covariance(real_features, mu_r)
mean_sq = sum((a - b) ** 2 for a, b in zip(mu_r, mu_g))
sqrt_prod = jacobi_sqrt(prod)                    # matrix square root
return mean_sq + trace(cov_r) + trace(cov_g) - 2 * trace(sqrt_prod)
score = clip_like(image, prompt)                 # cosine, higher is better
expected_a = 1 / (1 + 10 ** ((r_b - r_a) / 400))
actual_a = 1.0 if winner == "a" else 0.0
delta = k * (actual_a - expected_a)              # k=32
return r_a + delta, r_b - delta
```

## Audio metrics in code
type: annotated-code
lang: python
from: phases/06-speech-and-audio/17-audio-evaluation-metrics/docs/en.md

```python
transform = Compose([ToLowerCase(), RemovePunctuation(), Strip()])
score = wer(truth="<ref>", hypothesis="<hyp>",
            truth_transform=transform, hypothesis_transform=transform)
sv = EncoderClassifier.from_hparams("speechbrain/spkrec-ecapa-voxceleb")
emb_ref = sv.encode_batch(load_wav("reference.wav"))
emb_clone = sv.encode_batch(load_wav("cloned.wav"))
secs = torch.nn.functional.cosine_similarity(emb_ref, emb_clone, dim=-1).item()
fad = FrechetAudioDistance()
score = fad.get_fad_score("generated_folder/", "reference_folder/")
```

## Metric functions
type: task-table
from: phases/08-generative-ai/14-evaluation-fid-clip-score/code/main.py, phases/06-speech-and-audio/17-audio-evaluation-metrics/code/main.py, phases/06-speech-and-audio/17-audio-evaluation-metrics/docs/en.md

| Tác vụ | Mã |
|---|---|
| FID ảnh | `fid(real_features, gen_features)` |
| Elo từ một cặp | `elo_update(r_a, r_b, winner, k=32)` |
| Tỷ lệ lỗi từ | `wer(ref, hyp)` |
| Tỷ lệ lỗi ký tự | `cer(ref, hyp)` |
| Tỷ lệ lỗi bằng nhau | `eer_from_scores(same, diff)` |
| Khoảng cách dạng FAD | `embedding_fad_like(real_embeds, fake_embeds)` |
| Độ chính xác nhiều lựa chọn | `mmau_accuracy(predictions, golds)` |
| WER khứ hồi TTS | `ttr_wer(tts_model, asr_model, texts)` |

## Image metrics side by side
type: comparison
from: phases/08-generative-ai/14-evaluation-fid-clip-score/docs/en.md
span: 2

| Yếu tố | FID | Điểm CLIP | CMMD | Ưu tiên của con người |
|---|---|---|---|---|
| Đo lường | chất lượng mẫu | tuân thủ prompt | chất lượng, các khác biệt tinh tế | ưu tiên tổng thể |
| Các đặc trưng | Inception-v3, 2048-D | ảnh và văn bản CLIP | CLIP | con người hoặc một giám khảo LLM |
| Tối thiểu | 10k so với thật giữ riêng | 30k | 5k | 200 cặp mù |
| Điểm yếu | N nhỏ, các miền xa ImageNet | bố cục yếu, các prompt ngắn | không được bao phủ | phương sai giám khảo, lựa chọn prompt |

## Sampling cost of unified models
type: comparison
from: phases/12-multimodal-ai/14-show-o-discrete-diffusion-unified/docs/en.md

| Yếu tố | Chameleon, Emu3 | Transfusion | Show-o |
|---|---|---|---|
| Giải mã | các token tự hồi quy | diffusion liên tục | diffusion rời rạc có mask |
| Số bước | 1024-4096 lượt | ~20 | ~16 |
| Mỗi bước | một token | lượt transformer đầy đủ | các token top-K được chốt |

## Audio numbers to beat
type: concepts
from: phases/06-speech-and-audio/17-audio-evaluation-metrics/docs/en.md

- **WER**: dưới 5% là ngang bằng con người trên lời nói đọc.
- **UTMOS**: tương quan ~0.9 với MOS của con người. F5-TTS 3.95, ground truth 4.08.
- **SECS**: trên 0.75 là một bản sao có thể nhận ra.
- **CLAP**: trên 0.3 là căn chỉnh văn bản-âm thanh hợp lý.
- **EER**: ECAPA trên VoxCeleb1-O cho 0.87%.
- **FAD**: MusicGen-small trên MusicCaps 4.5. Thấp hơn là tốt hơn.
- **MMAU-Pro**: xác suất ngẫu nhiên là 25% trên 4 lựa chọn.
- **Barge-in**: mục tiêu dưới 150 ms.

## Defaults
type: defaults
from: phases/08-generative-ai/14-evaluation-fid-clip-score/docs/en.md, phases/08-generative-ai/14-evaluation-fid-clip-score/code/main.py, phases/06-speech-and-audio/17-audio-evaluation-metrics/docs/en.md, phases/12-multimodal-ai/14-show-o-discrete-diffusion-unified/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Elo `k` | 32 | `elo_update` |
| Điểm Elo bắt đầu | 1000 | Cả hai mô hình |
| Các mẫu FID | 10k | FID N thấp không đáng tin cậy |
| Các mẫu điểm CLIP | 30k | Lấy trung bình thành một số vô hướng |
| Đầu vào Inception | 299×299 | Khớp các độ phân giải |
| Người nghe MOS | 20+ | 100+ mẫu mỗi mô hình |
| Các bước Show-o `T` | 8 | Lịch trình cosine |
| Ngưỡng sàn tỷ lệ giữ | 0.15 | `keep_ratio` mỗi bước |

## Troubleshooting
type: troubleshooting
from: phases/08-generative-ai/14-evaluation-fid-clip-score/docs/en.md, phases/06-speech-and-audio/17-audio-evaluation-metrics/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| FID thấp từ ít mẫu | N nhỏ đánh giá thấp hiệp phương sai | Dùng N từ 10k trở lên |
| FID vô nghĩa trên các khuôn mặt hoặc nghệ thuật | Inception được huấn luyện trên ImageNet | Bộ trích xuất miền, ví dụ FD-DINO |
| FID dịch chuyển giữa các độ phân giải | Resize 299×299 | So sánh ở độ phân giải khớp |
| Điểm CLIP tăng, ảnh không tốt hơn | "chất lượng cao, 4k, kiệt tác" | Kiểm tra binding và độ bão hòa |
| Elo vô nghĩa | Các mô hình đã thấy các prompt benchmark | Dùng các tập prompt giữ riêng |
| WER 5% che giấu 30% trên các giọng vùng miền | WER tổng hợp | Báo cáo theo lát cắt nhân khẩu học |
| UTMOS kém trên âm thanh được sao chép | Được huấn luyện trên lời nói sạch | Dùng một hội đồng MOS theo miền |
| FAD không so sánh được | Các tập tham chiếu khác nhau | Cùng tập tham chiếu cho mọi mô hình |

## Rules
type: tips
from: phases/08-generative-ai/14-evaluation-fid-clip-score/docs/en.md, phases/06-speech-and-audio/17-audio-evaluation-metrics/docs/en.md

- Chuẩn hóa văn bản trước WER. Báo cáo quy tắc chuẩn hóa.
- Báo cáo các phân phối. P50/P95/P99 cho độ trễ, theo lớp, theo danh mục.
- Chạy một benchmark công khai và một tập giữ riêng nội bộ.
- Cache các đặc trưng thật một lần dưới dạng một tệp `.npz`.
- Sinh đánh giá theo batch với `num_images_per_prompt=8`.
- Dùng ba thước đo đồng thuận, cộng một đánh giá định tính.

## Questions
type: qa
from: phases/08-generative-ai/14-evaluation-fid-clip-score/docs/en.md, phases/06-speech-and-audio/17-audio-evaluation-metrics/docs/en.md, phases/12-multimodal-ai/14-show-o-discrete-diffusion-unified/docs/en.md

- **Tại sao CMMD?** Nó dùng các đặc trưng CLIP và MMD. Nó ít chệch hơn và không có giả định Gaussian.
- **SECS cao, MOS thấp?** Âm sắc đúng nhưng giọng nói không tự nhiên.
- **EER hay minDCF?** minDCF liên quan đến production hơn. Nó đặt trọng số chi phí tại một điểm vận hành.
- **10k mẫu SDXL tốn gì?** Khoảng 11 giờ trên một L4 với từng yêu cầu một.
- **Tại sao Show-o inpaint miễn phí?** Việc huấn luyện của nó dự đoán các token có mask.
