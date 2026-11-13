---
id: python-dev-environment
title: Python Dev Environment for AI
code: PD
subtitle: Cài uv, tạo một venv mỗi dự án, ghim với lockfile, kiểm tra lộ trình, thiết lập VS Code và tránh các lỗi Python âm thầm.
hue: 210
sources: phases/00-setup-and-tooling/01-dev-environment, phases/00-setup-and-tooling/06-python-environments, phases/00-setup-and-tooling/08-editor-setup, phases/00-setup-and-tooling/13-python-for-ai-engineering
source_hash: c1902990e64b40be
---

## The four-layer stack
type: architecture
from: phases/00-setup-and-tooling/01-dev-environment/docs/en.md

```arch
node | sys | 1,1 | 1. System Foundation | OS, shell, git, editor, GPU drivers | process
node | pkg | 2,1 | 2. Package Managers | uv, pnpm, cargo, juliaup | store
node | run | 3,1 | 3. Language Runtimes | Python 3.11+, Node 20+, Rust, Julia | process
node | lib | 4,1 | 4. AI/ML Libraries | PyTorch, JAX, transformers | model
edge | sys | pkg | install first
edge | pkg | run |
edge | run | lib |
```

## Install the toolchain
type: command-table
from: phases/00-setup-and-tooling/01-dev-environment/docs/en.md
span: 2

| Lệnh | Chức năng |
|---|---|
| `xcode-select --install` | Các công cụ build và git macOS |
| `sudo apt install -y build-essential git curl wget unzip` | Các công cụ cơ sở Ubuntu hoặc Debian |
| `wsl --install -d Ubuntu-24.04` | Windows: sử dụng WSL2 |
| `curl -LsSf https://astral.sh/uv/install.sh \| sh` | Cài uv |
| `uv python install 3.12` | Cài Python 3.12 |
| `fnm install 22` rồi `fnm use 22` | Node.js 22 cho các bài học TypeScript |
| `npm install -g pnpm` | Cài pnpm |

## Make an environment
type: task-table
from: phases/00-setup-and-tooling/06-python-environments/docs/en.md
span: 2

| Tác vụ | Mã |
|---|---|
| uv venv (khuyến nghị) | `uv venv` rồi `source .venv/bin/activate` |
| Dự án mới với pyproject.toml | `uv init my-ai-project` rồi `uv add torch numpy matplotlib` |
| Venv tích hợp | `python3 -m venv .venv` |
| Kích hoạt trên Windows | `.venv\Scripts\activate` |
| Môi trường Conda | `conda create -n myproject python=3.12` rồi `conda activate myproject` |
| Cài một nhóm bổ sung | `uv pip install -e ".[torch,llm]"` |
| Tạo một lockfile | `uv pip compile pyproject.toml -o requirements.lock` |
| Cài từ lockfile | `uv pip install -r requirements.lock` |

## pyproject.toml with extras
type: annotated-code
lang: toml
from: phases/00-setup-and-tooling/06-python-environments/docs/en.md

```toml
[project]
name = "ai-engineering-from-scratch"
version = "0.1.0"
requires-python = ">=3.11"            # course minimum
dependencies = [
    "numpy>=1.26",
    "matplotlib>=3.8",
    "jupyter>=1.0",
    "scikit-learn>=1.4",
]
[project.optional-dependencies]
torch = ["torch>=2.3", "torchvision>=0.18"]   # uv pip install -e ".[torch]"
llm = ["anthropic>=0.39", "openai>=1.50"]     # uv pip install -e ".[llm]"
```

## Check the route
type: command-table
from: phases/00-setup-and-tooling/01-dev-environment/docs/en.md, phases/00-setup-and-tooling/01-dev-environment/code/verify.py, phases/00-setup-and-tooling/06-python-environments/docs/en.md, phases/00-setup-and-tooling/06-python-environments/code/env_setup.sh

| Lệnh | Chức năng |
|---|---|
| `verify.py --route beginner` | Lộ trình mặc định. Yêu cầu python và git |
| `--route ml-foundations` | Cũng yêu cầu numpy |
| `--route agent-skills` | Yêu cầu python, git, node và npx |
| `--route llm-engineering`, `agents`, `mcp`, `certification` | Yêu cầu python và git |
| `--show-later` | Cũng kiểm tra các công cụ tùy chọn và về sau |
| `[PASS]`, `[FAIL]`, `[LATER]` | Trạng thái mỗi phép thăm dò. Mã thoát 1 khi FAIL |
| `bash .../code/env_setup.sh` | Tạo `.venv` tại gốc repo và xác minh nó |

## Install PyTorch and check the GPU
type: annotated-code
lang: bash
from: phases/00-setup-and-tooling/01-dev-environment/docs/en.md, phases/00-setup-and-tooling/06-python-environments/docs/en.md

```bash
nvidia-smi                                    # driver CUDA version
uv pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu124
uv pip install torch torchvision torchaudio   # macOS: plain build with MPS
python -c "import torch; print(torch.version.cuda)"   # PyTorch CUDA version
python -c "import torch; print(torch.__version__)"    # install worked
which python                                  # must show .venv/bin/python
```

## VS Code settings
type: defaults
from: phases/00-setup-and-tooling/08-editor-setup/docs/en.md, phases/00-setup-and-tooling/08-editor-setup/code/vscode/settings.json

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `python.analysis.typeCheckingMode` | `"basic"` | Phát hiện các kiểu đối số sai trước một lần chạy |
| `editor.formatOnSave` | `true` | Black định dạng mỗi lần lưu |
| `black-formatter.args` | `["--line-length", "88"]` | Black ngắt dòng tại 88 |
| `editor.rulers` | `[88, 120]` | 120 đánh dấu các docstring dài |
| `notebook.output.scrolling` | `true` | Đầu ra huấn luyện dài giữ nhỏ gọn |
| `files.autoSave` | `"afterDelay"` | `files.autoSaveDelay` là 1000 |
| `terminal.integrated.scrollback` | 10000 | Số dòng giữ trong terminal |
| `ruff.lint.run` | `"onSave"` | Ruff lint mỗi lần lưu |

## Troubleshooting
type: troubleshooting
from: phases/00-setup-and-tooling/01-dev-environment/docs/en.md, phases/00-setup-and-tooling/06-python-environments/docs/en.md, phases/00-setup-and-tooling/08-editor-setup/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Thiếu các package khi chạy | Venv chưa hoạt động | `source .venv/bin/activate` |
| `which python` hiển thị `/usr/bin/python` | Cài toàn cục | Kích hoạt, rồi cài lại |
| Môi trường Conda hỏng | `pip install` trộn vào conda | Conda trước, các package pip cuối |
| GPU không được sử dụng | CUDA PyTorch trên CUDA driver | CUDA PyTorch phải <= CUDA driver |
| Cài Torch thất bại trên Mac | Các wheel `--index-url .../cuXXX` | Cài bản build thông thường |
| `Not installing fnm due to missing dependencies.` | Không có `unzip` | `sudo apt install -y unzip` |
| `Cannot install under Rosetta 2` | Terminal chạy như `i386` | `arch -arm64 brew install fnm` |
| Không tìm thấy `code` trên macOS | Lệnh shell không trong PATH | "Install 'code' command in PATH" |

## Silent Python bugs
type: annotated-code
lang: python
from: phases/00-setup-and-tooling/13-python-for-ai-engineering/docs/en.md, phases/00-setup-and-tooling/13-python-for-ai-engineering/code/main.py

```python
independent = list(weights)                  # assignment does not copy
grid = [[0] * 3 for _ in range(2)]           # not [[0] * 3] * 2
def add_good(item, bucket=None): ...         # never bucket=[]
hidden: list[int] = field(default_factory=lambda: [64, 32])
random.Random(seed).shuffle(order)           # private generator
sum(x * y for x, y in zip(a, b, strict=True))  # ValueError on a length mismatch
for epoch in range(2):
    sizes = [len(b) for b in batches(range(10), 4)]  # new generator each epoch
raise ValueError(f"label must be an integer, got {text!r}") from None
if __name__ == "__main__":                   # tests import without the demo
```

## Questions
type: qa
from: phases/00-setup-and-tooling/06-python-environments/docs/en.md, phases/00-setup-and-tooling/13-python-for-ai-engineering/docs/en.md, phases/00-setup-and-tooling/01-dev-environment/docs/en.md

- **Một môi trường cho toàn bộ khóa học?** Không. Các phase cần các dependency xung đột. Sử dụng một chiến lược theo phase.
- **Khi nào conda?** Cho một CUDA toolkit không cài hệ thống, hoặc trên một cluster dùng chung.
- **Commit `.venv`?** Không. Thêm `.venv/` vào `.gitignore`. Commit `pyproject.toml` và lockfile.
- **Không có CUDA trên Mac?** Đó là điều được dự kiến. MPS là backend GPU Apple.
- **Tại sao `(3, 2)` với `(3,)` thất bại?** Các chiều cuối 2 và 3 khác nhau. Sử dụng `keepdims=True`.

## Tips
type: tips
from: phases/00-setup-and-tooling/01-dev-environment/docs/en.md, phases/00-setup-and-tooling/06-python-environments/docs/en.md, phases/00-setup-and-tooling/13-python-for-ai-engineering/docs/en.md

- Chạy mọi lệnh bài học từ gốc repository.
- Sửa dòng preflight thất bại đầu tiên trước khi bạn đọc dòng tiếp theo.
- Cài các công cụ về sau khi một bài học yêu cầu chúng.
- Cung cấp `encoding="utf-8"` cho mỗi lần mở file. Mở các file CSV với `newline=""`.
- Chia dữ liệu trước chuẩn hóa. Chỉ fit các thống kê trên phần chia huấn luyện.

## Editor and SSH commands
type: command-table
from: phases/00-setup-and-tooling/08-editor-setup/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `code --install-extension <id>` | Cài một extension theo ID |
| `code --list-extensions` | Liệt kê các ID extension đã cài |
| `ssh-keygen -t ed25519 -C "<email>"` | Tạo một khóa SSH |
| `ssh-copy-id user@your-gpu-box-ip` | Đăng nhập không mật khẩu vào máy GPU |
| `Remote-SSH: Connect to Host` | Mở thư mục từ xa như cục bộ |
| `watch -n 1 nvidia-smi` | Theo dõi GPU trong một terminal chia đôi |
