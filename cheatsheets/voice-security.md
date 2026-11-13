---
id: voice-security
title: Speaker Verification, Spoofing and Watermarks
code: SV
subtitle: Đăng ký, chấm điểm và đặt ngưỡng người nói, phát hiện âm thanh giả mạo và đánh dấu mọi lần sinh bằng watermark và C2PA.
hue: 0
sources: phases/06-speech-and-audio/06-speaker-recognition-verification, phases/06-speech-and-audio/16-anti-spoofing-audio-watermarking, phases/18-ethics-safety-alignment/23-watermarking-synthid-stable-signature-c2pa
source_hash: 724639f70381c5ae
---

## Verify and mark
type: architecture
from: phases/06-speech-and-audio/06-speaker-recognition-verification/docs/en.md, phases/06-speech-and-audio/16-anti-spoofing-audio-watermarking/docs/en.md

```arch
node | test | 1,1 | Test utterance | 3 s or more | client
node | cm | 2,1 | Countermeasure | AASIST or RawNet2 | model
node | emb | 3,1 | Speaker encoder | ECAPA-TDNN, 192-d | model
node | score | 4,1 | Cosine score | threshold from a dev set | process
node | gen | 1,2 | TTS output | every generation | model
node | wm | 2,2 | AudioSeal | 16-bit payload | process
node | c2pa | 3,2 | C2PA manifest | signed metadata | store
node | enr | 4,2 | Enrollment | 3 to 5 clean clips, mean | store
edge | test | cm | real or fake
edge | cm | emb | real
edge | emb | score |
edge | enr | score | anchor
edge | gen | wm |
edge | wm | c2pa | sign
```

## Tasks in code
type: task-table
from: phases/06-speech-and-audio/06-speaker-recognition-verification/docs/en.md, phases/06-speech-and-audio/16-anti-spoofing-audio-watermarking/docs/en.md, phases/18-ethics-safety-alignment/23-watermarking-synthid-stable-signature-c2pa/code/main.py
span: 2

| Tác vụ | Mã |
|---|---|
| Xác minh người nói | `verify(enroll, test, threshold=0.75)` |
| EER và ngưỡng của nó | `eer(same_scores, diff_scores)` |
| Phân tách người nói trong cuộc họp | `Pipeline.from_pretrained("pyannote/speaker-diarization-3.1")` |
| Tải bộ sinh watermark | `AudioSeal.load_generator("audioseal_wm_16bits")` |
| Phát hiện watermark | `detector.detect_watermark(watermarked, sample_rate=16000)` |
| Đặc trưng giả mạo đồ chơi | `spectral_rolloff(spec, percentile=0.85)` |
| Watermark văn bản đồ chơi | `watermarked_sample(n, seed_prefix, bias=0.9)` |
| z-score token xanh | `detect(tokens)` |

## Verify with ECAPA
type: annotated-code
lang: python
from: phases/06-speech-and-audio/06-speaker-recognition-verification/docs/en.md

```python
from speechbrain.pretrained import EncoderClassifier
clf = EncoderClassifier.from_hparams(source="speechbrain/spkrec-ecapa-voxceleb")
enroll = torch.stack([clf.encode_batch(load(x))           # 3-5 clean samples
                      for x in enrollment_clips]).mean(0)  # average them
score = clf.similarity(enroll, clf.encode_batch(load("test.wav"))).item()
verdict = score > 0.25                                     # tune on your data
```

## Embed and detect AudioSeal
type: annotated-code
lang: python
from: phases/06-speech-and-audio/16-anti-spoofing-audio-watermarking/docs/en.md

```python
generator = AudioSeal.load_generator("audioseal_wm_16bits")
detector = AudioSeal.load_detector("audioseal_detector_16bits")
audio = load_wav("generated.wav", sr=16000)[None, None, :]
payload = torch.tensor([[1, 0, 1, 1, 0, 1, 0, 0, 1, 1, 0, 1, 0, 1, 1, 0]])
watermark = generator.get_watermark(audio, sample_rate=16000, message=payload)
watermarked = audio + watermark
result, decoded_payload = detector.detect_watermark(watermarked, sample_rate=16000)
```

## Ship a generation
type: flow
from: phases/06-speech-and-audio/16-anti-spoofing-audio-watermarking/docs/en.md

1. **Sự đồng ý**: với tham chiếu nhân bản, `verify_consent(user_id, clone_reference)` trước.
2. **Tổng hợp**: `tts_model.synthesize(text, voice)`.
3. **Watermark**: `audioseal_embed(audio, payload=build_payload(user_id, model_id))`.
4. **Ký**: `c2pa_sign(audio_with_wm, user_id, timestamp=now())` cho manifest.
5. **Ghi log**: giữ audit log tuân thủ chính sách lưu giữ.
6. **Kiểm tra**: chạy bộ phát hiện trong CI của bạn.

## Formulas
type: concepts
from: phases/06-speech-and-audio/06-speaker-recognition-verification/docs/en.md, phases/18-ethics-safety-alignment/23-watermarking-synthid-stable-signature-c2pa/docs/en.md, phases/18-ethics-safety-alignment/23-watermarking-synthid-stable-signature-c2pa/code/main.py, phases/06-speech-and-audio/16-anti-spoofing-audio-watermarking/docs/en.md

- **EER**: ngưỡng mà Tỷ lệ Chấp nhận Sai bằng Tỷ lệ Từ chối Sai.
- **AAM-softmax**: $\cos(\theta + m)$ cho lớp đúng. Điển hình $m = 0.2$, $s = 30$.
- **Xác minh**: 1:1. Nhận dạng: 1:N. Open-set: người nói chưa đăng ký trong tập kiểm thử.
- **Danh sách xanh**: hash K token trước, thêm $\delta$ vào logit xanh.
- **z-score**: (số lượng xanh - kỳ vọng) / $\sqrt{n p (1 - p)}$, $p = 0.5$.
- **Độ chính xác Khôi phục Bit**: tỷ lệ bit payload được khôi phục sau tấn công.

## Watermark families
type: concepts
from: phases/06-speech-and-audio/16-anti-spoofing-audio-watermarking/docs/en.md, phases/18-ethics-safety-alignment/23-watermarking-synthid-stable-signature-c2pa/docs/en.md

- **AudioSeal**: định vị cục bộ, mỗi khung. Sống sót qua MP3, AAC, EQ, tốc độ ±10%, nhiễu SNR +10 dB.
- **WavMark**: 32 bit/giây. Nhiễu Gaussian hoặc nén MP3 loại bỏ nó.
- **WaveVerify**: bộ sinh FiLM, bộ phát hiện Mixture-of-Experts. Xử lý đảo ngược và tốc độ.
- **Stable Signature**: decoder ảnh đã fine-tune. Fine-tune decoder loại bỏ nó.
- **SynthID-text**: lấy mẫu token tiếp theo có độ chệch. Diễn đạt lại phá hủy nó.
- **Dịch cao độ**: Độ chính xác Khôi phục Bit dưới 0.6 cho tất cả watermark.

## Numbers
type: defaults
from: phases/06-speech-and-audio/06-speaker-recognition-verification/docs/en.md, phases/06-speech-and-audio/16-anti-spoofing-audio-watermarking/docs/en.md, phases/18-ethics-safety-alignment/23-watermarking-synthid-stable-signature-c2pa/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Embedding ECAPA | 192-d | WavLM-large là 256-d |
| Ngưỡng ECAPA | 0.25 | Điển hình SpeechBrain, điều chỉnh nó |
| Mẫu đăng ký | 3-5 | Mẫu sạch, lấy trung bình |
| ECAPA trên VoxCeleb1-O | 0.87% | EER, 15 M tham số |
| ASVspoof 5 SOTA | ~7.23% | EER. Trong thực tế kỳ vọng 5-10% |
| Payload AudioSeal | 16-bit | Mỗi khung ở 16 kHz |
| Bộ phát hiện AudioSeal | 485× thời gian thực | Nhanh hơn WavMark 1000× |
| z watermark văn bản | 4 | z >= 4 là bằng chứng rất mạnh |

## Abbreviations
type: glossary
from: phases/06-speech-and-audio/06-speaker-recognition-verification/docs/en.md, phases/06-speech-and-audio/16-anti-spoofing-audio-watermarking/docs/en.md, phases/18-ethics-safety-alignment/23-watermarking-synthid-stable-signature-c2pa/docs/en.md

- **ECAPA-TDNN**: conv 1D, squeeze-excitation, attention pooling thành 192-d.
- **PLDA**: LDA Xác suất. Chấm điểm tỷ số khả năng trên cosine.
- **AS-norm**: chuẩn hóa mỗi điểm so với một nhóm kẻ mạo danh.
- **CM**: biện pháp đối phó. Lời nói thật hoặc tổng hợp.
- **SASV**: xác minh người nói cộng CM trong một hệ thống sinh trắc học.
- **AASIST**: graph attention trên đặc trưng phổ. SOTA chống giả mạo.
- **C2PA**: metadata nguồn gốc được ký bằng mật mã, có dấu hiệu phát hiện can thiệp.
- **SynthID**: watermark cho văn bản, ảnh, âm thanh và video.

## Troubleshooting
type: troubleshooting
from: phases/06-speech-and-audio/06-speaker-recognition-verification/docs/en.md, phases/06-speech-and-audio/16-anti-spoofing-audio-watermarking/docs/en.md, phases/18-ethics-safety-alignment/23-watermarking-synthid-stable-signature-c2pa/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| EER tăng trên cuộc gọi điện thoại | Huấn luyện trên video web VoxCeleb | Đánh giá trên kênh mục tiêu |
| EER suy giảm mạnh | Âm thanh kiểm thử dưới 3 giây | Lấy âm thanh kiểm thử dài hơn |
| Anchor thất bại cho một người nói | Một lần đăng ký nhiễu | Lấy trung bình 3 mẫu sạch trở lên |
| Độ lớn chi phối điểm | Embedding chưa chuẩn hóa | Chuẩn hóa L2 trước |
| Bộ phát hiện thất bại trong thực tế | AASIST overfit ASVspoof LA | Hiệu chuẩn trên miền của bạn |
| Watermark mất sau chỉnh sửa | Dịch cao độ mạnh | Giữ phương án phát hiện dự phòng |
| Manifest thiếu khi lưu trữ lại | Gỡ metadata và mã hóa lại | Thêm cả watermark |
| Watermark văn bản mất | Diễn đạt lại | Đừng chỉ dựa vào nó |

## Use X when
type: tips
from: phases/06-speech-and-audio/06-speaker-recognition-verification/docs/en.md, phases/06-speech-and-audio/16-anti-spoofing-audio-watermarking/docs/en.md

- Closed-set 1:1 trên edge: ECAPA-TDNN cộng ngưỡng cosine.
- Open-set trên cloud: WavLM-SV cộng AS-norm.
- Cuộc họp và podcast: `pyannote/speaker-diarization-3.1`.
- Phát hành TTS hoặc nhân bản: AudioSeal trên mọi đầu ra.
- Mở khóa bằng giọng nói: ensemble AASIST và ECAPA cộng thử thách xác thực trực tiếp.
- Gian lận tổng đài: AASIST trên mẫu 20% cuộc gọi.

## Questions
type: qa
from: phases/06-speech-and-audio/16-anti-spoofing-audio-watermarking/docs/en.md, phases/18-ethics-safety-alignment/23-watermarking-synthid-stable-signature-c2pa/docs/en.md, phases/06-speech-and-audio/06-speaker-recognition-verification/docs/en.md

- **Watermark hay bộ phát hiện?** Cả hai. Dịch cao độ loại bỏ hầu hết watermark.
- **Cụm từ xác thực trực tiếp có chặn nhân bản không?** Nó chặn phát lại, không chặn nhân bản thời gian thực.
- **Không có tín hiệu SynthID nghĩa là thật?** Không. Các mô hình khác không thêm nó.
- **Tại sao C2PA và watermark?** Metadata phong phú nhưng có thể bị gỡ. Watermark tồn tại nhưng mang bit.
- **Bạn báo cáo gì cùng EER?** EER và ngưỡng tại EER.
