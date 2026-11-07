---
id: asr-whisper
title: Speech Recognition and Whisper
code: SR
subtitle: Giải mã CTC, chạy và tinh chỉnh Whisper, đặt cổng bằng VAD, và phát hành pipeline WAV sang phụ đề.
hue: 265
sources: phases/06-speech-and-audio/04-speech-recognition-asr, phases/06-speech-and-audio/05-whisper-architecture-finetuning, phases/07-transformers-deep-dive/10-audio-transformers-whisper, phases/06-speech-and-audio/14-voice-activity-detection-turn-taking, projects/voice-note-transcriber-pipeline
source_hash: 778a930fb3a9e490
---

## Tasks in code
type: task-table
from: phases/06-speech-and-audio/04-speech-recognition-asr/code/main.py, phases/06-speech-and-audio/04-speech-recognition-asr/docs/en.md, phases/06-speech-and-audio/05-whisper-architecture-finetuning/code/main.py, phases/06-speech-and-audio/05-whisper-architecture-finetuning/docs/en.md, phases/07-transformers-deep-dive/10-audio-transformers-whisper/code/main.py, phases/06-speech-and-audio/14-voice-activity-detection-turn-taking/code/main.py
span: 2

| Tác vụ | Mã |
|---|---|
| Giải mã CTC tham lam | `ctc_greedy(frame_probs)` |
| Giải mã CTC beam | `ctc_beam(frame_probs, beam_width=8)` |
| Tỷ lệ lỗi từ | `wer(ref, hyp)` |
| Lập kế hoạch chunk cho clip 10 phút | `chunk_schedule(600.0, chunk_s=30.0, stride_s=5.0)` |
| Máy trạng thái kết thúc lượt | `TurnDetector(silence_hangover_ms=500, min_speech_ms=250)` |
| LoRA trên attention | `LoraConfig(r=16, lora_alpha=32, target_modules=["q_proj", "v_proj"])` |

## Whisper inside
type: architecture
from: phases/07-transformers-deep-dive/10-audio-transformers-whisper/docs/en.md, phases/06-speech-and-audio/05-whisper-architecture-finetuning/docs/en.md

```arch
node | audio | 1,1 | Audio | 16 kHz, pad or clip to 30 s | client
node | mel | 2,1 | Log-mel | 80 mels x 3000 frames | process
node | stem | 3,1 | Conv stem | kernel 3, stride 2 | process
node | enc | 4,1 | Encoder | 1500 timesteps | model
node | prompt | 3,2 | Task tokens | language, task, timestamps | store
node | dec | 4,2 | Decoder | causal self-attn + cross-attn | model
node | text | 2,2 | BPE tokens | 51,865-token vocab | client
edge | audio | mel |
edge | mel | stem |
edge | stem | enc | 1500
edge | enc | dec | cross-attn
edge | prompt | dec | prefix
edge | dec | text |
```

## Transcribe with Whisper
type: annotated-code
lang: python
from: phases/06-speech-and-audio/05-whisper-architecture-finetuning/docs/en.md

```python
import whisper
model = whisper.load_model("large-v3-turbo")
result = model.transcribe("clip.wav",
    language="en",                     # stops LID drift
    task="transcribe",                 # or <|translate|> to English
    temperature=0.0,                   # no sampling fallback
    condition_on_previous_text=False)  # prevents runaway repetition
print(result["text"])
for seg in result["segments"]:         # start, end, text per segment
    print(seg["start"], seg["end"], seg["text"])
```

## Faster runtimes and VAD
type: annotated-code
lang: python
from: phases/07-transformers-deep-dive/10-audio-transformers-whisper/docs/en.md, phases/06-speech-and-audio/05-whisper-architecture-finetuning/docs/en.md, phases/06-speech-and-audio/14-voice-activity-detection-turn-taking/docs/en.md
span: 2

```python
from faster_whisper import WhisperModel
model = WhisperModel("large-v3-turbo", compute_type="int8_float16")  # 4x faster
segments, info = model.transcribe("meeting.wav", vad_filter=True)    # VAD gate
from silero_vad import load_silero_vad, get_speech_timestamps
vad = load_silero_vad()
segments = get_speech_timestamps(audio, vad, sampling_rate=16000, threshold=0.5,
    min_speech_duration_ms=250, min_silence_duration_ms=500, speech_pad_ms=300)
```

## ASR formulations
type: concepts
from: phases/06-speech-and-audio/04-speech-recognition-asr/docs/en.md, phases/06-speech-and-audio/05-whisper-architecture-finetuning/docs/en.md, phases/07-transformers-deep-dive/10-audio-transformers-whisper/docs/en.md

- **CTC**: token theo từng frame cộng blank. Không LM nội bộ. Nhanh.
- **CTC tham lam**: gộp lặp, bỏ blank. `a a _ _ a b b _ c` cho `a a b c`.
- **RNN-T**: predictor cộng joiner. Có thể stream, với LM nội bộ.
- **Attention enc-dec**: chất lượng ngoại tuyến tốt nhất. Không thể stream nếu không có công việc kỹ thuật.
- **WER**: $(S + D + I) / N$. Trên 20% là không dùng được. Dưới 5% là ngang con người.
- **Turbo**: decoder 4 lớp (từ 32). Nhanh hơn 8×, tổn thất WER <1%.
- **Prompt**: `<|startoftranscript|>` `<|en|>` `<|transcribe|>` hoặc `<|translate|>`, rồi `<|notimestamps|>`.

## Defaults
type: defaults
from: phases/06-speech-and-audio/05-whisper-architecture-finetuning/docs/en.md, phases/06-speech-and-audio/14-voice-activity-detection-turn-taking/docs/en.md, projects/voice-note-transcriber-pipeline/solution/pipeline.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `temperature` | 0.0 | Ghi đè chuỗi dự phòng |
| `condition_on_previous_text` | False | Dừng dây chuyền ảo giác |
| `no_speech_threshold` | 0.6 | Phát hiện im lặng |
| `threshold` Silero | 0.5 | 0.3 là nhạy |
| `min_speech_duration_ms` | 250 | Từ chối tiếng ho và tiếng ghế |
| Thời gian chờ im lặng | 500-800 ms | Ngắn hơn ngắt lời, dài hơn cho cảm giác chậm chạp |
| Buffer pre-roll | 300-500 ms | Giữ từ đầu tiên |

## Run the project
type: annotated-code
lang: bash
from: projects/voice-note-transcriber-pipeline/README.md
span: 2

```bash
python3 scripts/project_test.py voice-note-transcriber-pipeline --init my-voice-pipeline
python3 scripts/project_test.py voice-note-transcriber-pipeline --all --solution --strict
cd projects/voice-note-transcriber-pipeline/solution
python3 pipeline.py --input fixtures/repair-note.wav --transcript-file fixtures/reference.json --out voice-output
ffmpeg -i YOUR_NOTE.m4a -ac 1 -ar 16000 -c:a pcm_s16le YOUR_NOTE.wav  # mono 16-bit PCM
python3 pipeline.py --input YOUR_NOTE.wav --endpoint <url> --model YOUR_MODEL --out voice-output
```

## Project pipeline
type: flow
from: projects/voice-note-transcriber-pipeline/solution/pcm.py, projects/voice-note-transcriber-pipeline/solution/activity.py, projects/voice-note-transcriber-pipeline/solution/transcribe.py, projects/voice-note-transcriber-pipeline/solution/provider.py, projects/voice-note-transcriber-pipeline/solution/captions.py, projects/voice-note-transcriber-pipeline/solution/pipeline.py

1. **decode_wav**: chỉ mono, 16-bit, không nén. Mẫu chia cho 32768.
2. **activity**: chỉ với `--segment`. RMS mỗi frame `frame_ms=20`, `threshold=0.02`, gộp khoảng trống `gap_ms=40`, bỏ span dưới `min_ms=40`.
3. **transcribe**: `encode_wav` từng span. Thử lại `TimeoutError` tối đa `retries=1`. Mỗi hàng giữ `audio_sha256` và `attempts`.
4. **http_recognizer**: các trường multipart `model` và `file`. Giới hạn phản hồi 1 MB. Timeout 30 s.
5. **captions**: header `WEBVTT`. Thời gian cue `stamp()` theo hh:mm:ss.mmm. Chồng lấp gây thất bại.
6. **export_transcript**: ghi transcript.json, captions.vtt, audio.wav và index.html.

## Project flags
type: command-table
from: projects/voice-note-transcriber-pipeline/solution/pipeline.py, projects/voice-note-transcriber-pipeline/README.md

| Lệnh | Chức năng |
|---|---|
| `--input <wav>` | WAV PCM mono 16-bit, tối đa 20 MB |
| `--out <dir>` | Thư mục đầu ra, mặc định `voice-output` |
| `--transcript-file <json>` | Văn bản tham chiếu ngoại tuyến gắn với SHA256 âm thanh |
| `--endpoint <url>` | Tải WAV lên endpoint audio/transcriptions |
| `--segment` | Chia hoạt động RMS trước nhận dạng |
| `--review-file <json>` | Kết xuất lại transcript.json đã sửa |

## Troubleshooting
type: troubleshooting
from: phases/06-speech-and-audio/04-speech-recognition-asr/docs/en.md, phases/06-speech-and-audio/05-whisper-architecture-finetuning/docs/en.md, phases/06-speech-and-audio/14-voice-activity-detection-turn-taking/docs/en.md, projects/voice-note-transcriber-pipeline/solution/pcm.py, projects/voice-note-transcriber-pipeline/solution/provider.py, projects/voice-note-transcriber-pipeline/README.md

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| "Cảm ơn đã xem!" trên im lặng | Không VAD | Đặt cổng VAD trước khi gọi Whisper |
| Clip nhiễu ra tiếng Nhật | Lệch LID tự động | Buộc `language="en"` |
| Một lỗi lặp trong cửa sổ sau | Dây chuyền văn bản trước | `condition_on_previous_text=False` |
| Văn bản trong padding của clip 2 s | Pad đến 30 s | `pad=False` hoặc đặt cổng VAD |
| Đầu ra gần ngẫu nhiên | Mel librosa, thống kê sai | `whisper.audio.log_mel_spectrogram` |
| Agent ngắt lời người dùng | Thời gian chờ quá ngắn | Thời gian chờ 500-800 ms, endpoint ngữ nghĩa |
| "16-bit mono PCM required" | Đầu vào stereo hoặc nén | Chuyển đổi bằng `ffmpeg -ac 1 -ar 16000` |
| "Remote endpoints require HTTPS" | HTTP đến host từ xa | Dùng HTTPS. HTTP chỉ cho loopback |

## Questions
type: qa
from: phases/06-speech-and-audio/04-speech-recognition-asr/docs/en.md, phases/06-speech-and-audio/05-whisper-architecture-finetuning/docs/en.md, phases/06-speech-and-audio/14-voice-activity-detection-turn-taking/docs/en.md

- **Khi nào đóng băng encoder?** Với ít hơn 10 giờ dữ liệu. Chỉ tinh chỉnh decoder.
- **Bao nhiêu dữ liệu để fine-tune?** 10 đến 100 giờ âm thanh lĩnh vực mục tiêu với bản chép lời.
- **Tại sao CTC beam thay vì tham lam?** Beam search cho phép hợp nhất LM. CTC không có LM nội bộ.
- **Thủ thuật flush là gì?** Khi kết thúc giọng nói, flush STT. Buffer 500 ms kết thúc trong ~125 ms.
- **VAD năng lượng trong production?** Không. Nó kích hoạt trên mọi nhiễu trên -40 dBFS.
