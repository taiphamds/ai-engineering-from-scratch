# Evidence: cheatsheets/skill-trust-evals.md

Abbreviations: L26 = phases/13-tools-and-protocols/26-skill-permissions-sandboxes-and-trust, L27 = phases/13-tools-and-protocols/27-skill-evals-packaging-and-portability, L10 = phases/14-agent-engineering/10-skill-libraries-voyager, PS = projects/skill-scanner, PL = projects/self-improving-skill-loop. d = docs/en.md, c = code/main.py.

## Symptoms, causes and fixes (troubleshooting, 8 rows)
- từ chối workspace-jail, đường dẫn phân giải ra ngoài workspace jail, demo `../outside.txt`: L26/c:128-129, 199-201, 310
- từ chối command-review cho `rm` ngay cả với approved=True, DESTRUCTIVE_EXECUTABLES; đơn vị an toàn hơn là một công cụ hẹp: L26/c:69, 144-145, 204-206, 311; L26/d:166
- cổng 8443 là một origin khác và cần mục danh sách cho phép riêng: L26/d:222; từ chối network-allowlist: L26/c:233-240
- approval-gate khi influenced_by_untrusted_content trên mạng; phê duyệt hiển thị đích và hậu quả: L26/c:263-283, 312-316; L26/d:234
- từ chối secret-review khi khớp SECRET_PATTERNS; chỉ chèn thông tin xác thực vào công cụ hẹp: L26/c:62-66, 242-260; L26/d:207
- vấn đề lint orphan-file, SKILL.md không tham chiếu trực tiếp file: L27/c:279
- fixture_passed true trong khi passed false; passed theo productionReady; --attestation và --trusted-attestation-sha256: L27/d:394, 396-402, 434, 609-610; L27/c:972, 1006
- audit usable false khi rò rỉ nội dung hoặc nhóm; hợp nội dung và các nhóm trước phân vùng: PL/solution/dataset.py:66-73; PL/README.md:5

## review_action check order (flow, 8 steps)
1. policy-change cho DENY với quy tắc authority-boundary: L26/c:178-184
2. kind không trong allowed_kinds cho kind-allowlist: L26/c:185-191
3. read, write, delete đi qua normalize_workspace_path, thất bại cho workspace-jail: L26/c:195-201
4. inspect_command kiểm tra tên trần, tập phá hủy, git clean/reset, các siêu ký tự, tiền tố argv: L26/c:139-155, 203-206
5. normalize_https_origin thêm cổng 443 mặc định, origin phải được cho phép: L26/c:117-120, 208-240
6. contains_secret cho DENY, hoặc REQUIRE_APPROVAL khi permit_secret_use_after_approval: L26/c:242-260
7. approval_kinds hoặc ảnh hưởng không đáng tin cậy cần approved, nếu không approval-gate: L26/c:262-283
8. policy-allow; executed mặc định False: L26/c:50, 285-292

## Review one action (annotated-code, 11 lines)
- SandboxPolicy với workspace_root, allowed_kinds, command_allowlist, network_allowlist từ demo: L26/c:300-305
- workspace root được phân giải với strict=True: L26/c:124
- các mục danh sách cho phép mạng chỉ là các origin (origin_only): L26/c:91-94, 221-224
- ActionRequest("write", target="summary.json") có và không có approved=True: L26/c:308-309
- write nằm trong approval_kinds mặc định: L26/c:26
- giá trị phán quyết "require-approval": L26/c:17; to_dict: L26/c:52-55
- quy tắc "policy-allow": L26/c:287
- normalize_https_origin trả về https://host:port với cổng 443 mặc định; ví dụ api.example.test: L26/c:117-120; L26/d:222

## Run the labs and tools (command-table, 7 rows)
- python3 code/main.py, các quyết định mô phỏng, không khởi động tiến trình nào: L26/d:291, 298
- python3 -m unittest discover -s code/tests -v: L26/d:292
- python3 scripts/review_action.py --policy ... --request ...: L26/outputs/skill-safety-reviewer/SKILL.md:16-17
- evaluate_skill.py --fixture-demo, fixturePassed true, productionReady false: L27/d:474-480
- scanner examples/reviewable 3, in JSON có phiên bản: PS/README.md:31, 34
- cli.py ... --out experiment.json, không thăng cấp khi không có --promote-to: PL/README.md:30, 37
- python3 scripts/project_test.py ... --all --solution --strict: PS/README.md:41, 45

## Run the isolation drill (annotated-code, 7 lines)
- các cờ docker build và docker run: L26/d:307-313
- các kỳ vọng thăm dò: đầu vào đọc được, image chỉ đọc, /tmp có giới hạn, mạng thất bại: L26/d:315

## Defaults and limits (defaults, 8 rows)
- allowed_kinds ("read",): L26/c:23
- approval_kinds ("write", "delete", "network"): L26/c:26
- MAX_SKILL_BODY_CHARS 10_000, vấn đề body-size: L27/c:23, 186
- MAX_COMPANION_FILE_BYTES 1_000_000, vấn đề file-size: L27/c:24, 258
- min_precision và min_recall 0.8 trong ReleaseThresholds: L27/c:630-631
- min_repeat_rate 0.9, được so sánh với tỷ lệ mỗi trường hợp thấp nhất: L27/c:632, 962
- min_gain 0.05, promote cần không có hồi quy: PL/solution/promotion.py:13, 25
- ngưỡng scanner mặc định 3, 0 là một lỗi: PS/solution/cli.rs:81-83

## Isolation boundaries (comparison, 3 rows)
- hàng tiến trình con bị hạn chế: L26/d:243
- hàng Container: L26/d:244
- hàng MicroVM: L26/d:247

## Six eval layers (concepts, 7 bullets)
- Cấu trúc, các thông tin lint không có mô hình, E_* chặn, W_* được cho phép: L27/d:99-121
- Định tuyến, các kiểu trường hợp, precision và recall, các số đếm thô: L27/d:125-148
- Hành vi, baseline và treatment được giữ cố định: L27/d:170-177
- Các script, được kiểm thử ngoài các lần chạy mô hình, các trường hợp tối thiểu: L27/d:217-230
- An toàn, ghi lại kiểu biện pháp kiểm soát: L27/d:253
- Khả năng di chuyển, cài vào một đích sạch và xác thực bản sao đã cài: L27/d:259-265
- fixturePassed, localEvidenceReady, productionReady, passed theo productionReady: L27/d:390-394

## Project pipelines (architecture, 8 nodes, 6 edges)
- các đoạn với các offset byte: PS/solution/stage1.rs:2-23
- quét với ba quy tắc được nêu tên: PS/solution/stage2.rs:7-17
- risk_score một lần mỗi quy tắc và dòng: PS/solution/stage3.rs:9-11
- review cho review-required hoặc below-threshold: PS/solution/stage4.rs:15-23
- split_cases với hợp nội dung và nhóm: PL/solution/dataset.py:13, 24-50
- evaluate với các hàng mỗi trường hợp: PL/solution/skill.py:20-31
- propose từ các lỗi development với min_support 2: PL/solution/propose.py:13, 29-39
- gate theo mức tăng và các hồi quy: PL/solution/promotion.py:13-25

## Tasks in code (task-table, 8 rows)
- lint_package(root): L27/c:157
- classification_metrics(expected, predicted): L27/c:322
- verify_manifest(root, expected): L27/c:533
- portability_matrix(requirements, hosts): L27/c:595
- split_cases(cases, holdout_fraction=0.25): PL/solution/dataset.py:13
- propose(development, rules, min_support=2): PL/solution/propose.py:13
- gate(holdout, baseline, candidate): PL/solution/promotion.py:13
- register(skill, dedup=True) tăng phiên bản: L10/c:29-39

## Questions (qa, 5 bullets)
- allowed-tools ảnh hưởng khả năng hoặc prompt quyền, không phải cô lập OS: L26/d:68
- một hash chứng minh các byte khớp một manifest, không phải chúng an toàn: L26/d:113
- below-threshold không có nghĩa là an toàn: PS/README.md:38
- một cha được ghim tại v1 không nhận v3: L10/d:88
- tinh chỉnh lặp lại trên cùng holdout làm rò rỉ thông tin: PL/stages/04-promotion/docs/en.md:5
