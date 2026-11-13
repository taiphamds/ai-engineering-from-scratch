---
id: pretraining-data
title: Pre-Training Data Pipelines
code: PP
subtitle: Làm sạch, khử trùng lặp, tải xuống, tokenize, chia shard và tạo cửa sổ một corpus pretraining. Python từ các bài học.
hue: 28
sources: phases/10-llms-from-scratch/03-data-pipelines, phases/19-capstone-projects/31-tokenized-dataset-sliding-window, phases/19-capstone-projects/42-large-corpus-downloader, phases/19-capstone-projects/43-hdf5-tokenized-corpus
source_hash: 4e29cc278516394f
---

## Tasks
type: task-table
from: phases/10-llms-from-scratch/03-data-pipelines/code/main.py, phases/19-capstone-projects/31-tokenized-dataset-sliding-window/code/main.py, phases/19-capstone-projects/42-large-corpus-downloader/code, phases/19-capstone-projects/43-hdf5-tokenized-corpus/code

| Tác vụ | Mã |
|---|---|
| Chạy một bản demo bài học | `python3 code/main.py` |
| Chạy các kiểm thử | `python3 -m unittest discover code/tests -v` |
| Loại bỏ các bản gần trùng lặp | `deduplicate(filtered_docs, threshold=0.8)` |
| Đóng gói các id thành các chuỗi | `pack_sequences(token_ids, seq_length, pad_id=0)` |
| Tải xuống một shard | `process_shard(plan, downloader, dedup, manifest)` |
| Ghi các shard HDF5 | `pipeline.write_corpus(shards)` |
| Kiểm tra các hash shard | `validate_corpus(entries)` |
| Đọc một khoảng token | `store.get_slice(start, stop)` |

## Corpus to batch
type: architecture
from: phases/19-capstone-projects/42-large-corpus-downloader/docs/en.md, phases/19-capstone-projects/43-hdf5-tokenized-corpus/docs/en.md

```arch
node | url | 1,1 | Shard URLs | ShardPlanner | client
node | dl | 2,1 | StreamingDownloader | Range resume | process
node | zst | 3,1 | ZstdDocIterator | one doc per line | process
node | dedup | 4,1 | Dedup | MinHasher + LSHIndex | process
node | man | 4,2 | manifest.json | shard sha256 | store
node | h5 | 3,2 | HDF5ShardWriter | one .h5 per shard | store
node | store | 2,2 | MmapTokenStore | swmr reads | store
node | win | 1,2 | SlidingWindowDataloader | input, target | gpu
edge | url | dl | GET
edge | dl | zst | bytes
edge | zst | dedup | docs
edge | dedup | man | verdicts
edge | man | h5 | JSONL shards
edge | h5 | store | shards.json
edge | store | win | get_slice
```

## Clean and filter
type: annotated-code
lang: python
from: phases/10-llms-from-scratch/03-data-pipelines/code/main.py, phases/10-llms-from-scratch/03-data-pipelines/docs/en.md

```python
def clean_text(text):
    text = re.sub(r"<[^>]+>", "", text)  # strip HTML tags
    text = re.sub(r"http\S+", "", text)  # drop URLs
    text = re.sub(r"[^\x20-\x7E\n]", "", text)  # printable ASCII only
    text = re.sub(r"\n{3,}", "\n\n", text)  # collapse blank lines
    text = re.sub(r" {2,}", " ", text)  # collapse spaces
    return text.strip()

def quality_filter(text, min_words=50, max_ratio_caps=0.3, max_ratio_special=0.1):
    ...  # False for stubs, ALL CAPS spam, symbol noise
```

## Cleaning stages
type: flow
from: phases/10-llms-from-scratch/03-data-pipelines/docs/en.md

1. **Loại bỏ HTML**: chỉ giữ văn bản nhìn thấy được.
2. **Phát hiện ngôn ngữ**: fastText lid.176.bin. Dưới độ tin cậy 0.8 không phải tiếng Anh sạch.
3. **Bộ lọc chất lượng**: perplexity cao đối chiếu với một mô hình Wikipedia nghĩa là spam.
4. **Khử trùng lặp**: MinHash cộng LSH. Loại bỏ một bản sao trên Jaccard 0.8.
5. **Loại bỏ PII**: regex cho PII có cấu trúc, các mô hình NER cho các tên.
6. **Tokenize và đóng gói**: nối thêm `tokenizer.eos_id` sau mỗi tài liệu.

## Sliding window dataset
type: annotated-code
lang: python
from: phases/19-capstone-projects/31-tokenized-dataset-sliding-window/code/main.py

```python
ds = SlidingWindowDataset(ids, context_length=16, stride=8)  # stride None means context_length
SlidingWindowDataset.count_windows(num_ids, context_length, stride)  # 1 + usable // stride
x, y = ds[0]  # window[:-1], window[1:]
loader = make_dataloader(ds, batch_size=4, base_seed=7, epoch=0)
generator.manual_seed(base_seed + epoch)  # same seed, same order
```

## Resume a download
type: flow
from: phases/19-capstone-projects/42-large-corpus-downloader/code/main.py, phases/19-capstone-projects/42-large-corpus-downloader/docs/en.md

1. **StreamingDownloader**: đọc `<shard_id>.partial.json` cạnh `<shard_id>.zst`.
2. **_verify_partial**: kích thước file phải bằng `verified_bytes`. Sha256 phải bằng `sha256_prefix_hex`.
3. **Không khớp**: xóa shard và checkpoint. Khởi động lại từ byte không.
4. **Khớp**: gửi `Range` là `bytes={resume_from}-` và mở shard trong chế độ `ab`.
5. **Kiểm tra phản hồi**: trạng thái phải là 206 với một `Content-Range` khớp. Nếu không thực hiện một GET đầy đủ.
6. **Mỗi chunk**: `_write_checkpoint` với `os.replace`, rồi `out.write(buf)`.

## Dedup and filter defaults
type: defaults
from: phases/10-llms-from-scratch/03-data-pipelines/code/main.py, phases/19-capstone-projects/42-large-corpus-downloader/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `min_words` | 50 | Các trang sơ khai thất bại |
| `max_ratio_caps` | 0.3 | Spam TOÀN CHỮ HOA thất bại |
| `max_ratio_special` | 0.1 | Nhiễu ký hiệu thất bại |
| `threshold` | 0.8 | Jaccard để loại bỏ một bản sao |
| `num_hashes` | 128 | Độ dài chữ ký |
| `bands` | 16 | Bài học 03. Bài học 42 sử dụng `DEFAULT_BANDS = 32` |
| `DEFAULT_SHINGLE_WIDTH` | 5 | Demo sử dụng `shingle_width=3` |
| `CHUNK_BYTES` | `1 << 16` | Kích thước đọc tải xuống |

## Storage defaults
type: defaults
from: phases/19-capstone-projects/43-hdf5-tokenized-corpus/code/main.py, phases/19-capstone-projects/43-hdf5-tokenized-corpus/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `DEFAULT_CHUNK_SIZE` | 8192 | Demo sử dụng `chunk_size=512` |
| `DEFAULT_WINDOW_SIZE` | 64 | Đọc `window_size + 1` token |
| `BOUNDARY_TOKEN_ID` | 0 | Dấu phân cách giữa các tài liệu |
| `TOKEN_DTYPE` | `np.uint16` | Các id byte dịch đi một |
| `maxshape` | `(None,)` | Tập dữ liệu có thể đổi kích thước |
| `libver` | `"latest"` | Bắt buộc trên bộ ghi cho SWMR |

## Numbers and formulas
type: concepts
from: phases/10-llms-from-scratch/03-data-pipelines/docs/en.md, phases/19-capstone-projects/31-tokenized-dataset-sliding-window/docs/en.md, phases/19-capstone-projects/42-large-corpus-downloader/docs/en.md, phases/19-capstone-projects/42-large-corpus-downloader/code/main.py

- **Số cửa sổ**: `max(0, 1 + (N - (T + 1)) // S)` cho N id, ngữ cảnh T, stride S.
- **Stride**: `T // 2` tăng gấp đôi tập dữ liệu. `1` tăng nó theo hệ số `T`.
- **Va chạm LSH**: `1 - (1 - s^r)^b` với `k = b * r`.
- **Ngưỡng LSH**: gần `(1/b)^(1/r)`. Với b=32, r=4 nó gần s = 0.42.
- **Nén**: tiếng Anh khoảng 3-4 ký tự mỗi token.
- **Mức sử dụng chuỗi**: dưới 90% nghĩa là đóng gói lãng phí tính toán.
- **Tỷ lệ khử trùng lặp**: nhóm Llama đã loại bỏ xấp xỉ 38% dữ liệu web.
- **Chinchilla**: tăng quy mô tham số và token xấp xỉ bằng nhau.

## Troubleshooting
type: troubleshooting
from: phases/19-capstone-projects/42-large-corpus-downloader/docs/en.md, phases/19-capstone-projects/42-large-corpus-downloader/code/main.py, phases/19-capstone-projects/43-hdf5-tokenized-corpus/docs/en.md, phases/19-capstone-projects/31-tokenized-dataset-sliding-window/docs/en.md, phases/10-llms-from-scratch/03-data-pipelines/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Shard được tiếp tục chứa rác | Offset và file khác nhau | Kiểm tra tiền tố sha256 trước |
| Máy chủ bỏ qua `Range` | Trạng thái không phải 206 | Đóng nó và thực hiện một GET đầy đủ |
| Hậu tố trùng lặp sau mất điện | Các byte được ghi trước checkpoint | Checkpoint trước, rồi ghi |
| Mô hình học dự đoán giá trị không | Bộ đọc đọc padding bằng không | Cắt tại `token_count` |
| "file is locked" | Không có `libver="latest"` hoặc SWMR muộn | Tạo các tập dữ liệu, rồi đặt `swmr_mode` |
| Thông lượng giảm một nửa | Chunk không khớp cửa sổ | Chia chunk theo bội của `window_size` |
| Các lần chạy phân kỳ không có lý do | Không có seed xáo trộn | Truyền `base_seed` mỗi epoch |
| `ValueError` từ `LSHIndex` | `bands` không phải ước của `num_hashes` | Chọn các band là ước của 128 |

## Q&A
type: qa
from: phases/10-llms-from-scratch/03-data-pipelines/docs/en.md, phases/19-capstone-projects/31-tokenized-dataset-sliding-window/docs/en.md, phases/19-capstone-projects/42-large-corpus-downloader/docs/en.md, phases/19-capstone-projects/43-hdf5-tokenized-corpus/docs/en.md

- **Tại sao đóng gói thay vì pad?** Padding lãng phí tính toán trên các token không dạy gì.
- **Tại sao một mask chéo khối?** Các token Tài liệu A không được attend đến các token Tài liệu B.
- **Bộ cắt lát làm gì với một đuôi ngắn?** Nó loại bỏ cửa sổ cuối.
- **Tại sao khử trùng lặp trước tokenization?** Tokenization đắt. Đừng trả cho nó hai lần.
- **Tại sao đánh dấu tombstone các bản trùng lặp?** Manifest giữ liên kết đến bản được giữ.
- **Tại sao một HDF5 mỗi shard nguồn?** Một sự cố làm mất tối đa một shard.

## Tips
type: tips
from: phases/19-capstone-projects/42-large-corpus-downloader/docs/en.md, phases/19-capstone-projects/43-hdf5-tokenized-corpus/docs/en.md, phases/19-capstone-projects/31-tokenized-dataset-sliding-window/docs/en.md

- Các trainer đọc `shards.json`, không phải danh sách thư mục.
- Xác minh sha256 manifest trong `manifest.lock` trước khi bạn tin các hàng shard.
- Gọi `dataset.flush()` sau mỗi lần đổi kích thước trong chế độ SWMR.
- Đệm các token đến kích thước chunk, rồi đổi kích thước. Không bao giờ ghi từng tài liệu một.
- Hầu hết các lần chạy sử dụng một stride bằng độ dài ngữ cảnh.
