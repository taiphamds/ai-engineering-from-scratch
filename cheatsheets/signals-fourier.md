---
id: signals-fourier
title: Complex Numbers, Fourier and Signals
code: CN
subtitle: Các phép xoay phức, DFT và FFT, các cửa sổ, lấy mẫu, spectrogram, các mel filterbank và MFCC. Python từ các bài học.
hue: 290
sources: phases/01-math-foundations/19-complex-numbers, phases/01-math-foundations/20-fourier-transform, phases/06-speech-and-audio/01-audio-fundamentals, phases/06-speech-and-audio/02-spectrograms-mel-features
source_hash: 0f1df4b429171683
---

## Cooley-Tukey FFT, 8 points
type: architecture
from: phases/01-math-foundations/20-fourier-transform/docs/en.md

```arch
node | x | 1,1 | x[0..7] | 8 samples
node | even | 2,1 | Even half | x[0,2,4,6]
node | odd | 2,2 | Odd half | x[1,3,5,7]
node | ek | 3,1 | E[0..3] | 4-pt FFT
node | ok | 3,2 | O[0..3] | 4-pt FFT
node | out | 4,1 | X[0..7] | E[k] +/- twiddle * O[k]
edge | x | even | split
edge | x | odd | split
edge | even | ek |
edge | odd | ok |
edge | ek | out | combine
edge | ok | out | twiddle
```

## Waveform to log-mel and MFCC
type: flow
from: phases/06-speech-and-audio/02-spectrograms-mel-features/docs/en.md, phases/06-speech-and-audio/02-spectrograms-mel-features/code/main.py

1. **Frame**: cắt các cửa sổ 25 ms với một hop 10 ms. Tại 16 kHz đó là 400 và 160 mẫu.
2. **Cửa sổ**: nhân mỗi frame với `hann(N)`. Nó làm các mép giảm dần về không.
3. **STFT**: lấy độ lớn FFT của mỗi frame. Shape là `(n_frames, n_freq_bins)`.
4. **Mel**: nhân với filterbank tam giác. 80 mel trên 0 đến 8 kHz là tiêu chuẩn ASR.
5. **Log**: `log(mel_spec + 1e-10)` nén dải động.
6. **MFCC**: áp dụng `dct_ii` cho mỗi frame log-mel. Giữ 13 hệ số đầu tiên.

## Tasks in code
type: task-table
from: phases/01-math-foundations/19-complex-numbers/docs/en.md, phases/01-math-foundations/20-fourier-transform/docs/en.md, phases/01-math-foundations/20-fourier-transform/code/fourier.py, phases/06-speech-and-audio/02-spectrograms-mel-features/docs/en.md

| Tác vụ | Mã |
|---|---|
| Xoay một điểm 45 độ | `point * euler(math.pi / 4)` |
| N điểm trên đường tròn đơn vị | `roots_of_unity(N)` |
| Biến đổi và nghịch đảo, O(N^2) | `dft(x)`, rồi `idft(X)` |
| Biến đổi nhanh, lũy thừa của 2 | `fft(x)` |
| Năng lượng mỗi tần số | `power_spectrum(X)` |
| Tích chập tuyến tính bằng FFT | `convolve_fft(x, h)` |
| Tách một tín hiệu thành các frame | `frame(signal, frame_len, hop)` |
| Ma trận mel filterbank | `mel_filterbank(n_mels, n_fft, sr)` |

## Spectra in NumPy and SciPy
type: annotated-code
lang: python
from: phases/01-math-foundations/19-complex-numbers/docs/en.md, phases/01-math-foundations/20-fourier-transform/docs/en.md, phases/06-speech-and-audio/01-audio-fundamentals/docs/en.md

```python
waveform, sr = sf.read("clip.wav", dtype="float32")  # float32 in [-1, 1]
spectrum = np.fft.fft(signal)
freqs = np.fft.fftfreq(256, d=1/256)  # frequency of each bin
power = np.abs(spectrum) ** 2  # power spectrum
window = windows.hann(256)  # from scipy.signal
result = fftconvolve(signal, kernel, mode='full')
frequencies, times, Zxx = stft(signal, fs=sample_rate, nperseg=256)
spectrogram = np.abs(Zxx) ** 2  # (n_frequencies, n_time_frames)
print(cmath.exp(1j * cmath.pi))  # Euler: close to -1
```

## Mel features from scratch
type: annotated-code
lang: python
from: phases/06-speech-and-audio/02-spectrograms-mel-features/docs/en.md, phases/06-speech-and-audio/02-spectrograms-mel-features/code/main.py

```python
def hz_to_mel(f):
    return 2595.0 * math.log10(1.0 + f / 700.0)
mag = stft_magnitude(signal, frame_len=400, hop=160)  # Hann + DFT per frame
fb = mel_filterbank(n_mels, n_fft, sr)  # 80 mels, n_fft=400 gives (80, 201)
mel_spec = apply_filterbank(cmag, fb)  # one weighted sum per mel bin
lm = log_transform(mel_spec)  # eps=1e-10
mfcc = dct_ii(lm[len(lm) // 2], 13)  # coefficient 0 is overall energy
```

## Key formulas
type: concepts
from: phases/01-math-foundations/19-complex-numbers/docs/en.md, phases/01-math-foundations/20-fourier-transform/docs/en.md, phases/06-speech-and-audio/02-spectrograms-mel-features/docs/en.md

- **Nhân**: $(a + bi)(c + di) = (ac - bd) + (ad + bc)i$. Các độ lớn nhân, các góc cộng.
- **Dạng cực**: $r = \sqrt{a^2 + b^2}$ và $\theta = \mathop{\mathrm{atan2}}(b, a)$.
- **Euler**: $e^{i\theta} = \cos\theta + i \sin\theta$. Nhân với nó để xoay $\theta$.
- **DFT**: $X[k] = \sum_{n=0}^{N-1} x[n] \, e^{-2\pi i k n/N}$.
- **DFT nghịch đảo**: số mũ dương và một hệ số $1/N$. Tái tạo là chính xác.
- **Các bin**: $f_k = k \cdot f_s / N$, độ phân giải $f_s / N$, tối đa $f_s / 2$.
- **Định lý tích chập**: $x * h = \text{IFFT}(\text{FFT}(x) \cdot \text{FFT}(h))$.
- **Mel**: $m = 2595 \cdot \log_{10}(1 + f / 700)$.

## Sample rates
type: command-table
from: phases/06-speech-and-audio/01-audio-fundamentals/docs/en.md

| Lệnh | Chức năng |
|---|---|
| 8 kHz | Điện thoại. Nyquist tại 4 kHz triệt các phụ âm. Tránh cho ASR |
| 16 kHz | Tiêu chuẩn ASR. Một clip 10 s là 160,000 số thực |
| 22.05 kHz | Huấn luyện vocoder TTS cho các mô hình cũ hơn |
| 24 kHz | TTS hiện đại |
| 44.1 kHz | Âm thanh CD, âm nhạc |
| 48 kHz | Phim, âm thanh chuyên nghiệp, TTS độ trung thực cao |

## Window functions
type: command-table
from: phases/01-math-foundations/20-fourier-transform/docs/en.md

| Lệnh | Chức năng |
|---|---|
| Chữ nhật | Không cửa sổ. Các búp phụ -13 dB. Tín hiệu tuần hoàn chính xác trong N |
| Hann | 0.5 (1 - cos(2 pi n / (N-1))). -31 dB. Mục đích chung |
| Hamming | 0.54 - 0.46 cos(2 pi n / (N-1)). -42 dB. Phân tích tiếng nói |
| Blackman | Búp chính rộng. -58 dB. Triệt búp phụ là quan trọng |

## Numbers and defaults
type: defaults
from: phases/06-speech-and-audio/01-audio-fundamentals/docs/en.md, phases/06-speech-and-audio/02-spectrograms-mel-features/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Độ dài frame tại 16 kHz | 400 | Cửa sổ 25 ms |
| Hop tại 16 kHz | 160 | 10 ms. 10 s cho 998 frame |
| Các bin mel cho ASR | 80 | Phân loại âm thanh sử dụng 128 |
| Các hệ số MFCC | 13 | Phát hiện từ khóa sử dụng 40 |
| Epsilon log-mel | 1e-10 | Bên trong log(mel_spec + eps) |
| Epsilon log-độ lớn | 1e-6 | Bên trong log(abs(X) + eps) |
| FFT 1024 điểm tại 16 kHz | 15.6 Hz | 512 bin dùng được trên 0 đến 8 kHz |
| Định dạng trao đổi PCM | 16 bit | int16, phạm vi cộng hoặc trừ 32,767 |

## Troubleshooting
type: troubleshooting
from: phases/06-speech-and-audio/01-audio-fundamentals/docs/en.md, phases/06-speech-and-audio/02-spectrograms-mel-features/docs/en.md, phases/01-math-foundations/20-fourier-transform/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Đầu ra rác trông như một lỗi mô hình | Tần số lấy mẫu không khớp | Khớp tần số lấy mẫu trước. 16 kHz mono float32 |
| Âm 7 kHz đạt đỉnh tại 3 kHz | Aliasing trên Nyquist | Lọc thông thấp trước giảm mẫu |
| Các tần số cao giả | Rò rỉ phổ tại các mép frame | Áp dụng một cửa sổ Hann hoặc Hamming |
| Thất bại âm thầm khi suy luận | Số mel không khớp, 80 đối chiếu 128 | Ghi log shape đặc trưng tại cả hai đầu |
| Đầu vào sai cho Whisper | dB-mel, không phải log-mel | Cấp log-mel |
| WER tăng gấp đôi trong production | Drift chuẩn hóa | Sử dụng cùng chuẩn hóa trong huấn luyện và suy luận |
| Phổ phẳng trong các frame cuối | Padding bằng không ở cuối | Pad đối xứng hoặc lặp lại |
| Tích chập FFT quấn vòng | DFT tính tích chập vòng | Zero-pad đến N + M - 1 |

## Questions
type: qa
from: phases/01-math-foundations/19-complex-numbers/docs/en.md, phases/01-math-foundations/20-fourier-transform/docs/en.md, phases/06-speech-and-audio/02-spectrograms-mel-features/docs/en.md

- **Zero-padding có thêm độ phân giải không?** Không. Độ phân giải cần $T = 1 / \Delta f$ giây dữ liệu.
- **Tại sao chỉ giữ N/2 + 1 bin đầu tiên?** Với đầu vào thực, $X[N-k]$ là liên hợp của $X[k]$.
- **Tại sao i là một phép xoay?** Nhân với i để xoay 90 độ. Hai lần xoay cho $i^2 = -1$.
- **RoPE sử dụng điều này thế nào?** Nó xoay các query và key. Vị trí tương đối trở thành một góc.
- **Tại sao mel, không phải Hz?** Con người nghe cao độ trên một thang log. 100 đến 200 Hz nghe như 1000 đến 2000 Hz.
- **Parseval nói gì?** Năng lượng giống nhau trong các miền thời gian và tần số.

## Tips
type: tips
from: phases/01-math-foundations/19-complex-numbers/docs/en.md, phases/01-math-foundations/20-fourier-transform/docs/en.md, phases/06-speech-and-audio/02-spectrograms-mel-features/docs/en.md

- Bắt đầu với 80 log-mel trừ khi bạn làm việc về âm nhạc.
- Một FFT lớn hơn cho độ phân giải tần số tốt hơn và độ phân giải thời gian tệ hơn.
- Sử dụng độ dài lũy thừa của 2 cho FFT. Zero-pad đến lũy thừa tiếp theo của 2.
- N căn đơn vị có độ lớn 1 và tổng bằng không.
- Kiểm tra `idft(dft(x))` đối chiếu với x. Nó phải khớp đến độ chính xác máy.
- Hệ số MFCC 0 encode năng lượng tổng thể. Các mô hình thường bỏ nó.
