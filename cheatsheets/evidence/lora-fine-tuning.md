# Evidence: cheatsheets/lora-fine-tuning.md

L08 = phases/11-llm-engineering/08-fine-tuning-lora, ADV = L08/outputs/prompt-lora-advisor.md, SKILL = L08/outputs/skill-fine-tuning-guide.md, SFT = phases/10-llms-from-scratch/06-instruction-tuning-sft, C38 = phases/19-capstone-projects/38-classifier-finetuning, C39 = phases/19-capstone-projects/39-instruction-tuning-sft

## Tasks (task-table, 8)
- get_peft_model(model, lora_config): L08/docs/en.md:449
- model.print_trainable_parameters(): L08/docs/en.md:450
- BitsAndBytesConfig(load_in_4bit=True, bnb_4bit_quant_type="nf4"): L08/docs/en.md:458-460
- count_parameters(model): L08/docs/en.md:297-306; L08/code/lora.py:55
- model.save_pretrained("./lora-adapter"): L08/docs/en.md:504
- merge_lora_weights(model): L08/docs/en.md:312, 417
- F.cross_entropy(..., ignore_index=ignore_index): C39/code/main.py:439-443
- freeze_body(model): C38/code/main.py:173-179; C38/docs/en.md:122

## LoRA path in one layer (architecture, 8 nodes)
- Đầu vào x: L08/docs/en.md:63
- Đầu ra y sau khi gộp: L08/docs/en.md:68
- W được đóng băng, A, B cấp vào phép gộp: L08/docs/en.md:63-67
- W là out x in: L08/docs/en.md:44
- A r x in, khởi tạo Gaussian: L08/docs/en.md:52, 75
- B out x r, khởi tạo bằng không: L08/docs/en.md:52, 75
- Thang alpha / r: L08/docs/en.md:79-82
- Cộng Wx + BAx được đổi tỷ lệ: L08/docs/en.md:82
- Đã gộp W' = W + (alpha/r) BA: L08/docs/en.md:186

## LoRA from scratch (annotated-code, 13 lines)
- LoRALayer, __init__, scaling, A, B, forward: L08/docs/en.md:236-247; L08/code/lora.py:6-17
- Vòng lặp đóng băng LinearWithLoRA và lan truyền xuôi: L08/docs/en.md:255-267; L08/code/lora.py:20-29
- chú thích "BA bắt đầu bằng không": L08/docs/en.md:250. "đóng băng W": L08/docs/en.md:270
- thân __init__ của LinearWithLoRA được tóm tắt trong một dòng chú thích (L08/docs/en.md:256-261)

## QLoRA with PEFT (annotated-code, 11 lines)
- BitsAndBytesConfig 4 trường: L08/docs/en.md:458-463
- from_pretrained với quantization_config, device_map="auto": L08/docs/en.md:465-469 (tên mô hình được thay bằng <model>)
- LoraConfig task_type, r=16, lora_alpha=32, lora_dropout=0.05, target_modules: L08/docs/en.md:441-447
- get_peft_model: L08/docs/en.md:449, 471
- save_pretrained, 10-100MB: L08/docs/en.md:504, 507
- ý nghĩa double quant: L08/docs/en.md:136. query và value: L08/docs/en.md:103

## One SFT training step (flow, 7)
1. template <INST> ... <RESP> ...: C39/docs/en.md:22-25
2. INST_ID 256, RESP_ID 257, PAD_ID 258: C39/docs/en.md:67-69; C39/code/main.py:40-42
3. sft_collate pad đến dài nhất: C39/docs/en.md:74, 133; C39/code/main.py:397-410
4. -100 trên chỉ dẫn, padding, ranh giới: C39/docs/en.md:75-78; C39/code/main.py:414-420
5. mô hình thấy toàn bộ chuỗi: C39/docs/en.md:46
6. shifted_loss, i dự đoán i+1, ignore_index=-100: C39/docs/en.md:40, 89; C39/code/main.py:432-443
7. Adam, khớp chính xác mỗi epoch thứ năm: C39/docs/en.md:103, 105

## Key formulas (concepts, 6)
- y = Wx + BAx, W được đóng băng: L08/docs/en.md:46-49
- cập nhật có tỷ lệ: L08/docs/en.md:82
- 2 · r · d thay vì d^2: L08/docs/en.md:14
- r=16 trên 4096x4096, 131,072 trong 16,777,216, 0.78%: L08/docs/en.md:54-57
- gộp W' = W + (alpha/r) · BA, không chi phí phụ: L08/docs/en.md:186
- 8B fp16 khoảng 56GB: L08/docs/en.md:22

## Defaults (8)
- r 16: SKILL:51
- lora_alpha 32, 2 x hạng, alpha = hạng thận trọng: SKILL:51; ADV:35-36; L08/docs/en.md:444
- lora_dropout 0.05, 0.1 dưới 5K: SKILL:54; ADV:56-57
- target_modules q_proj, v_proj: ADV:40, 43
- QLoRA lr 2e-4: SKILL:53; ADV:46
- LoRA fp16 lr 5e-5: SKILL:53
- SFT đầy đủ lr 2e-5, thấp hơn 15x: SFT/docs/en.md:125, 132
- các epoch 1-3: SKILL:55

## Troubleshooting (7)
- các loss NaN, pad token: SKILL:63
- loss không giảm, thử 2e-4: SKILL:88
- cách khắc phục overfitting: SKILL:95
- hạng quá thấp hoặc các đích sai: SKILL:96-97
- các kỹ năng chung giảm, 1e-5 đến 5e-5, 1-3 epoch: SFT/docs/en.md:138, 142, 144
- mô hình dự đoán chỉ dẫn khi không có mask: C39/docs/en.md:142; cách khắc phục C39/docs/en.md:75-77
- OOM, bộ tối ưu hóa phân trang, paged_adamw_8bit: L08/docs/en.md:138, 493

## Abbreviations (8)
- LoRA: L08/docs/en.md:531
- QLoRA: L08/docs/en.md:532
- NF4 16 mức tại các phân vị: L08/docs/en.md:134, 535
- PEFT: L08/docs/en.md:171
- TRL: L08/docs/en.md:172
- SFT: SFT/docs/en.md:589
- ChatML: SFT/docs/en.md:82-90
- Lượng tử hóa kép về fp8: L08/docs/en.md:136

## Questions (5)
- B bằng không khi khởi tạo: L08/docs/en.md:75, 250
- alpha đổi tỷ lệ cập nhật: L08/docs/en.md:85
- gộp hoặc tách riêng: L08/docs/en.md:184-188
- mask chỉ dẫn: C39/docs/en.md:142
- khi nào không fine-tuning: L08/docs/en.md:198-204; SKILL:34-36

## Tips (5)
- prompt, rồi RAG, rồi fine-tuning: L08/docs/en.md:198-204
- đánh giá mỗi 100 bước, checkpoint tốt nhất theo loss đánh giá: SKILL:56-57
- so sánh mô hình nền cộng prompt với mô hình nền cộng LoRA trên 200+: SKILL:70-72
- chỉ head trên 800 ví dụ: C38/docs/en.md:131
- loss văn bản thô tăng trên 10-15%: SFT/docs/en.md:477

## Choose a method (command-table, 5)
- fine-tuning đầy đủ ~56GB, VRAM >= 2x kích thước mô hình: L08/docs/en.md:128; ADV:22
- mô hình nền LoRA fp16 ~18GB, VRAM >= kích thước mô hình: L08/docs/en.md:129; ADV:23
- QLoRA 4 bit ~6GB, VRAM >= kích thước mô hình / 4: L08/docs/en.md:130; ADV:24
- r=16 đa miền, làm theo chỉ dẫn, trò chuyện: ADV:30
- r=32 sinh mã, suy luận phức tạp, toán: ADV:31
