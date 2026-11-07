---
id: ai-governance
title: Cards, Provenance, Regulation and Welfare
code: CP
subtitle: Các ngày của EU AI Act, bốn chế độ, ba card, các trường AB 2013, EV phúc lợi và các bên đánh giá bên ngoài.
hue: 30
sources: phases/18-ethics-safety-alignment/19-model-welfare-research, phases/18-ethics-safety-alignment/24-regulatory-frameworks-eu-us-uk-korea, phases/18-ethics-safety-alignment/26-model-system-dataset-cards, phases/18-ethics-safety-alignment/27-data-provenance-training-governance, phases/18-ethics-safety-alignment/28-alignment-research-ecosystem
source_hash: 96dcbbdf572f3a15
---

## EU AI Act timeline
type: flow
from: phases/18-ethics-safety-alignment/24-regulatory-frameworks-eu-us-uk-korea/docs/en.md, phases/18-ethics-safety-alignment/24-regulatory-frameworks-eu-us-uk-korea/code/main.py

1. **1 tháng Tám 2024**: EU AI Act có hiệu lực.
2. **2 tháng Hai 2025**: các thực hành bị cấm và hiểu biết AI áp dụng.
3. **2 tháng Tám 2025**: nghĩa vụ GPAI và quản trị áp dụng.
4. **10 tháng Bảy 2025**: Bộ quy tắc thực hành GPAI. 3 chương, 12 cam kết.
5. **17 tháng Mười Hai 2025**: dự thảo đầu tiên của Bộ quy tắc minh bạch cho Điều 50.
6. **2 tháng Tám 2026**: áp dụng đầy đủ, minh bạch Điều 50 và hình phạt.
7. **2 tháng Tám 2027**: GPAI hiện hữu và hệ thống rủi ro cao nhúng.

## Four regimes side by side
type: comparison
span: 2
from: phases/18-ethics-safety-alignment/24-regulatory-frameworks-eu-us-uk-korea/docs/en.md

| Yếu tố | EU | US | UK | Hàn Quốc |
|---|---|---|---|---|
| Cơ quan hoặc luật | EU AI Act | CAISI thuộc NIST | AI Security Institute | AI Framework Act |
| Ngày chính | Có hiệu lực 1 tháng Tám 2024 | Đổi tên tháng Sáu 2025 | Đổi tên tháng Hai 2025 | Có hiệu lực tháng Một 2026 |
| Lập trường | Nghiêm ngặt, phân tầng rủi ro | Ủng hộ tăng trưởng | Tập trung an ninh hẹp | Do MSIT dẫn dắt |
| Nghĩa vụ chính | Tầng rủi ro, nhãn Điều 50 | Tiêu chuẩn và đổi mới | An ninh năng lực tiên phong | Đại diện địa phương cho công ty AI nước ngoài |
| Bổ sung | Phạt đến 15M EUR hoặc 3% | Các bang lấp khoảng trống liên bang | Mở mã nguồn Inspect | Hợp nhất 19 dự luật AI |
| Tín hiệu | Chuẩn so sánh cho quy định liên quan quyền riêng tư | Ít đánh giá trước triển khai hơn | Bỏ cách định khung thiên kiến và tự do ngôn luận | AISI Điều 12 thuộc MSIT |

## EU AI Act risk tiers
type: concepts
from: phases/18-ethics-safety-alignment/24-regulatory-frameworks-eu-us-uk-korea/docs/en.md

- **Bị cấm (Điều 5)**: chấm điểm xã hội, nhận dạng sinh trắc học từ xa thời gian thực ở nơi công cộng.
- **Rủi ro cao (Phụ lục III)**: việc làm, giáo dục, tín dụng, thực thi pháp luật, tư pháp, di cư.
- **Nghĩa vụ rủi ro cao**: đánh giá sự phù hợp, quản lý rủi ro, ghi log, minh bạch.
- **GPAI**: mọi nhà cung cấp GPAI có nghĩa vụ từ 2 tháng Tám 2025.
- **GPAI rủi ro hệ thống**: trên 1e25 FLOP tính toán huấn luyện. Ước tính 5-15 công ty.
- **Rủi ro hạn chế**: nhãn Điều 50 cho nội dung do AI tạo.
- **Các chương bộ quy tắc**: Minh bạch và Bản quyền ràng buộc mọi GPAI. An toàn và An ninh ràng buộc GPAI rủi ro hệ thống.

## Card scopes
type: architecture
from: phases/18-ethics-safety-alignment/26-model-system-dataset-cards/docs/en.md, phases/18-ethics-safety-alignment/27-data-provenance-training-governance/docs/en.md

```arch
node | prov | 1,1 | Data provenance | AB 2013, TDM opt-out | store
node | sheet | 2,1 | Datasheet | Gebru et al. 2018
node | model | 3,1 | Model Card | Mitchell et al. 2019 | model
node | sys | 4,1 | System Card | model + safety stack
node | dcard | 2,2 | Data Card | telescopic, periscopic, microscopic
node | reg | 4,2 | GPAI Code | Transparency chapter
edge | prov | sheet | upstream
edge | sheet | model | accuracy
edge | model | sys | deployment
edge | sheet | dcard | layered
edge | reg | model | requires
```

## Run the lesson code
type: command-table
from: phases/18-ethics-safety-alignment/19-model-welfare-research/code/main.py, phases/18-ethics-safety-alignment/24-regulatory-frameworks-eu-us-uk-korea/code/main.py, phases/18-ethics-safety-alignment/26-model-system-dataset-cards/code/main.py, phases/18-ethics-safety-alignment/27-data-provenance-training-governance/code/main.py, phases/18-ethics-safety-alignment/28-alignment-research-ecosystem/code/main.py

| Lệnh | Chức năng |
|---|---|
| `python3 code/main.py` (L19) | In EV và INVEST hoặc bỏ qua mỗi can thiệp |
| `python3 code/main.py` (L24) | In `TIMELINE` quy định |
| `python3 code/main.py` (L26) | In model card, datasheet, system card |
| `python3 code/main.py` (L27) | In bản tóm tắt 12 mục AB 2013 |
| `flag_followups(summary)` | Liệt kê nghĩa vụ tiếp nối mà các trường kích hoạt |
| `render_markdown(summary)` | Ghi `(missing)` cho trường rỗng |
| `python3 code/main.py` (L28) | In bản đồ `ECOSYSTEM` của năm tổ chức |

## AB 2013 Section 3111(a) fields
type: annotated-code
lang: python
from: phases/18-ethics-safety-alignment/27-data-provenance-training-governance/code/main.py, phases/18-ethics-safety-alignment/27-data-provenance-training-governance/docs/en.md

```python
AB_2013_FIELDS = [
    "sources_or_owners",                            # 1
    "how_dataset_furthers_intended_purpose",        # 2
    "number_of_data_points (or range)",             # 3
    "types_of_data_points (label types or general characteristics)",  # 4
    "purchased_or_licensed (Y/N)",                  # 6
    "cleaning_processing_or_modification_description",  # 9
    "dates_first_used_during_development",          # 11
    "uses_synthetic_data_generation (Y/N)",         # 12, new vs datasheets
]
# 5 copyright flag: respect EU TDM opt-out
# 7 personal information flag: triggers CPRA obligations
# 8 aggregate consumer information, 10 collection time period
```

## Welfare expected value
type: annotated-code
lang: python
from: phases/18-ethics-safety-alignment/19-model-welfare-research/code/main.py

```python
def ev(intervention, scenario):
    return (intervention.benefit_if_welfare_matters
            * scenario.moral_patienthood_probability
            - intervention.cost_usd_per_conversation)
verdict = "INVEST" if v > 0 else "skip"   # invest iff EV > 0
Intervention("end-conversation on extreme edge cases", 0.002, 1.0)
Intervention("shutdown deployed model", 1000.0, 2.0)
Scenario("low moral-patienthood probability", 0.01)
Scenario("high moral-patienthood probability", 0.50)
```

## Numbers to know
type: defaults
from: phases/18-ethics-safety-alignment/19-model-welfare-research/code/main.py, phases/18-ethics-safety-alignment/26-model-system-dataset-cards/docs/en.md, phases/18-ethics-safety-alignment/27-data-provenance-training-governance/docs/en.md, phases/18-ethics-safety-alignment/28-alignment-research-ecosystem/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| Chi phí kết thúc hội thoại | 0.002 | USD mỗi hội thoại trong mã L19 |
| p tư cách đối tượng đạo đức | 0.01 | Trung bình 0.10, cao 0.50 |
| Card có cân nhắc đạo đức | 0.3% | Kiểm toán Hugging Face, Oreamuno và cộng sự 2023 |
| Mức tăng tải xuống của card chi tiết | đến 29% | Liang và cộng sự 2024 |
| Ngày đăng AB 2013 | ngày 1 tháng Một 2026 | Cho hệ thống được phát hành vào hoặc sau ngày 1 tháng Một 2022 |
| Các nguồn hàng đầu có hạn chế mới | khoảng 25% | 2023 -> 2024, Consent in Crisis |
| Quy mô MATS | 527+ nhà nghiên cứu | 180+ bài báo, h-index 47 |
| Cựu thành viên MATS trong an toàn | ~80% | Cựu thành viên trước 2025 |

## Troubleshooting
type: troubleshooting
span: 2
from: phases/18-ethics-safety-alignment/27-data-provenance-training-governance/docs/en.md, phases/18-ethics-safety-alignment/27-data-provenance-training-governance/code/main.py, phases/18-ethics-safety-alignment/26-model-system-dataset-cards/docs/en.md, phases/18-ethics-safety-alignment/19-model-welfare-research/docs/en.md, phases/18-ethics-safety-alignment/24-regulatory-frameworks-eu-us-uk-korea/docs/en.md, phases/18-ethics-safety-alignment/28-alignment-research-ecosystem/docs/en.md

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| Yêu cầu xóa dữ liệu trong trọng số | Không thể xóa chính xác từng phần | Tuân thủ lúc thu thập. Unlearning chỉ một phần |
| Tập dữ liệu chứa thông tin cá nhân | AB 2013 mục 7 | Đáp ứng nghĩa vụ CPRA |
| Tập dữ liệu chứa tài liệu có bản quyền | AB 2013 mục 5 | Tôn trọng tín hiệu từ chối EU TDM |
| Tuyên bố trong card không có chứng minh | Card chỉ mang tuyên bố | Thêm chứng thực xác minh được (Laminator) |
| Tự báo cáo phúc lợi đi theo câu hỏi | Tự báo cáo đi theo kỳ vọng người dùng | Dùng hành vi, sinh vật mô hình và probe |
| Phòng thí nghiệm đánh giá mô hình riêng | Xung đột lợi ích mang tính cấu trúc | Thêm các bên đánh giá bên ngoài |
| Triển khai qua nhiều khu vực pháp lý | Quy tắc khác nhau theo khu vực pháp lý | Tuân thủ nghiêm ngặt nhất, thường là EU AI Act |
| Model card chỉ có placeholder | Các mục yếu | Thêm phân tích định lượng phân tách |

## Use each card when
type: tips
from: phases/18-ethics-safety-alignment/26-model-system-dataset-cards/docs/en.md

- Dùng Model Card để ghi tài liệu mô hình: mục đích sử dụng, yếu tố, chỉ số, phân tích phân tách.
- Dùng Datasheet để ghi tài liệu dữ liệu: động cơ, thành phần, thu thập, gán nhãn, cách dùng, phân phối, bảo trì.
- Dùng Data Card khi người đọc khác nhau: telescopic cho người không chuyên, microscopic cho kiểm toán viên.
- Dùng System Card cho triển khai: bảo mật, bảo vệ khỏi prompt injection, phát hiện rút trộm dữ liệu, ứng phó sự cố.
- Thêm các trường bền vững cho carbon, nước và dấu chân năng lượng tính toán.

## Abbreviations
type: glossary
from: phases/18-ethics-safety-alignment/24-regulatory-frameworks-eu-us-uk-korea/docs/en.md, phases/18-ethics-safety-alignment/27-data-provenance-training-governance/docs/en.md, phases/18-ethics-safety-alignment/28-alignment-research-ecosystem/docs/en.md

- **GPAI**: General-Purpose AI. Các mô hình nền tảng lớn.
- **CAISI**: Center for AI Standards and Innovation. Đổi tên từ US AISI.
- **MSIT**: Ministry of Science and ICT. Là nơi đặt AISI Hàn Quốc.
- **TDM**: khai phá văn bản và dữ liệu. Ngoại lệ của Chỉ thị Bản quyền EU với quyền từ chối.
- **CPRA**: Privacy Rights Act. AB 2013 mục 7 kích hoạt nó.
- **MATS**: ML Alignment & Theory Scholars. Cố vấn và nguồn cung nhân tài.
- **METR**: Model Evaluation and Threat Research. Đánh giá năng lực dựa trên tác vụ.
- **Tín hiệu từ chối**: robots.txt, C2PA "No AI Training," TDM.Reservation.

## Questions
type: qa
from: phases/18-ethics-safety-alignment/19-model-welfare-research/docs/en.md, phases/18-ethics-safety-alignment/27-data-provenance-training-governance/docs/en.md, phases/18-ethics-safety-alignment/28-alignment-research-ecosystem/docs/en.md

- **Phúc lợi mô hình có phải tuyên bố ý thức không?** Không. Nó là tuyên bố giá trị kỳ vọng dưới bất định đạo đức.
- **Claude Opus 4 và 4.1 đã phát hành gì?** Chúng có thể kết thúc hội thoại trong các trường hợp biên cực đoan.
- **Điểm hút hạnh phúc tinh thần là gì?** Các cặp phiên bản Claude hội tụ vào hưng phấn thiền định.
- **Lợi ích hợp pháp có cần đồng thuận không?** Không. Nội dung công khai của bên thứ nhất với quyền từ chối là đủ theo quan điểm DPA 2025.
- **Ai làm gì ngoài các phòng thí nghiệm?** Redwood: AI Control. Apollo: eval mưu đồ. Eleos: eval phúc lợi.
- **Tại sao đánh giá bên ngoài?** Cấu trúc đa tổ chức là kiểm soát chất lượng.
