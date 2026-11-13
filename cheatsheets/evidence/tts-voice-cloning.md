# Evidence: cheatsheets/tts-voice-cloning.md

Abbreviations: P06 = phases/06-speech-and-audio. L07 = P06/07-text-to-speech, L08 = P06/08-voice-cloning-conversion, L13 = P06/13-neural-audio-codecs. d = docs/en.md, c = code/main.py.

## TTS and cloning pipeline (architecture, 7 nodes, 6 edges)
- Văn bản, chuẩn hóa trước phonemizer: L07/d:16, 153
- Phonemizer espeak, dự phòng grapheme-to-phoneme: L07/d:79, 154
- Mô hình âm học văn bản thành mel, [T, 80], mel_channels=80: L07/d:17, 116, 131
- Vocoder HiFi-GAN, mel thành dạng sóng: L07/d:18, 174-175
- Clip tham chiếu 5 s cộng bản chép lời: L07/d:108
- Encoder người nói thành embedding người nói, decoder có điều kiện theo nó: L08/d:27
- Watermark ~32 bit payload: L08/d:112

## Tasks in code (task-table, 8)
- phonemize("Hello world", language="en-us", backend="espeak"): L07/d:79
- KPipeline(lang_code="a"), voice="af_bella": L07/d:89-90
- F5TTS().infer(ref_file, ref_text, gen_text): L07/d:99-105, L08/d:80-86
- vc.convert(source=..., target_pool=[...]): L08/d:97
- sc.embed(wav, sr=24000, message=payload): L08/d:108
- model.set_target_bandwidth(6.0): L13/d:90
- semantic = codes[:, 0], acoustic = codes[:, 1:]: L13/d:122-123
- rvq_encode(values, codebook_size=8, n_codebooks=4): L13/c:46

## Clone and watermark (annotated-code, 9 lines)
- from f5_tts.api import F5TTS, tts = F5TTS(): L08/d:80-81
- ref_file="my_voice_5s.wav", ref_text, gen_text: L07/d:101-105
- bản chép lời tham chiếu phải khớp âm thanh chính xác: L08/d:89
- SilentCipher(model="2024-06-01"), các byte payload: L08/d:106-107
- sc.embed, ~32 bit: L08/d:108, 112
- sc.detect trả về các byte payload: L08/d:109

## Encode with a codec (annotated-code, 11 lines)
- EncodecModel.encodec_model_24khz(), set_target_bandwidth(6.0) kbps: L13/d:89-90
- 8 codebook tại 6 kbps: L13/d:99
- torch.no_grad(), model.encode(wav), codes, scale = encoded[0], shape: L13/d:93-96
- model.decode([(codes, scale)]): L13/d:105
- from moshi.models import loaders, loaders.get_mimi(): L13/d:116-117
- mimi.encode(wav), (1, 8, frames@12.5Hz): L13/d:120
- semantic được căn chỉnh WavLM, acoustic âm sắc, ngữ điệu, nhiễu: L13/d:61, 122-126

## Consent gate (flow, 5 steps)
1. verify_signature(consent_record), "Signed consent required": L08/d:118
2. consent_record["speaker_id"] == hash_speaker(ref_audio): L08/d:119
3. tts.infer(ref_file=ref_audio, gen_text=text): L08/d:120
4. watermark(wav, payload=consent_record["id"]): L08/d:121
5. log có thể phát hiện can thiệp: L08/d:44

## Formulas and numbers (concepts, 7)
- RVQ codebook đầu tiên lượng tử hóa đầu ra, thứ hai phần dư: L13/d:27
- decoder cộng các mã được chọn mỗi frame: L13/d:29
- 1024 mã, 8 codebook, 1024^8 = 10^24: L13/d:27
- 10 × 12.5 × 8 = 1000 token: L13/d:130-134
- RVQ đồ chơi codebook_size 8, bits_per_frame = n_cb * 3: L13/c:77, 84
- 12.5 ms tại 24 kHz = 300 mẫu: L07/c:114
- upsample_rates=[8, 8, 2, 2], 256x: L07/d:116, 118

## Codec numbers (defaults, 7)
- EnCodec-24k 75 Hz, mặc định 4 codebook @ 1.5 kbps: L13/d:33, 47
- DAC-44.1k 86 Hz, độ trung thực cao nhất, 44.1 kHz toàn dải: L13/d:35, 48
- SNAC-24k ~12 Hz thô, chi tiết tại 50 Hz: L13/d:37, 49
- Mimi 12.5 Hz, 8 codebook @ 4.4 kbps: L13/d:39, 50
- mỗi mã 0-1023: L13/d:99; 1024 mã: L13/d:27
- dừng tại 8-12 codebook, độ trung thực và độ dài chuỗi tăng: L13/d:155
- Kokoro xuất 24 kHz, lấy mẫu lại cho 16 kHz: L07/d:156

## Models (concepts, 7)
- Tacotron 2 seq2seq, AR, chậm, chao đảo trên văn bản dài: L07/d:26
- FastSpeech 2 bộ dự đoán thời lượng, 1 lượt, nhanh hơn 10×: L07/d:28
- VITS encoder + flow thời lượng + HiFi-GAN từ đầu đến cuối: L07/d:30, 25M: L07/d:65
- F5-TTS diffusion transformer flow matching, 5 s, 335M: L07/d:32
- Kokoro 82M chạy được trên CPU chỉ tiếng Anh: L07/d:34
- KNN-VC các frame WavLM, lân cận gần nhất trong pool: L08/d:100
- Mimi codebook 0 được chưng cất từ WavLM, 1-7 âm học: L13/d:39

## Abbreviations (glossary, 8)
- TTS ba phần: L07/d:16-18
- VC A nói X thành B: L08/d:17
- PPG các posterior ASR mỗi frame: L08/d:161
- RVQ chuỗi các codebook nhỏ: L13/d:174
- SECS > 0.70 không thể phân biệt với hầu hết người nghe: L08/d:58
- UTMOS không tham chiếu, ground truth 4.08: L07/d:54, 62
- CMOS ưu tiên A-so-với-B: L07/d:53
- PESQ / ViSQOL tương quan với MOS: L13/d:178

## Troubleshooting (troubleshooting, 8)
- "Dr. Smith" Doctor hoặc Drive, chuẩn hóa trước phonemizer: L07/d:153
- Các danh từ riêng OOV, G2P dự phòng: L07/d:154
- vượt ±1.0, np.clip(wav, -1, 1): L07/d:155
- Kokoro 24 kHz so với 16 kHz, lấy mẫu lại hoặc aliasing: L07/d:156
- bản chép lời tham chiếu lệch, bao gồm dấu câu: L08/d:140
- tham chiếu có vang, ghi âm khô mic gần: L08/d:141
- rò rỉ ngôn ngữ, XTTS, VALL-E X: L08/d:143
- Mimi 12.5 Hz rồi EnCodec 50 Hz thất bại âm thầm: L13/d:156

## Use X when (tips, 7)
- Kokoro (CPU) tiếng Anh thời gian thực: L07/d:142
- F5-TTS hoặc OpenVoice v2 cho bản nhân bản zero-shot 5 giây: L08/d:131
- KNN-VC hoặc Diff-HierVC cho chuyển đổi: L08/d:133
- mô hình sinh: Mimi hoặc SNAC, nén: Opus: L13/d:151
- Opus thắng mỗi bit: L13/d:75
- DAC-44.1k tái tạo độ trung thực cao nhất: L13/d:145
- các gate watermark và đồng ý: L08/d:21, 44

## Questions (qa, 5)
- codec tái tạo thuần cho lời nói mờ từ văn bản: L13/d:19
- một codebook lớn cần hàng triệu mã: L13/d:27
- codebook Mimi 0 mang nội dung, mất nó phá hủy khả năng hiểu: L13/d:157
- nhân bản văn bản + tham chiếu, chuyển đổi âm thanh nguồn + tham chiếu: L08/d:16-17
- few-shot 5-30 phút, LoRA trong một giờ: L08/d:31
