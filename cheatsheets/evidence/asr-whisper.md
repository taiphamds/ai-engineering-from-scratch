# Evidence: cheatsheets/asr-whisper.md

Abbreviations: P06 = phases/06-speech-and-audio. L04 = P06/04-speech-recognition-asr, L05 = P06/05-whisper-architecture-finetuning, L14 = P06/14-voice-activity-detection-turn-taking, W07 = phases/07-transformers-deep-dive/10-audio-transformers-whisper, PJ = projects/voice-note-transcriber-pipeline. d = docs/en.md, c = code/main.py, S = PJ/solution.

## Tasks in code (task-table, 6)
- ctc_greedy(frame_probs): L04/c:16
- ctc_beam(frame_probs, beam_width=8): L04/c:27
- wer(ref, hyp): L04/c:50
- chunk_schedule(600.0, chunk_s=30.0, stride_s=5.0), clip 10 phút: L05/c:34, 86-87
- TurnDetector(silence_hangover_ms=500, min_speech_ms=250): L14/c:39-40
- LoraConfig(r=16, lora_alpha=32, target_modules=["q_proj", "v_proj"]): L05/d:116-117

## Whisper inside (architecture, 7 nodes, 6 edges)
- Âm thanh 16 kHz, cắt/pad đến 30 s: W07/d:28
- Log-mel 80 mel, ~3,000 frame: W07/d:28, L05/d:26
- Stem Conv kernel 3, stride 2, 3,000 xuống 1,500: W07/d:32
- Encoder trên 1,500 bước thời gian: W07/d:36
- Token tác vụ ngôn ngữ, tác vụ, timestamp: L05/d:39-41
- Decoder causal self-attn + cross-attn: L05/d:28
- Token BPE trên từ vựng 51,865 token: L05/d:29
- prompt làm tiền tố decoder: W07/d:44, 56

## Transcribe with Whisper (annotated-code, 10 lines)
- import whisper, load_model("large-v3-turbo"): L05/d:82-83
- model.transcribe với language, task, temperature, condition_on_previous_text: L05/d:84-90
- language="en" chống lệch LID: L04/d:154
- tác vụ translate cho tiếng Anh: L05/d:40
- temperature=0.0 ghi đè chuỗi dự phòng: L05/d:96
- ngăn lặp mất kiểm soát: L05/d:89
- result["text"], result["segments"], seg start/end/text: L05/d:91-93

## Faster runtimes and VAD (annotated-code, 7 lines)
- from faster_whisper import WhisperModel, compute_type="int8_float16": W07/d:147-148
- nhanh hơn 4×: W07/d:187
- model.transcribe("meeting.wav", vad_filter=True): W07/d:149
- import silero_vad, load_silero_vad(): L14/d:74-76
- get_speech_timestamps(... sampling_rate=16000, threshold=0.5, min_speech_duration_ms=250, min_silence_duration_ms=500, speech_pad_ms=300): L14/d:78-84

## ASR formulations (concepts, 7)
- CTC token mỗi frame cộng blank, không LM nội bộ, không tự hồi quy nhanh: L04/d:16, 26-28
- tham lam gộp lặp, bỏ blank, a a _ _ a b b _ c sang a a b c: L04/d:72
- RNN-T predictor + joiner, có thể stream, LM nội bộ: L04/d:30-32
- attention enc-dec tốt nhất ngoại tuyến, không thể stream nếu không có công việc kỹ thuật: L04/d:36
- WER (S + D + I) / N, trên 20% không dùng được, dưới 5% ngang con người: L04/d:40
- Turbo decoder 4 lớp từ 32, 8×, tổn thất WER <1%: L05/d:31
- token prompt startoftranscript, en, transcribe/translate, notimestamps: L05/d:36-41

## Defaults (defaults, 7)
- temperature 0.0, chuỗi dự phòng: L05/d:96
- condition_on_previous_text False, ảo giác dây chuyền: L05/d:96
- no_speech_threshold 0.6 phát hiện im lặng: L05/d:96
- Silero threshold 0.5 mặc định, 0.3 nhạy: L14/d:34
- giọng nói tối thiểu 250 ms, tiếng ho hoặc tiếng ghế: L14/d:35, 81
- thời gian chờ im lặng 500-800 ms, quá ngắn ngắt lời, quá dài chậm chạp: L14/d:36
- pre-roll 300-500 ms, ngăn "hey" bị cắt: L14/d:37

## Run the project (annotated-code, 6 lines)
- project_test.py --init my-voice-pipeline: PJ/README.md:8
- project_test.py --all --solution --strict: PJ/README.md:10
- cd projects/voice-note-transcriber-pipeline/solution: PJ/README.md:11
- pipeline.py --input fixtures/repair-note.wav --transcript-file fixtures/reference.json --out voice-output: PJ/README.md:12
- ffmpeg -i YOUR_NOTE.m4a -ac 1 -ar 16000 -c:a pcm_s16le YOUR_NOTE.wav: PJ/README.md:32
- pipeline.py --endpoint ... --model YOUR_MODEL: PJ/README.md:24

## Project pipeline (flow, 6 steps)
1. decode_wav mono, sampwidth 2, comptype NONE, chia cho 32768: S/pcm.py:13-29
2. activity frame_ms=20, threshold=0.02, min_ms=40, gap_ms=40, RMS, gộp, bỏ ngắn: S/activity.py:11, 22-34. Chỉ với --segment: S/pipeline.py:115-118
3. transcribe encode_wav mỗi span, thử lại TimeoutError, retries=1, audio_sha256, attempts: S/transcribe.py:12, 27-44
4. http_recognizer các trường multipart model và file, giới hạn phản hồi 1 MB, timeout=30: S/provider.py:63, 85, 102-103
5. captions header WEBVTT, stamp hh:mm:ss.mmm, cue chồng lấp gây thất bại: S/captions.py:12-23, 27, 40-41
6. export_transcript ghi transcript.json, captions.vtt, audio.wav, index.html: S/pipeline.py:15, 30-32, 53

## Project flags (command-table, 6)
- --input, 20 MB: S/pipeline.py:61, 86-87, PJ/README.md:29
- --out mặc định voice-output: S/pipeline.py:62
- --transcript-file gắn với SHA256 âm thanh: S/pipeline.py:68-72
- --endpoint tải lên âm thanh được chọn: S/pipeline.py:64-67, PJ/README.md:21
- --segment chia theo năng lượng âm học: S/pipeline.py:79-83
- --review-file transcript.json đã sửa: S/pipeline.py:73-77

## Troubleshooting (troubleshooting, 8)
- "Cảm ơn đã xem!" trên im lặng, đặt cổng VAD: L04/d:152, L05/d:158
- Lệch LID sang tiếng Nhật hoặc tiếng Wales, buộc language="en": L04/d:154
- dây chuyền condition_on_previous_text, đặt False: L05/d:159
- clip ngắn pad đến 30 s, pad=False hoặc đặt cổng VAD: L05/d:160
- mel librosa, whisper.audio.log_mel_spectrogram: L05/d:161
- thời gian chờ quá ngắn ngắt lời, 500-800 ms, xác định điểm kết thúc ngữ nghĩa: L14/d:143, 146
- "16-bit mono PCM required": S/pcm.py:20, chuyển đổi bằng ffmpeg: PJ/README.md:29-32
- "Remote endpoints require HTTPS", HTTP chỉ cho loopback: S/provider.py:54-55, PJ/README.md:27

## Questions (qa, 5)
- đóng băng encoder dưới 10 giờ: L05/d:68
- 10–100 giờ âm thanh lĩnh vực mục tiêu: L05/d:65
- LM bên ngoài qua beam search, CTC không có LM nội bộ: L04/d:28
- thủ thuật flush buffer 500 ms trong ~125 ms: L14/d:41
- cổng năng lượng -40 dBFS kích hoạt trên mọi nhiễu, không có chỗ trong production: L14/d:26, 54
