---
id: voice-assistants-realtime
title: Real-Time Voice Assistants
code: RT
subtitle: VAD, phát hiện lượt, barge-in, ngân sách độ trễ và giọng nói song công đầy đủ cho agent giọng nói trả lời kịp thời.
hue: 285
sources: phases/06-speech-and-audio/11-real-time-audio-processing, phases/06-speech-and-audio/12-voice-assistant-pipeline, phases/06-speech-and-audio/14-voice-activity-detection-turn-taking, phases/06-speech-and-audio/15-streaming-speech-to-speech-moshi-hibiki, phases/14-agent-engineering/22-voice-agents-pipecat-livekit, phases/19-capstone-projects/03-realtime-voice-assistant
source_hash: bd10481585db3e17
---

## Cascaded voice pipeline
type: architecture
from: phases/06-speech-and-audio/12-voice-assistant-pipeline/docs/en.md, phases/19-capstone-projects/03-realtime-voice-assistant/docs/en.md

```arch
node | mic | 1,1 | Mic | 16 kHz mono, 20 ms | client
node | vad | 2,1 | VAD | Silero, speech gate | process
node | stt | 3,1 | Streaming STT | partial transcripts | model
node | turn | 4,1 | Turn detector | score above 0.6 | model
node | llm | 4,2 | LLM with tools | streams tokens | model
node | tool | 3,2 | Tool side channel | filler after 300ms | process
node | tts | 2,2 | Streaming TTS | first chunk in 200ms | model
node | spk | 1,2 | Speaker | WebRTC jitter buffer | client
edge | mic | vad | frames
edge | vad | stt | speech
edge | stt | turn | partials
edge | turn | llm | commit
edge | llm | tool | call
edge | llm | tts | tokens
edge | tts | spk | audio
edge | vad | tts | barge-in cancel
```

## Capstone scheduler, one turn
type: flow
from: phases/19-capstone-projects/03-realtime-voice-assistant/code/ts/src/orchestrator.ts, phases/19-capstone-projects/03-realtime-voice-assistant/code/main.py

1. **IDLE**: khung lời nói đầu tiên chuyển trạng thái sang LISTENING.
2. **LISTENING**: mỗi khung im lặng thêm 20 ms vào `silenceRunMs`.
3. **LISTENING**: tại 500 ms im lặng, `turnCompletionScore` đọc bản chép lời một phần cuối cùng.
4. **WAITING**: điểm từ 0.6 trở lên chốt lượt và đặt `turnCompleteMs`.
5. **THINKING**: lời gọi công cụ được kích hoạt. Tại 300 ms agent nói "một giây, để tôi kiểm tra".
6. **THINKING**: công cụ trả về tại 420 ms. Token LLM đầu tiên đến 140 ms sau.
7. **SPEAKING**: âm thanh đầu tiên xuất ra 180 ms sau token LLM đầu tiên.
8. **Barge-in**: lời nói trong THINKING hoặc SPEAKING hủy TTS và kích hoạt lại ASR.

## Latency budget per turn
type: defaults
from: phases/06-speech-and-audio/11-real-time-audio-processing/docs/en.md, phases/06-speech-and-audio/12-voice-assistant-pipeline/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Mic đến buffer | 20 ms | Một khung |
| VAD | 10 ms | Silero chạy dưới 1 ms mỗi khung |
| ASR (streaming) | 150 ms | Bản chép lời một phần |
| LLM (token đầu tiên) | 100 ms | Stream các token |
| TTS (chunk đầu tiên) | 100 ms | Bắt đầu trước phản hồi đầy đủ |
| Render đến loa | 20 ms | Một khung |
| Tổng cộng | ~400 ms | Trên 500 ms tạo cảm giác máy móc |
| Âm thanh TTS đầu tiên, CPU laptop | 800 ms | Mục tiêu capstone Giai đoạn 6 |

## VAD and turn settings
type: defaults
from: phases/06-speech-and-audio/14-voice-activity-detection-turn-taking/docs/en.md, phases/06-speech-and-audio/11-real-time-audio-processing/docs/en.md, phases/19-capstone-projects/03-realtime-voice-assistant/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Ngưỡng Silero | 0.5 | 0.3 nhạy. Ít cắt từ đầu tiên hơn |
| Lời nói tối thiểu | 250 ms | Loại tiếng ho và tiếng ghế |
| Silence hangover | 500-800 ms | Quá ngắn cắt ngang người dùng |
| Buffer pre-roll | 300-500 ms | Giữ từ đầu tiên |
| Cổng năng lượng | -40 dBFS | Kích hoạt với mọi tiếng ồn trên nó |
| Kích thước khung | 20 ms | 320 mẫu ở 16 kHz |
| Ring buffer | 32,000 mẫu | 2 s ở 16 kHz |
| Chốt lượt (capstone) | 0.6 | Cộng 500ms im lặng VAD |

## Silero VAD segments
type: annotated-code
lang: python
from: phases/06-speech-and-audio/14-voice-activity-detection-turn-taking/docs/en.md

```python
from silero_vad import load_silero_vad, get_speech_timestamps
vad = load_silero_vad()
audio = torch.tensor(waveform_16k, dtype=torch.float32)
segments = get_speech_timestamps(
    audio, vad, sampling_rate=16000,
    threshold=0.5,  # 0.3 is sensitive
    min_speech_duration_ms=250,  # drops coughs
    min_silence_duration_ms=500,  # silence hangover
    speech_pad_ms=300,  # pre-roll pad
)
for s in segments:
    print(f"{s['start']/16000:.2f}s - {s['end']/16000:.2f}s")
```

## Barge-in and the flush trick
type: annotated-code
lang: python
from: phases/06-speech-and-audio/12-voice-assistant-pipeline/docs/en.md, phases/06-speech-and-audio/14-voice-activity-detection-turn-taking/docs/en.md

```python
tts_task = asyncio.create_task(tts_loop())
while True:
    chunk = await mic.get()
    if vad(chunk):  # user speaks during TTS
        tts_task.cancel()  # stop the reply
        await speaker.stop()
        await new_turn()  # restart STT
        break

def flush_on_end(stt_client, audio_buffer):
    stt_client.send_audio(audio_buffer)
    stt_client.send_flush()  # forces output now
    return stt_client.recv_transcript(timeout_ms=150)
```

## Run the lessons
type: command-table
from: phases/06-speech-and-audio/11-real-time-audio-processing/code/main.py, phases/06-speech-and-audio/12-voice-assistant-pipeline/docs/en.md, phases/19-capstone-projects/03-realtime-voice-assistant/code/main.py, phases/19-capstone-projects/03-realtime-voice-assistant/code/ts/README.md

| Lệnh | Chức năng |
|---|---|
| `python3 code/main.py` | Chạy bộ mô phỏng của một bài học |
| `python main.py` | Bộ lập lịch capstone, các cuộc gọi sạch và barge-in |
| `pip install silero-vad` | VAD thực thay cho stub |
| `npm install` | Cài đặt client TypeScript |
| `npm start` | Hai phiên ngoại tuyến và một phép thăm dò ws, thoát 0 |
| `npm start -- --serve` | Giữ máy chủ ws hoạt động |
| `npm test` | Trình chạy node --test qua tsx |
| `npm run typecheck` | Chạy `tsc --noEmit` |

## Core terms
type: concepts
from: phases/06-speech-and-audio/11-real-time-audio-processing/docs/en.md, phases/06-speech-and-audio/14-voice-activity-detection-turn-taking/docs/en.md, phases/19-capstone-projects/03-realtime-voice-assistant/docs/en.md, phases/14-agent-engineering/22-voice-agents-pipecat-livekit/docs/en.md

- **Ring buffer**: buffer vòng cố định. Không cấp phát trong hot path.
- **Jitter buffer**: sắp xếp lại các gói đến muộn. Quá nhỏ gây khoảng trống. Quá lớn thêm độ trễ.
- **Pre-roll**: âm thanh được giữ trước khi VAD kích hoạt. Nó ngăn việc cắt từ đầu tiên.
- **Silence hangover**: thời gian chờ sau khi VAD trở về 0, trước khi kết thúc lượt.
- **Điểm kết thúc ngữ nghĩa**: bộ phân loại đọc các từ, không chỉ sự im lặng.
- **Thủ thuật flush**: flush STT khi kết thúc lời nói. 500 ms nhìn trước kết thúc trong ~125 ms.
- **Câu lấp khoảng chờ**: cụm từ ngắn khi công cụ mất hơn 300ms.
- **DOWNSTREAM**: khung Pipecat từ nguồn đến đích, âm thanh vào và lời nói ra.
- **UPSTREAM**: khung điều khiển Pipecat, như hủy, metric và barge-in.

## Full-duplex Moshi, one 80 ms step
type: flow
from: phases/06-speech-and-audio/15-streaming-speech-to-speech-moshi-hibiki/docs/en.md, phases/06-speech-and-audio/15-streaming-speech-to-speech-moshi-hibiki/code/main.py

1. **Mimi**: mã hóa âm thanh người dùng ở 12.5 Hz với 8 codebook.
2. **Temporal Transformer**: 7B tham số. Đọc token người dùng và các token cuối của chính nó.
3. **Temporal Transformer**: phát token văn bản tiếp theo, độc thoại nội tâm.
4. **Depth Transformer**: 2 lớp. Dự đoán 8 codebook lần lượt.
5. **Client**: `decode_audio_mimi` biến token thành âm thanh và phát nó.
6. **Ngân sách**: khung 80 ms cộng độ trễ âm học 80 ms là 160 ms. 200 ms trên một GPU L4.

## Troubleshooting
type: troubleshooting
from: phases/06-speech-and-audio/12-voice-assistant-pipeline/docs/en.md, phases/06-speech-and-audio/11-real-time-audio-processing/docs/en.md, phases/06-speech-and-audio/14-voice-activity-detection-turn-taking/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Thiếu từ đầu tiên | VAD bắt đầu muộn một nhịp | Ngưỡng 0.3 và pre-roll |
| Bot nói lấn người dùng | LLM tiếp tục sau ngắt lời | Kết nối VAD để hủy LLM |
| "Cảm ơn đã xem" trên im lặng | Whisper trên khung im lặng | Luôn dùng cổng VAD |
| ASR nghe giọng bot | Không khử tiếng vọng | WebRTC AEC3 |
| Agent cắt ngang người dùng giữa câu | Hangover quá ngắn | 500-800 ms và bộ phát hiện lượt |
| Phản hồi đầu tiên chậm | TTS khởi động trên yêu cầu đầu tiên | Khởi động nó bằng lượt chạy giả |
| Artifact vocoder nghe được | Chunk TTS dưới 200 ms | Chunk 320 ms |
| Trục trặc khi có tải | GIL làm luồng âm thanh thiếu tài nguyên | Thư viện âm thanh C-callback |

## Glossary
type: glossary
from: phases/06-speech-and-audio/11-real-time-audio-processing/docs/en.md, phases/06-speech-and-audio/14-voice-activity-detection-turn-taking/docs/en.md, phases/14-agent-engineering/22-voice-agents-pipecat-livekit/docs/en.md

- **AEC**: khử tiếng vọng. Trừ đường truyền từ loa đến mic.
- **TPR @ 5% FPR**: điểm benchmark VAD. Silero 87.7%, WebRTC VAD 50.0%.
- **MultimodalAgent**: lớp LiveKit. Âm thanh vào, âm thanh ra, không văn bản ở giữa.
- **VoicePipelineAgent**: lớp LiveKit. STT, LLM, TTS với điều khiển cấp văn bản.

## Q&A
type: qa
from: phases/06-speech-and-audio/11-real-time-audio-processing/docs/en.md, phases/06-speech-and-audio/14-voice-activity-detection-turn-taking/docs/en.md, phases/06-speech-and-audio/15-streaming-speech-to-speech-moshi-hibiki/docs/en.md, phases/14-agent-engineering/22-voice-agents-pipecat-livekit/docs/en.md, phases/19-capstone-projects/03-realtime-voice-assistant/docs/en.md

- **Con người đổi lượt nhanh thế nào?** Khoảng 230 ms. Trên 1500 ms tạo cảm giác bị hỏng.
- **Pipeline hay Moshi?** Dùng pipeline cho công cụ. Moshi không được huấn luyện cho gọi công cụ.
- **Tại sao không flush với Whisper streaming?** Nó dựa trên block và luôn chờ chunk.
- **Đầu cuối cao cấp là gì?** 450 đến 600 ms. 800 đến 1200 ms là phổ biến.
- **Mức chuẩn capstone là gì?** p50 âm thanh đầu tiên xuất ra dưới 800ms, cắt ngang sai dưới 3%.
- **Barge-in cần gì trong Pipecat?** Khung hình hủy UPSTREAM trở lại TTS và LLM.
