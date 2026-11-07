---
id: audio-generation-alms
title: Music Generation and Audio-Language Models
code: MG
subtitle: Token codec, MusicGen, encoder và projector âm thanh, Thinker và Talker, ngân sách TTFAB và bẫy âm thanh.
hue: 285
sources: phases/06-speech-and-audio/09-music-generation, phases/06-speech-and-audio/10-audio-language-models, phases/08-generative-ai/11-audio-generation, phases/12-multimodal-ai/19-audio-language-whisper-to-af3, phases/12-multimodal-ai/20-omni-models-thinker-talker
source_hash: 453110680f89bafa
---

## Audio becomes codec tokens
type: architecture
from: phases/08-generative-ai/11-audio-generation/docs/en.md

```arch
node | wave | 1,1 | Waveform | 16-48 kHz | client
node | enc | 2,1 | Encoder conv | per-timestep vector | process
node | rvq | 3,1 | RVQ | 8 codebooks at 75 Hz | store
node | gen | 3,2 | Generator | token-AR or diffusion | model
node | dec | 2,2 | Codec decoder | tokens to audio | process
node | out | 1,2 | Audio out | |
edge | wave | enc |
edge | enc | rvq | vectors
edge | rvq | gen | indices
edge | gen | dec | new tokens
edge | dec | out |
```

## Numbers that matter
type: concepts
from: phases/08-generative-ai/11-audio-generation/docs/en.md, phases/06-speech-and-audio/09-music-generation/docs/en.md, phases/12-multimodal-ai/19-audio-language-whisper-to-af3/docs/en.md, phases/12-multimodal-ai/20-omni-models-thinker-talker/docs/en.md

- **Tốc độ codec**: 8 codebook RVQ ở 75 Hz cho 600 token/giây.
- **Sàn stream**: ở 75 token/giây, sinh ≥75 token/giây mỗi người dùng.
- **Sàn Talker**: token giọng nói 50 Hz cần ≥50 tok/s từ Talker.
- **Codebook**: 1024 hoặc 2048 mục là điển hình.
- **Codec MusicGen**: EnCodec ở 32 kHz với 4 codebook.
- **Hình dạng Log-Mel**: 30 s ở tốc độ frame 100 Hz cho (3000, 80).
- **Lượt đi về**: dưới 500ms, người dùng ngừng nhận thấy độ trễ.

## Two generator families
type: concepts
from: phases/08-generative-ai/11-audio-generation/docs/en.md, phases/06-speech-and-audio/09-music-generation/docs/en.md

- **Tự hồi quy token**: transformer chỉ decoder trên token RVQ làm phẳng.
- **Song song trễ**: MusicGen phát K stream codebook với độ lệch theo stream.
- **VALL-E**: token giọng nói từ prompt văn bản và mẫu giọng 3 giây.
- **Latent diffusion**: Stable Audio Open hoạt động trên âm thanh nén. Tốt cho vòng lặp.
- **Flow matching**: Stable Audio 2.5 dùng nó trên latent âm thanh liên tục.
- **Xu hướng**: flow matching thắng cho âm nhạc. Token-AR chi phối giọng nói.

## MusicGen, melody and FAD
type: annotated-code
lang: python
from: phases/06-speech-and-audio/09-music-generation/docs/en.md

```python
from audiocraft.models import MusicGen
model = MusicGen.get_pretrained("facebook/musicgen-small")  # 300M, fast
model.set_generation_params(duration=10)  # seconds of audio
wav = model.generate(["upbeat synthwave with driving drums, 128 BPM"])
torchaudio.save("out.wav", wav[0].cpu(), 32000)  # 32 kHz output
melody, sr = torchaudio.load("humming.wav")
wav = model.generate_with_chroma(  # keeps the tune, swaps timbre
    ["jazz piano cover"], melody.squeeze(), sr)
from frechet_audio_distance import FrechetAudioDistance
fad = FrechetAudioDistance()  # VGGish embedding distance
fad.get_fad_score("generated_folder/", "reference_folder/")  # lower is better
```

## Audio-language model template
type: flow
from: phases/06-speech-and-audio/10-audio-language-models/docs/en.md

1. **Encoder âm thanh**: Whisper encoder, BEATs, CLAP hoặc WavLM tạo đặc trưng.
2. **Projector**: lớp tuyến tính hoặc MLP ánh xạ đặc trưng vào không gian embedding LLM.
3. **LLM**: decoder đọc token văn bản và âm thanh xen kẽ rồi viết văn bản.
4. **Giai đoạn 1**: đóng băng encoder và LLM. Huấn luyện projector trên dữ liệu ASR hoặc tạo chú thích.
5. **Giai đoạn 2**: fine-tune đầy đủ hoặc LoRA trên tác vụ âm thanh chỉ dẫn.
6. **Giai đoạn 3**: tùy chọn. Thêm decoder giọng nói cho giọng nói vào và giọng nói ra.

## Projector and audio Q-former
type: annotated-code
lang: python
from: phases/06-speech-and-audio/10-audio-language-models/docs/en.md, phases/12-multimodal-ai/19-audio-language-whisper-to-af3/code/main.py

```python
class AudioProjector(nn.Module):
    def __init__(self, audio_dim=1280, llm_dim=4096):
        super().__init__()
        self.down = nn.Linear(audio_dim, llm_dim)  # audio to LLM width
        self.act = nn.GELU()
        self.up = nn.Linear(llm_dim, llm_dim)
    def forward(self, audio_features):
        return self.up(self.act(self.down(audio_features)))
qf = QFormer(n_queries=8, hidden=20)  # N=8 queries
tokens = qf.forward(frames)  # 99 frames in, 8 tokens out
```

## Log-Mel and encoder settings
type: defaults
from: phases/12-multimodal-ai/19-audio-language-whisper-to-af3/docs/en.md, phases/12-multimodal-ai/19-audio-language-whisper-to-af3/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Sample rate | 16 kHz | Lấy mẫu lại trước |
| Cửa sổ | 25ms | `win_ms: int = 25` |
| Hop | 10ms | `hop_ms: int = 10` |
| Bộ lọc mel | 80 | 0-8000 Hz |
| Nén log | `math.log(1 + x)` | Dải động |
| Query Q-former | 32 hoặc 64 | AF3 dùng 64 |
| Whisper encoder | 12 lớp | Đóng băng trong mẫu ALM |

## Thinker and Talker
type: architecture
from: phases/12-multimodal-ai/20-omni-models-thinker-talker/docs/en.md

```arch
node | mic | 1,1 | Mic and VAD | speech tokens | client
node | think | 2,1 | Thinker | 7B-80B, TMRoPE | model
node | talk | 3,1 | Talker | 200M-1B | model
node | dec | 3,2 | Speech decoder | SNAC, MoVQGAN | process
node | spk | 2,2 | Speakers | audio samples | client
edge | mic | think | audio tokens
edge | think | talk | text tokens
edge | talk | dec | RVQ indices
edge | dec | spk | stream
```

## TTFAB budget at 7B
type: defaults
from: phases/12-multimodal-ai/20-omni-models-thinker-talker/docs/en.md, phases/12-multimodal-ai/20-omni-models-thinker-talker/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Mic đến token âm thanh | 40-80ms | Stream |
| Prefill | 100-200ms | Nhiều hơn hẳn ở 70B |
| Token văn bản Thinker đầu tiên | 40ms | Tăng theo kích thước Thinker |
| Talker trên token văn bản đầu tiên | 20ms | Ít nhất 15ms trong mô hình bài học |
| Commit token giọng nói đầu tiên | 40ms | Trước giải mã residual-VQ |
| Giải mã residual-VQ | 30ms | `rvq_decode = 30` |
| Giải mã dạng sóng giọng nói | 50-80ms | `wave_decode = 70` |
| Tổng TTFAB | 320-490ms | 600-900ms ở 70B |

## Troubleshooting
type: troubleshooting
from: phases/06-speech-and-audio/09-music-generation/docs/en.md, phases/06-speech-and-audio/10-audio-language-models/docs/en.md, phases/08-generative-ai/11-audio-generation/docs/en.md

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| Âm nhạc lặp sau 30 s | Mô hình AR lặp | Crossfade, hoặc dùng ACE-Step |
| Nhịp độ rời BPM | Mô hình trôi | Tag BPM, `beat_track` librosa |
| Từ được hát không rõ | Mô hình mở yếu về lời bài hát | API thương mại hoặc fine-tune |
| Ảo giác trên im lặng | Vấn đề Whisper encoder | Đặt cổng VAD |
| Người nói bị trộn sau 10 phút | Suy giảm âm thanh dài | Phân tách người nói trước, rồi tóm tắt |
| Đa âm thanh gần 25% | Mức ngẫu nhiên | Không tin tác vụ "clip nào" |
| Lỗi từ lớp RVQ 1 lan rộng | Tích lũy lỗi RVQ | Temperature 0 trên lớp cao hơn |
| Artifact tại chỗ nối clip | Ranh giới crossfade | Overlap-add cẩn thận |

## Tasks in code
type: task-table
span: 2
from: phases/06-speech-and-audio/10-audio-language-models/docs/en.md, phases/06-speech-and-audio/10-audio-language-models/code/main.py, phases/12-multimodal-ai/19-audio-language-whisper-to-af3/code/main.py, phases/12-multimodal-ai/20-omni-models-thinker-talker/code/main.py, phases/08-generative-ai/11-audio-generation/code/main.py, phases/08-generative-ai/11-audio-generation/docs/en.md

| Tác vụ | Mã |
|---|---|
| Tải processor ALM | `AutoProcessor.from_pretrained("Qwen/Qwen2.5-Omni-7B")` |
| Sinh câu trả lời | `model.generate(**inputs, max_new_tokens=200)` |
| Tải MMAU-Pro | `load_dataset("gamma-lab-umd/MMAU-Pro", split="test")` |
| Chấm MMAU-Pro chính thức | `evaluate_mmau_pro_comprehensive.py` |
| Cắt âm thanh thành frame | `window_frames(wave, 16000, 25, 10)` |
| Liệt kê thành phần TTFAB | `ttfab(cfg)` |
| Lấy mẫu token codec | `generate(counts, style, start, length, rng, temperature=1.0)` |

## Q&A
type: qa
from: phases/12-multimodal-ai/19-audio-language-whisper-to-af3/docs/en.md, phases/12-multimodal-ai/20-omni-models-thinker-talker/docs/en.md

- **Khi nào cascade đủ?** Chép lời là mục tiêu, không âm nhạc và không cảm xúc.
- **Khi nào cần end-to-end?** Âm nhạc, cảm xúc, nhiều người nói hoặc suy luận âm thanh phức tạp.
- **Cascade mất gì?** Tâm trạng, danh tính người nói, thời điểm và dấu hiệu deepfake.
- **Tại sao Talker nhỏ?** Talker 7B tụt sau sàn 50 tok/s.
- **Tại sao TMRoPE?** Nó cho mỗi token timestamp tuyệt đối. Thị giác, âm thanh và văn bản căn chỉnh.
- **Bán song công hay song công hoàn toàn?** Qwen2.5-Omni mặc định bán song công. Moshi hỗ trợ song công hoàn toàn.

## Tips
type: tips
from: phases/06-speech-and-audio/09-music-generation/docs/en.md, phases/06-speech-and-audio/10-audio-language-models/docs/en.md, phases/08-generative-ai/11-audio-generation/docs/en.md

- Để phát hành an toàn, chỉ sinh nhạc không lời.
- Gắn watermark và metadata cho mỗi lần sinh.
- Báo cáo từng `category` MMAU-Pro riêng.
- Kiểm tra codec trước. Nó giới hạn chất lượng đầu ra. DAC hiện tốt nhất trong số mở.
- Với nhân bản giọng nói, thêm phát hiện lạm dụng và danh sách từ chối.
