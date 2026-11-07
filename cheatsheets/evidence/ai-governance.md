# Evidence: cheatsheets/ai-governance.md

Abbreviations: P18 = phases/18-ethics-safety-alignment. L19 = P18/19-model-welfare-research, L24 = P18/24-regulatory-frameworks-eu-us-uk-korea, L26 = P18/26-model-system-dataset-cards, L27 = P18/27-data-provenance-training-governance, L28 = P18/28-alignment-research-ecosystem. d = docs/en.md, c = code/main.py.

## EU AI Act timeline (flow, 7 steps)
1. Có hiệu lực 1 tháng Tám 2024: L24/d:25, 33-36, L24/c:15
2. 2 tháng Hai 2025 các thực hành bị cấm và hiểu biết AI: L24/d:33, L24/c:18
3. 2 tháng Tám 2025 GPAI và quản trị: L24/d:34, L24/c:22
4. 10 tháng Bảy 2025 Bộ quy tắc thực hành GPAI, 3 chương, 12 cam kết: L24/d:42-48, L24/c:21
5. 17 tháng Mười Hai 2025 dự thảo đầu tiên Bộ quy tắc minh bạch: L24/d:52, L24/c:23
6. 2 tháng Tám 2026 áp dụng đầy đủ, Điều 50, hình phạt: L24/d:35, L24/c:27
7. 2 tháng Tám 2027 GPAI hiện hữu và rủi ro cao nhúng: L24/d:36, L24/c:28

## Four regimes side by side (comparison, 6 rows)
- Cơ quan hoặc luật: EU AI Act L24/d:23-25, CAISI thuộc NIST L24/d:60, AI Security Institute L24/d:56, AI Framework Act L24/d:62-64
- Ngày chính: 1 tháng Tám 2024 L24/d:25, tháng Sáu 2025 L24/d:58, tháng Hai 2025 L24/d:54, có hiệu lực tháng Một 2026 L24/d:64
- Lập trường: nghiêm ngặt, phân tầng rủi ro L24/d:75, ủng hộ tăng trưởng L24/d:60, tập trung an ninh hẹp L24/d:77, do MSIT dẫn dắt L24/d:78
- Nghĩa vụ chính: tầng rủi ro và Điều 50 L24/d:25-30, tiêu chuẩn và đổi mới L24/d:60, an ninh năng lực tiên phong L24/d:56, đại diện địa phương cho công ty AI nước ngoài L24/d:67
- Bổ sung: hình phạt 15M EUR / 3% L24/d:35, các bang lấp khoảng trống liên bang L24/d:76, mở mã nguồn Inspect L24/d:56, hợp nhất 19 dự luật AI L24/d:64
- Tín hiệu: chuẩn so sánh cho quy định liên quan quyền riêng tư L24/d:75, giảm đánh giá trước triển khai L24/d:60, bỏ cách định khung thiên kiến và tự do ngôn luận L24/d:56, AISI Điều 12 thuộc MSIT L24/d:66

## EU AI Act risk tiers (concepts, 7)
- Bị cấm Điều 5: L24/d:27
- Các lĩnh vực rủi ro cao Phụ lục III: L24/d:28
- Nghĩa vụ rủi ro cao: L24/d:28
- GPAI từ 2 tháng Tám 2025: L24/d:29
- Rủi ro hệ thống >1e25 FLOP, 5-15 công ty: L24/d:29, 46, 120
- Rủi ro hạn chế Điều 50: L24/d:30
- Các chương bộ quy tắc và đối tượng chúng ràng buộc: L24/d:44-46

## Card scopes (architecture, 6 nodes, 5 edges)
- Nguồn gốc dữ liệu, AB 2013, quyền từ chối TDM, trước datasheet: L27/d:19, 23-25, 43, L26/d:81
- Datasheet Gebru và cộng sự 2018: L26/d:38
- Model Card Mitchell và cộng sự 2019, phụ thuộc datasheet chính xác: L26/d:23, 49
- System Card bao phủ mô hình + stack an toàn + triển khai: L26/d:62
- Data Card telescopic, periscopic, microscopic: L26/d:51-56
- Chương Minh bạch Bộ quy tắc GPAI yêu cầu model card: L26/d:77

## Run the lesson code (command-table, 7)
- L19 in EV và INVEST hoặc bỏ qua: L19/c:8, 58-63
- L24 in TIMELINE: L24/c:8, 14, 36-37
- L26 in model card, datasheet, system card: L26/d:89, L26/c:11, 117-123
- L27 in bản tóm tắt 12 mục: L27/c:8, 74-79
- flag_followups(summary): L27/c:46-58
- render_markdown(summary) ghi (missing): L27/c:61-64
- L28 in bản đồ ECOSYSTEM của năm tổ chức: L28/c:6, 12-48, 55

## AB 2013 Section 3111(a) fields (annotated-code)
- Danh sách AB_2013_FIELDS và chuỗi trường: L27/c:14-27
- 12 mục trong Mục 3111(a): L27/d:25-37
- Mục 12 mới so với datasheet: L27/d:39
- Mục 5 cờ bản quyền, quyền từ chối EU TDM: L27/c:52-53
- Mục 7 thông tin cá nhân kích hoạt CPRA: L27/d:39, L27/c:48-49
- Mục 8 và 10: L27/d:33, 35

## Welfare expected value (annotated-code)
- phần thân hàm ev: L19/c:29-34
- phán quyết INVEST nếu v > 0: L19/c:55, 62
- kết thúc hội thoại 0.002, 1.0: L19/c:38
- tắt 1000.0, 2.0: L19/c:40
- kịch bản thấp 0.01, cao 0.50: L19/c:45, 47

## Numbers to know (defaults, 8)
- Kết thúc hội thoại 0.002 USD mỗi hội thoại: L19/c:19, 38, 68
- Tư cách đối tượng đạo đức 0.01, 0.10, 0.50: L19/c:45-47
- 0.3% cân nhắc đạo đức, Oreamuno và cộng sự 2023: L26/d:36
- Đến 29% tăng tải xuống, Liang và cộng sự 2024: L26/d:74
- ngày 1 tháng Một 2026 đăng cho hệ thống vào hoặc sau ngày 1 tháng Một 2022: L27/d:25
- Khoảng 25% nguồn hàng đầu, 2023 -> 2024: L27/d:68
- MATS 527+, 180+ bài báo, h-index 47: L28/d:28-31
- ~80% cựu thành viên trước 2025 trong an toàn/an ninh: L28/d:34

## Troubleshooting (troubleshooting, 8)
- Không thể xóa, cửa sổ tuân thủ lúc thu thập, unlearning một phần: L27/d:57-64
- Thông tin cá nhân kích hoạt CPRA: L27/d:39, L27/c:48-49
- Tài liệu bản quyền, quyền từ chối EU TDM: L27/c:52-53
- Chứng thực xác minh được Laminator: L26/d:75
- Tự báo cáo nhạy với kỳ vọng người dùng, đa phương pháp: L19/d:57-59
- Xung đột lợi ích tự đánh giá của phòng thí nghiệm, bên đánh giá bên ngoài: L28/d:68
- Nhiều khu vực pháp lý, tuân thủ nghiêm ngặt nhất, thường EU: L24/d:80
- Các mục placeholder, phân tích phân tách: L26/d:97-99, 32

## Use each card when (tips, 5)
- Các mục Model Card: L26/d:25-34
- Các mục Datasheet: L26/d:40-47
- Người đọc Data Card, telescopic và microscopic: L26/d:53-58
- Các mục System Card: L26/d:62-67
- Các trường bền vững: L26/d:76

## Abbreviations (glossary, 8)
- GPAI: L24/d:29, 115
- CAISI: L24/d:60, 118
- MSIT: L24/d:66
- TDM: L27/d:43, 103
- CPRA: L27/d:39
- MATS: L28/d:23-25, 102
- METR: L28/d:50-52
- Tín hiệu từ chối: L27/d:105

## Questions (qa, 6)
- Tuyên bố giá trị kỳ vọng dưới bất định đạo đức: L19/d:21, 68
- Claude Opus 4 và 4.1 kết thúc hội thoại trong trường hợp biên cực đoan: L19/d:39
- Điểm hút hạnh phúc tinh thần: L19/d:51
- Lợi ích hợp pháp với quyền từ chối, không yêu cầu đồng thuận: L27/d:49
- Redwood AI Control, Apollo eval mưu đồ, Eleos eval phúc lợi: L28/d:38, 46, 60
- Cấu trúc đa tổ chức là kiểm soát chất lượng: L28/d:68
