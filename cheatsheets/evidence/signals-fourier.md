# Evidence: cheatsheets/signals-fourier.md

Abbreviations: L19 = phases/01-math-foundations/19-complex-numbers, L20 = phases/01-math-foundations/20-fourier-transform, A01 = phases/06-speech-and-audio/01-audio-fundamentals, A02 = phases/06-speech-and-audio/02-spectrograms-mel-features. d = docs/en.md. L20/c = code/fourier.py, A02/c = code/main.py.

## Cooley-Tukey FFT, 8 points (architecture, 6 nodes, 6 edges)
- x[0..7] 8 mẫu, tách chẵn/lẻ: L20/d:93-94
- Nửa chẵn x[0,2,4,6]: L20/d:93
- Nửa lẻ x[1,3,5,7]: L20/d:94
- E[0..3] từ FFT 4 điểm: L20/d:95
- O[0..3] từ FFT 4 điểm: L20/d:96
- X[0..7] kết hợp với các hệ số twiddle: L20/d:97-98
- X[k] = E[k] + twiddle O[k], X[k + N/2] = E[k] - twiddle O[k]: L20/d:81-82

## Waveform to log-mel and MFCC (flow, 6 steps)
1. cửa sổ 25 ms, hop 10 ms, 400 và 160 mẫu tại 16 kHz: A02/d:22
2. cửa sổ hann(N) làm các mép giảm dần: A02/d:57-61, 161
3. độ lớn FFT mỗi frame, shape (n_frames, n_freq_bins): A02/d:22
4. Filterbank tam giác, 80 mel trên 0 đến 8 kHz: A02/d:26-28
5. log(mel_spec + 1e-10): A02/d:30
6. DCT kiểu II, 13 hệ số đầu: A02/d:32, 120

## Tasks in code (task-table, 8 rows)
- point * euler(math.pi / 4): L19/d:338-339
- roots_of_unity(N): L19/d:383-384
- dft(x), idft(X), O(N^2): L20/d:300, 319, L19/d:359
- fft(x) lũy thừa của 2: L20/d:334-337
- power_spectrum(X): L20/d:360
- convolve_fft(x, h), zero-pad đến len(x) + len(h) - 1: L20/d:363-378
- frame(signal, frame_len, hop): A02/d:45
- mel_filterbank(n_mels, n_fft, sr): A02/d:83

## Spectra in NumPy and SciPy (annotated-code, 9 lines)
- sf.read("clip.wav", dtype="float32"), float32 trong [-1, 1]: A01/d:41, 61
- np.fft.fft(signal), np.fft.fftfreq(256, d=1/256), np.abs(spectrum) ** 2: L20/d:389-392
- windows.hann(256) từ scipy.signal: L20/d:401-403
- fftconvolve(signal, kernel, mode='full'): L20/d:411-413
- stft(signal, fs=sample_rate, nperseg=256), np.abs(Zxx) ** 2: L20/d:421-422
- Shape (n_frequencies, n_time_frames): L20/d:425
- print(cmath.exp(1j * cmath.pi)): L19/d:405-407, e^{i pi} = -1: L19/d:138

## Mel features from scratch (annotated-code, 7 lines)
- hz_to_mel: A02/d:77-78, A02/c:56-57
- stft_magnitude(signal, frame_len=400, hop=160), Hann + DFT: A02/d:66-69
- mel_filterbank, 80 mel với n_fft=400 cho (80, 201): A02/d:98, A02/c:64
- mel_spec = apply_filterbank(cmag, fb): A02/c:85, 149
- lm = log_transform(mel_spec), eps=1e-10: A02/c:100, 150
- mfcc = dct_ii(lm[len(lm) // 2], 13), hệ số 0 là năng lượng: A02/c:159-161

## Key formulas (concepts, 8 bullets)
- Nhân phức, các độ lớn nhân và các góc cộng: L19/d:61, 114-120
- Dạng cực r và atan2: L19/d:107-108
- Euler và phép xoay: L19/d:131, 153
- định nghĩa DFT: L20/d:34
- DFT nghịch đảo, số mũ dương, 1/N, chính xác: L20/d:60-65
- Tần số bin, độ phân giải, Nyquist: L20/d:127-129
- Định lý tích chập: L20/d:143
- Công thức mel: A02/d:26

## Sample rates (command-table, 6 rows)
- 8 kHz: A01/d:32
- 16 kHz, 10 s tại 16 kHz là 160,000 số thực: A01/d:26, 33
- 22.05 kHz: A01/d:34
- 24 kHz: A01/d:35
- 44.1 kHz: A01/d:36
- 48 kHz: A01/d:37

## Window functions (command-table, 4 rows)
- Chữ nhật -13 dB: L20/d:183
- Công thức Hann, -31 dB: L20/d:184, 190
- Công thức Hamming, -42 dB: L20/d:185, 191
- Blackman -58 dB: L20/d:186

## Numbers and defaults (defaults, 8 rows)
- 400 mẫu, 25 ms: A02/d:22, 50
- 160 hop, 10 ms, 998 frame cho 10 s: A02/d:22, 50
- 80 mel, 128 cho phân loại âm thanh: A02/d:26, 130
- 13 MFCC, 40 cho phát hiện từ khóa: A02/d:32, 133
- 1e-10 log-mel eps: A02/d:30
- 1e-6 log-độ lớn eps: A02/d:24
- FFT 1024 điểm tại 16 kHz, 512 bin, 15.6 Hz: A01/d:45
- PCM 16 bit, ±32,767: A01/d:41

## Troubleshooting (troubleshooting, 8 rows)
- Tần số lấy mẫu không khớp trông như một lỗi mô hình, 16 kHz mono float32: A01/d:111
- 7 kHz tại 10 kHz gập về 3 kHz: A01/d:97; thông thấp trước giảm mẫu: A01/d:39
- Rò rỉ phổ, áp dụng cửa sổ: L20/d:175-177
- Số mel không khớp: A02/d:139
- dB so với log cho Whisper: A02/d:141
- Drift chuẩn hóa tăng gấp đôi WER: A02/d:142
- Rò rỉ padding: A02/d:143
- Tích chập vòng, zero-pad đến N + M - 1: L20/d:155

## Questions (qa, 6 bullets)
- Zero-padding không tăng độ phân giải, T = 1 / delta f: L20/d:280-282
- Đối xứng liên hợp, N/2 + 1 hệ số đầu: L20/d:53
- i là một phép xoay 90 độ: L19/d:220
- RoPE xoay các vector query và key: L19/d:245
- Mel và nhận thức cao độ log: A02/d:16
- Parseval năng lượng được bảo toàn: L20/d:209

## Tips (tips, 6 bullets)
- Bắt đầu với 80 log-mel trừ khi âm nhạc: A02/d:135
- Kích thước FFT đánh đổi độ phân giải tần số lấy thời gian: A02/d:34
- Lũy thừa của 2, zero-pad: L20/d:106
- Các căn đơn vị độ lớn 1, tổng bằng không: L19/d:387-389
- DFT rồi IDFT trả lại tín hiệu: L19/d:378
- Hệ số 0 encode năng lượng, được bỏ: A02/d:120
