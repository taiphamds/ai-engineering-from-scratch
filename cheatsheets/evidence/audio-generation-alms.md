# Evidence: cheatsheets/audio-generation-alms.md

Abbreviations: L09 = phases/06-speech-and-audio/09-music-generation, L10 = phases/06-speech-and-audio/10-audio-language-models, G11 = phases/08-generative-ai/11-audio-generation, M19 = phases/12-multimodal-ai/19-audio-language-whisper-to-af3, M20 = phases/12-multimodal-ai/20-omni-models-thinker-talker. d = docs/en.md, c = code/main.py.

## Audio becomes codec tokens (architecture, 6 nodes, 5 edges)
- Dạng sóng 16-48 kHz: G11/d:3
- Encoder conv, vector theo bước thời gian: G11/d:26, 29-30
- RVQ, 8 codebook ở 75 Hz, chỉ mục: G11/d:26, 31-34
- Bộ sinh token-AR hoặc diffusion: G11/d:18, 39-41
- Decoder codec đảo ngược encoder: G11/d:26
- Âm thanh ra: G11/d:18, 26

## Numbers that matter (concepts, 7)
- 8 codebook RVQ ở 75 Hz = 600 token/giây: G11/d:26
- ~75 token/giây, ≥75 token/giây mỗi người dùng: G11/d:132
- Token giọng nói 50 Hz, Talker ≥50 tok/s: M20/d:92
- codebook 1024 hoặc 2048 điển hình: G11/d:123
- EnCodec 32 kHz, 4 codebook: L09/d:24, 163
- (3000, 80) cho 30 s ở 100 Hz: M19/d:41
- dưới 500ms người dùng ngừng nhận thấy độ trễ: M20/d:26

## Two generator families (concepts, 6)
- tự hồi quy token, transformer chỉ decoder trên token RVQ làm phẳng: G11/d:39
- song song trễ, K stream với độ lệch theo stream: G11/d:39
- VALL-E prompt văn bản cộng mẫu giọng 3 giây: G11/d:39
- Stable Audio Open latent diffusion trên âm thanh nén, vòng lặp: L09/d:30
- Stable Audio 2.5 flow matching trên latent âm thanh liên tục: G11/d:41
- flow matching thắng âm nhạc, token-AR chi phối giọng nói: G11/d:43

## MusicGen, melody and FAD (annotated-code, 11 lines)
- import, get_pretrained, set_generation_params, generate, torchaudio.save 32000: L09/d:80-86
- small 300M nhanh: L09/d:89
- torchaudio.load, generate_with_chroma, melody.squeeze(), sr: L09/d:94-99
- giữ giai điệu, đổi âm sắc: L09/d:102
- FrechetAudioDistance, get_fad_score: L09/d:107-110
- Khoảng cách VGGish: L09/d:113. thấp hơn tốt hơn: L09/d:40

## Audio-language model template (flow, 6)
1. các lựa chọn encoder âm thanh Whisper, BEATs, CLAP, WavLM: L10/d:29
2. projector tuyến tính hoặc MLP vào không gian embedding LLM: L10/d:30
3. Decoder LLM, token văn bản + âm thanh xen kẽ, sinh văn bản: L10/d:31
4. Giai đoạn 1 đóng băng encoder + LLM, projector trên ASR / tạo chú thích: L10/d:35
5. Giai đoạn 2 fine-tune đầy đủ / LoRA trên tác vụ chỉ dẫn: L10/d:36
6. Giai đoạn 3 decoder giọng nói tùy chọn cho giọng nói vào / giọng nói ra: L10/d:37

## Projector and audio Q-former (annotated-code, 10 lines)
- lớp AudioProjector, audio_dim=1280, llm_dim=4096, down/act/up, forward: L10/d:115-123
- QFormer(n_queries=8, hidden=20), N=8 query: M19/c:114, 117
- qf.forward(frames), 99 frame vào, 8 token ra: M19/c:116, 118-120

## Log-Mel and encoder settings (defaults, 7)
- lấy mẫu lại 16 kHz: M19/d:35
- cửa sổ 25ms, win_ms: int = 25: M19/d:36, M19/c:25
- hop 10ms, hop_ms: int = 10, tốc độ frame 100 Hz: M19/d:36, 41, M19/c:25
- 80 bộ lọc mel 0-8000 Hz: M19/d:38
- math.log(1 + x) dải động: M19/c:70, M19/d:39
- 32 hoặc 64 query, AF3 dùng 64: M19/d:61, 73
- Whisper encoder 12 lớp, đóng băng trong mẫu ALM: M19/d:45, 49

## Thinker and Talker (architecture, 5 nodes, 4 edges)
- Mic và VAD, token hóa giọng nói: M20/d:21
- Thinker 7B-80B văn bản: M20/d:36. TMRoPE trong Thinker: M20/d:51-53
- Talker 200M-1B, token giọng nói rời rạc (chỉ mục residual-VQ): M20/d:37
- Decoder giọng nói SNAC, MoVQGAN, mẫu âm thanh: M20/d:38
- streaming giữa các giai đoạn: M20/d:42-47

## TTFAB budget at 7B (defaults, 8)
- mic đến token âm thanh 40-80ms: M20/d:80
- prefill 100-200ms ở 7B, nhiều hơn ở 70B: M20/d:81
- token văn bản Thinker đầu tiên 40ms: M20/d:82
- Talker token văn bản đầu tiên 20ms: M20/d:83
- commit token giọng nói đầu tiên 40ms: M20/d:84
- giải mã residual-VQ 30ms, rvq_decode = 30: M20/d:85, M20/c:42
- giải mã dạng sóng 50-80ms, wave_decode = 70: M20/d:86, M20/c:45
- tổng 320-510ms ở 7B, 600-900ms ở 70B: M20/d:88

## Troubleshooting (troubleshooting, 8)
- lặp sau 30 s, crossfade hoặc ACE-Step: L09/d:139
- lệch nhịp độ, tag BPM, beat_track librosa: L09/d:140
- từ không rõ, API thương mại hoặc fine-tune: L09/d:141
- ảo giác trên im lặng, Whisper encoder, đặt cổng VAD: L10/d:160
- sau 10 phút quy người nói hỏng, phân tách người nói trước: L10/d:159
- đa âm thanh mức ngẫu nhiên, 25%: L10/d:66, 158
- tích lũy lỗi RVQ, temperature 0 trên lớp cao hơn: G11/d:88
- artifact tại ranh giới, overlap-add cẩn thận: G11/d:90

## Tasks in code (task-table, 7)
- AutoProcessor.from_pretrained("Qwen/Qwen2.5-Omni-7B"): L10/d:94
- model.generate(**inputs, max_new_tokens=200): L10/d:106
- load_dataset("gamma-lab-umd/MMAU-Pro", split="test"): L10/d:132
- evaluate_mmau_pro_comprehensive.py: L10/d:143
- window_frames(wave, 16000, 25, 10): M19/c:77
- ttfab(cfg): M20/c:26
- generate(counts, style, start, length, rng, temperature=1.0): G11/c:45

## Q&A (qa, 6)
- cascade nếu chép lời, không âm nhạc, không cảm xúc: M19/d:96
- end-to-end cho âm nhạc, cảm xúc, nhiều người nói, suy luận phức tạp: M19/d:97
- cascade mất tâm trạng, người nói, thời điểm, dấu hiệu deepfake: M19/d:85-88
- Talker 7B tụt sau 50 tok/s: M20/d:92
- TMRoPE timestamp tuyệt đối qua thị giác, âm thanh, văn bản: M20/d:53, 131
- Qwen2.5-Omni mặc định bán song công, Moshi song công hoàn toàn: M20/d:68, 70

## Tips (tips, 5)
- chỉ sinh nhạc không lời: L09/d:66
- watermark + metadata: L09/d:69
- báo cáo từng loại riêng: L10/d:144
- codec giới hạn chất lượng, DAC tốt nhất trong số mở: G11/d:87
- phát hiện lạm dụng + danh sách từ chối: G11/d:92
