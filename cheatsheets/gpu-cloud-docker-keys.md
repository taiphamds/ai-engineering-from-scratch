---
id: gpu-cloud-docker-keys
title: GPUs, Cloud, Docker and API Keys
code: GC
subtitle: Kiểm tra GPU, tính kích thước một mô hình cho VRAM, chạy CUDA trong Docker, lưu các khóa API và sửa các lỗi API.
hue: 135
sources: phases/00-setup-and-tooling/03-gpu-setup-and-cloud, phases/00-setup-and-tooling/04-apis-and-keys, phases/00-setup-and-tooling/07-docker-for-ai
source_hash: e45710fb5dcd7c6b
---

## Where to run
type: defaults
from: phases/00-setup-and-tooling/03-gpu-setup-and-cloud/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| GPU NVIDIA cục bộ | $0 | Cài CUDA + cuDNN. Sử dụng thường xuyên, các tập dữ liệu lớn |
| Google Colab (gói miễn phí) | $0 | Runtime > Change runtime type > T4 GPU |
| GPU đám mây (Lambda, RunPod, Vast.ai) | $0.20-2.00/giờ | SSH + cài đặt. Huấn luyện nghiêm túc |
| CPU | các giai đoạn 1-3 | Phần lớn các bài học chạy ổn trên CPU |
| Quy tắc kinh nghiệm fp16 | 2 byte mỗi tham số | Giữ phần dư cho các activation |

## Check the GPU
type: annotated-code
lang: python
from: phases/00-setup-and-tooling/03-gpu-setup-and-cloud/docs/en.md, phases/00-setup-and-tooling/03-gpu-setup-and-cloud/code/gpu_check.py

```python
torch.cuda.is_available()                     # False means no GPU
torch.version.cuda                            # PyTorch CUDA version
torch.cuda.get_device_name(0)                 # GPU name
props = torch.cuda.get_device_properties(0)
vram_gb = props.total_memory / 1e9            # VRAM in GB
params_fp16 = vram_gb * 1e9 / 2               # max parameters in fp16
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
torch.cuda.synchronize()                      # before and after a GPU timing
```

## Store and use an API key
type: flow
from: phases/00-setup-and-tooling/04-apis-and-keys/docs/en.md, phases/00-setup-and-tooling/04-apis-and-keys/code/first_api_call.py, phases/00-setup-and-tooling/04-apis-and-keys/code/first_api_call.ts

1. **Shell**: `export ANTHROPIC_API_KEY="sk-ant-..."`. Không bao giờ đặt các khóa trong mã.
2. **Tệp .env**: `ANTHROPIC_API_KEY=sk-ant-...`. Thêm `.env` vào `.gitignore`.
3. **SDK**: `anthropic.Anthropic()` đọc khóa từ môi trường.
4. **Yêu cầu**: endpoint, khóa và một nội dung với `model`, `max_tokens`, `messages`.
5. **Phản hồi**: JSON với `content`, `usage` và `stop_reason`.

## First call with the SDK
type: annotated-code
lang: python
from: phases/00-setup-and-tooling/04-apis-and-keys/docs/en.md, phases/00-setup-and-tooling/04-apis-and-keys/code/first_api_call.py

```python
client = anthropic.Anthropic()
MODEL = os.environ.get("LLM_MODEL", "claude-sonnet-5")   # model id
response = client.messages.create(
    model=MODEL,
    max_tokens=256,
    messages=[{"role": "user", "content": "<prompt>"}]
)
print(response.content[0].text)                          # reply text
response.usage.input_tokens, response.usage.output_tokens  # billed tokens
```

## Raw HTTP call
type: defaults
from: phases/00-setup-and-tooling/04-apis-and-keys/docs/en.md, phases/00-setup-and-tooling/04-apis-and-keys/code/first_api_call.py, phases/00-setup-and-tooling/04-apis-and-keys/code/first_api_call.ts

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Endpoint | `https://api.anthropic.com/v1/messages` | `method="POST"` |
| `x-api-key` | `ANTHROPIC_API_KEY` | Header khóa |
| `anthropic-version` | `2023-06-01` | Header phiên bản |
| `LLM_MODEL` | `claude-sonnet-5` | Bí danh Sonnet không có ngày |
| `max_tokens` | 256 | Giá trị bài học |
| `MOCK` | `"1"` | Bản chuyển TypeScript khi đó bỏ qua mạng |

## API errors
type: troubleshooting
from: phases/00-setup-and-tooling/04-apis-and-keys/outputs/prompt-api-troubleshooter.md, phases/00-setup-and-tooling/04-apis-and-keys/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| 401 Unauthorized | Khóa sai hoặc thiếu | `echo $ANTHROPIC_API_KEY \| head -c 10` |
| 403 Forbidden | Không có quyền cho endpoint hoặc mô hình | Kiểm tra các quyền khóa |
| 429 Too Many Requests | Bị giới hạn tốc độ | Chờ và thử lại, hoặc giảm tần suất |
| 400 Bad Request | Nội dung sai định dạng | Kiểm tra các trường, tên mô hình, định dạng tin nhắn |
| 500/502/503 | Vấn đề phía máy chủ | Chờ một phút và thử lại |
| Timeout | Yêu cầu mất quá lâu | Giảm max_tokens hoặc dùng streaming |
| Connection refused | URL cơ sở hoặc mạng sai | `curl -I https://api.anthropic.com` |

## Install Docker and GPU access
type: command-table
from: phases/00-setup-and-tooling/07-docker-for-ai/docs/en.md
span: 2

| Lệnh | Chức năng |
|---|---|
| `curl -fsSL https://get.docker.com \| sh` | Cài Docker trên Ubuntu |
| `sudo usermod -aG docker $USER` | Docker không cần sudo. Đăng xuất rồi vào lại |
| `docker run hello-world` | Xác minh cài đặt |
| `sudo apt-get install -y nvidia-container-toolkit` | Quyền truy cập GPU cho các container (Linux) |
| `sudo nvidia-ctk runtime configure --runtime=docker` | Đăng ký runtime, rồi `sudo systemctl restart docker` |
| `docker run --rm --gpus all nvidia/cuda:12.4.1-base-ubuntu22.04 nvidia-smi` | Kiểm thử GPU trong một container |

## Base images
type: defaults
from: phases/00-setup-and-tooling/07-docker-for-ai/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `nvidia/cuda:12.4.1-devel-ubuntu22.04` | ~4 GB | nvcc cho flash-attn, bitsandbytes |
| `nvidia/cuda:12.4.1-runtime-ubuntu22.04` | ~1.5 GB | Mã biên dịch sẵn. Không có các trình biên dịch |
| `pytorch/pytorch:2.6.0-cuda12.4-cudnn9-runtime` | ~6 GB | PyTorch đã được cài đặt |
| `python:3.12-slim` | ~150 MB | Không có CUDA. Chỉ CPU |

## Build and run the dev image
type: annotated-code
lang: bash
from: phases/00-setup-and-tooling/07-docker-for-ai/docs/en.md, phases/00-setup-and-tooling/07-docker-for-ai/code/Dockerfile

```bash
docker build -t ai-dev -f phases/00-setup-and-tooling/07-docker-for-ai/code/Dockerfile .
docker run --rm -it --gpus all \
    -v $(pwd):/workspace \               # your code
    -v ~/models:/models \                # models survive rebuilds
    -p 8888:8888 \                       # Jupyter port
    ai-dev jupyter notebook --ip=0.0.0.0 --port=8888 --no-browser --allow-root
```

## Compose stack
type: architecture
from: phases/00-setup-and-tooling/07-docker-for-ai/code/docker-compose.yml, phases/00-setup-and-tooling/07-docker-for-ai/docs/en.md

```arch
node | host | 1,1 | Host folders | ~/models, ~/datasets, repo | store
node | dev | 2,1 | ai-dev | Jupyter on 8888, nvidia GPU | gpu
node | qd | 3,1 | qdrant | qdrant/qdrant:v1.12.5 | store
node | vol | 3,2 | qdrant_data | /qdrant/storage | store
edge | host | dev | volumes
edge | dev | qd | http://qdrant:6333
edge | qd | vol | volume
```

## Docker tasks
type: task-table
from: phases/00-setup-and-tooling/07-docker-for-ai/docs/en.md

| Tác vụ | Mã |
|---|---|
| Khởi động stack | `docker compose up -d` |
| Dừng và xóa volume | `docker compose down -v` |
| Shell trong một dịch vụ | `docker compose exec ai-dev bash` |
| Các kích thước image | `docker images` |
| Thu hồi đĩa | `docker system prune -a` |
| GPU trong một container | `docker exec -it <container_id> nvidia-smi` |
| Theo dõi các nhật ký | `docker logs -f <container_id>` |

## Docker fixes
type: troubleshooting
from: phases/00-setup-and-tooling/07-docker-for-ai/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `No matching distribution found for torch==2.6.0+cu124` | Mac chọn image arm64 | `FROM --platform=linux/amd64` |
| Không có GPU trên một Mac hoặc máy CPU | Không có CUDA ở đó | Bỏ `--gpus all` và block triển khai NVIDIA |
| Mô hình 14 GB biến mất sau khi dừng | Không có volume mount | `-v ~/models:/models` |
| Không thể truy cập máy chủ từ host | Được bind vào localhost | `host="0.0.0.0"` và `-p 5000:5000` |

## Tips
type: tips
from: phases/00-setup-and-tooling/03-gpu-setup-and-cloud/docs/en.md, phases/00-setup-and-tooling/04-apis-and-keys/docs/en.md, phases/00-setup-and-tooling/07-docker-for-ai/docs/en.md

- Đo thời gian lượt chạy GPU thứ hai. Lượt chạy đầu bao gồm chi phí khởi động.
- Chạy `!nvidia-smi` trong Colab trước khi bạn tin một benchmark.
- Thiết lập từng khóa API khi một bài học cần nó.
- Đọc lần gọi HTTP thô khi một lần gọi SDK thất bại.
- Thêm các gói mới vào Dockerfile và build lại. Các lớp không đổi đến từ cache.
