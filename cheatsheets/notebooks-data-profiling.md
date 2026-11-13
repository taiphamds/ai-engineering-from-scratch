---
id: notebooks-data-profiling
title: Notebooks, Data Files and Profiling
code: ND
subtitle: Chạy notebook an toàn, tải và chia các tập dữ liệu, giữ các file lớn ngoài git, profile thời gian và bộ nhớ, phát hiện các lỗi AI âm thầm.
hue: 285
sources: phases/00-setup-and-tooling/05-jupyter-notebooks, phases/00-setup-and-tooling/09-data-management, phases/00-setup-and-tooling/12-debugging-and-profiling
source_hash: 51d70b9241509845
---

## Notebook shortcuts
type: command-table
from: phases/00-setup-and-tooling/05-jupyter-notebooks/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `pip install jupyterlab` rồi `jupyter lab` | Khởi động JupyterLab |
| `Escape` / `Enter` | Chế độ lệnh / chế độ chỉnh sửa |
| `Shift+Enter` | Chạy ô, chuyển đến ô tiếp theo |
| `A` / `B` | Chèn ô bên trên / bên dưới |
| `DD` | Xóa ô |
| `M` / `Y` | Chuyển thành markdown / mã |
| `Shift+Tab` | Hiển thị chữ ký hàm |
| `Ctrl+Shift+H` | Hiển thị tất cả phím tắt |

## Magic commands
type: command-table
from: phases/00-setup-and-tooling/05-jupyter-notebooks/docs/en.md, phases/00-setup-and-tooling/05-jupyter-notebooks/outputs/prompt-notebook-helper.md

| Lệnh | Chức năng |
|---|---|
| `%timeit np.random.randn(10000)` | Chạy nhiều lần và lấy trung bình. Các microbenchmark |
| `%%time` | Chạy ô một lần. Các lần chạy huấn luyện |
| `%matplotlib inline` | Các biểu đồ được render trong notebook |
| `!pip install scikit-learn` | `!` chạy bất kỳ lệnh shell nào |
| `%env CUDA_VISIBLE_DEVICES` | Kiểm tra một biến môi trường |
| `%who` | Liệt kê tất cả các biến trong bộ nhớ |
| `!which python` | Kiểm tra môi trường kernel |

## Notebook troubleshooting
type: troubleshooting
from: phases/00-setup-and-tooling/05-jupyter-notebooks/docs/en.md, phases/00-setup-and-tooling/05-jupyter-notebooks/outputs/prompt-notebook-helper.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Hoạt động với tôi, hỏng với người khác | Các ô chạy không đúng thứ tự | Kernel > Restart & Run All trước khi chia sẻ |
| Notebook sạch cần một ô đã xóa | Trạng thái ẩn trong kernel | Khởi động lại kernel thường xuyên |
| RAM tiếp tục tăng | Các biến tồn tại qua các ô | `del variable_name` và `gc.collect()` |
| Kernel chết âm thầm | UI che lỗi | Đọc terminal chạy Jupyter |
| `print(df)` hiển thị văn bản | Không phải biểu thức cuối cùng | Kết thúc ô bằng `df` |
| Lỗi import sau pip install | Package trong Python khác | `!pip install package` trong notebook |
| Ô chạy mãi | Chờ `input()` hoặc một vòng lặp | Kernel > Interrupt, hoặc `I` hai lần |
| Các file Colab biến mất | Phiên miễn phí kết thúc sau 90 phút không hoạt động | `drive.mount('/content/drive')` |

## Data pipeline
type: architecture
from: phases/00-setup-and-tooling/09-data-management/docs/en.md

```arch
node | hub | 1,1 | Hugging Face Hub | datasets and models | store
node | lib | 2,1 | datasets library | load or stream | process
node | cache | 3,1 | Local Cache | ~/.cache/huggingface/ | store
node | fmt | 2,2 | Format Conversion | CSV, JSON, Parquet, Arrow | process
node | split | 3,2 | Data Splits | train / val / test | process
node | train | 4,2 | Your Training Pipeline | | model
edge | hub | lib | download
edge | lib | cache | first load
edge | lib | fmt |
edge | fmt | split |
edge | split | train |
```

## Load, stream, convert, split
type: annotated-code
lang: python
from: phases/00-setup-and-tooling/09-data-management/docs/en.md, phases/00-setup-and-tooling/09-data-management/code/data_utils.py

```python
dataset = load_dataset("stanfordnlp/imdb", split="train")   # cached after first load
stream = load_dataset("wikimedia/wikipedia", "20231101.en", split="train", streaming=True)
dataset.to_parquet("imdb_train.parquet")                    # also to_csv, to_json
split = dataset.train_test_split(test_size=0.2, seed=42)
train_val = split["train"].train_test_split(test_size=0.125, seed=42)
train_ds, val_ds, test_ds = train_val["train"], train_val["test"], split["test"]
make_splits(ds, train_ratio=0.8, val_ratio=0.1, seed=42)    # data_utils helper
model_dir = snapshot_download("sentence-transformers/all-MiniLM-L6-v2")
```

## File formats
type: defaults
from: phases/00-setup-and-tooling/09-data-management/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| CSV | Chậm | Lớn. Con người đọc được, bảng tính |
| JSON | Chậm | Lớn. API, dữ liệu lồng nhau |
| Parquet | Nhanh | Nhỏ. Định dạng lưu trữ tốt nhất cho công việc AI |
| Arrow | Nhanh nhất | Nhỏ. Trong bộ nhớ, bên trong `datasets` |
| Phần chia huấn luyện | 80% | Xác thực 10%, kiểm thử 10% |
| Cache tập dữ liệu | `~/.cache/huggingface/datasets/` | Cache mô hình là `~/.cache/huggingface/hub/` |

## Keep big files out of git
type: task-table
from: phases/00-setup-and-tooling/09-data-management/docs/en.md
span: 2

| Tác vụ | Mã |
|---|---|
| Bỏ qua trọng số và dữ liệu | `*.safetensors`, `*.pt`, `data/*.parquet`, `models/` |
| Theo dõi với Git LFS | `git lfs track "*.safetensors"` |
| Commit các quy tắc LFS | `git add .gitattributes` |
| Khởi động DVC | `dvc init` |
| Theo dõi dữ liệu với DVC | `dvc add data/training_set.parquet` |
| Commit con trỏ | `git add data/training_set.parquet.dvc data/.gitignore` |
| Push dữ liệu lên S3 | `dvc remote add -d myremote s3://my-bucket/dvc-store` rồi `dvc push` |

## Debug and profile tools
type: task-table
from: phases/00-setup-and-tooling/12-debugging-and-profiling/docs/en.md
span: 2

| Tác vụ | Mã |
|---|---|
| Chỉ dừng khi loss không tốt | `if loss.item() > 100 or torch.isnan(loss): breakpoint()` |
| Kiểm tra trong pdb | `p outputs.shape`, `p loss.item()`, rồi `c` hoặc `q` |
| Profile các hàm | `python -m cProfile -s cumtime train.py` |
| Profile các dòng | `@profile`, rồi `kernprof -l -v train.py` |
| Bộ nhớ theo dòng | `python -m memory_profiler your_script.py` |
| Các cấp phát hàng đầu | `tracemalloc.take_snapshot().statistics("lineno")` |
| Bộ nhớ GPU | `torch.cuda.memory_allocated()`, `torch.cuda.memory_reserved()` |
| Các đường cong huấn luyện | `SummaryWriter("runs/experiment_1")`, rồi `tensorboard --logdir=runs` |

## Debug workflow
type: flow
from: phases/00-setup-and-tooling/12-debugging-and-profiling/docs/en.md

1. **Trước huấn luyện**: chạy `check_shapes` với một batch mẫu.
2. **10 bước đầu tiên**: `debug_print` loss, các đầu ra và gradient. Không có NaN.
3. **Trong huấn luyện**: ghi log loss, learning rate và các norm gradient vào TensorBoard.
4. **Khi nó hỏng**: đặt `breakpoint()` tại điểm thất bại.
5. **Cho tốc độ**: đo thời gian tải dữ liệu, truyền xuôi và truyền ngược. Profile bộ nhớ gần OOM.

## Silent AI bugs
type: troubleshooting
from: phases/00-setup-and-tooling/12-debugging-and-profiling/docs/en.md, phases/00-setup-and-tooling/12-debugging-and-profiling/outputs/prompt-debug-ai-code.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| NaN sau vài bước | Learning rate quá cao | Giảm 10x. Thêm gradient clipping |
| NaN ngay lập tức | Log của không hoặc số âm | `torch.log(x + 1e-8)` |
| Loss kẹt tại ln(num_classes) | Không có luồng gradient | Loại bỏ `.detach()` vô tình |
| Độ chính xác kiểm thử 99% | Rò rỉ dữ liệu | `check_data_leakage(train_set, test_set)` |
| OOM | Batch quá lớn | Giảm một nửa batch. `torch.cuda.empty_cache()` |
| OOM trong truyền ngược | Các gradient chưa được xóa | `optimizer.zero_grad()` mỗi bước |
| Chậm, mức sử dụng GPU thấp | Nút thắt tải dữ liệu | `num_workers=4` và `pin_memory=True` |
| Tensor trên thiết bị sai | Tensor CPU, mô hình GPU | `check_devices(model, *tensors)` |

## Read the curves
type: qa
from: phases/00-setup-and-tooling/12-debugging-and-profiling/docs/en.md

- **Loss không giảm?** Learning rate quá thấp, hoặc một vấn đề kiến trúc.
- **Loss dao động mạnh?** Learning rate quá cao.
- **Loss huấn luyện giảm, loss xác thực tăng?** Overfitting.
- **Các histogram trọng số sụp về không?** Tiêu biến gradient.
- **Các histogram gradient bùng nổ?** Thêm gradient clipping.

## Tips
type: tips
from: phases/00-setup-and-tooling/05-jupyter-notebooks/docs/en.md, phases/00-setup-and-tooling/09-data-management/docs/en.md, phases/00-setup-and-tooling/12-debugging-and-profiling/docs/en.md

- Khám phá trong notebook, đưa vào sử dụng trong script.
- Sử dụng `%timeit` cho các microbenchmark và `%%time` cho các lần chạy huấn luyện.
- Luôn đặt một seed. Cùng seed cho cùng phần chia.
- Sử dụng streaming khi một tập dữ liệu không vừa trên đĩa.
- Tải dữ liệu thường chiếm 60% thời gian huấn luyện. Đặt `num_workers > 0`.
