---
id: gpt-from-scratch-training
title: Train and Load a GPT from Scratch
code: TL
subtitle: Xây dựng GPT 124M, huấn luyện nó với AdamW và warmup cosine, nạp các trọng số GPT-2, kiểm soát pipeline bằng cổng.
hue: 28
sources: phases/19-capstone-projects/35-gpt-model-assembly, phases/19-capstone-projects/36-training-loop-eval, phases/19-capstone-projects/37-loading-pretrained-weights, phases/19-capstone-projects/44-cosine-lr-warmup, phases/10-llms-from-scratch/13-building-complete-llm-pipeline
source_hash: 06e61dd1d80fe8c1
---

## Run the lessons
type: command-table
from: phases/19-capstone-projects/35-gpt-model-assembly/docs/en.md, phases/19-capstone-projects/36-training-loop-eval/docs/en.md, phases/19-capstone-projects/37-loading-pretrained-weights/docs/en.md, phases/19-capstone-projects/44-cosine-lr-warmup/docs/en.md, phases/10-llms-from-scratch/13-building-complete-llm-pipeline/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `python3 code/main.py` (35) | Đếm 124M tham số, sinh bằng một cấu hình nhỏ |
| `python3 code/main.py` (36) | Huấn luyện một mô hình nhỏ, ghi `outputs/losses.jsonl` |
| `python3 code/main.py` (37) | Ghi `outputs/gpt2-stub.safetensors`, nạp nó |
| `python3 code/main.py` (44) | 20 bước, lr và chuẩn gradient mỗi bước, biểu đồ văn bản |
| `python code/main.py plan` | Xác thực manifest, ước tính chi phí, in DAG |
| `python code/main.py run` | Thực thi các giai đoạn, ghi `manifest.out.yaml` |
| `python code/main.py gate` | Áp dụng các cổng đánh giá. In `SHIP` hoặc `HOLD` |
| `build_param_groups(model, weight_decay)` | Các nhóm AdamW, phân chia decay |

## GPTConfig defaults (124M)
type: defaults
from: phases/19-capstone-projects/35-gpt-model-assembly/code/main.py, phases/19-capstone-projects/35-gpt-model-assembly/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `vocab_size` | 50257 | Các hàng của bảng token |
| `context_length` | 1024 | Các hàng của bảng vị trí |
| `d_model` | 768 | Độ rộng embedding |
| `num_heads` | 12 | `d_model` phải chia hết cho nó |
| `num_layers` | 12 | Mười hai module `TransformerBlock` |
| `mlp_expansion` | 4 | Tầng ẩn MLP gấp 4 lần `d_model` |
| `dropout` | 0.1 | Bản minh họa nhỏ đặt 0.0 |
| `weight_tying` | True | `lm_head` dùng chung `tok_embed` |

## GPTModel forward
type: architecture
from: phases/19-capstone-projects/35-gpt-model-assembly/code/main.py, phases/19-capstone-projects/35-gpt-model-assembly/docs/en.md

```arch
node | ids | 1,1 | Token ids | shape B, T | client
node | tok | 2,1 | tok_embed | 50257, 768 | store
node | pos | 2,2 | pos_embed | 1024, 768 learned | store
node | add | 3,1 | Add | embed_dropout | process
node | blk | 4,1 | 12 blocks | pre-LN TransformerBlock | model
node | ln | 4,2 | final_ln | LayerNorm | process
node | head | 3,2 | lm_head | logits B, T, 50257 | model
edge | ids | tok | ids
edge | ids | pos | 0 to T-1
edge | tok | add |
edge | pos | add |
edge | add | blk |
edge | blk | ln |
edge | ln | head |
edge | head | tok | tied weight
```

## Build, count and sample
type: annotated-code
lang: python
from: phases/19-capstone-projects/35-gpt-model-assembly/code/main.py

```python
ref_model = GPTModel(GPTConfig())  # 124M reference
count_parameters(ref_model)  # unique params, tied once
GPTModel(GPTConfig(weight_tying=False))  # adds vocab_size * d_model
self.lm_head.weight = self.tok_embed.weight  # share, never copy
generate(tiny_model, prompt, max_new_tokens=12,
         temperature=0.8, top_k=20, seed=42)  # temperature must be positive
top_k_filter(logits, top_k)  # others to -inf
window = tokens[:, -model.cfg.context_length:]  # sliding window
```

## One training step
type: flow
from: phases/19-capstone-projects/36-training-loop-eval/code/main.py, phases/19-capstone-projects/36-training-loop-eval/docs/en.md

1. **make_batches**: mục tiêu là đầu vào dịch một vị trí.
2. **Lịch trình**: `cosine_with_warmup` đặt `group["lr"]` trong mỗi nhóm tham số.
3. **calc_loss_batch**: lan truyền xuôi, làm phẳng thành `(batch * seq, vocab)`, cross entropy.
4. **Lan truyền ngược**: `loss.backward()`, rồi `clip_grad_norm_` tại `max_norm=1.0`.
5. **AdamW**: `optimizer.step()` với `betas=(0.9, 0.95)`.
6. **Ghi nhật ký**: nối thêm `{"step", "train_loss", "lr"}` vào `losses.jsonl`.
7. **Thăm dò**: mỗi `eval_every` bước chạy `evaluate_model` và `generate_and_print_sample`.

## Training loop core
type: annotated-code
lang: python
from: phases/19-capstone-projects/36-training-loop-eval/code/main.py

```python
optimizer = torch.optim.AdamW(
    build_param_groups(model, cfg.weight_decay),  # decay split
    lr=cfg.max_lr, betas=(0.9, 0.95))
for step in range(cfg.num_steps):
    lr = cosine_with_warmup(step, cfg.warmup_steps, cfg.num_steps, cfg.max_lr, cfg.min_lr)
    for group in optimizer.param_groups:
        group["lr"] = lr
    inputs, targets = next(train_loader)
    optimizer.zero_grad(set_to_none=True)
    loss = calc_loss_batch(model, inputs, targets)  # flat cross entropy
    loss.backward()
    torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=cfg.grad_clip)
    optimizer.step()
```

## Schedule and size numbers
type: concepts
from: phases/19-capstone-projects/44-cosine-lr-warmup/docs/en.md, phases/19-capstone-projects/35-gpt-model-assembly/docs/en.md, phases/10-llms-from-scratch/13-building-complete-llm-pipeline/docs/en.md

- **Warmup**: `lr_max * step / warmup_steps` đến `warmup_steps`.
- **Cosine**: `lr_min + 0.5 * (lr_max - lr_min) * (1 + cos(pi * progress))`.
- **Ngưỡng sàn**: qua `total_steps` tốc độ giữ ở `lr_min`.
- **Kích thước warmup**: một tỷ phần của tổng số bước. Thông thường từ 1 đến 3 phần trăm.
- **Kích thước ngưỡng sàn**: `lr_min` ở 10 phần trăm của `lr_max` giữ bộ tối ưu hóa tiếp tục học.
- **Chia sẻ trọng số**: tiết kiệm 50257 nhân 768 = 38 triệu tham số.
- **Khởi tạo residual**: đổi tỷ lệ các phép chiếu đầu ra theo `1 / sqrt(2 * num_layers)`.
- **FLOP tiền huấn luyện**: 6 x tham số x token.

## GPT-2 names to local names
type: comparison
span: 2
from: phases/19-capstone-projects/37-loading-pretrained-weights/docs/en.md, phases/19-capstone-projects/37-loading-pretrained-weights/code/main.py

| Yếu tố | Tệp GPT-2 | Mô hình cục bộ |
|---|---|---|
| Embedding token | `wte.weight` | `tok_embed.weight` |
| Embedding vị trí | `wpe.weight` | `pos_embed.weight` |
| Thang LayerNorm 1 | `h.N.ln_1.weight` | `blocks.N.ln1.scale` |
| QKV hợp nhất, chuyển vị | `h.N.attn.c_attn.weight` | `blocks.N.attn.qkv.weight` |
| Đầu ra attention, chuyển vị | `h.N.attn.c_proj.weight` | `blocks.N.attn.out_proj.weight` |
| MLP fc1, chuyển vị | `h.N.mlp.c_fc.weight` | `blocks.N.mlp.fc1.weight` |
| MLP fc2, chuyển vị | `h.N.mlp.c_proj.weight` | `blocks.N.mlp.fc2.weight` |
| LayerNorm cuối | `ln_f.weight`, `ln_f.bias` | `final_ln.scale`, `final_ln.shift` |

## Load safetensors weights
type: annotated-code
lang: python
from: phases/19-capstone-projects/37-loading-pretrained-weights/code/main.py

```python
make_stub_safetensors(STUB_PATH, cfg, seed=42)  # offline fixture
model = GPTModel(cfg)
report = load_safetensors(model, STUB_PATH, verbose=False)
report.summary()  # loaded= missing= unexpected= shape_mismatch=
report.ok()  # no missing, no shape_mismatch
model.lm_head.weight.data_ptr() == model.tok_embed.weight.data_ptr()  # tied
```

## Troubleshooting
type: troubleshooting
from: phases/19-capstone-projects/36-training-loop-eval/docs/en.md, phases/19-capstone-projects/37-loading-pretrained-weights/docs/en.md, phases/19-capstone-projects/44-cosine-lr-warmup/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Loss gần không, mô hình không học gì | Không dịch một vị trí | Mục tiêu ở các vị trí 1..T |
| Thang LayerNorm về không | Weight decay trên thang | Thang và bias trong nhóm không decay |
| Một batch xấu xóa sạch nhiều giờ | Gradient rất lớn | `clip_grad_norm_` trước `step` |
| Cùng các mẫu trước và sau khi nạp | Ánh xạ tên bỏ sót mọi tensor | Đọc `LoadReport` |
| `shape_mismatch` trong báo cáo | Các chiều khác với cấu hình | Loader không gán gì. Sửa cấu hình |
| LR lệch một ở cuối lượt chạy | Lịch trình ba phần ghép lại | Một hàm trên `step`, kiểm thử các biên |

## Pipeline eval gates
type: defaults
from: phases/10-llms-from-scratch/13-building-complete-llm-pipeline/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `mmlu` | 65.0 | Phải ít nhất bằng mức này |
| `humaneval` | 40.0 | Phải ít nhất bằng mức này |
| `truthfulqa` | 50.0 | Phải ít nhất bằng mức này |
| `safety_refusal_rate` | 0.05 | Phải nhiều nhất bằng mức này |
| `kl_from_reference` | 25.0 | Phải nhiều nhất bằng mức này |
| `cost_total_usd` | 50000.0 | Phải nhiều nhất bằng mức này |
| `budget_usd` | 50000.0 | Lượt chạy dừng khi vượt ngân sách |
| `seed` | 42 | Trường manifest |

## Q&A
type: qa
from: phases/19-capstone-projects/37-loading-pretrained-weights/docs/en.md, phases/19-capstone-projects/36-training-loop-eval/docs/en.md, phases/19-capstone-projects/44-cosine-lr-warmup/docs/en.md

- **Tại sao chuyển vị khi nạp?** `c_attn`, `c_proj` và `c_fc` dùng bố cục conv1d. `nn.Linear` muốn bản chuyển vị.
- **Tại sao in một mẫu trong huấn luyện?** Loss là một số vô hướng. Một mẫu cho thấy một mô hình bị kẹt trên một token.
- **Tại sao cắt các batch đánh giá một lần?** Các batch giống hệt nhau làm loss đánh giá so sánh được giữa các lượt chạy.
- **Lịch trình đọc bước của nó ở đâu?** Từ `global_step` trong checkpoint, không phải một bộ đếm cục bộ.
