---
id: audio-features
title: Audio Features, Classification and Metrics
code: AF
subtitle: Lấy mẫu, chia frame, lấy cửa sổ, mel, MFCC, phân loại và chấm âm thanh. Python stdlib từ các bài học.
hue: 25
sources: phases/06-speech-and-audio/01-audio-fundamentals, phases/06-speech-and-audio/02-spectrograms-mel-features, phases/06-speech-and-audio/03-audio-classification, phases/06-speech-and-audio/17-audio-evaluation-metrics
source_hash: bfd4e5e3ac478c89
---

## Waveform to label
type: architecture
from: phases/06-speech-and-audio/02-spectrograms-mel-features/docs/en.md, phases/06-speech-and-audio/03-audio-classification/docs/en.md, phases/06-speech-and-audio/03-audio-classification/code/main.py

```arch
node | wav | 1,1 | Waveform | floats in [-1, 1] | client
node | frame | 2,1 | Frames | 400 samples, hop 160 | process
node | stft | 3,1 | STFT | Hann window, FFT | process
node | mel | 4,1 | Mel filterbank | 80 triangles | process
node | log | 4,2 | Log-mel | Whisper input | store
node | mfcc | 3,2 | MFCC | DCT-II, keep 13 | process
node | pool | 2,2 | Pool | mean + var, 26 dims | process
node | clf | 1,2 | Classifier | k-NN, CNN, AST, BEATs | model
edge | wav | frame |
edge | frame | stft |
edge | stft | mel | magnitude
edge | mel | log | log
edge | log | mfcc | DCT
edge | mfcc | pool |
edge | pool | clf | cosine
```

## Formulas
type: concepts
from: phases/06-speech-and-audio/01-audio-fundamentals/docs/en.md, phases/06-speech-and-audio/02-spectrograms-mel-features/docs/en.md, phases/06-speech-and-audio/03-audio-classification/docs/en.md

- **Thời gian**: $t = n / sr$. Clip 10 s ở 16 kHz là 160,000 số thực dấu phẩy động.
- **Nyquist**: $sr / 2$. Năng lượng trên nó alias xuống bin thấp hơn.
- **Alias**: âm 7 kHz lấy mẫu ở 10 kHz gập về $10 - 7 = 3$ kHz.
- **Bin**: bin $k$ là $k \cdot sr / N$ Hz. Độ phân giải là $sr / N$.
- **Mel**: $m = 2595 \cdot \log_{10}(1 + f / 700)$
- **Hann**: $w(n) = 0.5 (1 - \cos(2 \pi n / (N - 1)))$
- **Frame**: $1 + (T - L) / hop$. 10 s ở 16 kHz cho 998 frame.
- **Mixup**: $x = \lambda x_1 + (1 - \lambda) x_2$, tương tự cho $y$.

## Feature defaults
type: defaults
from: phases/06-speech-and-audio/02-spectrograms-mel-features/docs/en.md, phases/06-speech-and-audio/01-audio-fundamentals/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Độ dài frame | 400 | 25 ms ở 16 kHz |
| Hop | 160 | 10 ms ở 16 kHz |
| Cửa sổ | Hann | Làm biên frame thuôn về không |
| Bin mel, ASR | 80 | Bao phủ 0 đến 8 kHz |
| Bin mel, phân loại | 128 | AST, PANNs, BEATs |
| Số MFCC | 13 | Bỏ hệ số 0, nó là năng lượng |
| Sàn log `eps` | 1e-10 | log(mel_spec + 1e-10) |
| Phát hiện từ khóa | 40 MFCC | Cho thiết bị rất nhỏ |

## Tasks in code
type: task-table
from: phases/06-speech-and-audio/01-audio-fundamentals/code/main.py, phases/06-speech-and-audio/02-spectrograms-mel-features/code/main.py, phases/06-speech-and-audio/03-audio-classification/code/main.py

| Tác vụ | Mã |
|---|---|
| Tổng hợp âm | `sine(freq_hz, sr, seconds, amp=0.5)` |
| Tìm tần số trội | `peak_freq(samples, sr)` |
| Chia frame tín hiệu | `frame_signal(signal, frame_len, hop)` |
| Biên độ STFT | `stft_magnitude(signal, frame_len, hop)` |
| Ngân hàng bộ lọc mel | `mel_filterbank(n_mels, n_fft, sr)` |
| Log-mel | `log_transform(mel_spec, eps=1e-10)` |
| MFCC | `dct_ii(x, n_coeffs)` |
| Bỏ phiếu k-NN | `knn(q, bank, labels, k=3)` |

## MFCC k-NN baseline
type: annotated-code
lang: python
from: phases/06-speech-and-audio/03-audio-classification/code/main.py

```python
sr = 8000                                   # demo rate in the code
mag = stft_mag(signal, frame_len, hop)      # Hann, then DFT per frame
fb = mel_filterbank(n_mels, frame_len, sr)  # n_mels x (n_fft // 2 + 1)
mels = apply_filterbank(mag, fb)            # weighted sum per mel bin
lm = log_transform(mels)                    # log(max(v, eps))
feats = [dct_ii(f, n_mfcc) for f in lm]     # 13 coefficients per frame
emb = summarize(feats)                      # mean + var, 26 dims
pred = knn(emb, X_train, y_train, k=3)      # cosine top k, majority vote
```

## Score a model
type: annotated-code
lang: python
from: phases/06-speech-and-audio/17-audio-evaluation-metrics/docs/en.md
span: 2

```python
from jiwer import wer, Compose, ToLowerCase, RemovePunctuation, Strip
transform = Compose([ToLowerCase(), RemovePunctuation(), Strip()])
score = wer(truth="Please turn on the lights.", hypothesis="please turn on the light",
            truth_transform=transform, hypothesis_transform=transform)
sv = EncoderClassifier.from_hparams("speechbrain/spkrec-ecapa-voxceleb")
secs = torch.nn.functional.cosine_similarity(emb_ref, emb_clone, dim=-1).item()  # SECS
fad = FrechetAudioDistance()
score = fad.get_fad_score("generated_folder/", "reference_folder/")  # lower is better
```

## Libraries
type: command-table
from: phases/06-speech-and-audio/01-audio-fundamentals/docs/en.md, phases/06-speech-and-audio/02-spectrograms-mel-features/docs/en.md, phases/06-speech-and-audio/03-audio-classification/docs/en.md, phases/06-speech-and-audio/17-audio-evaluation-metrics/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `soundfile` | Đọc WAV, FLAC, OGG dưới dạng float32 |
| `torchaudio.transforms.Resample` | Lấy mẫu lại với chống alias tích hợp |
| `numpy.fft.rfft` | FFT thực cho âm thanh thực |
| `torch.stft` | STFT vector hóa |
| `librosa.power_to_db` | dB chuẩn hóa theo tham chiếu |
| `ffprobe` | Báo cáo sr, kênh và codec của file |
| `jiwer` | WER và CER với chuẩn hóa |
| `ASTForAudioClassification.from_pretrained` | Tải AST để fine-tune |

## Pick a classifier
type: concepts
from: phases/06-speech-and-audio/03-audio-classification/docs/en.md

- **Dưới 1000 clip**: k-NN trên trung bình MFCC cộng tăng cường âm thanh.
- **1K đến 100K clip**: fine-tune BEATs hoặc AST.
- **Trên 100K clip**: huấn luyện từ đầu hoặc fine-tune Whisper-encoder.
- **Thời gian thực, edge**: CNN 40 MFCC, lượng tử hóa thành int8.
- **Đa nhãn**: BEATs-iter3 với BCE loss, mixup và SpecAugment.
- **Các lớp loại trừ nhau**: báo cáo độ chính xác top-1 và top-5.
- **Các lớp mất cân bằng**: báo cáo recall từng lớp và macro F1.

## Metrics
type: glossary
from: phases/06-speech-and-audio/17-audio-evaluation-metrics/docs/en.md

- **WER**: Word Error Rate. (S + D + I) / N sau chuẩn hóa.
- **CER**: Character Error Rate. Cho ngôn ngữ có thanh điệu.
- **RTFx**: giây âm thanh trên giây thời gian thực. Cao hơn tốt hơn.
- **MOS**: Mean Opinion Score. 1 đến 5, 20+ người nghe, 100+ mẫu.
- **UTMOS**: bộ dự đoán MOS được học. Tương quan ~0.9 với MOS con người.
- **SECS**: cosine ECAPA của tham chiếu và bản sao. Trên 0.75 là nhận ra được.
- **EER**: ngưỡng nơi FAR bằng FRR. ECAPA trên VoxCeleb1-O: 0.87%.
- **DER**: (FA + Miss + Confusion) / tổng thời gian người nói.
- **FAD**: khoảng cách Fréchet trên embedding VGGish. Thấp hơn tốt hơn.

## Troubleshooting
type: troubleshooting
from: phases/06-speech-and-audio/01-audio-fundamentals/docs/en.md, phases/06-speech-and-audio/02-spectrograms-mel-features/docs/en.md, phases/06-speech-and-audio/17-audio-evaluation-metrics/docs/en.md

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| Dữ liệu rác trông như lỗi mô hình | Stereo 44.1 kHz vào Whisper | Lấy mẫu lại thành 16 kHz mono float32 |
| Đỉnh FFT ở tần số sai | Năng lượng trên Nyquist bị alias | Lọc thông thấp trước giảm mẫu |
| Thất bại âm thầm sau triển khai | 80 mel khi huấn luyện, 128 khi suy luận | Ghi log hình dạng đặc trưng ở cả hai đầu |
| Mel trông khác | Trích đặc trưng ở 22.05 kHz | Sửa SR trước trích đặc trưng |
| Đầu vào Whisper trông sai | dB-mel, không phải log-mel | Đưa log-mel vào. Mã tùy chỉnh không tự phát hiện |
| WER tăng gấp đôi trong production | Chuẩn hóa theo phát ngôn khi huấn luyện, toàn cục khi suy luận | Dùng cùng chuẩn hóa |
| Frame cuối phẳng | Zero-padding ở cuối clip | Pad đối xứng hoặc sao chép |
| WER 5% che 30% trên giọng vùng miền | WER tổng hợp | Báo cáo theo lát nhân khẩu học |

## Questions
type: qa
from: phases/06-speech-and-audio/02-spectrograms-mel-features/docs/en.md, phases/06-speech-and-audio/01-audio-fundamentals/docs/en.md, phases/06-speech-and-audio/17-audio-evaluation-metrics/docs/en.md

- **Tại sao mel, không Hz?** Con người nghe cao độ theo thang log.
- **Tại sao cửa sổ?** Nó loại rò rỉ phổ ở biên frame.
- **Tại sao log-biên độ?** Biên độ thô trải 5-6 bậc độ lớn.
- **FFT lớn hơn?** Độ phân giải tần số tốt hơn. Độ phân giải thời gian kém hơn.
- **Tại sao FFT, không DFT?** DFT là O(N²). FFT là O(N log N).
- **Tại sao minDCF?** Nó đặt trọng số chi phí ở điểm hoạt động đã chọn.

## Tips
type: tips
from: phases/06-speech-and-audio/01-audio-fundamentals/docs/en.md, phases/06-speech-and-audio/02-spectrograms-mel-features/docs/en.md, phases/06-speech-and-audio/03-audio-classification/docs/en.md, phases/06-speech-and-audio/17-audio-evaluation-metrics/docs/en.md

- Khớp sample rate trước khi khớp bất kỳ thứ gì khác.
- Nếu không làm âm nhạc, bắt đầu với 80 log-mel.
- Bắt đầu với backbone đóng băng, không phải mô hình mới.
- Dùng lấy mẫu cân bằng trong huấn luyện, không trong đánh giá.
- Chuẩn hóa văn bản trước khi chấm WER. Báo cáo quy tắc.
- Báo cáo P50/P95/P99 cho độ trễ.
- Giữ tập giữ riêng nội bộ. Benchmark công khai bão hòa.
