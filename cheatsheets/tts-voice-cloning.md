---
id: tts-voice-cloning
title: Text-to-Speech, Voice Cloning and Codecs
code: TV
subtitle: Văn bản thành âm vị thành mel thành dạng sóng, nhân bản với đồng ý và một watermark, và tokenize âm thanh với các codec RVQ.
hue: 320
sources: phases/06-speech-and-audio/07-text-to-speech, phases/06-speech-and-audio/08-voice-cloning-conversion, phases/06-speech-and-audio/13-neural-audio-codecs
source_hash: 0c206b955d3a0633
---

## TTS and cloning pipeline
type: architecture
from: phases/06-speech-and-audio/07-text-to-speech/docs/en.md, phases/06-speech-and-audio/08-voice-cloning-conversion/docs/en.md

```arch
node | text | 1,1 | Text | normalize first | client
node | g2p | 2,1 | Phonemizer | espeak, G2P fallback | process
node | ac | 3,1 | Acoustic model | text to mel, 80 channels | model
node | voc | 4,1 | Vocoder | HiFi-GAN, mel to waveform | model
node | ref | 2,2 | Reference clip | 5 s plus its transcript | store
node | spk | 3,2 | Speaker encoder | speaker embedding | model
node | wm | 4,2 | Watermark | ~32 bits of payload | process
edge | text | g2p |
edge | g2p | ac | phonemes
edge | ac | voc | mel
edge | ref | spk |
edge | spk | ac | embedding
edge | voc | wm | waveform
```

## Tasks in code
type: task-table
from: phases/06-speech-and-audio/07-text-to-speech/docs/en.md, phases/06-speech-and-audio/08-voice-cloning-conversion/docs/en.md, phases/06-speech-and-audio/13-neural-audio-codecs/docs/en.md, phases/06-speech-and-audio/13-neural-audio-codecs/code/main.py
span: 2

| Tác vụ | Mã |
|---|---|
| Chuyển thành âm vị | `phonemize("Hello world", language="en-us", backend="espeak")` |
| Kokoro trên CPU | `KPipeline(lang_code="a")`, rồi `tts(text, voice="af_bella")` |
| Nhân bản zero-shot | `F5TTS().infer(ref_file=<wav>, ref_text=<text>, gen_text=<text>)` |
| Chuyển đổi giọng nói | `vc.convert(source=<wav>, target_pool=[<wav>, <wav>])` |
| Nhúng một watermark | `sc.embed(wav, sr=24000, message=payload)` |
| EnCodec tại 6 kbps | `model.set_target_bandwidth(6.0)` |
| Phân tách ngữ nghĩa Mimi | `semantic = codes[:, 0]`, `acoustic = codes[:, 1:]` |
| RVQ đồ chơi | `rvq_encode(values, codebook_size=8, n_codebooks=4)` |

## Clone and watermark
type: annotated-code
lang: python
from: phases/06-speech-and-audio/08-voice-cloning-conversion/docs/en.md, phases/06-speech-and-audio/07-text-to-speech/docs/en.md

```python
from f5_tts.api import F5TTS
tts = F5TTS()
wav = tts.infer(ref_file="my_voice_5s.wav",                    # 5 s reference
    ref_text="The quick brown fox jumps over the lazy dog.",    # must match exactly
    gen_text="Please remind me to water the plants.")
sc = SilentCipher(model="2024-06-01")
payload = b"consent_id:abc123;ts:1745353200"
watermarked = sc.embed(wav, sr=24000, message=payload)  # ~32 bits
detected = sc.detect(watermarked, sr=24000)             # payload bytes
```

## Encode with a codec
type: annotated-code
lang: python
from: phases/06-speech-and-audio/13-neural-audio-codecs/docs/en.md

```python
model = EncodecModel.encodec_model_24khz()
model.set_target_bandwidth(6.0)            # kbps, 8 codebooks
with torch.no_grad():
    encoded = model.encode(wav)
codes, scale = encoded[0]                  # (1, n_codebooks, n_frames)
wav_recon = model.decode([(codes, scale)])
mimi = loaders.get_mimi()                  # from moshi.models
codes = mimi.encode(wav)                   # (1, 8, frames@12.5Hz)
semantic = codes[:, 0]                     # content, WavLM-aligned
acoustic = codes[:, 1:]                    # timbre, prosody, noise
```

## Consent gate
type: flow
from: phases/06-speech-and-audio/08-voice-cloning-conversion/docs/en.md

1. **Gate**: `verify_signature(consent_record)` phải đạt. Nếu không "Signed consent required".
2. **Người nói**: `consent_record["speaker_id"]` phải bằng `hash_speaker(ref_audio)`.
3. **Nhân bản**: `tts.infer(ref_file=ref_audio, gen_text=text)`.
4. **Đánh dấu**: `watermark(wav, payload=consent_record["id"])`.
5. **Log**: lưu bản ghi đồng ý trong một log có thể phát hiện can thiệp.

## Formulas and numbers
type: concepts
from: phases/06-speech-and-audio/13-neural-audio-codecs/docs/en.md, phases/06-speech-and-audio/13-neural-audio-codecs/code/main.py, phases/06-speech-and-audio/07-text-to-speech/docs/en.md, phases/06-speech-and-audio/07-text-to-speech/code/main.py

- **RVQ**: codebook 1 lượng tử hóa đầu ra encoder. Mỗi cái tiếp theo lượng tử hóa phần dư.
- **Decode**: decoder cộng các mã được chọn mỗi frame.
- **Từ vựng**: 8 codebook có 1024 mã cho $1024^8 = 10^{24}$.
- **Các token LM**: $10 \times 12.5 \times 8 = 1000$ token cho 10 s Mimi.
- **Bit RVQ đồ chơi**: 8 mã là 3 bit. Bit mỗi frame là 3 nhân số codebook.
- **Hop mel**: 12.5 ms tại 24 kHz là 300 mẫu.
- **HiFi-GAN**: các tỷ lệ tăng mẫu 8, 8, 2, 2 cho 256x, tốc độ mel thành tốc độ âm thanh.

## Codec numbers
type: defaults
from: phases/06-speech-and-audio/13-neural-audio-codecs/docs/en.md, phases/06-speech-and-audio/07-text-to-speech/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Tốc độ frame EnCodec-24k | 75 Hz | Mặc định 4 codebook @ 1.5 kbps |
| Tốc độ frame DAC-44.1k | 86 Hz | Độ trung thực cao nhất, toàn dải |
| Tốc độ thô SNAC-24k | ~12 Hz | Chi tiết tại 50 Hz |
| Tốc độ frame Mimi | 12.5 Hz | 8 codebook @ 4.4 kbps |
| Các mã mỗi codebook | 1024 | Mỗi mã là 0-1023 |
| Số codebook | 8-12 | Nhiều hơn thêm độ trung thực và độ dài chuỗi |
| Đầu ra Kokoro | 24 kHz | Lấy mẫu lại cho các bên tiêu thụ 16 kHz |

## Models
type: concepts
from: phases/06-speech-and-audio/07-text-to-speech/docs/en.md, phases/06-speech-and-audio/08-voice-cloning-conversion/docs/en.md, phases/06-speech-and-audio/13-neural-audio-codecs/docs/en.md

- **Tacotron 2**: seq2seq tự hồi quy. Chậm, chao đảo trên văn bản dài.
- **FastSpeech 2**: bộ dự đoán thời lượng, 1 lượt, nhanh hơn Tacotron 10×.
- **VITS**: encoder, flow thời lượng và HiFi-GAN, được huấn luyện từ đầu đến cuối. 25M.
- **F5-TTS**: diffusion transformer flow-matching. Nhân bản từ 5 s. 335M.
- **Kokoro**: 82M, chạy được trên CPU, chỉ tiếng Anh.
- **KNN-VC**: đổi mỗi frame nguồn WavLM bằng frame pool đích gần nhất của nó.
- **Mimi**: codebook 0 được chưng cất từ WavLM. Các codebook 1-7 là âm học.

## Abbreviations
type: glossary
from: phases/06-speech-and-audio/07-text-to-speech/docs/en.md, phases/06-speech-and-audio/08-voice-cloning-conversion/docs/en.md, phases/06-speech-and-audio/13-neural-audio-codecs/docs/en.md

- **TTS**: Text-to-Speech. Frontend văn bản, mô hình âm học, vocoder.
- **VC**: chuyển đổi giọng nói. Lời nói của A được viết lại bằng giọng của B.
- **PPG**: Phonetic posteriorgram. Các posterior ASR mỗi frame làm nội dung.
- **RVQ**: Residual Vector Quantization. Một chuỗi các codebook nhỏ.
- **SECS**: cosine embedding người nói. Trên 0.70 không thể phân biệt với hầu hết người nghe.
- **UTMOS**: bộ dự đoán MOS không tham chiếu. Ground truth đạt 4.08.
- **CMOS**: Comparative MOS. Một ưu tiên A-so-với-B.
- **PESQ / ViSQOL**: các chỉ số khách quan tương quan với MOS.

## Troubleshooting
type: troubleshooting
from: phases/06-speech-and-audio/07-text-to-speech/docs/en.md, phases/06-speech-and-audio/08-voice-cloning-conversion/docs/en.md, phases/06-speech-and-audio/13-neural-audio-codecs/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| "Dr." được đọc là "Drive" | Không có bộ chuẩn hóa văn bản | Chuẩn hóa trước phonemizer |
| Danh từ riêng phát âm sai | Token OOV | Đưa một mô hình G2P dự phòng vào sử dụng |
| Đầu ra vượt ±1.0 | Scaling mel không khớp | `np.clip(wav, -1, 1)` |
| Aliasing phía sau | Kokoro 24 kHz vào một pipeline 16 kHz | Lấy mẫu lại |
| Căn chỉnh nhân bản hỏng | Văn bản tham chiếu khác âm thanh | Khớp nó chính xác, bao gồm dấu câu |
| Tiếng vọng trong bản nhân bản | Tham chiếu có vang | Ghi âm khô, mic gần |
| Bản nhân bản tiếng Pháp giữ giọng | Rò rỉ ngôn ngữ | XTTS hoặc VALL-E X |
| LM thất bại âm thầm | Mimi 12.5 Hz, rồi EnCodec 50 Hz | Giữ một tốc độ frame |

## Use X when
type: tips
from: phases/06-speech-and-audio/07-text-to-speech/docs/en.md, phases/06-speech-and-audio/08-voice-cloning-conversion/docs/en.md, phases/06-speech-and-audio/13-neural-audio-codecs/docs/en.md

- Tiếng Anh thời gian thực trên CPU: Kokoro.
- Nhân bản từ một tham chiếu 5 s: F5-TTS hoặc OpenVoice v2.
- Viết lại lời nói thành một giọng đích: KNN-VC hoặc Diff-HierVC.
- Mô hình sinh trên âm thanh: bắt đầu với Mimi hoặc SNAC.
- Pipeline nén: sử dụng Opus. Nó thắng mỗi bit.
- Tái tạo độ trung thực cao nhất: DAC-44.1k.
- Mọi bản nhân bản: một watermark và một bản ghi đồng ý.

## Questions
type: qa
from: phases/06-speech-and-audio/13-neural-audio-codecs/docs/en.md, phases/06-speech-and-audio/08-voice-cloning-conversion/docs/en.md

- **Tại sao tách các token ngữ nghĩa và âm học?** Các token tái tạo thuần cho lời nói mờ từ văn bản.
- **Tại sao RVQ, không phải một codebook?** Một codebook lớn cần hàng triệu mã.
- **Codebook Mimi nào quan trọng?** Codebook 0. Mất nó phá hủy khả năng hiểu.
- **Nhân bản hay chuyển đổi?** Nhân bản nhận văn bản. Chuyển đổi nhận lời nói nguồn.
- **Fine-tune few-shot?** 5-30 phút giọng đích, LoRA trong một giờ.
