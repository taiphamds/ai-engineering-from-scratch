---
id: re-from-scratch-tools
title: Binary Analysis Tools from Scratch
code: BA
subtitle: Đọc ELF và Mach-O, giải mã x86-64, xây dựng CFG, nâng lên C và chứng minh nó. Chỉ Python stdlib.
hue: 28
sources: phases/13-tools-and-protocols/32-program-anatomy-elf-from-scratch, phases/13-tools-and-protocols/33-disassembly-and-control-flow, phases/13-tools-and-protocols/34-lifting-to-pseudocode, projects/binary-inspector, projects/mini-decompiler
source_hash: 41d66339fce016da
---

## From bytes to checked C
type: architecture
from: phases/13-tools-and-protocols/32-program-anatomy-elf-from-scratch/docs/en.md, phases/13-tools-and-protocols/33-disassembly-and-control-flow/docs/en.md, phases/13-tools-and-protocols/34-lifting-to-pseudocode/docs/en.md, projects/mini-decompiler/README.md

```arch
node | obj | 1,1 | Object file | ledger.c built by clang | store
node | elf | 2,1 | ELF reader | sections, symbols, rela | process
node | dec | 3,1 | Decoder | REX, ModRM, SIB | process
node | cfg | 4,1 | CFG | blocks, dominators | process
node | ir | 4,2 | Lifter | IR, flags variable | process
node | ssa | 3,2 | SSA | phi, rename | process
node | opt | 2,2 | Simplify | substitute, dead code | process
node | c | 1,2 | Structure | if, while, do while | model
edge | obj | elf | bytes
edge | elf | dec | function bytes
edge | dec | cfg | instructions
edge | cfg | ir |
edge | ir | ssa |
edge | ssa | opt |
edge | opt | c | C text
```

## Run the lessons
type: command-table
from: phases/13-tools-and-protocols/32-program-anatomy-elf-from-scratch/docs/en.md, phases/13-tools-and-protocols/33-disassembly-and-control-flow/docs/en.md, phases/13-tools-and-protocols/34-lifting-to-pseudocode/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `python3 code/main.py` (32) | Header, các section, symbol, relocation, bản đồ |
| `python3 code/main.py <object>` (32) | Đọc một file. Chọn ELF hoặc Mach-O |
| `python3 code/main.py` (33) | Một báo cáo JSON cho mọi fixture |
| `python3 code/main.py disasm <object>` | Listing với các đích relocation |
| `python3 code/main.py cfg <object> <function>` | Phân tích một hàm |
| `python3 code/main.py` (34) | IR, SSA, mã giả cạnh Ghidra |
| `python3 -m unittest discover -s code/tests -v` | Bộ kiểm thử các bài học 32 và 34 |
| `python3 code/tests/test_main.py` | Bộ kiểm thử bài học 33 |

## ELF64 record formats
type: task-table
from: phases/13-tools-and-protocols/32-program-anatomy-elf-from-scratch/docs/en.md

| Tác vụ | Mã |
|---|---|
| Header sau e_ident, offset 16 | `"<HHIQQQIHHHHHH"` |
| Header section, 64 byte | `<IIQQQQIIQQ` |
| Symbol, 24 byte | `<IBBHQQ` |
| Bản ghi Rela, 24 byte | `<QQq` |
| Header chương trình, 56 byte | `<IIQQQQQQ` |
| Chỉ số symbol của r_info | `ELF64_R_SYM(i)` là `i >> 32` |
| Kiểu của r_info | `ELF64_R_TYPE(i)` là `i & 0xffffffff` |
| Symbol Mach-O, 16 byte | `nlist_64` không có trường kích thước |

## Address arithmetic
type: concepts
from: phases/13-tools-and-protocols/32-program-anatomy-elf-from-scratch/docs/en.md, phases/13-tools-and-protocols/33-disassembly-and-control-flow/docs/en.md, phases/13-tools-and-protocols/34-lifting-to-pseudocode/docs/en.md

- **Các byte hàm**: offset file là `sh_offset + st_value - sh_addr`. Độ dài là `st_size`.
- **R_X86_64_PC32**: linker ghi `S + A - P` vào trường.
- **R_X86_64_64**: `S + A`. **R_X86_64_PLT32**: `L + A - P`.
- **Đích RIP**: addend cộng 4. `.rodata+0x10` trên một `lea` nghĩa là `.rodata+0x14`.
- **PT_LOAD**: offset file là `p_offset + (address - p_vaddr)`.
- **Kích thước Mach-O**: symbol tiếp theo trong cùng section trừ symbol này.
- **Chia cho 10**: `0x66666667` với dịch 34. Sai số 6 tối đa là 8.

## Read an object in Python
type: annotated-code
lang: python
from: phases/13-tools-and-protocols/32-program-anatomy-elf-from-scratch/docs/en.md, phases/13-tools-and-protocols/32-program-anatomy-elf-from-scratch/code/main.py

```python
from main import ElfFile, MachOFile, FIXTURES
elf = ElfFile.from_path(FIXTURES / "ledger-x86_64-O1.o")
elf.header.e_shoff, elf.header.e_shnum      # 0x428 and 11 headers
elf.function_span("percent_change")         # 16 bytes at 0x40
elf.function_bytes("percent_change")        # 85 ff 74 09 ...
elf.relocations_for(".text")                # 3 R_X86_64_PC32 records
elf.file_offset_map()                       # 3 gaps of alignment
tiny = ElfFile.from_path(FIXTURES / "tiny-x86_64")
tiny.address_to_file_offset(0x4000b0)       # 0xb0 through PT_LOAD
macho = MachOFile.from_path(FIXTURES / "ledger-arm64-O1.o")
macho.function_span("_percent_change")      # 24 bytes at 648
```

## Sweep or descent: grade at -O0
type: comparison
from: phases/13-tools-and-protocols/33-disassembly-and-control-flow/docs/en.md

| Yếu tố | Quét tuyến tính | Duyệt đệ quy | Duyệt với bảng |
|---|---|---|---|
| Các chỉ thị | 34 | 25 | 33 |
| Các khối | 9 | 3 | 8 |
| Các cạnh | 7 | 2 | 11 |
| Thất bại | dữ liệu được giải mã thành mã | dừng tại `jmpq *%rax` | không có gì |
| Sử dụng cho | đồng thuận oracle | những byte nào chạy | CFG đầy đủ |

## Analyze a new object
type: flow
from: phases/13-tools-and-protocols/33-disassembly-and-control-flow/docs/en.md

1. **Oracle**: so sánh bộ giải mã với `llvm-objdump -d` trước.
2. **Duyệt**: đi từ mọi symbol hàm. Đọc `unresolved`.
3. **Các bảng**: khớp mẫu bảng và relocation của nó cho mỗi bước nhảy gián tiếp.
4. **Các byte**: các byte mà chỉ lượt quét nhận là padding hoặc dữ liệu.
5. **CFG**: xây dựng nó với các bảng đã khôi phục. Mỗi cạnh ngược là một vòng lặp.

## Instruction to IR
type: command-table
from: phases/13-tools-and-protocols/34-lifting-to-pseudocode/docs/en.md

| Lệnh | Chức năng |
|---|---|
| `testl %edi, %edi` | `flags = test(edi, edi)` |
| `je 0xd` | `if je(flags) goto 0xd else goto 0x4` |
| `xorl %eax, %eax` | `eax = 0` |
| `cltd` | `edx = signfill(eax)` |
| `movslq %edi, %rax` | `rax = sext64(edi)` |
| `sarq $0x22, %rcx` | `rcx = rcx >>s 34` |
| `pushq %rbp` và các lần di chuyển frame | không có gì, quản lý frame |
| `retq` | `return rax` |

## Failures and fixes
type: troubleshooting
span: 2
from: phases/13-tools-and-protocols/32-program-anatomy-elf-from-scratch/docs/en.md, phases/13-tools-and-protocols/33-disassembly-and-control-flow/docs/en.md, phases/13-tools-and-protocols/34-lifting-to-pseudocode/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| "`percent_change` ở 0" | `st_value` được dùng như một offset file | Sử dụng `sh_offset + st_value - sh_addr`, ở đây `0x40` |
| "`grade` là 48 byte" | Padding `66 90` được tính là mã | `st_size` là 46. Padding không thuộc symbol nào |
| "bảng bắt đầu tại `0x10`" | Addend được đọc như offset đích | Cộng 4 byte vào cuối chỉ thị: `0x14` |
| Một listing có vẻ hợp lý trên một bảng dữ liệu | Quét tuyến tính giải mã dữ liệu thành mã | Duyệt từ symbol không nhận byte dữ liệu nào |
| "jmp rax" và các khối chết | Bước nhảy gián tiếp không có bảng | Đọc các đích từ `.rela.rodata` và kiểm tra giới hạn |
| Decompiler báo cáo một tham số thứ ba | `idivl` ghi `%rdx` và độ rộng trả về là một phỏng đoán | Đọc trước ghi trên một thanh ghi đối số là một tham số |

## The two projects
type: comparison
span: 2
from: projects/binary-inspector/README.md, projects/binary-inspector/API.md, projects/mini-decompiler/README.md

| Yếu tố | binary-inspector | mini-decompiler |
|---|---|---|
| Xây dựng | Bộ kiểm tra tĩnh cho ELF, PE/COFF, Mach-O | Decompiler cho một tập con x86-64 |
| Đầu vào | Object ELF64, object COFF, image PE32+, Mach-O 64 | Object ELF64 `ET_REL` được clang build |
| Đầu ra | Báo cáo JSON, bản đồ byte HTML, diff build | C có cấu trúc và `report.json` |
| Chạy | `python3 cli.py inspect <file> --json report.json` | `python3 -m minidec verify <object> --source <source>` |
| Kiểm tra | Các điểm bắt đầu hàm được chấm với precision và recall | Các byte được mask và một lưới hành vi |
| Thoát | 2 với `error: <message>` trên một file không hợp lệ | 0 khi `pass` hoặc `behaviour-only`, nếu không 1 |

## Project commands
type: command-table
span: 2
from: projects/binary-inspector/README.md, projects/binary-inspector/API.md, projects/mini-decompiler/README.md, projects/mini-decompiler/solution/minidec/cli.py

| Lệnh | Chức năng |
|---|---|
| `python3 scripts/project_test.py <project> --init learning-artifacts/<project>` | Tạo workspace. Giai đoạn 1 thất bại có chủ ý |
| `python3 scripts/project_test.py <project> --all --path learning-artifacts/<project> --strict` | Chạy bộ chấm tích lũy |
| `python3 cli.py inspect <stripped> --truth <unstripped> --html report.html` | Chấm các điểm bắt đầu hàm đối chiếu với bản build chưa strip |
| `python3 cli.py diff <old> <new> --json diff.json` | Tăng trưởng section, các symbol di chuyển, các import thay đổi |
| `python3 -m minidec decompile <object> --ir --no-division-idioms` | Hiển thị IR và SSA, giữ phép nhân magic |
| `python3 -m minidec verify <object> --source <source> --opt O1 --out <dir>` | Biên dịch lại, so sánh các byte, chạy lưới |

## Questions
type: qa
from: phases/13-tools-and-protocols/33-disassembly-and-control-flow/docs/en.md, phases/13-tools-and-protocols/34-lifting-to-pseudocode/docs/en.md, phases/13-tools-and-protocols/32-program-anatomy-elf-from-scratch/docs/en.md, projects/mini-decompiler/README.md

- **Tại sao oracle đồng thuận với lượt quét trên bẫy?** `llvm-objdump` cũng là một lượt quét tuyến tính.
- **Khi nào một cạnh là cạnh ngược?** Đích của nó dominate nguồn của nó. Nó đánh dấu một vòng lặp.
- **Tại sao `do while` trong `total` tại -O1?** Header cũng là khối có cạnh ngược.
- **Tại sao không có bảng nhảy trong `grade` tại -O1?** Mỗi case trả về một hằng số. Một bảng giá trị đã thay thế các bước nhảy.
- **Một lượt đạt hành vi có chứng minh tương đương không?** Không. Nó bao phủ lưới được khai báo trên một máy chủ.
