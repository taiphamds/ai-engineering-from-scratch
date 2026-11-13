# Evidence: cheatsheets/vlm-architectures.md

Abbreviations: V25 = phases/04-computer-vision/25-vision-language-models, M03 = phases/12-multimodal-ai/03-blip2-qformer-bridge, M04 = phases/12-multimodal-ai/04-flamingo-gated-cross-attention, M05 = phases/12-multimodal-ai/05-llava-visual-instruction-tuning, M07 = phases/12-multimodal-ai/07-open-weight-vlm-recipes, C60 = phases/19-capstone-projects/60-projection-layer-modality-align, C61 = phases/19-capstone-projects/61-cross-attention-fusion. d = docs/en.md, c = code/main.py.

## The ViT-MLP-LLM pattern (architecture, 7 nodes, 6 edges)
- Ảnh H x W x 3: V25/d:31
- Bộ mã hóa thị giác CLIP-L, SigLIP, DINOv3: V25/d:31, 47
- Projector MLP 2-4 lớp hoặc Q-former: V25/d:33, 48
- Prompt văn bản, tokenizer LLM, token văn bản (M, d_llm): V25/d:35-36
- Xen kẽ hoặc nối, token ảnh trong không gian LLM: V25/d:34, 37
- Decoder LLM sinh câu trả lời văn bản: V25/d:39-40, 49
- Nhãn cạnh (N, d_vit) và (N, d_llm): V25/d:32, 34

## Bridge mechanisms (concepts, 8)
- Projector MLP Linear, GELU, Linear, (N_patches, d_vit) sang (N_patches, d_llm): V25/d:126-130, 136
- Q-Former 32 truy vấn học được, ViT đóng băng, 32 token thị giác: M03/d:29, 40
- Perceiver resampler K = 64 latent, số lượng đầu ra cố định: M04/d:33, 38
- Cross-attention có cổng tanh(alpha) * cross + x, alpha khởi tạo 0: M04/d:49, 53
- Cross-attention Q từ một luồng, K và V từ luồng khác: C61/d:146
- Loss căn chỉnh cosine 1 - cos_sim, 0 đến 2: C60/d:56
- DeepStack đặc trưng ViT nhiều mức: V25/d:55, 272
- Định nghĩa CMER: V25/d:95, 274

## Three training stages (flow, 5 steps)
1. Căn chỉnh, đóng băng ViT và LLM, projector trên cặp ảnh-chú thích: V25/d:61
2. LLaVA giai đoạn 1, 558k cặp, loss LM trên chú thích, vài giờ: M05/d:55, 57
3. Tiền huấn luyện, mở đóng băng tất cả, 500M+ cặp: V25/d:62
4. Tinh chỉnh chỉ dẫn trên bộ ba (ảnh, câu hỏi, câu trả lời): V25/d:63
5. LLaVA giai đoạn 2, projector và LLM, 158k lượt: M05/d:61

## Tasks in code (task-table, 8)
- Projector(vit_dim=768, llm_dim=4096, hidden=4096): V25/d:124
- deepstack_features(per_layer_features): V25/c:40
- cross_modal_error_rate(image_emb, text_emb, text_confidence): V25/c:31, V25/d:188
- perceiver_resampler(patches, num_latents=8, num_blocks=2): M04/c:114
- gated_cross_attention_step(text_hidden, visual, alpha=0.0): M04/c:125
- interleaved_mask(seq), ảnh đứng trước gần nhất: M04/c:89-91, 146
- build_llava_prompt(system, user, image_tokens=576): M05/c:116
- causal_mask(length): C61/c:45

## Merge image tokens into the text (annotated-code, 7 lines)
- vision_tokens = self.vit(image), chú thích hình dạng: V25/d:153
- vision_embeds = self.projector(vision_tokens): V25/d:154
- text_embeds = self.llm.get_input_embeddings()(input_ids): V25/d:157
- out = text_embeds.clone(): V25/d:166
- for b in range(input_ids.size(0)): V25/d:168
- positions = (input_ids[b] == self.image_token_id).nonzero(as_tuple=True)[0]: V25/d:169
- out[b, positions] = vision_embeds[b], placeholder <image>: V25/d:174, 178

## Train only the projection (annotated-code, 9 lines)
- cfg = AlignConfig(), 768, 1024, 512, 200 bước: C60/c:49-56, 207
- encoder = VisionEncoder(encoder_cfg).eval(): C60/c:151
- freeze(encoder), requires_grad_(False): C60/c:124-126, 152
- projector = MLPProjector(...): C60/c:157
- with torch.no_grad(), _, cls = encoder(img), text_emb = text(ids): C60/c:171-173
- bảng đóng băng MockTextEmbedding: C60/c:73, 154-155
- image_emb = projector(cls): C60/c:175
- loss = cosine_alignment_loss(image_emb, text_emb): C60/c:176

## Bridge numbers (defaults, 7)
- Q-Former 32 truy vấn, 188M tham số: M03/d:23
- Latent Perceiver 64 sau 6 block: M04/d:33, 38
- Block có cổng mỗi M = 4, alpha khởi tạo 0: M04/d:44, 53
- LLaVA 576 token, lưới 24x24: M03/d:73, MLP 1024 → 4096 → 4096: M05/d:37
- AnyRes 2880 token, crop 336x336 cộng ảnh thu nhỏ: M05/d:89
- Mức token tối ưu 576-1024, 64 quá ít cho OCR: M07/d:51
- Độ phân giải động tối thiểu 256, tối đa 1280 pixel mỗi cạnh dài: M07/d:96

## Troubleshooting (troubleshooting, 6)
- ValueError trên token ảnh, pad trước đến cùng số lượng: V25/d:170-173
- 12% cặp thu thập không được neo theo ảnh: V25/d:90, CMER và chuyển sang con người rà soát: V25/d:98
- Suy luận không gian 50-60%, dùng keypoint/tư thế, độ sâu hoặc phát hiện: V25/d:106
- Fine-tune làm suy giảm văn bản, cổng mở quá rộng quá nhanh: M04/d:125, alpha khởi tạo 0: M04/d:53, lịch cổng: M04/d:150
- OCR yếu, 64 token quá ít, 576-1024 token: M07/d:51, AnyRes trên OCR: M07/d:71
- Context LLaVA đầy nhanh hơn, 576 token: M03/d:73, Q-Former ở 32 token: M03/d:75, M07/d:53

## Abbreviations (glossary, 6)
- VLM gắn bộ mã hóa ảnh vào mô hình ngôn ngữ đầy đủ: V25/d:21
- ITC: M03/d:47, 129
- ITM: M03/d:48, 130
- ITG: M03/d:49, 131
- CMER: V25/d:92, 274
- AnyRes: M05/d:165

## Questions (qa, 6)
- Q-Former cho ngân sách token, MLP cho chất lượng mỗi token: M03/d:75
- BLIP-2 VQA một ảnh với ngân sách hạn chế, Flamingo cho few-shot và nhiều ảnh: M04/d:109
- Alpha 0 nghĩa là bước 0 bằng LLM tiền huấn luyện: M04/d:58
- Không mask cross-attention, ảnh được quan sát đầy đủ: C61/d:59
- Hai lớp, GELU cho một chỗ uốn phi tuyến, linear chỉ quay và điều chỉnh tỷ lệ: C60/d:44
- Số lượng token thị giác ~60%, bộ mã hóa ~20%, bộ kết nối ~5%: M07/d:81-83

## Default open-VLM recipe (tips, 6)
- SigLIP 2 SO400m/14, DINOv2 ViT-g/14 cho phân đoạn/định vị: M07/d:92
- MLP 2 lớp trên token patch, bỏ qua Q-Former trừ khi bị hạn chế token: M07/d:93
- 7B cho chi phí, 70B cho chất lượng: M07/d:94, kích thước LLM đặt mức trần: M07/d:55
- PixMo + ShareGPT4V + Cauldron: M07/d:95, chú thích con người thắng distillation: M07/d:15, 61
- Giai đoạn 1 ở 384 cố định, động lên đến 1280 cho OCR: M07/d:75, tăng dần: M07/d:71
- SigLIP thay CLIP thêm 3+ điểm MMMU: M07/d:41
