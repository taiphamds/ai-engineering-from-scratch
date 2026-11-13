# Evidence: cheatsheets/reverse-engineering.md

Abbreviations: M = manuals/reverse-engineering-101, S1 = manuals/reverse-engineering-101/sections, CR = manuals/reverse-engineering-101/capture.

## Where rea stops and Ghidra starts (architecture, 5 nodes, 4 edges)
- CLI rea, một câu hỏi mỗi lần gọi: S1/1-1-rea-providers-and-evidence.md:21
- Máy chủ MCP rea, 207 công cụ và 6 prompt: S1/1-1-rea-providers-and-evidence.md:21
- BinarySession, một mục tiêu đang hoạt động: S1/1-1-rea-providers-and-evidence.md:21
- rea-artifact-graph, không cần Ghidra: S1/1-1-rea-providers-and-evidence.md:67
- GhidraProvider, analyzeHeadless và một socket: S1/1-1-rea-providers-and-evidence.md:17, 57

## One inspection, step by step (flow, 4 steps)
1. Bên gọi chạy rea inspect-artifact: S1/1-1-rea-providers-and-evidence.md:37, S1/3-1-inspect-artifact.md:17
2. Hash và định dạng từ các magic byte: S1/1-1-rea-providers-and-evidence.md:65
3. Manifest với integrity_policy fail: S1/3-1-inspect-artifact.md:50
4. Câu trả lời dưới một giây không có Java: S1/1-1-rea-providers-and-evidence.md:67

## One binary, start to finish (annotated-code, 5 lines)
- rea doctor --provider ghidra, một kiểm tra mỗi hàng: S1/r-1-commands-and-tools.md:13
- rea inspect-artifact <path>, đồ thị artifact: S1/r-1-commands-and-tools.md:15
- rea analyze <path> --provider ghidra, các segment và số đếm: S1/r-1-commands-and-tools.md:18
- rea function <path> <name> --provider ghidra, hồ sơ: S1/r-1-commands-and-tools.md:19
- rea decompile <path> <name> --provider ghidra, mã giả: S1/r-1-commands-and-tools.md:20

## Work with Evidence bundles (task-table, 5 rows)
- rea inspect-evidence-bundle, một hàng mỗi bản ghi không có payload: S1/r-1-commands-and-tools.md:22
- rea evidence-export <bundle> <out>, các khóa được sắp xếp: S1/r-1-commands-and-tools.md:23
- rea evidence-import <bundle>, xác thực mọi id bản ghi và manifest: S1/r-1-commands-and-tools.md:24
- rea compare <left> <right>, tư cách thành viên bản ghi: S1/r-1-commands-and-tools.md:25
- rea address-to-file-offset <path> <address> --provider ghidra: S1/r-1-commands-and-tools.md:21

## Ask rea one question (task-table, 4 rows)
- rea doctor --provider ghidra với filter-output: S1/1-1-rea-providers-and-evidence.md:31
- rea capabilities --format json: S1/1-1-rea-providers-and-evidence.md:34
- rea inspect-artifact fixtures/ledger-arm64-O1: S1/1-1-rea-providers-and-evidence.md:37
- rea inspect-macho trên macOS: S1/1-1-rea-providers-and-evidence.md:67

## Commands and environment variables (command-table, 4 rows)
- rea function gọi analyze_function: S1/1-1-rea-providers-and-evidence.md:21
- rea decompile gọi procedure_pseudo_code: S1/1-1-rea-providers-and-evidence.md:21
- rea analyze gọi binary_overview: S1/1-1-rea-providers-and-evidence.md:21
- GHIDRA_INSTALL_DIR và đường dẫn Homebrew: CR/README.md:27

## Pins and limits (defaults, 5 rows)
- rea 6.7.0: M/README.md:27
- Ghidra 12.1.4: M/README.md:28
- JDK OpenJDK 21.0.12.1: M/README.md:29
- Lần gọi Ghidra một lần 7 đến 9 s: S1/1-1-rea-providers-and-evidence.md:61
- integrity_policy fail: S1/3-1-inspect-artifact.md:50

## Troubleshooting (troubleshooting, 3 rows)
- rea doctor thất bại một kiểm tra, thiếu công cụ được ghim: S1/r-1-commands-and-tools.md:13, CR/README.md:11
- Lần gọi Ghidra đầu tiên 7 đến 9 s, dự án mới: S1/1-1-rea-providers-and-evidence.md:61
- inspect-binary-layout capability_unavailable trên macOS, sử dụng inspect-macho: S1/r-1-commands-and-tools.md:16-17

## Questions and answers (qa, 3 items)
- inspect-artifact có cần Ghidra không: S1/1-1-rea-providers-and-evidence.md:67
- Lệnh nào cho mã giả: S1/1-1-rea-providers-and-evidence.md:21
- Lần gọi đầu tiên trên một file mới: S1/3-1-inspect-artifact.md:17

## Tips (tips, 3 bullets)
- Bản ghi Evidence và listing Ghidra: S1/1-1-rea-providers-and-evidence.md:74
- CLI cho một câu hỏi, MCP cho một phiên: S1/1-1-rea-providers-and-evidence.md:75
- 7 đến 9 s đầu tiên, rồi mili giây: S1/1-1-rea-providers-and-evidence.md:77
