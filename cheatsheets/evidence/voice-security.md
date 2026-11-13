# Evidence: cheatsheets/voice-security.md

Abbreviations: P06 = phases/06-speech-and-audio. L06 = P06/06-speaker-recognition-verification, L16 = P06/16-anti-spoofing-audio-watermarking, E23 = phases/18-ethics-safety-alignment/23-watermarking-synthid-stable-signature-c2pa. d = docs/en.md, c = code/main.py.

## Verify and mark (architecture, 8 nodes, 6 edges)
- Phát ngôn kiểm thử, EER suy giảm dưới 3 giây: L06/d:142
- Biện pháp đối phó AASIST hoặc RawNet2, thật so với giả: L16/d:3, 37-39, 182
- Bộ mã hóa người nói ECAPA-TDNN 192-d: L06/d:22, 24
- Điểm cosine so với ngưỡng, điều chỉnh trên tập dev giữ riêng: L06/d:22, 144
- Đầu ra TTS, AudioSeal trên mọi đầu ra: L16/d:153
- Payload AudioSeal 16-bit: L16/d:51
- Metadata C2PA đã ký: L16/d:71, E23/d:52
- Đăng ký lấy trung bình 3-5 mẫu sạch: L06/d:109-110, 143
- cạnh ký (c2pa_sign sau watermark): L16/d:142-143

## Tasks in code (task-table, 8)
- verify(enroll, test, threshold=0.75): L06/d:82
- eer(same_scores, diff_scores), trả về eer và ngưỡng: L06/d:89, 100
- Pipeline.from_pretrained("pyannote/speaker-diarization-3.1"): L06/d:121
- AudioSeal.load_generator("audioseal_wm_16bits"): L16/d:108
- detector.detect_watermark(watermarked, sample_rate=16000): L16/d:116
- spectral_rolloff(spec, percentile=0.85): L16/d:82
- watermarked_sample(n, seed_prefix, bias=0.9): E23/c:41
- detect(tokens) z-score: E23/c:52-53

## Verify with ECAPA (annotated-code, 6 lines)
- from speechbrain.pretrained import EncoderClassifier: L06/d:105
- EncoderClassifier.from_hparams(source="speechbrain/spkrec-ecapa-voxceleb"): L06/d:107
- enroll trung bình của 3-5 mẫu sạch với torch.stack(...).mean(0): L06/d:109-110
- clf.similarity(enroll, clf.encode_batch(load("test.wav"))).item(): L06/d:112
- verdict = score > 0.25, điều chỉnh trên dữ liệu của bạn: L06/d:113

## Embed and detect AudioSeal (annotated-code, 7 lines)
- load_generator, load_detector: L16/d:108-109
- load_wav("generated.wav", sr=16000)[None, None, :]: L16/d:111
- tensor payload 16-bit: L16/d:112
- generator.get_watermark(audio, sample_rate=16000, message=payload): L16/d:113
- watermarked = audio + watermark: L16/d:114
- detector.detect_watermark trả về result và decoded_payload: L16/d:116-118

## Ship a generation (flow, 6 steps)
1. verify_consent(user_id, clone_reference) khi clone_reference không là None: L16/d:139-140
2. tts_model.synthesize(text, voice): L16/d:141
3. audioseal_embed(audio, payload=build_payload(user_id, model_id)): L16/d:142
4. c2pa_sign(audio_with_wm, user_id, timestamp=now()), manifest: L16/d:143-144
5. audit log tuân thủ chính sách lưu giữ: L16/d:147
6. phát hành bộ phát hiện trong CI của bạn: L16/d:161

## Formulas (concepts, 6)
- EER, FAR = FRR: L06/d:16
- AAM-softmax cos(θ + m), m=0.2, s=30: L06/d:30
- xác minh 1:1, nhận dạng 1:N, open-set: L06/d:12, 162-164
- hash K token trước, thêm δ vào logit xanh: E23/d:27-28
- z-score (xanh - kỳ vọng) / sqrt(expected * p(1-p)), p 0.5: E23/c:53, 62-64
- Định nghĩa Độ chính xác Khôi phục Bit: L16/d:185

## Watermark families (concepts, 6)
- AudioSeal định vị cục bộ mỗi khung, MP3/AAC, EQ, tốc độ ±10%, SNR +10 dB: L16/d:47-49
- WavMark 32 bit/giây, bị loại bỏ bởi nhiễu Gaussian hoặc MP3: L16/d:55-58
- WaveVerify bộ sinh FiLM, bộ phát hiện Mixture-of-Experts, đảo ngược và tốc độ: L16/d:63
- Stable Signature decoder đã fine-tune, fine-tune loại bỏ nó: E23/d:42-44
- SynthID-text lấy mẫu có độ chệch, không bền vững trước diễn đạt lại: E23/d:25-36
- dịch cao độ, Độ chính xác Khôi phục Bit dưới 0.6: L16/d:67

## Numbers (defaults, 8)
- ECAPA 192-d, WavLM-large 256-d: L06/d:22
- Ngưỡng điển hình ECAPA 0.25: L06/d:113
- đăng ký 3-5 mẫu sạch, lấy trung bình: L06/d:109
- ECAPA-TDNN VoxCeleb1-O 0.87%, 15 M: L06/d:43
- ASVspoof 5 ~7.23% EER, thực tế 5-10%: L16/d:33
- Payload AudioSeal 16-bit, mỗi khung ở 16 kHz: L16/d:47, 51
- bộ phát hiện 485× thời gian thực, nhanh hơn WavMark 1000×: L16/d:50
- z >= 4 bằng chứng rất mạnh: E23/c:88

## Abbreviations (glossary, 8)
- ECAPA-TDNN conv 1D, squeeze-excitation, attention pooling, 192-d: L06/d:24
- PLDA tỷ số khả năng trên cosine: L06/d:35, 167
- AS-norm so với một nhóm trung bình và độ lệch chuẩn của kẻ mạo danh: L06/d:36
- CM biện pháp đối phó thật so với tổng hợp: L16/d:182
- SASV xác minh người nói + CM: L16/d:183
- AASIST graph attention trên đặc trưng phổ, SOTA: L16/d:37, 187
- C2PA metadata đã ký có dấu hiệu phát hiện can thiệp: E23/d:52, 107
- SynthID văn bản, ảnh, âm thanh, video: E23/d:104

## Troubleshooting (troubleshooting, 8)
- không khớp kênh video web VoxCeleb so với điện thoại: L06/d:141
- EER suy giảm dưới 3 giây: L06/d:142
- đăng ký nhiễu làm nhiễm độc anchor, ≥3 mẫu sạch: L06/d:143
- chuẩn hóa L2 trước, độ lớn chi phối: L06/d:145
- AASIST trên ASVspoof LA overfit, hiệu chuẩn: L16/d:162
- dịch cao độ loại bỏ hầu hết watermark, phương án phát hiện dự phòng: L16/d:163
- C2PA bị vượt qua bằng mã hóa lại, thêm watermark: L16/d:164
- watermark văn bản không sống sót qua diễn đạt lại: E23/d:64

## Use X when (tips, 6)
- closed-set 1:1 edge ECAPA-TDNN + cosine: L06/d:133
- open-set cloud WavLM-SV + AS-norm: L06/d:134
- phân tách người nói pyannote/speaker-diarization-3.1: L06/d:135
- AudioSeal trên mọi đầu ra TTS: L16/d:153
- mở khóa giọng nói ensemble AASIST + ECAPA, xác thực trực tiếp: L16/d:154
- tổng đài AASIST trên mẫu 20%: L16/d:155

## Questions (qa, 5)
- cả phát hiện và watermark, dịch cao độ: L16/d:18, 67
- xác thực trực tiếp ngăn phát lại, không ngăn nhân bản thời gian thực: L16/d:165
- không có tín hiệu SynthID không phải bằng chứng tính xác thực: E23/d:63
- metadata bị gỡ nhưng phong phú, watermark tồn tại nhưng mang bit: E23/d:55-56
- báo cáo eer và threshold_at_eer: L06/d:100
