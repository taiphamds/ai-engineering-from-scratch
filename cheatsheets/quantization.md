---
id: quantization
title: Quantization Formats Compared
code: QF
subtitle: Chọn một định dạng trọng số theo phần cứng, engine và workload. Bit, bộ nhớ, các lệnh và những bẫy làm mất độ chính xác.
hue: 30
sources: phases/10-llms-from-scratch/11-quantization, phases/17-infrastructure-and-production/07-tensorrt-llm-blackwell, phases/17-infrastructure-and-production/09-production-quantization, phases/11-llm-engineering/08-fine-tuning-lora
source_hash: c4748b8c82542092
---

## Production formats side by side
type: comparison
span: 2
from: phases/17-infrastructure-and-production/09-production-quantization/docs/en.md

| Yếu tố | GGUF Q4_K_M | GPTQ | AWQ | FP8 |
|---|---|---|---|---|
| Bit | 4-5 | 4-8 | 4 | 8 |
| Điểm phù hợp nhất | CPU, biên, laptop | Multi-LoRA trên vLLM | Production GPU trung tâm dữ liệu | Trung tâm dữ liệu Hopper/Ada/Blackwell |
| Các engine | llama.cpp, Ollama | vLLM, TGI | vLLM (Marlin-AWQ), TGI | vLLM, TRT-LLM, SGLang |
| Tốc độ 7B trong vLLM | ~93 tok/s | ~712 tok/s | ~741 tok/s | Không đưa ra con số |
| Mức tăng kernel | Không có trên GPU | Marlin: 2.6x so với không Marlin | Marlin-AWQ: 10.9x so với ngây thơ | Native trên Hopper Tensor Cores |
| Chất lượng | Gần BF16 tại 4-5 bit | Lượt hiệu chuẩn | Pass@1 tốt nhất tại INT4 | Gần như không mất mát |

## Use X when
type: tips
from: phases/17-infrastructure-and-production/09-production-quantization/docs/en.md, phases/11-llm-engineering/08-fine-tuning-lora/docs/en.md

- Serve CPU hoặc biên: GGUF Q4_K_M.
- Serve GPU, chat thông thường, không LoRA: AWQ.
- Serve GPU với multi-LoRA: GPTQ với Marlin.
- Workload suy luận: FP8.
- Trung tâm dữ liệu Blackwell với chất lượng đã xác thực: NVFP4 + FP8 KV.
- Fine-tune trên một GPU tiêu dùng: QLoRA với một nền NF4.
- Chưa chắc: chạy một đánh giá 1,000 mẫu trên mỗi định dạng ứng viên.

## Bit layouts
type: concepts
from: phases/10-llms-from-scratch/11-quantization/docs/en.md, phases/17-infrastructure-and-production/07-tensorrt-llm-blackwell/docs/en.md

- **FP32**: 1 dấu, 8 số mũ, 23 phần định trị. Sử dụng cho tích lũy.
- **BF16**: 1 dấu, 8 số mũ, 7 phần định trị. Cùng phạm vi với FP32.
- **FP16**: 1 dấu, 5 số mũ, 10 phần định trị. Giá trị tối đa ~65,504.
- **FP8 E4M3**: 1 dấu, 4 số mũ, 3 phần định trị. Các trọng số và activation suy luận.
- **FP8 E5M2**: 1 dấu, 5 số mũ, 2 phần định trị. Các gradient huấn luyện.
- **INT8**: 256 giá trị từ -128 đến 127. Cần một hệ số tỷ lệ.
- **INT4**: 16 mức. Cần GPTQ hoặc AWQ để giữ chất lượng.
- **NVFP4**: FP 4 bit với một hệ số tỷ lệ mỗi khối. Blackwell.

## Quantize and dequantize
type: annotated-code
lang: python
from: phases/10-llms-from-scratch/11-quantization/code/main.py, phases/10-llms-from-scratch/11-quantization/docs/en.md

```python
def quantize_symmetric(tensor, num_bits=8):
    qmin = -(2 ** (num_bits - 1))  # -128 at 8 bits
    qmax = 2 ** (num_bits - 1) - 1  # 127 at 8 bits
    abs_max = np.max(np.abs(tensor))  # per tensor: one scale
    if abs_max == 0:
        return np.zeros_like(tensor, dtype=np.int32), 1.0
    scale = abs_max / qmax
    quantized = np.clip(np.round(tensor / scale), qmin, qmax).astype(np.int32)
    return quantized, float(scale)

def dequantize_symmetric(quantized, scale):
    return quantized.astype(np.float64) * scale  # error at most scale / 2

zero_point = int(np.round(qmin - t_min / scale))  # asymmetric offset
```

## Llama 3 70B measured
type: comparison
from: phases/10-llms-from-scratch/11-quantization/docs/en.md

| Yếu tố | FP16 | FP8 | GPTQ INT4 | AWQ INT4 |
|---|---|---|---|---|
| Kích thước | 140GB | 70GB | 35GB | 35GB |
| Perplexity (WikiText-2) | 3.12 | 3.14 | 4.32 | 4.18 |
| MMLU | 79.5% | 79.3% | 77.8% | 78.1% |
| Token/giây (A100) | 38 | 55 | 72 | 75 |

## PTQ vs QAT
type: comparison
from: phases/10-llms-from-scratch/11-quantization/docs/en.md

| Yếu tố | PTQ | QAT |
|---|---|---|
| Chi phí | Vài phút đến vài giờ | Lần chạy huấn luyện đầy đủ |
| Chất lượng tại INT8 | Xuất sắc (mất < 0.1%) | Xuất sắc |
| Chất lượng tại INT4 | Tốt với GPTQ/AWQ (mất 1-3%) | Tốt hơn (mất < 1%) |
| Chất lượng tại INT2 | Kém | Dùng được cho một số tác vụ |
| Dữ liệu hiệu chuẩn | 128-1024 ví dụ | Tập dữ liệu huấn luyện đầy đủ |

## Sensitivity, low to high
type: flow
from: phases/10-llms-from-scratch/11-quantization/docs/en.md

1. **Các trọng số**: Gaussian gần không. INT4 hoạt động với GPTQ hoặc AWQ.
2. **Các activation**: phạm vi rộng hơn với các ngoại lệ. Sử dụng INT8 cẩn thận.
3. **KV cache**: các lỗi tích lũy trên tất cả các token tương lai. Sử dụng FP8 hoặc INT8.
4. **Các logit attention**: softmax khuếch đại lỗi. Giữ chúng trong FP16.

## HBM budget: 70B with AWQ
type: architecture
from: phases/17-infrastructure-and-production/09-production-quantization/docs/en.md

```arch
node | w | 1,1 | Weights | ~35 GB INT4 | store
node | kv | 2,1 | KV cache | ~20 GB, 128 x 2k | store
node | act | 3,1 | Activations | ~5 GB | store
node | gpu | 2,2 | H100 80GB | total ~60 GB | gpu
edge | w | gpu |
edge | kv | gpu |
edge | act | gpu |
```

## Quantize and serve
type: task-table
span: 2
from: phases/10-llms-from-scratch/11-quantization/docs/en.md

| Tác vụ | Mã |
|---|---|
| Chuyển đổi thành GGUF | `python llama.cpp/convert_hf_to_gguf.py <model> --outtype f16 --outfile <f16>.gguf` |
| Tạo Q4_K_M | `llama.cpp/build/bin/llama-quantize <f16>.gguf <out>.gguf Q4_K_M` |
| Serve GGUF | `llama.cpp/build/bin/llama-server -m <out>.gguf -c 4096 -ngl 99` |
| Cấu hình GPTQ | `GPTQConfig(bits=4, group_size=128)` |
| Hiệu chuẩn GPTQ | `model.quantize(calibration_texts[:128], batch_size=1)` |
| Bước công thức AWQ | `AWQModifier(duo_scaling="both")` |
| Phương án AWQ | `QuantizationModifier(ignore=["lm_head"], scheme="W4A16_ASYM", targets=["Linear"])` |
| Serve AWQ hoặc GPTQ | `vllm serve <model> --max-model-len 8192` |

## QLoRA base in 4-bit
type: annotated-code
lang: python
from: phases/11-llm-engineering/08-fine-tuning-lora/docs/en.md

```python
bnb_config = BitsAndBytesConfig(
    load_in_4bit=True,  # frozen base in 4-bit
    bnb_4bit_quant_type="nf4",  # levels at normal quantiles
    bnb_4bit_compute_dtype=torch.bfloat16,
    bnb_4bit_use_double_quant=True,  # scale constants to fp8
)
model = AutoModelForCausalLM.from_pretrained(
    "meta-llama/Llama-3.1-8B",
    quantization_config=bnb_config,
    device_map="auto",
)
model = get_peft_model(model, lora_config)  # adapters train in fp16
```

## Troubleshooting
type: troubleshooting
from: phases/17-infrastructure-and-production/09-production-quantization/docs/en.md, phases/17-infrastructure-and-production/07-tensorrt-llm-blackwell/docs/en.md, phases/10-llms-from-scratch/11-quantization/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| HumanEval Pass@1 giảm vài điểm | Được hiệu chuẩn trên văn bản web chung | Hiệu chuẩn trên dữ liệu trong miền |
| Hết HBM sau một mô hình 4 bit | KV cache giữ FP16/FP8 | Lập ngân sách trọng số, KV và các activation |
| MATH giảm ~3-5 điểm | AWQ INT4 trên một mô hình suy luận | Đưa FP8 hoặc BF16 vào sử dụng |
| ~93 tok/s trên 7B trong vLLM | GGUF là engine sai | Serve GGUF với llama.cpp |
| Các điểm số attention sụp đổ | KV cache trong FP4 | Giữ KV cache trong FP8 |
| INT4 ngây thơ phá hủy mô hình | Các lỗi làm tròn tích lũy | Sử dụng GPTQ hoặc AWQ với hiệu chuẩn |
| Chênh lệch perplexity > 2.0 | Có gì đó sai | Kiểm tra phương pháp và các thang tỷ lệ |
| Không có LoRA trên NVFP4 | Chưa hỗ trợ LoRA (đầu năm 2026) | Sử dụng GPTQ-Int4 trong vLLM |

## Q&A
type: qa
from: phases/10-llms-from-scratch/11-quantization/docs/en.md, phases/17-infrastructure-and-production/07-tensorrt-llm-blackwell/docs/en.md, phases/17-infrastructure-and-production/09-production-quantization/docs/en.md

- **Một chênh lệch perplexity tốt là gì?** Dưới 0.5 là xuất sắc.
- **Bao nhiêu ví dụ hiệu chuẩn cho GPTQ?** 128 ví dụ là điển hình.
- **Cấu hình Blackwell điển hình?** Các trọng số và activation NVFP4, KV cache FP8, bộ tích lũy attention FP32.
- **AWQ hay GPTQ?** Cùng dung lượng 4 bit. Chọn theo hỗ trợ LoRA.
- **GGUF Q4_K_M cho 70B?** Khoảng 40GB. 10-15 token/giây trên một M3 Max với 64GB.
