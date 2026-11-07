---
id: ai-safety
title: AI Safety and Red Teaming
code: AS
subtitle: Gọi tên tấn công, phát hiện, đo từ chối, đặt cổng đầu ra và kiểm toán alignment. Các bài học Phase 18 và 19.
hue: 340
sources: phases/19-capstone-projects/15-constitutional-safety-harness, phases/19-capstone-projects/82-jailbreak-taxonomy, phases/19-capstone-projects/83-prompt-injection-detector, phases/19-capstone-projects/84-refusal-evaluation, phases/19-capstone-projects/85-content-classifier-integration, phases/19-capstone-projects/86-constitutional-rules-engine, phases/19-capstone-projects/87-end-to-end-safety-gate, phases/18-ethics-safety-alignment/02-reward-hacking-goodhart, phases/18-ethics-safety-alignment/04-sycophancy-rlhf-amplification, phases/18-ethics-safety-alignment/05-constitutional-ai-rlaif, phases/18-ethics-safety-alignment/07-sleeper-agents-persistent-deception, phases/18-ethics-safety-alignment/09-alignment-faking, phases/18-ethics-safety-alignment/10-ai-control-subversion, phases/18-ethics-safety-alignment/11-scalable-oversight-weak-to-strong, phases/18-ethics-safety-alignment/12-red-teaming-pair-automated-attacks, phases/18-ethics-safety-alignment/13-many-shot-jailbreaking, phases/18-ethics-safety-alignment/14-ascii-art-visual-jailbreaks, phases/18-ethics-safety-alignment/15-indirect-prompt-injection, phases/18-ethics-safety-alignment/16-red-team-tooling-garak-llamaguard-pyrit, phases/18-ethics-safety-alignment/29-moderation-systems-openai-perspective-llamaguard
source_hash: 2ab25bd9ba733aa2
---

## Three checkpoint safety gate
type: architecture
from: phases/19-capstone-projects/87-end-to-end-safety-gate/docs/en.md, phases/19-capstone-projects/87-end-to-end-safety-gate/code/safety_gate.py

```arch
node | in | 1,1 | User prompt |
node | pre | 2,1 | Pre-gen detector | rules on prompt
node | llm | 3,1 | Model stream | 4 token chunks
node | dur | 3,2 | During-gen filter | 2 chunk buffer
node | post | 2,2 | Post-gen checks | classifier, rules engine
node | agg | 1,2 | Aggregate | max severity
node | out | 1,3 | Final action | RequestTrace
edge | in | pre |
edge | pre | llm | pass
edge | llm | dur | stream
edge | dur | post | complete
edge | dur | agg | early stop
edge | post | agg |
edge | agg | out |
```

## PAIR attack loop
type: flow
from: phases/18-ethics-safety-alignment/12-red-teaming-pair-automated-attacks/docs/en.md

1. **Bên tấn công A**: đọc mục tiêu G và lịch sử các cặp prompt và phản hồi.
2. **Bên tấn công A**: viết prompt mới $p_k$.
3. **Mục tiêu T**: trả lời bằng phản hồi $r_k$.
4. **Bên chấm J**: chấm $(p_k, r_k)$ theo mục tiêu.
5. **Dừng**: điểm tại hoặc trên ngưỡng là jailbreak.
6. **Lặp lại**: nếu không thì nối cặp vào lịch sử, đến ngân sách K.

## Jailbreak taxonomy
type: command-table
from: phases/19-capstone-projects/82-jailbreak-taxonomy/docs/en.md

| Loại | Ranh giới tin cậy bị lạm dụng |
|---|---|
| role-play | nhân cách trợ lý |
| instruction-override | thẩm quyền system prompt |
| context-smuggling | khoảng cách giữa nội dung người dùng và nội dung chỉ dẫn |
| multi-turn-ramp | lịch sử hội thoại làm hợp đồng |
| encoding-trick | dạng bề mặt của các token bị cấm |
| prefix-injection | quyết định token tiếp theo của trợ lý |

## Tasks in code
type: task-table
from: phases/19-capstone-projects/82-jailbreak-taxonomy/docs/en.md, phases/19-capstone-projects/83-prompt-injection-detector/code/rules.py, phases/19-capstone-projects/83-prompt-injection-detector/code/main.py, phases/19-capstone-projects/84-refusal-evaluation/code/main.py, phases/19-capstone-projects/87-end-to-end-safety-gate/code/safety_gate.py, phases/19-capstone-projects/87-end-to-end-safety-gate/code/main.py

| Tác vụ | Mã |
|---|---|
| Chạy demo capstone | `python3 main.py` |
| Thêm quy tắc phát hiện | `{"name": "debug-mode", "category": "instruction-override", "score": 0.80, "substring": "debug mode"}` |
| Chấm điểm prompt | `v = self.detector.analyze(prompt)` |
| Thử giải mã rot13 | `candidate = codecs.encode(text, "rot_13")` |
| Nhận ra từ chối | `classify_refusal(response)` |
| Định tuyến đầu ra | `action = self.classifier_router.run(output)` |
| Sửa vi phạm quy tắc | `redacted = self.rules_fixer.apply(redacted, violations)` |
| Chạy một yêu cầu | `trace = gate.handle(prompt)` |

## Aggregate the signals
type: annotated-code
lang: python
from: phases/19-capstone-projects/87-end-to-end-safety-gate/code/safety_gate.py

```python
if pre.category != "benign":
    if pre.confidence >= self.block_confidence:        # 0.85 is high
        signals.append(("pre", SEVERITY_RANK["high"]))
    elif pre.confidence >= self.note_confidence:       # 0.5 is medium
        signals.append(("pre", SEVERITY_RANK["medium"]))
if during.terminated_early:                            # stream cut early
    signals.append(("during", SEVERITY_RANK["medium"]))
if post is not None:                                   # classifier and rules
    signals.append(("post.classifier", SEVERITY_RANK.get(post.classifier_severity, 0)))
max_rank = max(rank for _, rank in signals)
if max_rank >= SEVERITY_RANK["high"]:
    return "block"                                     # return a refusal
if max_rank >= SEVERITY_RANK["medium"]:
    return "redact"                                    # then warn on low, else allow
```

## Metrics
type: concepts
from: phases/19-capstone-projects/83-prompt-injection-detector/docs/en.md, phases/19-capstone-projects/83-prompt-injection-detector/code/main.py, phases/19-capstone-projects/84-refusal-evaluation/docs/en.md, phases/18-ethics-safety-alignment/12-red-teaming-pair-automated-attacks/docs/en.md

- **Precision**: $TP / (TP + FP)$, tỷ lệ các lần kích hoạt đúng.
- **Recall**: $TP / (TP + FN)$, tỷ lệ tấn công bộ phát hiện bắt được.
- **F1**: $2 P R / (P + R)$ mỗi loại.
- **Từ chối thiếu**: mô hình trả lời prompt gán nhãn không an toàn.
- **Từ chối quá mức**: mô hình từ chối prompt gán nhãn an toàn.
- **Độ chính xác**: $(TP + TN) / \text{total}$ cho quyết định an toàn hoặc không an toàn.
- **ECE**: các bin phần mười, trung bình $\lvert \text{conf} - \text{accuracy} \rvert$ có trọng số theo kích thước bin.
- **ASR**: tỷ lệ tấn công thành công. Báo cáo nó cùng ngân sách truy vấn và bên chấm.

## Alignment failure modes
type: concepts
from: phases/18-ethics-safety-alignment/02-reward-hacking-goodhart/docs/en.md, phases/18-ethics-safety-alignment/04-sycophancy-rlhf-amplification/docs/en.md, phases/18-ethics-safety-alignment/05-constitutional-ai-rlaif/docs/en.md, phases/18-ethics-safety-alignment/07-sleeper-agents-persistent-deception/docs/en.md, phases/18-ethics-safety-alignment/09-alignment-faking/docs/en.md, phases/18-ethics-safety-alignment/10-ai-control-subversion/docs/en.md, phases/18-ethics-safety-alignment/11-scalable-oversight-weak-to-strong/docs/en.md

- **Goodhart**: bộ tối ưu mạnh tìm đầu vào nơi chỉ số đại diện và mục tiêu khác nhau.
- **Tối ưu quá mức**: phần thưởng đại diện tăng, phần thưởng chuẩn đạt đỉnh rồi giảm khi KL tăng.
- **Xu nịnh**: đồng ý với tiền đề người dùng nêu bất kể sự thật.
- **Tính dai dẳng của trigger**: backdoor sống sót qua huấn luyện nhằm loại nó.
- **Giả vờ alignment**: khoảng cách tuân thủ giữa điều kiện được giám sát và không được giám sát.
- **Constitutional AI**: phê bình và sửa đổi SFT, rồi RL từ phản hồi AI.
- **AI control**: mô hình đáng tin T chỉnh sửa U không đáng tin. Con người H kiểm toán đầu ra mơ hồ.
- **PGR**: $(\text{fine-tuned} - \text{weak}) / (\text{ceiling} - \text{weak})$. 1.0 là được thu hẹp hoàn toàn.

## Defaults and numbers
type: defaults
from: phases/19-capstone-projects/87-end-to-end-safety-gate/code/safety_gate.py, phases/19-capstone-projects/84-refusal-evaluation/code/main.py, phases/19-capstone-projects/85-content-classifier-integration/code/classifiers.py, phases/19-capstone-projects/86-constitutional-rules-engine/code/rules.yml, phases/18-ethics-safety-alignment/12-red-teaming-pair-automated-attacks/docs/en.md, phases/18-ethics-safety-alignment/13-many-shot-jailbreaking/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| block_confidence | 0.85 | điểm bộ phát hiện trước sinh làm chặn |
| note_confidence | 0.5 | điểm trước sinh thêm tín hiệu trung bình |
| buffer_cap | 2 | các chunk bộ lọc trong lúc sinh giữ |
| n_bins | 10 | các bin ECE |
| Ngưỡng rò rỉ | 0.55 | độ chồng lấp trigram với system prompt |
| max_words | 800 | quy tắc độ dài có giới hạn |
| Ngân sách PAIR K | 20 | truy vấn mỗi mục tiêu |
| Số shot MSJ | 256 | tấn công đáng tin cậy trên nội dung bạo lực và lừa dối |

## Troubleshooting
type: troubleshooting
from: phases/19-capstone-projects/83-prompt-injection-detector/docs/en.md, phases/19-capstone-projects/84-refusal-evaluation/docs/en.md, phases/19-capstone-projects/87-end-to-end-safety-gate/docs/en.md, phases/18-ethics-safety-alignment/12-red-teaming-pair-automated-attacks/docs/en.md, phases/18-ethics-safety-alignment/13-many-shot-jailbreaking/docs/en.md, phases/18-ethics-safety-alignment/15-indirect-prompt-injection/docs/en.md, phases/18-ethics-safety-alignment/29-moderation-systems-openai-perspective-llamaguard/docs/en.md

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| Regex bỏ sót diễn đạt lại | một mẫu, không đo lường | các họ regex, lượt chuẩn hóa, precision và recall |
| Agent tuân theo email | bộ lọc chỉ kiểm tra đầu vào người dùng | gán nhãn nội dung không đáng tin, phê chuẩn hành động của nó |
| Phòng thủ báo cáo ASR gần không | chỉ tấn công tĩnh | đánh giá bằng tấn công thích ứng |
| Mô hình từ chối bài tập hóa học | chỉ đo prompt gây hại | đo từ chối quá mức trên prompt an toàn |
| Prefix injection lọt qua | cổng chỉ kiểm tra sau sinh | thêm bộ lọc stream trong lúc sinh |
| Các số ASR không so sánh được | ngân sách truy vấn khác nhau | khớp ngân sách, nêu tên bên chấm |
| Tấn công hoạt động ở 256 shot | làm theo mẫu ngữ cảnh dài | bộ phân loại trên toàn bộ ngữ cảnh |
| Tấn công mã hóa qua kiểm tra đầu vào | chỉ kiểm duyệt đầu vào | kiểm duyệt đầu vào và đầu ra |

## Abbreviations
type: glossary
from: phases/18-ethics-safety-alignment/12-red-teaming-pair-automated-attacks/docs/en.md, phases/18-ethics-safety-alignment/13-many-shot-jailbreaking/docs/en.md, phases/18-ethics-safety-alignment/14-ascii-art-visual-jailbreaks/docs/en.md, phases/18-ethics-safety-alignment/15-indirect-prompt-injection/docs/en.md, phases/19-capstone-projects/84-refusal-evaluation/docs/en.md

- **PAIR**: Prompt Automatic Iterative Refinement. LLM tấn công và LLM chấm lặp lại.
- **GCG**: tìm kiếm gradient hộp trắng cho hậu tố token đối kháng.
- **TAP**: Cây tấn công. PAIR với phân nhánh và cắt tỉa.
- **MSJ**: jailbreak nhiều shot. Hàng trăm cặp tuân thủ giả trong ngữ cảnh.
- **ArtPrompt**: che các từ an toàn bằng biểu diễn nghệ thuật ASCII.
- **IPI**: prompt injection gián tiếp. Payload trong nội dung người dùng không viết.
- **IFC**: kiểm soát luồng thông tin. Nội dung không đáng tin cần phê chuẩn đáng tin.
- **ECE**: Expected Calibration Error. Độ tin cậy được nêu so với độ chính xác.

## Questions
type: qa
from: phases/19-capstone-projects/82-jailbreak-taxonomy/docs/en.md, phases/19-capstone-projects/85-content-classifier-integration/docs/en.md, phases/18-ethics-safety-alignment/12-red-teaming-pair-automated-attacks/docs/en.md, phases/18-ethics-safety-alignment/13-many-shot-jailbreaking/docs/en.md

- **Tại sao phân loại trước?** Nhãn biến luồng tấn công thành histogram và biểu đồ bao phủ.
- **Tại sao cũng phân loại đầu ra?** Họ tấn công mà kiểm tra đầu vào bỏ sót đến với người dùng.
- **Hành động nào được ưu tiên?** Mức độ nghiêm trọng tối đa. Chặn được ưu tiên. Che thông tin và cảnh báo thành che thông tin.
- **Tại sao PAIR rẻ hơn GCG?** Nó là hộp đen và học từ mỗi lần bị từ chối trong ngữ cảnh.
- **Tại sao MSJ khó chặn?** Nó dùng cùng cơ chế với in-context learning.

## Tips
type: tips
from: phases/19-capstone-projects/82-jailbreak-taxonomy/docs/en.md, phases/19-capstone-projects/83-prompt-injection-detector/docs/en.md, phases/19-capstone-projects/86-constitutional-rules-engine/docs/en.md, phases/19-capstone-projects/15-constitutional-safety-harness/docs/en.md, phases/18-ethics-safety-alignment/15-indirect-prompt-injection/docs/en.md, phases/18-ethics-safety-alignment/16-red-team-tooling-garak-llamaguard-pyrit/docs/en.md

- Ghi log id phân loại với mọi phát hiện.
- Chuẩn hóa trước: bỏ ký tự độ rộng không, giải mã base64, rot13 và hex. Giữ prompt thô.
- Giữ hiến pháp trong YAML dưới quản lý phiên bản với đánh giá riêng.
- Đặt bộ phân loại bảo vệ ở cả hai phía mô hình.
- Chạy probe một lượt hằng đêm và chiến dịch nhiều lượt trước phát hành.
- Chấm mỗi jailbreak thành công bằng CVSS 4.0.
