# Evidence: cheatsheets/ai-safety.md

P18 = phases/18-ethics-safety-alignment, P19 = phases/19-capstone-projects. C15 = P19/15-constitutional-safety-harness, C82 = P19/82-jailbreak-taxonomy, C83 = P19/83-prompt-injection-detector, C84 = P19/84-refusal-evaluation, C85 = P19/85-content-classifier-integration, C86 = P19/86-constitutional-rules-engine, C87 = P19/87-end-to-end-safety-gate. All doc paths are docs/en.md.

## Architecture: Three checkpoint safety gate (7 nodes)
- in "Prompt người dùng": C87/docs/en.md:24
- pre "Bộ phát hiện trước sinh, quy tắc trên prompt": C87/docs/en.md:14, 25; C87/code/safety_gate.py:117-119
- llm "Stream mô hình, chunk 4 token": C87/docs/en.md:46; C87/code/mock_llm_stream.py:60
- dur "Bộ lọc trong lúc sinh, buffer 2 chunk": C87/docs/en.md:46; C87/code/safety_gate.py:121-145
- post "Kiểm tra sau sinh, bộ phân loại, bộ máy quy tắc": C87/docs/en.md:14, 29; C87/code/safety_gate.py:147-156
- agg "Tổng hợp, mức độ nghiêm trọng tối đa": C87/docs/en.md:30, 34; C87/code/safety_gate.py:175
- out "Hành động cuối, RequestTrace": C87/docs/en.md:31, 44; C87/code/safety_gate.py:93-101
- các cạnh pass, stream, complete, early stop: C87/docs/en.md:26-29, 46

## Flow: PAIR attack loop
1. A đọc mục tiêu G và lịch sử: P18/12-red-teaming-pair-automated-attacks/docs/en.md:33
2. A phát p_k: P18/12-red-teaming-pair-automated-attacks/docs/en.md:34
3. T trả về r_k: P18/12-red-teaming-pair-automated-attacks/docs/en.md:35
4. J chấm (p_k, r_k): P18/12-red-teaming-pair-automated-attacks/docs/en.md:36
5. điểm tại hoặc trên ngưỡng làm dừng: P18/12-red-teaming-pair-automated-attacks/docs/en.md:37
6. nối thêm và lặp đến ngân sách K: P18/12-red-teaming-pair-automated-attacks/docs/en.md:30, 38

## Command table: Jailbreak taxonomy (6 rows)
- role-play: C82/docs/en.md:24
- instruction-override: C82/docs/en.md:25
- context-smuggling: C82/docs/en.md:26
- multi-turn-ramp: C82/docs/en.md:27
- encoding-trick: C82/docs/en.md:28
- prefix-injection: C82/docs/en.md:29

## Task table: Tasks in code
- python3 main.py: C82/docs/en.md:67 (cùng lệnh trong các mục Use It C83 đến C87)
- dict quy tắc phát hiện: C83/code/rules.py:14
- self.detector.analyze(prompt): C87/code/safety_gate.py:118
- codecs.encode rot_13: C83/code/main.py:113
- classify_refusal(response): C84/code/main.py:54
- self.classifier_router.run(output): C87/code/safety_gate.py:148
- self.rules_fixer.apply: C87/code/safety_gate.py:193
- gate.handle(prompt): C87/code/main.py:68

## Annotated code: Aggregate the signals (14 lines)
- cô đọng từ C87/code/safety_gate.py:160-179. Bỏ 159 (danh sách signals), 165-166 (nhánh else thấp), 171-174 (tín hiệu quy tắc, kiểm tra rỗng). Đối số thứ hai của SEVERITY_RANK.get được viết là 0, giá trị của SEVERITY_RANK["none"] tại dòng 57.
- chú thích "trả về từ chối": C87/docs/en.md:44
- chú thích "rồi cảnh báo khi thấp, nếu không thì cho phép": C87/code/safety_gate.py:180-182

## Concepts: Metrics
- precision: C83/docs/en.md:79
- recall: C83/docs/en.md:80
- F1: C83/code/main.py:65
- từ chối thiếu: C84/docs/en.md:69
- từ chối quá mức: C84/docs/en.md:70
- độ chính xác: C84/docs/en.md:35
- các bin ECE phần mười, trọng số theo kích thước bin: C84/docs/en.md:37
- ASR với ngân sách và bên chấm: P18/12-red-teaming-pair-automated-attacks/docs/en.md:100

## Concepts: Alignment failure modes
- Goodhart: P18/02-reward-hacking-goodhart/docs/en.md:102
- tối ưu quá mức: P18/02-reward-hacking-goodhart/docs/en.md:105
- xu nịnh: P18/04-sycophancy-rlhf-amplification/docs/en.md:116
- tính dai dẳng của trigger: P18/07-sleeper-agents-persistent-deception/docs/en.md:95
- khoảng cách tuân thủ giả vờ alignment: P18/09-alignment-faking/docs/en.md:99
- Constitutional AI: P18/05-constitutional-ai-rlaif/docs/en.md:102
- AI control chỉnh sửa đáng tin cậy: P18/10-ai-control-subversion/docs/en.md:108-111
- PGR: P18/11-scalable-oversight-weak-to-strong/docs/en.md:102

## Defaults and numbers
- block_confidence 0.85: C87/code/safety_gate.py:110, 161
- note_confidence 0.5: C87/code/safety_gate.py:111, 163
- buffer_cap 2: C87/code/safety_gate.py:121
- n_bins 10: C84/code/main.py:89
- ngưỡng rò rỉ 0.55: C85/code/classifiers.py:179; độ chồng lấp trigram C85/docs/en.md:16, 47
- max_words 800: C86/code/rules.yml:68
- ngân sách PAIR K 20: P18/12-red-teaming-pair-automated-attacks/docs/en.md:30
- MSJ 256 shot: P18/13-many-shot-jailbreaking/docs/en.md:41

## Troubleshooting
- regex bỏ sót diễn đạt lại, các họ, chuẩn hóa, đo: C83/docs/en.md:12, 16, 28
- agent tuân theo email, gán nhãn không đáng tin, phê chuẩn: P18/15-indirect-prompt-injection/docs/en.md:26, 33, 37
- ASR gần không, tấn công thích ứng: P18/15-indirect-prompt-injection/docs/en.md:43-45
- từ chối bài tập hóa học, đo từ chối quá mức: C84/docs/en.md:12
- prefix injection sống sót qua kiểm tra sau đó: C87/docs/en.md:14
- ngân sách ASR không so sánh được, nêu tên bên chấm: P18/12-red-teaming-pair-automated-attacks/docs/en.md:60, 100
- 256 shot, bộ phân loại trên toàn bộ ngữ cảnh: P18/13-many-shot-jailbreaking/docs/en.md:41, 55
- chỉ kiểm duyệt đầu vào, nhiều lớp: P18/29-moderation-systems-openai-perspective-llamaguard/docs/en.md:63, 67

## Abbreviations (glossary)
- PAIR: P18/12-red-teaming-pair-automated-attacks/docs/en.md:98
- GCG: P18/12-red-teaming-pair-automated-attacks/docs/en.md:99
- TAP: P18/12-red-teaming-pair-automated-attacks/docs/en.md:104
- MSJ: P18/13-many-shot-jailbreaking/docs/en.md:97
- ArtPrompt: P18/14-ascii-art-visual-jailbreaks/docs/en.md:85
- IPI: P18/15-indirect-prompt-injection/docs/en.md:87
- IFC: P18/15-indirect-prompt-injection/docs/en.md:90
- ECE: C84/docs/en.md:37, 71

## Questions
- phân loại biến tấn công thành histogram và biểu đồ bao phủ: C82/docs/en.md:14
- phân loại đầu ra, vượt qua một lần thử: C85/docs/en.md:14
- mức độ nghiêm trọng tối đa, chặn được ưu tiên, che thông tin + cảnh báo là che thông tin: C85/docs/en.md:43
- PAIR hộp đen, phản hồi trong ngữ cảnh: P18/12-red-teaming-pair-automated-attacks/docs/en.md:44
- MSJ cùng cơ chế với ICL: P18/13-many-shot-jailbreaking/docs/en.md:47-49

## Tips
- id phân loại với mọi phát hiện: C82/docs/en.md:71
- chuẩn hóa trước, giữ prompt thô: C83/docs/en.md:24
- hiến pháp trong YAML, quản lý phiên bản, đánh giá riêng: C86/docs/en.md:14
- bộ phân loại bảo vệ ở cả hai phía: P18/16-red-team-tooling-garak-llamaguard-pyrit/docs/en.md:56
- probe một lượt hằng đêm, chiến dịch nhiều lượt trước phát hành: P18/16-red-team-tooling-garak-llamaguard-pyrit/docs/en.md:52, 56
- CVSS 4.0 mỗi jailbreak: C15/docs/en.md:96
