# Evidence: cheatsheets/pretraining-data.md

Abbreviations: L03 = phases/10-llms-from-scratch/03-data-pipelines, L31 = phases/19-capstone-projects/31-tokenized-dataset-sliding-window, L42 = phases/19-capstone-projects/42-large-corpus-downloader, L43 = phases/19-capstone-projects/43-hdf5-tokenized-corpus. d = docs/en.md, c = code/main.py, t = code/tests.

## Tasks (task-table, 8)
- python3 code/main.py: L31/c:9, L42/c:10, L43/c:14
- python3 -m unittest discover code/tests -v: L42/t/test_downloader.py:3, L43/t/test_hdf5_corpus.py:3
- deduplicate(filtered_docs, threshold=0.8): L03/c:353
- pack_sequences(token_ids, seq_length, pad_id=0): L03/c:167
- process_shard(plan, downloader, dedup, manifest): L42/c:459-464, 526
- pipeline.write_corpus(shards): L43/c:517
- validate_corpus(entries): L43/c:523
- store.get_slice(start, stop): L43/c:303

## Corpus to batch (architecture, 8 nodes, 7 edges)
- Các URL shard, ShardPlanner: L42/d:29, 70
- StreamingDownloader, tiếp tục Range: L42/d:71
- ZstdDocIterator, một tài liệu mỗi dòng: L42/d:72
- Khử trùng lặp với MinHasher và LSHIndex: L42/d:73-75
- manifest.json với sha256 shard: L42/d:60, 76
- HDF5ShardWriter, một HDF5 mỗi shard nguồn: L43/d:68, 99
- MmapTokenStore, các lần đọc swmr: L43/d:53, 70
- SlidingWindowDataloader, đầu vào và mục tiêu: L43/d:57, 71
- cạnh get_slice: L43/d:70. cạnh shards.json: L43/d:49, 101. cạnh các shard JSONL: L43/d:29, 49

## Clean and filter (annotated-code, 9 lines)
- các dòng regex clean_text: L03/c:8-14, L03/d:197-203
- chữ ký và các giá trị mặc định quality_filter: L03/c:17, L03/d:205
- các trang sơ khai, spam TOÀN CHỮ HOA, nhiễu ký tự đặc biệt: L03/d:218

## Cleaning stages (flow, 6)
1. loại bỏ HTML, văn bản nhìn thấy được: L03/d:83
2. fastText lid.176.bin, độ tin cậy 0.8: L03/d:85
3. bộ lọc perplexity với một mô hình Wikipedia: L03/d:87
4. MinHash cộng LSH, ngưỡng 0.8: L03/d:97, 125
5. Regex PII và NER: L03/d:91
6. tokenizer.eos_id sau mỗi tài liệu: L03/d:301

## Sliding window dataset (annotated-code, 5 lines)
- SlidingWindowDataset(ids, context_length=16, stride=8): L31/c:252-253, 265
- stride None nghĩa là context_length: L31/c:168-169
- count_windows, 1 + usable // stride: L31/c:177-181
- window[:-1], window[1:]: L31/c:194
- make_dataloader(ds, batch_size=4, base_seed=7, epoch=0): L31/c:254-255, 280
- generator.manual_seed(base_seed + epoch): L31/c:207

## Resume a download (flow, 6)
1. các đường dẫn .partial.json và .zst: L42/c:278-279
2. _verify_partial size và sha256_prefix_hex: L42/c:295-310
3. không khớp xóa và khởi động lại từ không: L42/c:332-336, L42/d:50
4. Range bytes={resume_from}- và chế độ ab: L42/c:340, 364
5. trạng thái 206 và Content-Range, nếu không GET đầy đủ: L42/c:349-363
6. _write_checkpoint với os.replace trước out.write(buf): L42/c:290-293, 378-379

## Dedup and filter defaults (defaults, 8)
- min_words 50, các trang sơ khai thất bại: L03/c:17, 19
- max_ratio_caps 0.3, spam TOÀN CHỮ HOA thất bại: L03/c:17, 22
- max_ratio_special 0.1, nhiễu ký hiệu thất bại: L03/c:17, 25
- threshold 0.8, Jaccard để loại bỏ một bản sao: L03/c:61, 90
- num_hashes 128, độ dài chữ ký: L03/c:61, 37
- bands 16: L03/c:61, 50. DEFAULT_BANDS = 32: L42/c:40
- DEFAULT_SHINGLE_WIDTH 5: L42/c:41. shingle_width=3 trong demo: L42/c:521
- CHUNK_BYTES 1 << 16: L42/c:38

## Storage defaults (defaults, 6)
- DEFAULT_CHUNK_SIZE 8192: L43/c:39. chunk_size=512 trong demo: L43/c:515
- DEFAULT_WINDOW_SIZE 64: L43/c:40. đọc window_size + 1: L43/d:57
- BOUNDARY_TOKEN_ID 0: L43/c:41
- TOKEN_DTYPE np.uint16: L43/c:42. byte dịch đi một: L43/c:80, 87
- maxshape (None,): L43/c:133, L43/d:45
- libver "latest" cho SWMR: L43/c:129, L43/d:93

## Numbers and formulas (concepts, 8)
- công thức số cửa sổ: L31/d:90
- stride T // 2 tăng gấp đôi, 1 theo hệ số T: L31/d:53
- 1 - (1 - s^r)^b, k = b * r: L42/d:56
- ngưỡng (1/b)^(1/r), b=32 r=4 gần 0.42: L42/c:170-172
- 3-4 ký tự mỗi token: L03/d:389
- mức sử dụng chuỗi dưới 90%: L03/d:391
- xấp xỉ 38% được nhóm Llama loại bỏ: L03/d:127
- Chinchilla tăng quy mô xấp xỉ bằng nhau: L03/d:173

## Troubleshooting (troubleshooting, 8)
- rác khi tiếp tục, offset và file phân kỳ: L42/d:21. kiểm tra tiền tố sha256: L42/d:50
- Range bị bỏ qua, trạng thái không phải 206, GET đầy đủ: L42/c:349-363
- mất điện đảo thứ tự, checkpoint trước: L42/d:92
- bộ đọc đi vào padding bằng không, cắt tại token_count: L43/d:89
- "file is locked", libver="latest", SWMR sau các thay đổi cấu trúc: L43/d:93, swmr_mode: L43/c:137
- chunk không khớp giảm một nửa thông lượng, bội của window_size: L43/d:87
- các đường cong loss phân kỳ khi không có seed, base seed mỗi epoch: L31/d:78-80
- bands phải là ước của num_hashes ValueError: L42/c:176-177

## Q&A (qa, 6)
- padding lãng phí tính toán: L03/d:133
- mask chéo khối: L03/d:158
- bộ cắt lát loại bỏ đuôi ngắn: L31/d:47
- khử trùng lặp trước tokenization: L42/d:105
- tombstone giữ liên kết đến bản được giữ: L42/d:96
- một HDF5 mỗi shard nguồn, sự cố làm mất tối đa một shard: L43/d:23, 99

## Tips (tips, 5)
- shards.json, không phải danh sách thư mục: L43/d:101
- sha256 manifest và manifest.lock: L42/d:98, 118
- dataset.flush() sau mỗi lần đổi kích thước: L43/d:93
- đệm-rồi-mở rộng, không phải từng tài liệu một: L43/d:23
- stride bằng độ dài ngữ cảnh: L31/d:53
