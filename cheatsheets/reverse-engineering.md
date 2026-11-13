---
id: reverse-engineering
title: Reverse Engineering with rea
code: RE
subtitle: rea 6.7.0 với Ghidra 12.1.4: kiểm tra các binary, đọc các bản ghi Evidence và so sánh các bundle.
hue: 200
sources: manuals/reverse-engineering-101, phases/13-tools-and-protocols/32-program-anatomy-elf-from-scratch, phases/13-tools-and-protocols/33-disassembly-and-control-flow, phases/13-tools-and-protocols/34-lifting-to-pseudocode, phases/13-tools-and-protocols/35-evidence-confidence-and-unknowns, phases/13-tools-and-protocols/36-rebuild-and-prove-equal, phases/13-tools-and-protocols/37-the-reverse-engineering-landscape, phases/13-tools-and-protocols/38-calling-conventions-and-stack-frames, phases/13-tools-and-protocols/39-compiler-idioms-and-optimization, phases/13-tools-and-protocols/40-linking-loading-and-stripped-binaries, phases/13-tools-and-protocols/41-recovering-data-and-types, phases/13-tools-and-protocols/42-dynamic-analysis-of-your-own-program, phases/13-tools-and-protocols/43-bytecode-and-managed-formats, phases/13-tools-and-protocols/44-binary-diffing-and-symbolic-execution, phases/13-tools-and-protocols/45-ai-assisted-reverse-engineering
source_hash: 65dedcb05fc8fd0b
---

## Where rea stops and Ghidra starts
type: architecture
from: manuals/reverse-engineering-101/sections/1-1-rea-providers-and-evidence.md

```arch
node | cli | 1,1 | rea CLI | one question per call | client
node | mcp | 2,1 | rea MCP server | 207 tools, 6 prompts | client
node | session | 3,1 | BinarySession | one active target | process
node | art | 1,2 | rea-artifact-graph | no Ghidra needed | process
node | prov | 2,2 | GhidraProvider | analyzeHeadless and a socket | process
edge | cli | session | one question
edge | mcp | session | one session
edge | session | prov | bind Ghidra
edge | session | art | inspect
```

## One inspection, step by step
type: flow
from: manuals/reverse-engineering-101/sections/1-1-rea-providers-and-evidence.md, manuals/reverse-engineering-101/sections/3-1-inspect-artifact.md

1. **Bên gọi**: chạy `rea inspect-artifact fixtures/ledger-arm64-O1 --format json`. Không có Ghidra khởi động.
2. **rea-artifact-graph**: hash file với SHA-256 và phát hiện định dạng từ các magic byte.
3. **Manifest**: một nút và một occurrence, với `integrity_policy` đặt thành `fail`.
4. **Câu trả lời**: bản ghi Evidence trả về trong dưới một giây, không có Java.

## One binary, start to finish
type: annotated-code
lang: bash
from: manuals/reverse-engineering-101/sections/r-1-commands-and-tools.md

```bash
rea doctor --provider ghidra                        # is the provider healthy
rea inspect-artifact <path>                         # artifact graph of the file, no Ghidra
rea analyze <path> --provider ghidra                # segments, procedure and string counts
rea function <path> <name> --provider ghidra        # the dossier of one procedure
rea decompile <path> <name> --provider ghidra       # pseudocode of one procedure
```

## Work with Evidence bundles
type: task-table
from: manuals/reverse-engineering-101/sections/r-1-commands-and-tools.md

| Tác vụ | Mã |
|---|---|
| Liệt kê các bản ghi của một bundle không có payload | `rea inspect-evidence-bundle '{"path":"<bundle>", "detail": "summary"}'` |
| Ghi một bản sao chuẩn tắc với các khóa được sắp xếp | `rea evidence-export <bundle> <out>` |
| Xác thực mọi id bản ghi và manifest của một bundle | `rea evidence-import <bundle>` |
| So sánh hai bundle theo tư cách thành viên bản ghi | `rea compare <left> <right>` |
| Ánh xạ một địa chỉ ảo đến một offset file | `rea address-to-file-offset <path> <address> --provider ghidra` |

## Ask rea one question
type: task-table
from: manuals/reverse-engineering-101/sections/1-1-rea-providers-and-evidence.md

| Tác vụ | Mã |
|---|---|
| Kiểm tra Ghidra và môi trường | `rea doctor --provider ghidra --format json --filter-output healthy,environment_healthy,scope,scope_checks` |
| Liệt kê các khả năng | `rea capabilities --format json` |
| Kiểm tra một artifact | `rea inspect-artifact fixtures/ledger-arm64-O1 --format json` |
| Kiểm tra một bố cục Mach-O trên macOS | `rea inspect-macho` |

## Commands and environment variables
type: command-table
from: manuals/reverse-engineering-101/sections/1-1-rea-providers-and-evidence.md, manuals/reverse-engineering-101/capture/README.md

| Lệnh | Chức năng |
|---|---|
| `rea function` | Gọi `analyze_function` cho một hồ sơ mỗi thủ tục |
| `rea decompile` | Gọi `procedure_pseudo_code` cho mã giả |
| `rea analyze` | Gọi `binary_overview` cho toàn bộ binary |
| `GHIDRA_INSTALL_DIR` | Thư mục cài Ghidra, nếu không đường dẫn Homebrew |

## Pins and limits
type: defaults
from: manuals/reverse-engineering-101/README.md, manuals/reverse-engineering-101/capture/README.md, manuals/reverse-engineering-101/sections/1-1-rea-providers-and-evidence.md, manuals/reverse-engineering-101/sections/3-1-inspect-artifact.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| rea | 6.7.0 | Phiên bản package `rea-agents` |
| Ghidra | 12.1.4 | Bản build PUBLIC |
| JDK | OpenJDK 21.0.12.1 | `JAVA_HOME` hoặc đường dẫn Homebrew |
| Lần gọi Ghidra một lần | 7 đến 9 s | Import vào một dự án mới |
| `integrity_policy` | fail | Tham số của `inspect-artifact` |

## Troubleshooting
type: troubleshooting
from: manuals/reverse-engineering-101/sections/r-1-commands-and-tools.md, manuals/reverse-engineering-101/sections/1-1-rea-providers-and-evidence.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| `rea doctor` thất bại một kiểm tra | Thiếu rea 6.7.0, Ghidra 12.1.4 hoặc JDK 21 | Cài phiên bản được ghim và chạy lại `rea doctor` |
| Lần gọi Ghidra đầu tiên mất 7 đến 9 s | Ghidra import file vào một dự án mới | Giữ một phiên MCP mở |
| `inspect-binary-layout` trả về `capability_unavailable` | Nó sử dụng profile pwntools, chỉ Linux x64 | Chạy nó trên Linux x64, hoặc sử dụng `rea inspect-macho` trên macOS |

## Questions and answers
type: qa
from: manuals/reverse-engineering-101/sections/1-1-rea-providers-and-evidence.md, manuals/reverse-engineering-101/sections/3-1-inspect-artifact.md

- **`inspect-artifact` có cần Ghidra không?** Không. Nó trả về trong dưới một giây, không có Java.
- **Lệnh nào cho mã giả của một hàm?** `rea decompile`, gọi `procedure_pseudo_code`.
- **Lần gọi đầu tiên trên một file mới là gì?** Chạy `rea inspect-artifact`. Nó không cần engine.

## Tips
type: tips
from: manuals/reverse-engineering-101/sections/1-1-rea-providers-and-evidence.md

- Yêu cầu rea một bản ghi Evidence, và đọc listing của chính Ghidra khi bạn nghi ngờ nó.
- Sử dụng CLI cho một câu hỏi và máy chủ MCP cho một phiên nhiều câu hỏi.
- Dự kiến 7 đến 9 s cho câu hỏi Ghidra đầu tiên trên một file, và mili giây sau đó.
