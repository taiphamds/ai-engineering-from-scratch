# Evidence: cheatsheets/quantization.md

Abbreviations: Q = phases/10-llms-from-scratch/11-quantization, T = phases/17-infrastructure-and-production/07-tensorrt-llm-blackwell, P = phases/17-infrastructure-and-production/09-production-quantization, L = phases/11-llm-engineering/08-fine-tuning-lora.

## Production formats side by side (comparison)
- Bit 4-5, 4-8, 4, 8 cho GGUF Q4_K_M, GPTQ, AWQ, FP8: P/docs/en.md:29-32
- Điểm phù hợp nhất CPU biên laptop, multi-LoRA, GPU trung tâm dữ liệu, Hopper Ada Blackwell: P/docs/en.md:29-32
- Các engine llama.cpp Ollama, vLLM TGI, Marlin-AWQ, TRT-LLM SGLang: P/docs/en.md:29-32
- Tốc độ 7B ~93 tok/s GGUF: P/docs/en.md:40. ~712 tok/s GPTQ: P/docs/en.md:44. ~741 tok/s AWQ: P/docs/en.md:50. Không có con số FP8: P/docs/en.md:56
- Mức tăng kernel, Marlin 2.6x so với không Marlin: P/docs/en.md:44. Marlin-AWQ 10.9x so với ngây thơ: P/docs/en.md:50. FP8 native trên Hopper Tensor Cores: P/docs/en.md:56
- Chất lượng, gần BF16 tại 4-5 bit: P/docs/en.md:38. Lượt hiệu chuẩn: P/docs/en.md:44. Pass@1 tốt nhất tại INT4: P/docs/en.md:50. Gần như không mất mát: P/docs/en.md:56

## Use X when (tips)
- CPU/biên GGUF Q4_K_M: P/docs/en.md:92
- AWQ chat thông thường không LoRA: P/docs/en.md:93
- GPTQ với Marlin multi-LoRA: P/docs/en.md:94
- Suy luận FP8: P/docs/en.md:95
- NVFP4 + FP8 KV trên Blackwell: P/docs/en.md:96
- QLoRA NF4 trên một GPU tiêu dùng: L/docs/en.md:122,130
- đánh giá 1,000 mẫu: P/docs/en.md:97

## Bit layouts (concepts)
- FP32 1 dấu, 8 số mũ, 23 phần định trị: Q/docs/en.md:36. Tích lũy: Q/docs/en.md:45
- BF16 1 dấu, 8 số mũ, 7 phần định trị: Q/docs/en.md:38. Cùng phạm vi với FP32: Q/docs/en.md:49
- FP16 1 dấu, 5 số mũ, 10 phần định trị: Q/docs/en.md:37. Tối đa ~65,504: Q/docs/en.md:47
- FP8 E4M3 1 dấu, 4 số mũ, 3 phần định trị: Q/docs/en.md:39, 51
- FP8 E5M2 1 dấu, 5 số mũ, 2 phần định trị: Q/docs/en.md:40, 51
- INT8 256 giá trị từ -128 đến 127, hệ số tỷ lệ: Q/docs/en.md:41, 53
- INT4 16 mức, GPTQ hoặc AWQ: Q/docs/en.md:42, 55
- NVFP4 hệ số tỷ lệ mỗi khối: T/docs/en.md:31

## Quantize and dequantize (annotated-code)
- thân quantize_symmetric: Q/code/main.py:82-90
- dequantize_symmetric: Q/code/main.py:93-94
- dòng zero_point: Q/code/main.py:127
- lỗi tối đa scale / 2: Q/docs/en.md:104

## Llama 3 70B measured (comparison)
- Kích thước 140GB, 70GB, 35GB, 35GB: Q/docs/en.md:202-205
- Perplexity 3.12, 3.14, 4.32, 4.18: Q/docs/en.md:202-205
- MMLU 79.5%, 79.3%, 77.8%, 78.1%: Q/docs/en.md:202-205
- Token/giây trên A100 38, 55, 72, 75: Q/docs/en.md:202-205

## PTQ vs QAT (comparison)
- Chi phí, vài phút đến vài giờ so với lần chạy huấn luyện đầy đủ: Q/docs/en.md:150
- Chất lượng tại INT8, mất dưới 0.1% so với xuất sắc: Q/docs/en.md:151
- Chất lượng tại INT4, mất 1-3% so với dưới 1%: Q/docs/en.md:152
- Chất lượng tại INT2, kém so với dùng được cho một số tác vụ: Q/docs/en.md:153
- Dữ liệu hiệu chuẩn, 128-1024 ví dụ so với tập dữ liệu huấn luyện đầy đủ: Q/docs/en.md:154

## Sensitivity, low to high (flow)
- 1 các trọng số: Q/docs/en.md:114, 126
- 2 các activation: Q/docs/en.md:116, 127
- 3 KV cache: Q/docs/en.md:118, 128
- 4 các logit attention FP16: Q/docs/en.md:120, 129

## HBM budget: 70B with AWQ (architecture)
- Các trọng số ~35 GB: P/docs/en.md:77
- KV cache ~20 GB tại 128 x 2k: P/docs/en.md:78
- Các activation ~5 GB: P/docs/en.md:79
- Tổng ~60 GB vừa H100 80GB: P/docs/en.md:80

## Quantize and serve (task-table)
- convert_hf_to_gguf.py --outtype f16 --outfile: Q/docs/en.md:828
- llama-quantize Q4_K_M: Q/docs/en.md:829
- llama-server -m -c 4096 -ngl 99: Q/docs/en.md:830
- GPTQConfig(bits=4, group_size=128): Q/docs/en.md:783
- model.quantize(calibration_texts[:128], batch_size=1): Q/docs/en.md:786
- AWQModifier(duo_scaling="both"): Q/docs/en.md:804
- QuantizationModifier(... W4A16_ASYM ...): Q/docs/en.md:805
- vllm serve --max-model-len 8192: Q/docs/en.md:839

## QLoRA base in 4-bit (annotated-code)
- Các trường BitsAndBytesConfig: L/docs/en.md:458-463
- from_pretrained với quantization_config và device_map: L/docs/en.md:465-469
- get_peft_model: L/docs/en.md:471
- các adapter trong fp16: L/docs/en.md:474. Các phân vị NF4: L/docs/en.md:134. double quantization đến fp8: L/docs/en.md:136

## Troubleshooting (troubleshooting)
- Giảm Pass@1, văn bản web chung, sửa bằng trong miền: P/docs/en.md:69-71
- KV cache giữ FP16/FP8, lập ngân sách toàn diện: P/docs/en.md:75, 82
- AWQ INT4 ~3-5 điểm trên MATH, đưa FP8 hoặc BF16 vào sử dụng: P/docs/en.md:88
- ~93 tok/s, engine sai: P/docs/en.md:40, P/code/main.py:103
- KV trong FP4 làm sụp đổ attention, giữ FP8: T/docs/en.md:29
- INT4 ngây thơ phá hủy, hiệu chuẩn GPTQ/AWQ: Q/docs/en.md:25, 144
- Chênh lệch perplexity > 2.0 nghĩa là có gì đó sai: Q/docs/en.md:192
- Không hỗ trợ LoRA trên NVFP4, LoRA GPTQ-Int4 trong vLLM: P/docs/en.md:46, 63

## Q&A (qa)
- Chênh lệch perplexity < 0.5 xuất sắc: Q/docs/en.md:192
- 128 ví dụ điển hình cho GPTQ: Q/docs/en.md:159
- Cấu hình Blackwell: T/docs/en.md:35-38
- AWQ so với GPTQ cùng dung lượng, hỗ trợ LoRA: P/code/main.py:100
- GGUF Q4_K_M 70B khoảng 40GB, 10-15 token/giây trên M3 Max 64GB: Q/docs/en.md:218
