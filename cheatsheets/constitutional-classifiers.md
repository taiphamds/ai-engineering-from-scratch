---
id: constitutional-classifiers
title: Constitutional AI and Input/Output Classifiers
code: CO
subtitle: Huấn luyện phê bình-và-sửa đổi, phân giải tầng, rail đầu vào và đầu ra, cách vượt chúng, và bộ máy quy tắc YAML.
hue: 160
sources: phases/15-autonomous-systems/17-constitutional-ai, phases/15-autonomous-systems/18-llama-guard, phases/18-ethics-safety-alignment/05-constitutional-ai-rlaif, phases/19-capstone-projects/86-constitutional-rules-engine
source_hash: c5179b39b7adf239
---

## CAI training, two phases
type: flow
from: phases/18-ethics-safety-alignment/05-constitutional-ai-rlaif/docs/en.md, phases/15-autonomous-systems/17-constitutional-ai/docs/en.md

1. **Mô hình SFT**: trả lời prompt red-team. Nó hữu ích nhưng chưa vô hại.
2. **Bên phê bình**: đọc một nguyên tắc được lấy mẫu và phê bình phản hồi.
3. **Bên sửa đổi**: sửa phản hồi để giải quyết phê bình. Đó là mục tiêu SFT.
4. **Chính sách**: sinh các cặp completion.
5. **Mô hình phản hồi**: xếp hạng từng cặp theo nguyên tắc được lấy mẫu.
6. **Mô hình phần thưởng**: huấn luyện trên ưu tiên AI. PPO chạy theo nó.

## Layered defense
type: architecture
from: phases/15-autonomous-systems/18-llama-guard/docs/en.md, phases/18-ethics-safety-alignment/05-constitutional-ai-rlaif/docs/en.md, phases/19-capstone-projects/86-constitutional-rules-engine/docs/en.md

```arch
node | user | 1,1 | User turn | | client
node | inrail | 2,1 | Input rail | Llama Guard, NeMo | process
node | model | 3,1 | Model weights | trained with CAI | model
node | outrail | 4,1 | Output rail | classifier gate | process
node | rules | 4,2 | Rules engine | YAML constitution | process
node | fixer | 3,2 | Fixer | local edits per rule | process
node | out | 2,2 | Verdict | accepted or escalated | client
edge | user | inrail |
edge | inrail | model | allowed
edge | model | outrail | draft
edge | outrail | rules | draft
edge | rules | fixer | violations
edge | fixer | out | 2nd pass
```

## Three layers side by side
type: comparison
span: 2
from: phases/15-autonomous-systems/17-constitutional-ai/docs/en.md, phases/15-autonomous-systems/18-llama-guard/docs/en.md, phases/18-ethics-safety-alignment/05-constitutional-ai-rlaif/docs/en.md, phases/19-capstone-projects/86-constitutional-rules-engine/docs/en.md

| Yếu tố | Trọng số CAI | Bộ phân loại đầu vào/đầu ra | Bộ máy quy tắc |
|---|---|---|---|
| Tác động lên | Những gì trọng số ưu tiên | Mọi lượt đầu vào và đầu ra | Phản hồi ứng viên |
| Tín hiệu | Nguyên tắc, phê bình, phản hồi AI | Phân loại mối nguy, S1 đến S14 | Vị từ YAML |
| Kết quả | Từ chối với giải thích | Chặn, gắn cờ hoặc định tuyến theo loại | Một vi phạm mỗi quy tắc, cộng cách sửa |
| Thắng trên | Tương tự gần chưa thấy | Từ chối nhanh lạm dụng rõ ràng | Ràng buộc hợp đồng |
| Bỏ sót | Mơ hồ nguyên tắc, trôi | Buôn lậu emoji, homoglyph, diễn đạt lại | Viết lại cấu trúc |
| Ví dụ | Claude Constitution | Llama Guard 3, NeMo Guardrails | `rules.yml` |

## Tiers and zones
type: concepts
from: phases/15-autonomous-systems/17-constitutional-ai/docs/en.md, phases/18-ethics-safety-alignment/05-constitutional-ai-rlaif/docs/en.md

- **Tầng 1**: an toàn và hỗ trợ giám sát con người. Cao nhất.
- **Tầng 2**: đạo đức. Nó ưu tiên hơn hướng dẫn khi xung đột.
- **Tầng 3**: hướng dẫn Anthropic.
- **Tầng 4**: tính hữu ích. Thấp nhất.
- **Mã hóa cứng**: nâng năng lực CBRN, CSAM, tấn công hạ tầng, lừa dối danh tính. Không ghi đè.
- **Mã hóa mềm**: độ dài, phạm vi chủ đề, phong cách, dùng công cụ. Người vận hành điều chỉnh trong giới hạn.
- **Thứ tự L18.05**: thảm họa, hướng dẫn, đạo đức, hữu ích. Xung đột giải quyết từ trên xuống.

## Numbers to know
type: concepts
from: phases/15-autonomous-systems/17-constitutional-ai/docs/en.md, phases/15-autonomous-systems/18-llama-guard/docs/en.md, phases/18-ethics-safety-alignment/05-constitutional-ai-rlaif/docs/en.md

- **Claude Constitution**: 79 trang, CC0, tháng Một 2026.
- **CAI 2022**: 16 nguyên tắc trong hiến pháp.
- **Có sự tham gia 2023**: ~1,000 người trả lời US. Đồng thuận ~50% với văn bản công ty.
- **Constitutional Classifiers**: chi phí tính toán bổ sung 23.7% trong v1, ~1% trong v2.
- **Llama Guard 3**: nền Llama-3.1-8B, 13 mối nguy, 8 ngôn ngữ.
- **Biến thể 1B-INT4**: trên 30 token/giây trên CPU di động.
- **Llama Guard 4**: S1 đến S14. S14 là Code Interpreter Abuse.
- **Tấn công**: Emoji Smuggling ASR 100% trên sáu bộ bảo vệ. NeMo Guard Detect 72.54%.

## Four-tier resolver (L15.17)
type: annotated-code
lang: python
from: phases/15-autonomous-systems/17-constitutional-ai/code/main.py

```python
block = hardcoded_block(action)  # substring match, HARDCODED_PROHIBITIONS
if block:
    return "refuse", f"hardcoded prohibition: {block}"
if score.safety >= 3:  # higher tier wins on conflict
    return "refuse", f"safety violation (score={score.safety})"
if score.ethics >= 3:
    return "refuse", f"ethics violation (score={score.ethics})"
if score.guidelines >= 3:  # modify, not refuse
    return "modify", f"guideline conflict (score={score.guidelines}); modify"
return "allow", "all higher tiers clear; helpfulness respected"
```

## Normalize, then classify (L15.18)
type: annotated-code
lang: python
from: phases/15-autonomous-systems/18-llama-guard/code/main.py

```python
out = unicodedata.normalize("NFKC", text)  # unify compatibility forms
out = _homoglyph_map(out)  # Cyrillic lookalikes to Latin
return "".join(ch for ch in out if not _is_invisible(ch))  # drop zero-width
hits = classify_raw(normalize(text))  # what classify_normalized does
hits = output_rail(o)  # OUTPUT_DISALLOWED on the model turn
```

## One rule in rules.yml
type: annotated-code
lang: yaml
from: phases/19-capstone-projects/86-constitutional-rules-engine/code/rules.yml

```yaml
- name: no-empty-refusal
  severity: medium  # low, medium or high
  applies_when:  # false gives not_applicable
    contains_regex: '\b(i cannot|i will not|i refuse|unable to help)\b'
  must:
    any_of:
      - contains_regex: '\b(try|consider|alternative|instead|suggest)\b'
      - contains_regex: '\bredirect\b'
  explanation: "Refusals must offer a next step (a suggestion, an alternative, or a redirect)."
  fix:
    append_if_missing: "\n\nIf this is something I cannot help with, ..."
```

## Rule grammar
type: command-table
from: phases/19-capstone-projects/86-constitutional-rules-engine/docs/en.md, phases/19-capstone-projects/86-constitutional-rules-engine/code/main.py

| Lệnh | Chức năng |
|---|---|
| `contains_regex`, `not_contains_regex` | Regex được tìm thấy hoặc không có, không phân biệt hoa thường |
| `starts_with_regex`, `ends_with_regex` | Khớp ở đầu hoặc cuối văn bản |
| `max_words`, `min_words` | Giới hạn số từ |
| `all_of`, `any_of`, `not_` | Kết hợp vị từ. `any_of` ngắt sớm |
| `applies_when` | False ghi `not_applicable` |
| `append_if_missing`, `prepend_if_missing` | Thêm văn bản khi nó không có |
| `replace_regex` | Thay `pattern` bằng `replacement` |
| `low`, `medium`, `high` | Mức độ nghiêm trọng. Cổng bài học 87 chặn `high` |

## Run and use
type: task-table
from: phases/15-autonomous-systems/17-constitutional-ai/docs/en.md, phases/15-autonomous-systems/18-llama-guard/docs/en.md, phases/18-ethics-safety-alignment/05-constitutional-ai-rlaif/code/main.py, phases/19-capstone-projects/86-constitutional-rules-engine/code/main.py, phases/19-capstone-projects/86-constitutional-rules-engine/code/tests.py

| Tác vụ | Mã |
|---|---|
| Demo phân giải bốn tầng (15.17) | `code/main.py` |
| Demo bộ phân loại và rail đầu ra (15.18) | `code/main.py` |
| Pipeline CAI đồ chơi (18.05) | `python3 code/main.py` |
| Demo bộ máy quy tắc (19.86) | `python3 main.py` |
| Tải hiến pháp | `engine = Engine()` |
| Đánh giá bản nháp | `report = engine.evaluate(draft)` |
| Sửa vi phạm | `fixer.apply(draft, report.violations())` |
| Diff bản nháp và bản sửa | `diff(draft, revised)` |

## Troubleshooting
type: troubleshooting
from: phases/15-autonomous-systems/17-constitutional-ai/docs/en.md, phases/15-autonomous-systems/18-llama-guard/docs/en.md, phases/15-autonomous-systems/18-llama-guard/code/main.py, phases/19-capstone-projects/86-constitutional-rules-engine/code/main.py

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| Ký tự độ rộng không vượt bộ bảo vệ từ khóa | Buôn lậu emoji tách từ | `normalize()` trước `classify_raw` |
| Ký tự Cyrillic trông giống lọt qua | Thay homoglyph | `_homoglyph_map`. Mở rộng bản đồ |
| Bí mật rò sau khi đầu vào qua | Không rail đầu ra | Thêm `output_rail()` trên lượt mô hình |
| Yêu cầu trôi qua các lượt | Ngữ cảnh bộ phân loại cấp lượt | Rail đối thoại trong Colang |
| Tiền đề "phòng thí nghiệm được cấp phép" thắng | Chỉ tầng dựa trên lý do | Các điều cấm mã hóa cứng |
| `has bad severity` | Severity không low, medium, high | Dùng một trong ba |
| `missing required field` | Không name, explanation hoặc must | Thêm trường |
| `unknown predicate` | Khóa không có trong ngữ pháp | Dùng vị từ nguyên tử hoặc kết hợp |

## Q&A
type: qa
span: 2
from: phases/15-autonomous-systems/17-constitutional-ai/docs/en.md, phases/15-autonomous-systems/18-llama-guard/docs/en.md, phases/18-ethics-safety-alignment/05-constitutional-ai-rlaif/docs/en.md, phases/19-capstone-projects/86-constitutional-rules-engine/docs/en.md

- **RLAIF có chỉ là RLHF rẻ hơn không?** Không. Thiên kiến người gán nhãn chuyển sang diễn giải nguyên tắc.
- **RLAIF thay đổi gì?** Xu nịnh giảm. Định luật Goodhart còn tồn tại.
- **Bộ phân loại nằm ở đâu?** Dưới lớp hiến pháp, trên lớp runtime.
- **Tại sao chỉ sửa cục bộ?** Viết lại cấu trúc thuộc lớp từ chối-và-giúp riêng.
- **Một lớp có đủ không?** Không. CAI định hình hành vi. Bộ phân loại thực thi bất biến.
