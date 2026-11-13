# Evidence: cheatsheets/notebooks-data-profiling.md

Abbreviations: P0 = phases/00-setup-and-tooling. J = P0/05-jupyter-notebooks/docs/en.md, NH = P0/05-jupyter-notebooks/outputs/prompt-notebook-helper.md, D9 = P0/09-data-management/docs/en.md, DU = P0/09-data-management/code/data_utils.py, D12 = P0/12-debugging-and-profiling/docs/en.md, PD = P0/12-debugging-and-profiling/outputs/prompt-debug-ai-code.md.

## Notebook shortcuts (command-table, 8)
- pip install jupyterlab, jupyter lab: J:57, 64-65
- Escape chế độ lệnh, Enter chế độ chỉnh sửa: J:70
- Shift+Enter chạy ô, chuyển đến ô tiếp theo: J:76
- A / B chèn bên trên / bên dưới: J:77-78
- DD xóa ô: J:79
- M / Y chuyển thành markdown / mã: J:80-81
- Shift+Tab chữ ký hàm: J:90
- Ctrl+Shift+H tất cả phím tắt: J:83

## Magic commands (command-table, 7)
- %timeit chạy nhiều lần và lấy trung bình, các microbenchmark: J:116, 128
- %%time chạy một lần, các lần chạy huấn luyện: J:122, 128
- %matplotlib inline: J:133, 136
- !pip install scikit-learn, ! chạy bất kỳ lệnh shell nào: J:141, 144
- %env CUDA_VISIBLE_DEVICES: J:149
- %who liệt kê các biến: NH:24
- !which python: NH:31

## Notebook troubleshooting (troubleshooting, 8)
- Thực thi không đúng thứ tự, Kernel > Restart & Run All: J:225, NH:29
- Trạng thái ẩn, khởi động lại kernel thường xuyên: J:227
- Rò rỉ bộ nhớ, del variable_name và gc.collect(): J:229, NH:24
- Kernel chết âm thầm, kiểm tra terminal: NH:15
- print(df) cho văn bản, df cho bảng phong phú: NH:19
- Các lỗi import sau pip install, !pip install package: NH:31
- Ô chạy mãi, input(), Kernel > Interrupt hoặc I hai lần: NH:30
- Colab 90 phút không hoạt động, drive.mount('/content/drive'): J:199-200, NH:34-36

## Data pipeline (architecture, 6 nodes, 5 edges)
- Nút Hugging Face Hub: D9:24
- Nút thư viện datasets, tải hoặc stream: D9:25-26
- Cache cục bộ ~/.cache/huggingface/: D9:27
- Chuyển đổi định dạng CSV, JSON, Parquet, Arrow: D9:28
- Các phần chia dữ liệu huấn luyện / xác thực / kiểm thử: D9:29
- Pipeline huấn luyện của bạn: D9:30
- Cache sau lần tải xuống đầu tiên: D9:57

## Load, stream, convert, split (annotated-code, 8 lines)
- load_dataset("stanfordnlp/imdb", split="train"), được cache: D9:57, 79
- streaming=True wikipedia: D9:64
- to_parquet, to_csv, to_json: D9:81-83
- train_test_split(test_size=0.2, seed=42) rồi test_size=0.125: D9:110-111
- train_ds, val_ds, test_ds: D9:113-115
- make_splits(ds, train_ratio=0.8, val_ratio=0.1, seed=42): DU:80, 173
- snapshot_download("sentence-transformers/all-MiniLM-L6-v2"): D9:135

## File formats (defaults, 6)
- CSV Lớn, Chậm, con người đọc được: D9:90
- JSON Lớn, Chậm, API, dữ liệu lồng nhau: D9:91
- Parquet Nhỏ, Nhanh, định dạng lưu trữ tốt nhất: D9:92, 95
- Arrow Nhỏ, Nhanh nhất, trong bộ nhớ, datasets sử dụng nó: D9:93
- 80% huấn luyện, 10% xác thực, 10% kiểm thử: D9:101-103
- ~/.cache/huggingface/datasets/ và ~/.cache/huggingface/hub/: D9:57, 139

## Keep big files out of git (task-table, 7)
- Các mẫu .gitignore *.safetensors, *.pt, data/*.parquet, models/: D9:147-155
- git lfs track "*.safetensors": D9:162
- git add .gitattributes: D9:163
- dvc init: D9:172
- dvc add data/training_set.parquet: D9:173
- git add data/training_set.parquet.dvc data/.gitignore: D9:174
- dvc remote add -d myremote s3://my-bucket/dvc-store, dvc push: D9:206-207

## Debug and profile tools (task-table, 8)
- breakpoint có điều kiện tại loss.item() > 100 hoặc isnan: D12:67-68
- p outputs.shape, p loss.item(), c, q: D12:76-80
- python -m cProfile -s cumtime train.py: D12:144
- @profile và kernprof -l -v train.py: D12:154, 161
- python -m memory_profiler your_script.py: D12:199
- tracemalloc.take_snapshot(), statistics("lineno"): D12:177-178
- torch.cuda.memory_allocated(), memory_reserved(): D12:209-210
- SummaryWriter("runs/experiment_1"), tensorboard --logdir=runs: D12:315, 335

## Debug workflow (flow, 5 steps)
1. check_shapes với một batch mẫu: D12:375
2. debug_print cho 10 bước đầu tiên: D12:376
3. ghi log loss, learning rate, các norm gradient, TensorBoard: D12:377
4. breakpoint() tại điểm thất bại: D12:378
5. đo thời gian tải dữ liệu so với truyền xuôi so với truyền ngược, bộ nhớ gần OOM: D12:379

## Silent AI bugs (troubleshooting, 8)
- NaN sau vài bước, giảm 10x, clipping: PD:58
- NaN ngay lập tức, torch.log(x + 1e-8): PD:59
- Loss kẹt tại ln(num_classes), .detach() vô tình: PD:61
- Độ chính xác kiểm thử 99%, rò rỉ dữ liệu, check_data_leakage: PD:65, D12:276-279
- OOM, giảm kích thước batch, torch.cuda.empty_cache(): D12:215-216, PD:66
- OOM trong truyền ngược, optimizer.zero_grad(): PD:67
- Huấn luyện chậm, mức sử dụng GPU thấp, num_workers=4, pin_memory=True: PD:69
- Thiết bị sai, check_devices(model, *tensors): D12:293-296

## Read the curves (qa, 5)
- Loss không giảm: D12:340
- Loss dao động mạnh: D12:341
- Huấn luyện giảm, xác thực tăng, overfitting: D12:343
- Các histogram trọng số sụp đổ, tiêu biến gradient: D12:344
- Các histogram gradient bùng nổ, clipping: D12:345

## Tips (tips, 5)
- Khám phá trong notebook, đưa vào sử dụng trong script: J:215
- %timeit so với %%time: J:128
- Luôn đặt một seed: D9:120
- Streaming cho các tập dữ liệu quá lớn so với đĩa: D9:61
- Tải dữ liệu 60% thời gian, num_workers > 0: D12:137
