# Evidence: cheatsheets/audio-features.md

Abbreviations: P06 = phases/06-speech-and-audio. L01 = P06/01-audio-fundamentals, L02 = P06/02-spectrograms-mel-features, L03 = P06/03-audio-classification, L17 = P06/17-audio-evaluation-metrics. d = docs/en.md, c = code/main.py.

## Waveform to label (architecture, 8 nodes, 7 edges)
- Dạng sóng, số thực dấu phẩy động trong [-1, 1]: L02/d:12, L01/d:26
- Frame, 400 mẫu, hop 160: L02/d:22
- STFT, cửa sổ Hann, FFT: L02/d:22
- Ngân hàng bộ lọc mel, 80 tam giác: L02/d:26, 28
- Log-mel, đầu vào Whisper: L02/d:30, 165
- MFCC, DCT-II, giữ 13: L02/d:32
- Pool, trung bình + phương sai, 26 chiều: L03/d:81
- Bộ phân loại k-NN, CNN, AST, BEATs: L03/d:20-26
- cạnh magnitude (biên độ STFT vào ngân hàng bộ lọc): L02/d:28
- cạnh cosine (độ tương đồng cosine k-NN): L03/c:112-122

## Formulas (concepts, 8)
- t = n / sr, 10 s ở 16 kHz = 160,000 số thực dấu phẩy động: L01/d:26
- Nyquist sr/2, aliasing: L01/d:39
- 7 kHz ở 10 kHz gập về 3 kHz: L01/d:97
- bin k = k · sr / N, độ phân giải sr / N: L01/d:43, 132
- công thức mel: L02/d:26
- công thức Hann: L02/d:57-58
- frame 1 + (len - frame_len) // hop, 998 frame: L02/d:45-50
- Công thức Mixup: L03/d:173

## Feature defaults (defaults, 8)
- Độ dài frame 400, 25 ms ở 16 kHz: L02/d:22
- Hop 160, 10 ms: L02/d:22, 160
- Cửa sổ Hann, làm biên thuôn về không: L02/d:22, 161
- 80 bin mel, 0 đến 8 kHz: L02/d:26
- 128 log-mel cho AST, PANNs, BEATs: L02/d:130
- MFCC 13, hệ số đầu là năng lượng, bị bỏ: L02/d:32, 120
- eps 1e-10, log(mel_spec + 1e-10): L02/d:30, 103
- Phát hiện từ khóa 40 MFCC cho thiết bị rất nhỏ: L02/d:133

## Tasks in code (task-table, 8)
- sine(freq_hz, sr, seconds, amp=0.5): L01/c:14
- peak_freq(samples, sr): L01/c:60
- frame_signal(signal, frame_len, hop): L02/c:43
- stft_magnitude(signal, frame_len, hop): L02/c:50
- mel_filterbank(n_mels, n_fft, sr): L03/c:61
- log_transform(mel_spec, eps=1e-10): L02/c:100
- dct_ii(x, n_coeffs): L02/c:104
- knn(q, bank, labels, k=3): L03/c:119

## MFCC k-NN baseline (annotated-code, 8 lines)
- sr = 8000: L03/c:127
- stft_mag, Hann rồi DFT: L03/c:47-50, 98
- mel_filterbank(n_mels, frame_len, sr), half = n_fft // 2 + 1: L03/c:65, 99
- apply_filterbank tổng có trọng số: L03/c:77-82, 100
- log_transform log(max(v, eps)): L03/c:85-86, 101
- dct_ii mỗi frame, n_mfcc=13: L03/c:97, 102
- summarize trung bình + phương sai, 26 chiều: L03/c:105-109, L03/d:81
- knn(feat, X_train, y_train, k=3), bỏ phiếu đa số top k cosine: L03/c:119-122, 154

## Score a model (annotated-code, 8 lines)
- import jiwer và phép biến đổi Compose: L17/d:123-125
- wer(truth=..., hypothesis=..., transforms), ~0.17: L17/d:126-132
- EncoderClassifier.from_hparams("speechbrain/spkrec-ecapa-voxceleb"): L17/d:150-151
- cosine_similarity(emb_ref, emb_clone, dim=-1).item(): L17/d:155
- FrechetAudioDistance, get_fad_score: L17/d:161-163
- FAD thấp hơn tốt hơn: L17/d:78

## Libraries (command-table, 8)
- soundfile, WAV/FLAC/OGG, float32: L01/d:105
- torchaudio.transforms.Resample, chống alias tích hợp: L01/d:106
- numpy.fft.rfft: L01/d:89
- torch.stft vector hóa: L02/d:72
- librosa.power_to_db dB chuẩn hóa theo tham chiếu: L02/d:107
- ffprobe báo cáo sr/channels/codec: L01/d:109
- jiwer WER/CER với chuẩn hóa: L17/d:32, 222
- ASTForAudioClassification.from_pretrained: L03/d:125-128

## Pick a classifier (concepts, 7)
- Tập dữ liệu rất nhỏ (<1000 clip) k-NN trên trung bình MFCC + tăng cường: L03/d:146
- Trung bình 1K–100K fine-tune BEATs hoặc AST: L03/d:147
- Lớn >100K từ đầu hoặc Whisper-encoder: L03/d:148
- Edge thời gian thực CNN 40 MFCC int8: L03/d:149
- Đa nhãn BEATs-iter3 BCE + mixup + SpecAugment: L03/d:150
- Loại trừ nhau: độ chính xác top-1, top-5: L03/d:40
- Mất cân bằng: recall từng lớp + macro F1: L03/d:42

## Metrics (glossary, 9)
- WER (S + D + I) / N: L17/d:32, 210
- CER ngôn ngữ có thanh điệu: L17/d:34
- RTFx giây âm thanh trên giây thời gian thực, cao hơn tốt hơn: L17/d:36
- MOS 1-5, 20+ người nghe, 100+ mẫu: L17/d:42
- UTMOS tương quan ~0.9: L17/d:44
- SECS cosine ECAPA, > 0.75 bản sao nhận ra được: L17/d:46
- EER FAR = FRR, ECAPA VoxCeleb1-O 0.87%: L17/d:58
- DER (FA + Miss + Confusion) / total_speaker_time: L17/d:64
- FAD khoảng cách Fréchet trên embedding VGGish, thấp hơn tốt hơn: L17/d:78, 217

## Troubleshooting (troubleshooting, 8)
- Stereo 44.1 kHz vào Whisper, 16 kHz mono float32: L01/d:111
- năng lượng trên Nyquist bị alias, thông thấp trước giảm mẫu: L01/d:39
- số mel không khớp 80 so với 128, ghi log hình dạng đặc trưng: L02/d:139
- mel ở 22.05 kHz, sửa SR trước trích đặc trưng: L02/d:140
- dB so với log, mã tùy chỉnh không tự phát hiện: L02/d:141
- lệch chuẩn hóa tăng gấp đôi WER: L02/d:142
- zero-padding frame cuối phẳng, pad đối xứng hoặc sao chép: L02/d:143
- WER 5% che 30% trên giọng vùng miền, báo cáo theo lát: L17/d:193

## Questions (qa, 6)
- mel khớp cảm nhận cao độ theo log: L02/d:16
- cửa sổ loại rò rỉ phổ: L02/d:61
- biên độ thô trải 5-6 bậc: L02/d:24
- FFT lớn hơn: tần số tốt hơn, độ phân giải thời gian kém hơn: L02/d:34
- DFT O(N²), FFT O(N log N): L01/d:45, 89
- minDCF chi phí có trọng số tại điểm hoạt động: L17/d:60

## Tips (tips, 7)
- khớp sample rate trước: L01/d:111
- bắt đầu với 80 log-mel trừ khi âm nhạc: L02/d:135
- bắt đầu với backbone đóng băng: L03/d:153
- lấy mẫu cân bằng trong huấn luyện, không đánh giá: L03/d:34
- chuẩn hóa trước chấm điểm, báo cáo quy tắc: L17/d:184
- P50/P95/P99 cho độ trễ: L17/d:185
- tập giữ riêng nội bộ, bão hòa benchmark: L17/d:194
