# Evidence: cheatsheets/python-dev-environment.md

Abbreviations: P0 = phases/00-setup-and-tooling. D1 = P0/01-dev-environment/docs/en.md, V = P0/01-dev-environment/code/verify.py, D6 = P0/06-python-environments/docs/en.md, E = P0/06-python-environments/code/env_setup.sh, D8 = P0/08-editor-setup/docs/en.md, S = P0/08-editor-setup/code/vscode/settings.json, D13 = P0/13-python-for-ai-engineering/docs/en.md.

## The four-layer stack (architecture, 4 nodes, 3 edges)
- 1. Nền tảng hệ thống: OS, shell, git, trình soạn thảo, driver GPU: D1:31
- 2. Các trình quản lý package: uv, pnpm, cargo, juliaup: D1:30
- 3. Các runtime ngôn ngữ: Python 3.11+, Node 20+, Rust, Julia: D1:29
- 4. Các thư viện AI/ML: PyTorch, JAX, transformers: D1:29
- Các cạnh: cài từ dưới lên, mỗi lớp phụ thuộc lớp bên dưới: D1:34

## Install the toolchain (command-table, 7)
- `xcode-select --install`: D1:47-48
- apt install build-essential git curl wget unzip: D1:51-52
- `wsl --install -d Ubuntu-24.04`, sử dụng WSL2: D1:54-55
- script cài uv: D1:63
- `uv python install 3.12`: D1:65
- `fnm install 22`, `fnm use 22`, các bài học TypeScript: D1:87, 91-92
- `npm install -g pnpm`: D1:94

## Make an environment (task-table, 8)
- uv venv được khuyến nghị, `source .venv/bin/activate`: D6:54, 64-65
- `uv init my-ai-project`, `uv add torch numpy matplotlib`: D6:74-79
- `python3 -m venv .venv`: D6:87
- `.venv\Scripts\activate` trên Windows: D6:89
- `conda create -n myproject python=3.12`, `conda activate myproject`: D6:109-110
- `uv pip install -e ".[torch,llm]"`: D6:165
- `uv pip compile pyproject.toml -o requirements.lock`: D6:177
- `uv pip install -r requirements.lock`: D6:178

## pyproject.toml with extras (annotated-code, 13 lines)
- [project] name, version, requires-python ">=3.11", dependencies: D6:144-153
- các nhóm torch và llm tùy chọn: D6:155-157
- các lệnh cài đặt cho mỗi phần bổ sung trong các chú thích: D6:163-164

## Check the route (command-table, 7)
- `--route beginner` mặc định, yêu cầu python và git: V:172-175, 227-230
- ml-foundations yêu cầu numpy: V:178-180
- agent-skills yêu cầu python, git, node, npx: V:202-204
- llm-engineering, agents, mcp, certification yêu cầu python và git: V:184-186, 190-192, 196-198, 212-214
- `--show-later` kiểm tra các công cụ tùy chọn và về sau: V:232-236, D1:183-185
- trạng thái PASS, FAIL, LATER và trả về 1 khi chưa sẵn sàng: V:243-248, 290-291
- env_setup.sh tạo `.venv` tại gốc repo và xác minh nó: D6:250-253, E:6, 18-19

## Install PyTorch and check the GPU (annotated-code, 6 lines)
- `nvidia-smi` hiển thị phiên bản CUDA driver: D6:238
- dòng cài cu124: D1:138
- bản build thông thường macOS với MPS: D1:141-144
- `torch.version.cuda` hiển thị phiên bản CUDA PyTorch: D6:239
- `torch.__version__` nghĩa là cài đặt đã hoạt động: D1:228
- `which python` phải hiển thị .venv/bin/python: D6:197

## VS Code settings (defaults, 8)
- typeCheckingMode "basic", phát hiện các kiểu đối số sai: S:2, D8:104
- formatOnSave true, Black: S:9, D8:105
- black-formatter.args line-length 88, Black ngắt dòng tại 88: S:15, D8:106
- rulers [88, 120], 120 đánh dấu các docstring dài: S:19, D8:106
- notebook.output.scrolling true: S:40, D8:107
- files.autoSave "afterDelay", files.autoSaveDelay 1000: S:27-28
- terminal.integrated.scrollback 10000: S:44
- ruff.lint.run "onSave": S:17

## Troubleshooting (troubleshooting, 8)
- Quên kích hoạt, thiếu các package: D6:213-218
- Cài toàn cục, `which python` hiển thị /usr/bin/python: D6:185-198
- pip trộn vào conda, conda trước rồi pip cuối: D6:115, 201-211
- CUDA không khớp, CUDA PyTorch phải <= CUDA driver: D6:235-242
- `--index-url .../cuXXX` thất bại trên Mac, cài bản build thông thường: D1:141
- thông báo fnm thiếu unzip, `sudo apt install -y unzip`: D1:99
- lỗi Rosetta 2, `arch` in i386, `arch -arm64 brew install fnm`: D1:101-104
- không tìm thấy `code` trên macOS, Install 'code' command in PATH: D8:54

## Silent Python bugs (annotated-code, 10 lines)
- `independent = list(weights)`, phép gán không sao chép: D13:112, 55
- lưới comprehension so với `[[0] * 3] * 2`: D13:116-122, 132
- `bucket=None` mặc định, không phải `bucket=[]`: D13:250-259, 273
- `field(default_factory=lambda: [64, 32])`: D13:293, 316
- `random.Random(seed).shuffle(order)` bộ sinh riêng: D13:694, 715
- `zip(a, b, strict=True)` ném ValueError khi độ dài không khớp: D13:768, 810
- lần gọi `batches()` mới cho mỗi epoch: D13:744-746, 759
- `raise ValueError(...) from None`: D13:448, 467
- main guard cho phép các kiểm thử import main.py: D13:495, 507

## Questions (qa, 5)
- Một môi trường cho khóa học: không, chiến lược theo phase: D6:117-121
- Khi nào conda: CUDA toolkit không cài hệ thống, cluster dùng chung: D6:98-102
- Không commit .venv, thêm vào .gitignore, commit pyproject.toml và lockfile: D6:227-233
- Không có CUDA trên Mac là điều được dự kiến, backend MPS: D1:141
- (3, 2) với (3,) thất bại, các chiều cuối 2 và 3, keepdims=True: D13:1008-1010

## Tips (tips, 5)
- Chạy mọi lệnh từ gốc repository: D1:161-162
- Sửa dòng thất bại đầu tiên trước: D1:226
- Cài các công cụ về sau khi một bài học yêu cầu: D1:201-202
- encoding="utf-8" và newline="" cho CSV: D13:511, 555
- Chia trước chuẩn hóa, chỉ fit trên huấn luyện: D13:717, 814

## Editor and SSH commands (command-table, 6)
- `code --install-extension <id>`: D8:61, 206
- `code --list-extensions`: D8:206
- `ssh-keygen -t ed25519 -C ...`: D8:149
- `ssh-copy-id user@your-gpu-box-ip`: D8:150
- Remote-SSH: Connect to Host: D8:137, 142
- `watch -n 1 nvidia-smi` trong một terminal chia đôi: D8:133
