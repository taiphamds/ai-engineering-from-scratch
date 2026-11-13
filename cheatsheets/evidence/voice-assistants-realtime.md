# Evidence: cheatsheets/voice-assistants-realtime.md

Abbreviations: L11 = phases/06-speech-and-audio/11-real-time-audio-processing, L12 = phases/06-speech-and-audio/12-voice-assistant-pipeline, L14 = phases/06-speech-and-audio/14-voice-activity-detection-turn-taking, L15 = phases/06-speech-and-audio/15-streaming-speech-to-speech-moshi-hibiki, A22 = phases/14-agent-engineering/22-voice-agents-pipecat-livekit, C03 = phases/19-capstone-projects/03-realtime-voice-assistant. d = docs/en.md, c = code/main.py, ts = code/ts.

## Cascaded voice pipeline (architecture, 8 nodes, 8 edges)
- Mic mono 16 kHz, chunk 20 ms: L12/d:14, L12/d:30
- Cổng lời nói VAD Silero: L12/d:31, C03/d:39-42
- STT streaming, bản chép lời một phần: L12/d:32, C03/d:19
- Bộ phát hiện lượt, điểm trên 0.6: C03/d:82
- LLM với công cụ, stream token: L12/d:33, C03/d:84
- Kênh phụ công cụ, câu lấp khoảng chờ sau 300ms: C03/d:21, C03/d:90
- TTS streaming, chunk đầu tiên trong 200ms: C03/d:86
- Loa, jitter buffer WebRTC: C03/d:86
- Cạnh mic đến loa: L12/d:26. Hủy barge-in từ VAD đến TTS: L12/d:36, C03/d:88

## Capstone scheduler, one turn (flow, 8)
1. IDLE sang LISTENING khi có lời nói: C03/ts/src/orchestrator.ts:78-83
2. silenceRunMs += 20: C03/ts/src/orchestrator.ts:90-91
3. tại 500 ms, turnCompletionScore(finalPartial): C03/ts/src/orchestrator.ts:92-93
4. score >= 0.6, WAITING, turnCompleteMs: C03/ts/src/orchestrator.ts:94-96
5. lời gọi công cụ kích hoạt, câu lấp khoảng chờ tại 300 ms: C03/ts/src/orchestrator.ts:108-111, 123-125
6. công cụ trả về tại latencyMs 420, llmStartedAt + 140: C03/ts/src/orchestrator.ts:13, 127-130
7. ttsStartedAt + 180, âm thanh đầu tiên xuất ra: C03/ts/src/orchestrator.ts:137, 143-146
8. barge-in trong SPEAKING hoặc THINKING, hủy TTS, kích hoạt lại ASR: C03/ts/src/orchestrator.ts:59-66, C03/c:136-141

## Latency budget per turn (defaults, 8)
- Mic đến buffer 20 ms: L11/d:16
- VAD 10 ms: L11/d:17. Silero dưới 1 ms mỗi khung: L11/d:34
- ASR (streaming) 150 ms: L11/d:18
- LLM (token đầu tiên) 100 ms: L11/d:19
- TTS (chunk đầu tiên) 100 ms: L11/d:20
- Render đến loa 20 ms: L11/d:21
- Tổng cộng ~400 ms: L11/d:22. Trên 500 ms tạo cảm giác máy móc: L11/d:12
- Âm thanh TTS đầu tiên trong 800 ms trên CPU laptop: L12/d:22

## VAD and turn settings (defaults, 8)
- ngưỡng 0.5, 0.3 nhạy, ít cắt từ đầu tiên hơn: L14/d:34
- lời nói tối thiểu 250 ms, tiếng ho hoặc tiếng ghế: L14/d:35
- silence hangover 500-800 ms, quá ngắn ngắt lời người dùng: L14/d:36
- pre-roll 300-500 ms: L14/d:37
- cổng năng lượng -40 dBFS, kích hoạt với mọi tiếng ồn: L14/d:26
- khung 20 ms, 320 mẫu ở 16 kHz: L11/d:30
- ring buffer 32,000 mẫu, 2 s: L11/d:32
- chốt lượt 0.6 cộng 500ms im lặng VAD: C03/d:82

## Silero VAD segments (annotated-code, 12 lines)
- mã: L14/d:74-86
- 0.3 nhạy: L14/d:34. 250 ms tiếng ho: L14/d:35. 500 hangover: L14/d:36. 300 pre-roll: L14/d:37

## Barge-in and the flush trick (annotated-code, 13 lines)
- vòng lặp barge-in: L12/d:123-131. Hủy khi có VAD trong TTS: L12/d:36
- flush_on_end: L14/d:118-122. Flush buộc đầu ra tức thì: L14/d:41

## Run the lessons (command-table, 8)
- python3 code/main.py: L11/c:6
- python main.py, các phiên sạch và barge-in: C03/c:10, C03/c:211, C03/c:222
- pip install silero-vad: L12/d:138
- npm install: C03/ts/README.md:26
- npm start, hai phiên ngoại tuyến và tự thăm dò ws, thoát 0: C03/ts/README.md:27
- npm start -- --serve: C03/ts/README.md:28
- npm test, trình chạy node --test qua tsx: C03/ts/README.md:29
- npm run typecheck, tsc --noEmit: C03/ts/README.md:30

## Core terms (concepts, 9)
- ring buffer, không cấp phát trong hot path: L11/d:32
- jitter buffer, quá nhỏ có khoảng trống, quá lớn có độ trễ: L11/d:42
- pre-roll ngăn cắt từ đầu tiên: L12/d:171, L14/d:37
- silence hangover sau khi VAD trở về 0: L14/d:36, L14/d:164
- điểm kết thúc ngữ nghĩa xem các từ, không chỉ im lặng: L14/d:167
- thủ thuật flush, buffer 500 ms hoàn tất trong ~125 ms: L14/d:41
- câu lấp khoảng chờ khi công cụ mất hơn 300ms: C03/d:21, C03/d:143
- DOWNSTREAM nguồn đến đích, âm thanh vào, lời nói ra: A22/d:28, A22/d:121
- UPSTREAM hủy, metric, barge-in: A22/d:29, A22/d:122

## Full-duplex Moshi, one 80 ms step (flow, 6)
1. Mimi 12.5 Hz x 8 codebook: L15/d:24, L15/c:20
2. Temporal Transformer 7B, token người dùng và token của chính nó: L15/d:29, L15/d:31-32
3. token văn bản tiếp theo, độc thoại nội tâm: L15/d:33
4. depth transformer 2 lớp, codebook tuần tự: L15/d:38
5. decode_audio_mimi rồi phát: L15/d:105-109
6. lý thuyết 160 ms (80 + 80), 200 ms trên một L4: L15/d:16

## Troubleshooting (troubleshooting, 8)
- cắt từ đầu tiên, ngưỡng 0.3: L12/d:40. Pre-roll: L14/d:145
- nói lấn người dùng, kết nối VAD với cancel-LLM: L12/d:41
- "Cảm ơn đã xem" trên khung im lặng, cổng VAD: L12/d:42
- không AEC, TTS đi lại vào mic, WebRTC AEC3: L11/d:49
- hangover quá ngắn ngắt lời, 500-800 ms, bộ phát hiện lượt ngữ nghĩa: L14/d:143, L14/d:146
- TTS khởi động trên yêu cầu đầu tiên, lượt chạy giả: L11/d:48
- chunk dưới 200 ms, artifact vocoder, chunk 320 ms: L11/d:142
- GIL làm luồng âm thanh thiếu tài nguyên, thư viện âm thanh C-callback: L11/d:46

## Glossary (glossary, 4)
- AEC trừ đường truyền từ loa đến mic: L11/d:164
- TPR @ 5% FPR, 87.7% Silero, 50.0% WebRTC VAD: L14/d:49-50, L14/d:168
- MultimodalAgent âm thanh trực tiếp, không văn bản ở giữa: A22/d:47, A22/d:125
- VoicePipelineAgent STT, LLM, TTS, điều khiển cấp văn bản: A22/d:48, A22/d:126

## Q&A (qa, 6)
- ~230 ms độ trễ đổi lượt con người, trên 1500 ms bị hỏng: L11/d:12
- pipeline cho công cụ, Moshi không được huấn luyện gọi công cụ: L15/d:133, L15/d:145
- Whisper streaming dựa trên block, không flush: L14/d:125
- 450-600ms cao cấp, 800-1200ms phổ biến: A22/d:73
- p50 âm thanh đầu tiên xuất ra dưới 800ms, cắt ngang sai dưới 3%: C03/d:115-116
- khung hủy UPSTREAM cho barge-in: A22/d:60, A22/c:152
