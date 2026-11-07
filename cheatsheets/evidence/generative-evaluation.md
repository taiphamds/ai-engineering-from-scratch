# Evidence: cheatsheets/generative-evaluation.md

Abbreviations: E = phases/08-generative-ai/14-evaluation-fid-clip-score, A = phases/06-speech-and-audio/17-audio-evaluation-metrics, S = phases/12-multimodal-ai/14-show-o-discrete-diffusion-unified. d = docs/en.md, c = code/main.py.

## FID and CLIP score (architecture, 9 nodes, 8 edges)
- Node các ảnh thật, tập giữ riêng: E/d:75
- Node các ảnh được sinh, 10k trở lên: E/d:35, 172
- Node Inception-v3, các đặc trưng 2048-D: E/d:28
- Node khớp Gaussian, trung bình và hiệp phương sai theo mỗi nhóm: E/d:29
- Node FID, khoảng cách Fréchet, thấp hơn là tốt hơn: E/d:14, 30
- Node prompt, phía văn bản của CLIP: E/d:15, 44
- Node các encoder CLIP, ảnh và văn bản: E/d:15, 44
- Node cosine, theo ảnh: E/d:44
- Node điểm CLIP, cao hơn là tốt hơn, trung bình trên 30k: E/d:15, 47

## Production eval report (flow, 7 steps)
1. FID trên 10-30k mẫu so với thật giữ riêng: E/d:75
2. Điểm CLIP / CMMD trên cùng các mẫu: E/d:76
3. Tỷ lệ thắng trong một đấu trường mù so với mô hình trước: E/d:77
4. 50 đầu ra ngẫu nhiên được đánh dấu về giải phẫu bàn tay, kết xuất văn bản, số đối tượng: E/d:78
5. Tối thiểu 3 seed, báo cáo độ lệch chuẩn: E/d:129
6. Tập con 500 mẫu mỗi PR, ~30 phút: E/d:177
7. Hằng đêm FID 10k đầy đủ + HPSv2 + Elo: E/d:177

## Formulas (concepts, 8)
- Công thức FID: E/d:30
- clip_score = cos_sim(CLIP_image(x_gen), CLIP_text(prompt)): E/d:44
- Điểm kỳ vọng Elo: E/c:92
- Cập nhật Elo, r_b di chuyển -delta: E/c:93-95
- WER (S + D + I) / N, chuẩn hóa, CER cấp ký tự: A/d:32, 34
- Công thức DER: A/d:64
- Ngưỡng EER tại đó FAR = FRR: A/d:58, 215
- Tỷ lệ mask cosine Show-o, 1.0 ở bước 0, không có ở T: S/d:73, 76

## Image metrics in code (annotated-code, 11 lines)
- mean_vec, hiệp phương sai: E/c:74-77
- mean_sq: E/c:78
- jacobi_sqrt(prod): E/c:79-80, căn bậc hai ma trận: E/c:39
- giá trị trả về của fid: E/c:81
- clip_like(image, prompt): E/c:128
- expected_a, actual_a, delta, return: E/c:92-95
- k=32: E/c:91

## Audio metrics in code (annotated-code, 9 lines)
- Compose([ToLowerCase(), RemovePunctuation(), Strip()]): A/d:125
- wer với truth_transform và hypothesis_transform: A/d:126-131
- EncoderClassifier.from_hparams("speechbrain/spkrec-ecapa-voxceleb"): A/d:151
- encode_batch cho reference.wav và cloned.wav: A/d:153-154
- cosine_similarity(...).item(): A/d:155
- FrechetAudioDistance và get_fad_score: A/d:162-163

## Metric functions (task-table, 8)
- fid(real_features, gen_features): E/c:73
- elo_update(r_a, r_b, winner, k=32): E/c:91
- wer(ref, hyp): A/c:34
- cer(ref, hyp): A/c:39
- eer_from_scores(same, diff): A/c:43
- embedding_fad_like(real_embeds, fake_embeds): A/c:62
- mmau_accuracy(predictions, golds): A/c:75
- ttr_wer(tts_model, asr_model, texts): A/d:138

## Image metrics side by side (comparison, 4 rows)
- FID: chất lượng mẫu, Inception-v3 2048-D, 10k so với thật giữ riêng, N nhỏ và các miền không phải ImageNet: E/d:14, 28, 35-36, 140
- Điểm CLIP: tuân thủ prompt, các embedding CLIP, 30k, bố cục yếu và thiên lệch prompt ngắn: E/d:15, 50-51, 141
- CMMD: các đặc trưng CLIP, các khác biệt chất lượng tinh tế, 5k: E/d:54, 140
- Ưu tiên của con người: con người hoặc giám khảo LLM, 200 cặp mù, phương sai giám khảo và phân phối prompt: E/d:58, 67-68, 142

## Sampling cost of unified models (comparison, 3 rows)
- Chameleon / Emu3 tự hồi quy, N_tokens lượt, 1024-4096: S/d:51
- Transfusion diffusion liên tục, ~20 bước, lượt transformer đầy đủ: S/d:52
- Show-o diffusion rời rạc có mask, ~16 bước, chốt top-K: S/d:48, 53

## Audio numbers to beat (concepts, 8)
- WER < 5% ngang bằng con người trên lời nói đọc: A/d:32
- UTMOS tương quan ~0.9, F5-TTS 3.95, ground truth 4.08: A/d:44
- SECS > 0.75 bản sao có thể nhận ra: A/d:46
- CLAP > 0.3 căn chỉnh hợp lý: A/d:80
- ECAPA trên VoxCeleb1-O 0.87%: A/d:58
- FAD MusicGen-small trên MusicCaps 4.5, thấp hơn tốt hơn: A/d:78
- MMAU-Pro xác suất ngẫu nhiên 25% trên 4 lựa chọn: A/d:88
- Barge-in mục tiêu < 150 ms: A/d:100

## Defaults (defaults, 8)
- k=32: E/c:91
- các điểm bắt đầu 1000, 1000: E/c:133
- FID không đáng tin cậy dưới N=10k: E/d:127
- Điểm CLIP trên 30k, lấy trung bình thành một số vô hướng: E/d:47, 141
- Inception resize 299×299, so sánh ở độ phân giải khớp: E/d:128
- MOS 20+ người nghe, 100+ mẫu: A/d:42
- Show-o T = 8, cosine: S/c:3, 66, 92
- keep_ratio = max(0.15, ...): S/c:74

## Troubleshooting (troubleshooting, 8)
- N nhỏ đánh giá thấp hiệp phương sai, FID thấp giả tạo, N ≥ 10,000: E/d:35
- Inception được huấn luyện trên ImageNet, bộ trích xuất riêng theo miền: E/d:36, FD-DINO: E/d:168
- resize 299×299 giữa các độ phân giải: E/d:128
- "chất lượng cao, 4k, kiệt tác" thổi phồng điểm CLIP: E/d:52, kiểm tra độ bão hòa: E/d:130
- chồng lấp prompt benchmark, các tập prompt giữ riêng: E/d:131
- WER 5% có thể che giấu 30% trên lời nói có giọng vùng miền, báo cáo theo lát cắt nhân khẩu học: A/d:193
- UTMOS được huấn luyện trên lời nói sạch, chấm điểm âm thanh được sao chép kém: A/d:190, hội đồng theo miền: A/d:191
- FAD phụ thuộc vào tập tham chiếu: A/d:192

## Rules (tips, 6)
- chuẩn hóa trước khi chấm điểm, báo cáo quy tắc: A/d:184
- báo cáo các phân phối, P50/P95/P99, theo lớp, theo danh mục: A/d:185
- một benchmark công khai chuẩn: A/d:186, tập giữ riêng nội bộ: A/d:194
- cache các đặc trưng thật một lần dưới dạng .npz: E/d:175
- num_images_per_prompt=8: E/d:174
- ba thước đo xác nhận lẫn nhau + đánh giá định tính: E/d:80

## Questions (qa, 5)
- CMMD dùng các đặc trưng CLIP và MMD, ít chệch hơn, không có giả định Gaussian: E/d:54, 163
- SECS cao MOS thấp nghĩa là âm sắc đúng nhưng không tự nhiên: A/d:54
- minDCF liên quan đến production hơn, chi phí có trọng số tại điểm vận hành: A/d:60
- 10k mẫu SDXL ~11 giờ trên một L4: E/d:172
- inpainting miễn phí từ huấn luyện dự đoán có mask: S/d:66
