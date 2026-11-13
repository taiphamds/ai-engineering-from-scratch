---
id: lora-fine-tuning
title: Fine-Tuning with LoRA
code: FT
subtitle: Thêm các adapter LoRA, nạp một mô hình nền 4 bit cho QLoRA, mask các nhãn SFT, huấn luyện, gộp và gỡ lỗi. PyTorch, PEFT và bitsandbytes.
hue: 310
sources: phases/11-llm-engineering/08-fine-tuning-lora, phases/10-llms-from-scratch/06-instruction-tuning-sft, phases/19-capstone-projects/38-classifier-finetuning, phases/19-capstone-projects/39-instruction-tuning-sft
source_hash: e5edb281987b0b15
---

## Tasks
type: task-table
from: phases/11-llm-engineering/08-fine-tuning-lora/docs/en.md, phases/19-capstone-projects/39-instruction-tuning-sft/code/main.py, phases/19-capstone-projects/38-classifier-finetuning/code/main.py

| Tác vụ | Mã |
|---|---|
| Thêm LoRA vào một mô hình | `model = get_peft_model(model, lora_config)` |
| Hiển thị tỷ phần có thể huấn luyện | `model.print_trainable_parameters()` |
| Nạp mô hình nền ở 4 bit | `BitsAndBytesConfig(load_in_4bit=True, bnb_4bit_quant_type="nf4")` |
| Đếm các tham số có thể huấn luyện | `count_parameters(model)` |
| Chỉ lưu adapter | `model.save_pretrained("./lora-adapter")` |
| Gộp adapter vào W | `merge_lora_weights(model)` |
| Bỏ qua các nhãn được mask trong loss | `F.cross_entropy(..., ignore_index=ignore_index)` |
| Huấn luyện chỉ head | `freeze_body(model)` |

## LoRA path in one layer
type: architecture
from: phases/11-llm-engineering/08-fine-tuning-lora/docs/en.md

```arch
node | x | 1,1 | Input x |
node | w | 2,1 | Frozen W | out x in
node | a | 2,2 | A | r x in, Gaussian init
node | b | 3,2 | B | out x r, zero init
node | s | 4,2 | Scale | alpha / r
node | add | 4,1 | Add | Wx + scaled BAx
node | y | 5,1 | Output y |
node | m | 5,2 | Merged W' | W + (alpha/r) BA
edge | x | w |
edge | x | a |
edge | a | b |
edge | b | s |
edge | w | add |
edge | s | add |
edge | add | y |
edge | s | m | merge
```

## LoRA from scratch
type: annotated-code
lang: python
from: phases/11-llm-engineering/08-fine-tuning-lora/docs/en.md, phases/11-llm-engineering/08-fine-tuning-lora/code/lora.py

```python
class LoRALayer(nn.Module):
    def __init__(self, in_features, out_features, rank=8, alpha=16):
        super().__init__()
        self.scaling = alpha / rank  # alpha / r
        self.A = nn.Parameter(torch.randn(in_features, rank) * (1 / math.sqrt(rank)))
        self.B = nn.Parameter(torch.zeros(rank, out_features))  # BA starts at zero
    def forward(self, x):
        return (x @ self.A @ self.B) * self.scaling  # scaled low-rank update

class LinearWithLoRA(nn.Module):
    # __init__ wraps linear and builds self.lora
        for param in self.linear.parameters():
            param.requires_grad = False  # freeze W
    def forward(self, x):
        return self.linear(x) + self.lora(x)  # Wx + scaled BAx
```

## QLoRA with PEFT
type: annotated-code
lang: python
from: phases/11-llm-engineering/08-fine-tuning-lora/docs/en.md

```python
bnb_config = BitsAndBytesConfig(load_in_4bit=True,  # 4-bit base
    bnb_4bit_quant_type="nf4",  # NF4 levels
    bnb_4bit_compute_dtype=torch.bfloat16,
    bnb_4bit_use_double_quant=True)  # quantize the scales too
model = AutoModelForCausalLM.from_pretrained("<model>",
    quantization_config=bnb_config, device_map="auto")
lora_config = LoraConfig(task_type=TaskType.CAUSAL_LM, r=16,
    lora_alpha=32, lora_dropout=0.05,
    target_modules=["q_proj", "v_proj"])  # query and value
model = get_peft_model(model, lora_config)  # adds A and B
model.save_pretrained("./lora-adapter")  # 10-100MB adapter
```

## One SFT training step
type: flow
from: phases/19-capstone-projects/39-instruction-tuning-sft/docs/en.md, phases/19-capstone-projects/39-instruction-tuning-sft/code/main.py

1. **Template**: mỗi cặp trở thành `<INST> instruction <RESP> response`.
2. **Token hóa**: các id byte cộng `INST_ID = 256`, `RESP_ID = 257`, `PAD_ID = 258`.
3. **Collate**: `sft_collate` pad từng batch đến chuỗi dài nhất của nó.
4. **Mask**: các nhãn nhận `-100` trên chỉ dẫn, padding và ranh giới.
5. **Lan truyền xuôi**: mô hình thấy toàn bộ chuỗi, gồm cả chỉ dẫn.
6. **Loss**: `shifted_loss` dự đoán vị trí i+1 với `ignore_index=-100`.
7. **Bước**: Adam cập nhật phần thân. Khớp chính xác chạy mỗi epoch thứ năm.

## Key formulas
type: concepts
from: phases/11-llm-engineering/08-fine-tuning-lora/docs/en.md, phases/10-llms-from-scratch/06-instruction-tuning-sft/docs/en.md

- **Lan truyền xuôi LoRA**: $y = Wx + BAx$ với $W$ được đóng băng.
- **Cập nhật có tỷ lệ**: $y = Wx + \frac{\alpha}{r} \cdot BAx$
- **Số tham số**: hạng $r$ huấn luyện $2 \cdot r \cdot d$ tham số thay vì $d^2$.
- **Ví dụ**: $r=16$ trên 4096x4096 huấn luyện 131,072 trong 16,777,216. Đó là 0.78%.
- **Gộp**: $W' = W + (\alpha/r) \cdot BA$. Cùng kích thước, không có chi phí phụ suy luận.
- **Bộ nhớ fine-tuning đầy đủ**: 8B ở fp16 là khoảng 56GB với các gradient và trạng thái Adam.

## Defaults
type: defaults
from: phases/11-llm-engineering/08-fine-tuning-lora/outputs/skill-fine-tuning-guide.md, phases/11-llm-engineering/08-fine-tuning-lora/outputs/prompt-lora-advisor.md, phases/11-llm-engineering/08-fine-tuning-lora/docs/en.md, phases/10-llms-from-scratch/06-instruction-tuning-sft/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| r | 16 | khởi đầu an toàn cho phần lớn tác vụ |
| lora_alpha | 32 | 2 x hạng, alpha = hạng là thận trọng |
| lora_dropout | 0.05 | 0.1 dưới 5K ví dụ |
| target_modules | q_proj, v_proj | chỉ thêm nhiều hơn nếu chất lượng thấp |
| Tốc độ học QLoRA | 2e-4 | cao hơn fine-tuning đầy đủ |
| Tốc độ học LoRA fp16 | 5e-5 | thấp hơn QLoRA |
| Tốc độ học SFT đầy đủ | 2e-5 | Llama 2 Chat, thấp hơn tiền huấn luyện 15x |
| Các epoch | 1-3 | nhiều hơn có nguy cơ overfitting |

## Troubleshooting
type: troubleshooting
from: phases/11-llm-engineering/08-fine-tuning-lora/outputs/skill-fine-tuning-guide.md, phases/11-llm-engineering/08-fine-tuning-lora/docs/en.md, phases/10-llms-from-scratch/06-instruction-tuning-sft/docs/en.md, phases/19-capstone-projects/39-instruction-tuning-sft/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Các loss NaN với các mô hình Llama | pad token chưa được đặt | đặt pad token |
| Loss không giảm | tốc độ học quá thấp cho LoRA | thử 2e-4 |
| Loss giảm, chất lượng đánh giá kém | overfitting | ít epoch hơn, nhiều dropout hơn, nhiều dữ liệu hơn |
| Yếu trên các tác vụ phức tạp | hạng quá thấp hoặc các đích sai | thử r=32 hoặc thêm các lớp MLP |
| Các kỹ năng chung giảm sau SFT | tốc độ học quá cao | dùng 1e-5 đến 5e-5 và 1-3 epoch |
| Mô hình dự đoán chỉ dẫn | không có mask loss | đặt `-100` trên chỉ dẫn và padding |
| OOM trên các chuỗi dài | các trạng thái bộ tối ưu hóa vượt bộ nhớ GPU | dùng `optim="paged_adamw_8bit"` |

## Abbreviations
type: glossary
from: phases/11-llm-engineering/08-fine-tuning-lora/docs/en.md, phases/10-llms-from-scratch/06-instruction-tuning-sft/docs/en.md

- **LoRA**: Thích nghi hạng thấp. Đóng băng W, huấn luyện A và B.
- **QLoRA**: LoRA lượng tử hóa. Mô hình nền NF4 4 bit, các adapter fp16.
- **NF4**: Normal Float 4. 16 mức tại các phân vị chuẩn.
- **PEFT**: Thư viện Hugging Face cho LoRA, QLoRA, DoRA và IA3.
- **TRL**: Các trình huấn luyện Hugging Face cho SFT, DPO, GRPO, PPO và ORPO.
- **SFT**: Fine-tuning có giám sát trên các cặp chỉ dẫn và phản hồi.
- **ChatML**: định dạng vai trò với các token `<|im_start|>` và `<|im_end|>`.
- **Lượng tử hóa kép**: lượng tử hóa các thang theo block về fp8.

## Questions
type: qa
from: phases/11-llm-engineering/08-fine-tuning-lora/docs/en.md, phases/19-capstone-projects/39-instruction-tuning-sft/docs/en.md, phases/11-llm-engineering/08-fine-tuning-lora/outputs/skill-fine-tuning-guide.md

- **Tại sao B bằng không khi khởi tạo?** BA bắt đầu bằng không. Huấn luyện bắt đầu từ hành vi ban đầu.
- **Alpha làm gì?** Nó đổi tỷ lệ cập nhật theo alpha / r, tách khỏi tốc độ học cơ sở.
- **Gộp hay giữ riêng?** Giữ riêng để phục vụ nhiều tác vụ. Gộp cho một mô hình.
- **Tại sao mask chỉ dẫn?** Không được mask, mô hình học dự đoán chỉ dẫn và tín hiệu phản hồi nhỏ đi.
- **Khi nào không fine-tuning?** Khi một prompt hoạt động, khi bạn cần các sự thật (dùng RAG) hoặc dưới 500 ví dụ.

## Tips
type: tips
from: phases/11-llm-engineering/08-fine-tuning-lora/docs/en.md, phases/11-llm-engineering/08-fine-tuning-lora/outputs/skill-fine-tuning-guide.md, phases/19-capstone-projects/38-classifier-finetuning/docs/en.md, phases/10-llms-from-scratch/06-instruction-tuning-sft/docs/en.md

- Thử prompt engineering trước, rồi RAG, rồi fine-tuning.
- Đánh giá mỗi 100 bước trên một tập giữ riêng. Giữ checkpoint tốt nhất.
- So sánh mô hình nền cộng prompt với mô hình nền cộng LoRA trên 200+ ví dụ giữ riêng.
- Trên 800 ví dụ, chỉ huấn luyện head với một phần thân được đóng băng.
- Theo dõi loss văn bản thô. Tăng trên 10-15% nghĩa là SFT quá mạnh.

## Choose a method
type: command-table
from: phases/11-llm-engineering/08-fine-tuning-lora/outputs/prompt-lora-advisor.md, phases/11-llm-engineering/08-fine-tuning-lora/docs/en.md

| Lựa chọn | Dùng khi |
|---|---|
| Fine-tuning đầy đủ, khoảng 56GB cho 7B | VRAM >= 2x kích thước mô hình ở fp16 |
| LoRA trên mô hình nền fp16, khoảng 18GB | VRAM >= kích thước mô hình ở fp16 |
| QLoRA trên mô hình nền 4 bit, khoảng 6GB | VRAM >= kích thước mô hình / 4 |
| `r=16` | các tác vụ đa miền, làm theo chỉ dẫn, trò chuyện |
| `r=32` | sinh mã, suy luận phức tạp, toán |
