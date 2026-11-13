# Evidence: cheatsheets/re-from-scratch-tools.md

Abbreviations: P13 = phases/13-tools-and-protocols. D32 = P13/32-program-anatomy-elf-from-scratch/docs/en.md, M32 = P13/32-program-anatomy-elf-from-scratch/code/main.py, D33 = P13/33-disassembly-and-control-flow/docs/en.md, D34 = P13/34-lifting-to-pseudocode/docs/en.md. BI = projects/binary-inspector, MD = projects/mini-decompiler.

## From bytes to checked C (architecture)
- File object từ ledger.c được clang build: D32:21, D32:219, D32:306
- Bộ đọc ELF: các section, symbol, rela: D32:292-300
- Bộ giải mã: REX, ModRM, SIB: D33:47-67, D33:380-381
- CFG: các khối, dominator: D33:186-268, D33:385
- Bộ nâng: IR, biến flags: D34:145, D34:165-167
- SSA: phi và đổi tên: D34:206
- Đơn giản hóa: thay thế, mã chết: D34:235, D34:248
- Tạo cấu trúc: if, while, do while: D34:291-303
- Các cạnh: byte đến bộ đọc ELF, các byte hàm đến bộ giải mã (D32:304), thứ tự giai đoạn: D34:448-456, MD/README.md:72-79

## Run the lessons (command-table)
- python3 code/main.py trong bài học 32: D32:277-280
- python3 code/main.py với một đường dẫn, chọn ELF hoặc Mach-O: D32:288
- python3 code/main.py trong bài học 33, một báo cáo JSON: D33:349-352
- disasm FILE.o listing với các đích relocation: D33:388
- cfg FILE.o FUNCTION, phân tích một hàm: D33:388
- python3 code/main.py trong bài học 34, IR, SSA, văn bản Ghidra: D34:431-434
- python3 -m unittest discover -s code/tests -v: D32:394, D34:547
- python3 code/tests/test_main.py: D33:485

## ELF64 record formats (task-table)
- "<HHIQQQIHHHHHH" tại offset 16: D32:75, D32:326
- Elf64_Shdr 64 byte, <IIQQQQIIQQ: D32:82
- Elf64_Sym 24 byte, <IBBHQQ: D32:131
- Elf64_Rela 24 byte, <QQq: D32:164
- Elf64_Phdr 56 byte, <IIQQQQQQ: D32:199
- ELF64_R_SYM(i) là i >> 32: D32:164
- ELF64_R_TYPE(i) là i & 0xffffffff: D32:164
- nlist_64 16 byte không có trường kích thước: D32:249, D32:251

## Address arithmetic (concepts)
- sh_offset + st_value - sh_addr, độ dài st_size: D32:152
- R_X86_64_PC32 là S + A - P: D32:164, D33:71
- R_X86_64_64 là S + A, R_X86_64_PLT32 là L + A - P: D32:164
- .rodata+0x10 trên lea nghĩa là .rodata+0x14: D33:73
- p_offset + (address - p_vaddr): D32:211
- Kích thước Mach-O từ symbol tiếp theo trong cùng section: D32:251, D32:425
- 0x66666667 với dịch 34, sai số 6, tối đa 8: D34:262

## Read an object in Python (annotated-code)
- import ElfFile, MachOFile, FIXTURES: D32:323, D32:359
- ElfFile.from_path(FIXTURES / "ledger-x86_64-O1.o"): M32:876
- e_shoff 0x428 (1064) và 11 header: D32:70, D32:328, D32:331
- function_span: M32:377, 16 byte tại 0x40: D32:403
- function_bytes, 85 ff 74 09: M32:389, D32:160, D32:283
- relocations_for(".text"), 3 bản ghi: D32:304, D32:266
- file_offset_map, ba khoảng trống căn chỉnh: M32:407, D32:125
- tiny ElfFile.from_path(FIXTURES / "tiny-x86_64"): M32:878
- address_to_file_offset(0x4000b0) cho 0xb0 qua PT_LOAD: M32:393, M32:887, D32:208
- MachOFile.from_path và function_span("_percent_change"), 24 byte tại 648: D32:360-366

## Sweep or descent: grade at -O0 (comparison)
- Các chỉ thị 34, 25, 33: D33:307-309
- Các khối 9, 3, 8: D33:307-309
- Các cạnh 7, 2, 11: D33:307-309
- Thất bại mỗi phương pháp, jmpq *%rax chưa được giải quyết: D33:307-309
- Sử dụng: đồng thuận oracle (D33:117), những byte nào chạy (D33:184), CFG đầy đủ (D33:309, D33:398)

## Analyze a new object (flow)
1. So sánh oracle với llvm-objdump trước: D33:394
2. Duyệt từ mọi symbol hàm, đọc unresolved: D33:395
3. Mẫu bảng và relocation cho mỗi bước nhảy chưa được giải quyết: D33:396
4. Các byte mà chỉ lượt quét nhận là padding hoặc dữ liệu: D33:397
5. CFG với các bảng đã khôi phục, các cạnh ngược là các vòng lặp: D33:398

## Instruction to IR (command-table)
- testl %edi, %edi: D34:152
- je 0xd: D34:153
- xorl %eax, %eax: D34:154
- cltd: D34:155
- movslq %edi, %rax: D34:157
- sarq $0x22, %rcx: D34:158
- pushq %rbp và các lần di chuyển frame không tạo gì: D34:162
- retq trả về rax: D34:163

## Failures and fixes (troubleshooting)
- percent_change tại 0, st_value như offset: D32:416
- grade là 48 byte, padding 66 90: D32:417
- bảng bắt đầu tại 0x10, addend: D32:421
- Listing có vẻ hợp lý trên dữ liệu: D33:517
- jmp rax và các khối chết: D33:519
- Tham số thứ ba, idivl ghi %rdx: D34:575, D34:198-202

## The two projects (comparison)
- Xây dựng: BI/README.md:3, MD/README.md:3
- Đầu vào: BI/README.md:5, MD/README.md:60
- Đầu ra: BI/README.md:5, MD/README.md:41
- Chạy: BI/README.md:27, BI/API.md:77, MD/README.md:24, MD/README.md:38
- Kiểm tra: BI/README.md:5, MD/README.md:3
- Thoát: BI/API.md:81, MD/README.md:41

## Project commands (command-table)
- --init, giai đoạn 1 thất bại có chủ ý: BI/README.md:15-18, MD/README.md:11-14
- --all --path --strict bộ chấm tích lũy: BI/README.md:25, MD/README.md:21
- inspect với --truth và --html: BI/README.md:27, BI/API.md:77
- diff với --json, tăng trưởng section: BI/README.md:28, BI/API.md:85
- decompile --ir --no-division-idioms: MD/solution/minidec/cli.py:102, MD/solution/minidec/cli.py:104
- verify --source --opt O1 --out: MD/README.md:38, MD/solution/minidec/cli.py:109-111

## Questions (qa)
- Oracle là một lượt quét tuyến tính: D33:117, D33:184
- Đích cạnh ngược dominate nguồn: D33:268
- do while khi header có cạnh ngược: D34:303
- grade tại -O1 mỗi case trả về một hằng số: D32:195
- Lượt đạt hành vi bao phủ lưới được khai báo trên một máy chủ: MD/README.md:62
