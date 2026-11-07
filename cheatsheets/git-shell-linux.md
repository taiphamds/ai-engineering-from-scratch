---
id: git-shell-linux
title: Git, Shell and Linux for AI Work
code: GS
subtitle: Commit và tạo nhánh, pipe và lọc các nhật ký, giữ các lượt chạy sống trong tmux, chuyển các tệp đến một máy GPU và sửa các lỗi Linux.
hue: 25
sources: phases/00-setup-and-tooling/02-git-and-collaboration, phases/00-setup-and-tooling/10-terminal-and-shell, phases/00-setup-and-tooling/11-linux-for-ai
source_hash: 33bae92371a3e28d
---

## Where git moves your work
type: architecture
from: phases/00-setup-and-tooling/02-git-and-collaboration/docs/en.md

```arch
node | wd | 1,1 | Working Directory | your files | client
node | sa | 2,1 | Staging Area | next commit | queue
node | lr | 3,1 | Local Repo | commits | store
node | r | 4,1 | Remote (GitHub) | your fork | store
edge | wd | sa | git add
edge | sa | lr | git commit
edge | lr | r | git push
edge | r | lr | git fetch
edge | lr | wd | git pull
```

## Git tasks
type: task-table
from: phases/00-setup-and-tooling/02-git-and-collaboration/docs/en.md
span: 2

| Tác vụ | Mã |
|---|---|
| Đặt danh tính của bạn | `git config --global user.name "Your Name"` |
| Lưu công việc | `git add file.py` rồi `git commit -m "<message>"` |
| Sao lưu nó | `git push origin main` |
| Tạo nhánh cho một thí nghiệm | `git checkout -b experiment/new-optimizer` |
| Gộp nó trở lại | `git checkout main` rồi `git merge experiment/new-optimizer` |
| Làm việc trên fork của bạn | `git checkout -b my-progress` rồi `git push -u origin my-progress` |
| Lịch sử của một giai đoạn | `git log --oneline -- phases/00-setup-and-tooling` |
| Các tệp của một commit | `git show --stat <hash>` |

## Pipes and redirects
type: command-table
from: phases/00-setup-and-tooling/10-terminal-and-shell/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `>` | Ghi stdout vào một tệp (ghi đè) |
| `>>` | Nối thêm stdout vào một tệp |
| `2>` | Ghi stderr vào một tệp |
| `2>&1` | Gửi stderr đến cùng nơi với stdout |
| `\|` | Gửi stdout làm stdin đến lệnh tiếp theo |
| `python train.py > train_full.log 2>&1` | Cả hai luồng vào một tệp |
| `python train.py 2>&1 \| tee train.log` | Ghi nhật ký và hiển thị đầu ra |

## Filter training logs
type: annotated-code
lang: bash
from: phases/00-setup-and-tooling/10-terminal-and-shell/docs/en.md

```bash
cat train.log | grep "loss" | wc -l                   # count loss lines
grep "loss:" train.log | awk '{print $NF}' > losses.txt  # last field only
tail -f train.log | grep --line-buffered "ERROR"      # live errors
grep "final_accuracy" results/*.log | sort -t= -k2 -n -r  # best run first
diff <(grep "accuracy" exp1.log) <(grep "accuracy" exp2.log)
find . -name "*.py" | xargs wc -l | tail -1           # project size
env | grep -i cuda                                    # check before a run
```

## tmux sessions
type: task-table
from: phases/00-setup-and-tooling/10-terminal-and-shell/docs/en.md, phases/00-setup-and-tooling/11-linux-for-ai/docs/en.md

| Tác vụ | Mã |
|---|---|
| Bắt đầu một phiên có tên | `tmux new -s training` |
| Chia theo chiều ngang | `Ctrl+B` rồi `"` |
| Chia theo chiều dọc | `Ctrl+B` rồi `%` |
| Di chuyển giữa các pane | `Ctrl+B` rồi các phím mũi tên |
| Tách ra, lượt chạy tiếp tục | `Ctrl+B` rồi `d` |
| Gắn lại | `tmux attach -t training` |
| Liệt kê các phiên | `tmux ls` |
| Kết thúc một phiên | `tmux kill-session -t training` |

## Linux files, permissions, packages
type: command-table
from: phases/00-setup-and-tooling/11-linux-for-ai/docs/en.md
span: 2

| Lệnh | Chức năng |
|---|---|
| `mkdir -p a/b/c` | Tạo các thư mục lồng nhau |
| `rm -rf my-dir/` | Xóa một thư mục. Không có hoàn tác |
| `find . -name "*.ckpt" -size +1G` | Các checkpoint lớn hơn 1GB |
| `grep -r "learning_rate" .` | Tìm kiếm mọi tệp ở đây |
| `chmod +x train.sh` | Làm một script có thể thực thi |
| `chmod 755 deploy.sh` | Chủ sở hữu đầy đủ, những người khác đọc+thực thi |
| `sudo apt update && sudo apt install -y build-essential git curl wget tmux htop unzip python3-venv` | Các gói cho máy GPU mới |
| `sudo systemctl status nginx` | Kiểm tra một dịch vụ. Cũng có `start`, `stop`, `restart`, `enable` |

## Work on a remote GPU box
type: annotated-code
lang: bash
from: phases/00-setup-and-tooling/10-terminal-and-shell/docs/en.md, phases/00-setup-and-tooling/11-linux-for-ai/docs/en.md

```bash
ssh -i ~/.ssh/my_gpu_key user@gpu-box-ip       # connect with a key
scp model.pt user@gpu-box-ip:~/models/          # copy to remote
scp user@gpu-box-ip:~/results/metrics.json ./   # copy from remote
rsync -avz --progress ./data/ user@remote:/data/  # changed bytes only
ssh -L 8888:localhost:8888 user@gpu-box-ip      # remote Jupyter on localhost:8888
# ~/.ssh/config: Host gpu, HostName, User, IdentityFile
ssh -G gpu                                      # print the settings SSH uses
ssh gpu                                         # connect by the short name
```

## Troubleshooting
type: troubleshooting
from: phases/00-setup-and-tooling/11-linux-for-ai/docs/en.md, phases/00-setup-and-tooling/10-terminal-and-shell/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| "Permission denied" | Các bit quyền | `chmod +x` hoặc `sudo` |
| Lượt chạy chết khi đóng laptop | Phiên SSH kết thúc | Chạy nó bên trong tmux |
| `sed -i 's/a/b/' file` thất bại trên macOS | sed macOS cần `''` sau `-i` | `sed -i '' 's/a/b/' file` |
| Script Bash hỏng | Các kết thúc dòng Windows `\r\n` | Chạy `dos2unix` |
| Chỉ không tìm thấy tệp trên Linux | Hệ thống tệp phân biệt chữ hoa/thường | `Model.py` và `model.py` khác nhau |
| Không tìm thấy `pbcopy` | Không khả dụng qua SSH | Dùng `cat` hoặc `less` |
| Không có CUDA trong WSL2 | Driver Linux trong WSL | Cài driver NVIDIA Windows |
| Đĩa đầy | Các mô hình và tập dữ liệu | `du -sh *`, rồi xóa các cache |

## Course aliases
type: concepts
from: phases/00-setup-and-tooling/10-terminal-and-shell/code/shell_aliases.sh, phases/00-setup-and-tooling/10-terminal-and-shell/docs/en.md

- **Nạp chúng**: `source phases/00-setup-and-tooling/10-terminal-and-shell/code/shell_aliases.sh`
- **`gpu`, `gpumem`, `gpuprocs`**: trạng thái, bộ nhớ và các tiến trình GPU dưới dạng CSV.
- **`ae`, `uvvenv`**: kích hoạt `.venv`, hoặc tạo một môi trường bằng uv và kích hoạt nó.
- **`watchloss`, `taillog <pattern>`**: theo dõi `logs/*.log` cho một mẫu.
- **`trainenv <name>`**: phiên tmux với các pane `nvidia-smi` và `htop`.
- **`syncto <host> <remote_path>`**: rsync lên. `syncfrom` kéo trở lại.
- **`bigmodels`, `memhogs`**: các tệp mô hình lớn nhất, các tiến trình dùng bộ nhớ nhiều nhất.

## Questions
type: qa
from: phases/00-setup-and-tooling/10-terminal-and-shell/docs/en.md, phases/00-setup-and-tooling/11-linux-for-ai/docs/en.md, phases/00-setup-and-tooling/02-git-and-collaboration/docs/en.md

- **`&`, `nohup` hay tmux?** `nohup` và tmux sống sót qua một terminal bị đóng. Chỉ tmux cho phép bạn gắn lại.
- **`rsync` hay `scp`?** `rsync` cho bất cứ thứ gì lớn. Nó tiếp tục và gửi các byte thay đổi.
- **Tại sao fork repo khóa học?** Chỉ những người bảo trì có thể push. Fork của bạn là `origin`.
- **Rebase hay submodule?** Khóa học không cần chúng.
- **Chạy với quyền root?** Không. Chỉ dùng `sudo` khi cần.

## Tips
type: tips
from: phases/00-setup-and-tooling/02-git-and-collaboration/docs/en.md, phases/00-setup-and-tooling/10-terminal-and-shell/docs/en.md, phases/00-setup-and-tooling/11-linux-for-ai/docs/en.md

- Thêm `*.pt`, `*.pth` và `*.safetensors` vào `.gitignore`.
- Chạy `sudo apt update` trước mỗi lần cài đặt.
- Dùng tmux cho bất cứ thứ gì lâu hơn một vài phút.
- Kiểm tra lại đường dẫn trước `rm -rf`.
- macOS mặc định là `~/.zshrc`. Phần lớn các máy chủ Linux dùng `~/.bashrc`.

## Run, monitor and free disk
type: command-table
from: phases/00-setup-and-tooling/10-terminal-and-shell/docs/en.md, phases/00-setup-and-tooling/11-linux-for-ai/docs/en.md
span: 2

| Lệnh | Chức năng |
|---|---|
| `watch -n1 nvidia-smi` | Mức sử dụng GPU mỗi giây |
| `nvidia-smi --query-compute-apps=pid,name,used_memory --format=csv` | Các tiến trình trên GPU |
| `htop` | `F6` sắp xếp, `F5` cây, `F9` kết thúc, `/` tìm kiếm |
| `nohup python train.py > train.log 2>&1 &` | Lượt chạy nền sống sót khi đóng terminal |
| `df -h` | Mức sử dụng đĩa của mọi ổ |
| `du -sh ~/.cache` | Các mô hình pip và huggingface nằm ở đây |
| `du -h --max-depth=1 / 2>/dev/null \| sort -hr \| head -20` | Các mục chiếm dung lượng lớn nhất |
| `pip cache purge` và `sudo apt clean` | Xóa các cache |
