# Evidence: cheatsheets/git-shell-linux.md

Abbreviations: P0 = phases/00-setup-and-tooling. G = P0/02-git-and-collaboration/docs/en.md, T = P0/10-terminal-and-shell/docs/en.md, A = P0/10-terminal-and-shell/code/shell_aliases.sh, L = P0/11-linux-for-ai/docs/en.md.

## Where git moves your work (architecture, 4 nodes, 5 edges)
- Thư mục làm việc: G:27
- Khu vực staging: G:28
- Kho mã cục bộ: G:29
- Remote (GitHub): G:30
- git add, git commit, git push, git fetch, git pull: G:31-35
- Remote là fork của bạn: G:78

## Git tasks (task-table, 8)
- git config --global user.name: G:52
- git add file.py, git commit -m: G:60-61
- git push origin main: G:62
- git checkout -b experiment/new-optimizer: G:68
- git checkout main, git merge experiment/new-optimizer: G:72-73
- git checkout -b my-progress, git push -u origin my-progress: G:84, 111
- git log --oneline -- phases/00-setup-and-tooling: G:115
- git show --stat <hash>: G:115

## Pipes and redirects (command-table, 7)
- `>` ghi đè stdout: T:104
- `>>` nối thêm stdout: T:105
- `2>` stderr vào tệp: T:106
- `2>&1` stderr vào stdout: T:107
- `|` stdout làm stdin: T:108
- python train.py > train_full.log 2>&1: T:97
- python train.py 2>&1 | tee train.log: T:292

## Filter training logs (annotated-code, 7 lines)
- đếm các dòng loss: T:82
- awk '{print $NF}' > losses.txt: T:85
- tail -f với --line-buffered "ERROR": T:88
- sort -t= -k2 -n -r: T:91
- diff của hai nhật ký: T:295
- đếm các dòng của các tệp Python: T:307
- env | grep -i cuda: T:314

## tmux sessions (task-table, 8)
- tmux new -s training: T:156
- Ctrl+B rồi " chia theo chiều ngang: T:159, L:245
- Ctrl+B rồi % chia theo chiều dọc: T:162, L:244
- Ctrl+B rồi các phím mũi tên: T:165, L:246
- Ctrl+B rồi d tách ra, phiên tiếp tục chạy: T:168, L:238
- tmux attach -t training: T:171
- tmux ls: T:174
- tmux kill-session -t training: T:177

## Linux files, permissions, packages (command-table, 8)
- mkdir -p a/b/c: L:59
- rm -rf my-dir/, không hoàn tác: L:68, 71
- find . -name "*.ckpt" -size +1G: L:91
- grep -r "learning_rate" .: L:87
- chmod +x train.sh: L:109
- chmod 755 deploy.sh: L:110
- dòng apt cho máy GPU mới: L:132-143
- systemctl status, start, stop, restart, enable: L:173-177

## Work on a remote GPU box (annotated-code, 8 lines)
- ssh -i ~/.ssh/my_gpu_key: T:234
- scp đến và từ remote: T:237, 240
- rsync -avz --progress, chỉ các byte thay đổi: L:225, 229
- ssh -L 8888:localhost:8888, mở localhost:8888: T:246-247
- ~/.ssh/config Host gpu, HostName, User, IdentityFile: T:250-254
- ssh -G gpu in các thiết lập: T:347
- ssh gpu: T:257

## Troubleshooting (troubleshooting, 8)
- Permission denied, chmod +x hoặc sudo: L:116
- Đóng laptop giết lượt chạy, tmux ngăn điều đó: L:233
- sed macOS cần một chuỗi rỗng sau -i: L:278
- Windows \r\n làm hỏng các script bash, dos2unix: L:280
- Hệ thống tệp phân biệt chữ hoa/thường, Model.py và model.py: L:279
- pbcopy / pbpaste không khả dụng, dùng cat hoặc less: L:274-275
- Cài driver NVIDIA Windows cho CUDA trong WSL2: L:265
- Các mô hình và tập dữ liệu làm đầy đĩa, du -sh *, xóa các cache: L:182, 188, 196-203

## Course aliases (concepts, 7)
- source shell_aliases.sh: T:265
- gpu, gpumem, gpuprocs: A:9, 11, 12
- ae, uvvenv: A:30, 33
- watchloss, taillog: A:37, 41-44
- trainenv với các pane nvidia-smi và htop: A:65-73
- syncto, syncfrom: A:78-100
- bigmodels, memhogs: A:50, 137-139

## Questions (qa, 5)
- &, nohup, tmux: bảng sống sót và gắn lại: T:134-142
- rsync hơn scp cho bất cứ thứ gì lớn: L:224, 229
- Chỉ những người bảo trì có thể push, fork để origin là bản sao của bạn: G:78
- Không rebase, cherry-pick hoặc submodule: G:101
- Chỉ dùng sudo khi cần: L:156

## Tips (tips, 5)
- .gitignore cho .pt, .pth, .safetensors: G:106, 113
- sudo apt update trước: L:123
- tmux cho bất cứ thứ gì lâu hơn một vài phút: T:142
- Kiểm tra lại đường dẫn trước rm -rf: L:71
- ~/.zshrc trên macOS, ~/.bashrc trên Linux: L:276

## Run, monitor and free disk (command-table, 8)
- watch -n1 nvidia-smi: T:213
- nvidia-smi --query-compute-apps: T:216
- htop F6, F5, F9, /: T:220-223
- nohup python train.py > train.log 2>&1 &, sống sót khi đóng: T:119, 139
- df -h: L:185
- du -sh ~/.cache, pip và huggingface: L:189
- du -h --max-depth=1 các mục chiếm dung lượng lớn nhất: L:193
- pip cache purge, sudo apt clean: L:200, 203
