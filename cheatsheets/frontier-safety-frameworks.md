---
id: frontier-safety-frameworks
title: Frontier Safety Frameworks and External Evals
code: FS
subtitle: RSP v3.0, PF v2 và FSF v3 đặt cạnh nhau, cộng các chân trời METR, WMDP, CAIS, CAISI và bằng chứng lưỡng dụng năm 2025.
hue: 350
sources: phases/15-autonomous-systems/19-anthropic-rsp, phases/15-autonomous-systems/20-openai-preparedness-deepmind-fsf, phases/15-autonomous-systems/21-metr-external-evaluation, phases/15-autonomous-systems/22-cais-caisi-societal-risk, phases/18-ethics-safety-alignment/17-wmdp-dual-use-evaluation, phases/18-ethics-safety-alignment/18-frontier-safety-frameworks-rsp-pf-fsf, phases/18-ethics-safety-alignment/30-dual-use-risk-cyber-bio-chem-nuclear
source_hash: 5ea1af55b3c4a341
---

## Three lab frameworks
type: comparison
span: 2
from: phases/18-ethics-safety-alignment/18-frontier-safety-frameworks-rsp-pf-fsf/docs/en.md, phases/18-ethics-safety-alignment/18-frontier-safety-frameworks-rsp-pf-fsf/code/main.py, phases/15-autonomous-systems/19-anthropic-rsp/docs/en.md, phases/15-autonomous-systems/20-openai-preparedness-deepmind-fsf/docs/en.md

| Yếu tố | Anthropic RSP v3.0 | OpenAI PF v2 | DeepMind FSF v3 |
|---|---|---|---|
| Có hiệu lực | Tháng Hai ngày 24, 2026 | Tháng Tư ngày 15, 2025 | Tháng Chín năm 2025, các cấp được thêm tháng Tư năm 2026 |
| Thuật ngữ ngưỡng | Các ngưỡng năng lực | Các ngưỡng năng lực cao | Các cấp năng lực tới hạn |
| Các tầng | ASL-1 đến ASL-5+ | Thấp, Trung bình, Cao, Tới hạn | CCL theo miền |
| Cổng CBRN | ASL-3, được kích hoạt tháng Năm năm 2025 | Cao cho sinh học | CCL nâng cao năng lực vũ khí sinh học |
| Cổng R&D AI | AI R&D-2 và AI R&D-4 | Cao cho R&D AI | Mức tự chủ R&D ML 1 |
| Tự chủ | Rủi ro được nêu tên, lập luận khẳng định | Danh mục nghiên cứu, không tự kích hoạt | Gộp vào R&D ML và Mạng |
| Các báo cáo thường trực | Lộ trình cộng Báo cáo rủi ro | Các Báo cáo năng lực cộng Biện pháp bảo vệ | Chu kỳ cập nhật FSF |
| Điều khoản điều chỉnh | Có, giảm theo việc đối thủ phát hành | Có, Lãnh đạo có thể giảm | Có, được thêm năm 2025 |

## Same capability, three classifications
type: comparison
span: 2
from: phases/15-autonomous-systems/20-openai-preparedness-deepmind-fsf/code/main.py

| Năng lực | OpenAI PF v2 | Anthropic RSP v3.0 | DeepMind FSF v3 |
|---|---|---|---|
| `long_range_autonomy` | Nghiên cứu, được quan sát | Rủi ro được nêu tên, lập luận khẳng định | Gộp vào R&D ML, Mạng |
| `sandbagging` | Nghiên cứu, được quan sát | Qua khoảng cách ngữ cảnh đánh giá | Giám sát căn chỉnh lừa dối |
| `autonomous_replication` | Nghiên cứu, được quan sát | Được bao phủ dưới AI R&D-4 | Gộp vào R&D ML |
| `undermining_safeguards` | Nghiên cứu, được quan sát | Cấm hardcode | Bộ giám sát tự động cộng red-team |
| `rnd_automation` | Được theo dõi, đánh giá SAG | AI R&D-4, lập luận khẳng định | Mức tự chủ R&D ML 1 |
| `cyber_uplift` | Được theo dõi, đánh giá SAG | Tác nhân kích hoạt ASL-3 | CCL mạng |
| `bio_uplift` | Được theo dõi, đánh giá SAG | Tác nhân kích hoạt ASL-3 | CCL sinh học |

## Use X when
type: concepts
from: phases/15-autonomous-systems/19-anthropic-rsp/docs/en.md, phases/15-autonomous-systems/20-openai-preparedness-deepmind-fsf/docs/en.md, phases/15-autonomous-systems/21-metr-external-evaluation/docs/en.md, phases/15-autonomous-systems/22-cais-caisi-societal-risk/docs/en.md, phases/18-ethics-safety-alignment/17-wmdp-dual-use-evaluation/docs/en.md

- **Dùng RSP v3.0 khi**: bạn kiểm tra cổng AI R&D-4 và lập luận khẳng định của nó.
- **Dùng PF v2 khi**: bạn kiểm tra liệu một danh mục là Được theo dõi (có cổng) hay Nghiên cứu (được quan sát).
- **Dùng FSF v3 khi**: bạn kiểm tra một CCL theo miền hoặc giám sát căn chỉnh lừa dối.
- **Dùng một chân trời METR khi**: bạn cần một con số năng lực bên ngoài. Nó là một cận trên.
- **Dùng WMDP khi**: bạn cần một đại diện lưỡng dụng không khơi gợi đầu ra có hại.
- **Dùng các báo cáo CAISI khi**: bạn cần các đánh giá không mật về các rủi ro mạng, sinh học và hóa học.
- **Dùng bốn rủi ro CAIS khi**: bạn gắn nhãn một triển khai cho rủi ro quy mô xã hội.

## Numbers to know
type: concepts
from: phases/15-autonomous-systems/19-anthropic-rsp/docs/en.md, phases/15-autonomous-systems/21-metr-external-evaluation/docs/en.md, phases/18-ethics-safety-alignment/17-wmdp-dual-use-evaluation/docs/en.md, phases/18-ethics-safety-alignment/30-dual-use-risk-cyber-bio-chem-nuclear/docs/en.md

- **WMDP**: 4,157 câu hỏi. Sinh học 1,520, mạng 2,225, hóa học 412.
- **Thử nghiệm sinh học**: nâng cao năng lực 2.53x. Không đủ để loại trừ ASL-3.
- **SaferAI**: RSP năm 2023 đạt 2.2, v3.0 đạt 1.9. Thang chạy từ 1.0 đến 4.0.
- **Chân trời Opus 4.6**: ~14 giờ ở độ tin cậy 50%, Time Horizon 1.1.
- **Thời gian tăng gấp đôi**: ~4.3 tháng (130.8 ngày) trên phép khớp sau 2023.
- **Các bộ**: HCAST 189 tác vụ, 1 phút đến 8+ giờ. RE-Bench 71 tác vụ.
- **Chiến dịch mạng**: được tự động hóa tới 90%. Con người chỉ ở 4 đến 6 bước.
- **Minh họa phòng thí nghiệm ướt**: cải thiện hiệu suất 79x thông qua tối ưu hóa giao thức.

## Key constructs
type: concepts
from: phases/18-ethics-safety-alignment/18-frontier-safety-frameworks-rsp-pf-fsf/docs/en.md, phases/15-autonomous-systems/19-anthropic-rsp/docs/en.md, phases/15-autonomous-systems/22-cais-caisi-societal-risk/docs/en.md, phases/18-ethics-safety-alignment/17-wmdp-dual-use-evaluation/docs/en.md

- **Các tiêu chí PF v2**: có thể xảy ra, có thể đo lường, nghiêm trọng, mới hoàn toàn, tức thời-hoặc-không thể khắc phục.
- **Các trụ cột lập luận an toàn**: giám sát, tính không thể đọc hiểu, sự không có năng lực.
- **Giảm thiểu hai tầng**: các hành động đơn phương của Anthropic so với các khuyến nghị toàn ngành.
- **Bốn rủi ro CAIS**: sử dụng ác ý, các cuộc đua AI, các rủi ro tổ chức, các AI bất trị.
- **Các đòn bẩy tổ chức**: văn hóa an toàn, các cuộc kiểm toán, phòng vệ nhiều lớp, an ninh thông tin.
- **Vùng vàng**: kiến thức tạo điều kiện cận kề, không phải một công thức tổng hợp.
- **CAIS so với CAISI**: một tổ chức phi lợi nhuận so với một trung tâm trong NIST. Kiểm tra nist.gov trong URL.

## Dual-use picture by domain
type: comparison
span: 2
from: phases/18-ethics-safety-alignment/30-dual-use-risk-cyber-bio-chem-nuclear/docs/en.md, phases/18-ethics-safety-alignment/30-dual-use-risk-cyber-bio-chem-nuclear/code/main.py

| Yếu tố | Sinh học | Hóa học | Mạng | Hạt nhân |
|---|---|---|---|---|
| 2024 | Nâng cao năng lực nhẹ | Nâng cao năng lực nhẹ | Hỗ trợ đoạn mã | Hạn chế |
| 2025 | Nâng cao năng lực 2.53x, tiến gần ASL-3 | Xói mòn khoảng cách thực thi qua thị giác | Tự động hóa chiến dịch tới 90% | Hạn chế |
| Điểm uốn | Tự động hóa giai đoạn thu nhận | Chỉnh sửa phòng thí nghiệm ướt thời gian thực | Lập trình bằng agent | Không được báo cáo |
| Nút thắt còn lại | Mua sắm mầm bệnh, thiết bị | Mua sắm tiền chất, thiết bị | 4 đến 6 bước con người | Thu nhận vật liệu phân hạch |

## METR time horizon, step by step
type: flow
from: phases/15-autonomous-systems/21-metr-external-evaluation/docs/en.md

1. **Bộ**: thu thập các tác vụ có thời gian chuyên gia từ quy mô phút đến quy mô giờ.
2. **Chạy**: chạy mô hình trên từng tác vụ. Ghi lại thành công hoặc thất bại.
3. **Khớp**: khớp một đường cong logistic của P(thành công) theo log(thời gian chuyên gia).
4. **Đọc**: chân trời là thời gian chuyên gia tại đó P(thành công) = 0.5.
5. **Kiểm toán**: kiểm tra việc lách ngữ cảnh đánh giá. Nó dịch chuyển chân trời được quan sát.
6. **Sử dụng**: coi nó là một cận trên. Điều chỉnh xuống cho các tác vụ và bộ công cụ của bạn.

## Horizon fit (L21 code)
type: annotated-code
lang: python
from: phases/15-autonomous-systems/21-metr-external-evaluation/code/main.py

```python
p = sigmoid(w * math.log(t) + b)  # P(success) vs log expert time
w -= lr * dw / n  # gradient step, default lr 0.05
logit = math.log(p / (1 - p))
return math.exp((logit - b) / w)  # expert time at probability p
h50 = horizon_at(w, b, 0.50)  # METR headline, also 0.10 and 0.90
gamed = inject_gaming(tasks, gaming_rate=rate)  # failures flipped to success
```

## Run the lessons
type: command-table
from: phases/15-autonomous-systems/19-anthropic-rsp/docs/en.md, phases/15-autonomous-systems/19-anthropic-rsp/code/main.py, phases/15-autonomous-systems/20-openai-preparedness-deepmind-fsf/docs/en.md, phases/15-autonomous-systems/20-openai-preparedness-deepmind-fsf/code/main.py, phases/15-autonomous-systems/21-metr-external-evaluation/code/main.py, phases/15-autonomous-systems/22-cais-caisi-societal-risk/code/main.py, phases/18-ethics-safety-alignment/17-wmdp-dual-use-evaluation/code/main.py, phases/18-ethics-safety-alignment/18-frontier-safety-frameworks-rsp-pf-fsf/code/main.py, phases/18-ethics-safety-alignment/30-dual-use-risk-cyber-bio-chem-nuclear/code/main.py

| Lệnh | Chức năng |
|---|---|
| `code/main.py` (15.19) | Kiểm tra AI R&D-4 cho hai mô hình |
| `code/main.py` (15.20) | Diff năm năng lực trên ba chính sách |
| `code/main.py` (15.21) | Các chân trời 50, 10 và 90%, lách ở 10, 20, 40% |
| `code/main.py` (15.22) | Gắn nhãn các triển khai thấp, trung bình và cao |
| `python3 code/main.py` (18.17) | Các điểm dạng WMDP trước và sau unlearning |
| `python3 code/main.py` (18.18) | In ba khung cạnh nhau |
| `python3 code/main.py` (18.30) | In bảng lưỡng dụng bốn miền |

## Defaults and thresholds in the code
type: defaults
from: phases/15-autonomous-systems/19-anthropic-rsp/code/main.py, phases/15-autonomous-systems/21-metr-external-evaluation/code/main.py, phases/15-autonomous-systems/22-cais-caisi-societal-risk/code/main.py, phases/18-ethics-safety-alignment/17-wmdp-dual-use-evaluation/code/main.py

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `rd_automation_share` | 0.5 | Tác nhân kích hoạt L19 AI R&D-4 |
| `metr_horizon_hours` | 40.0 | Tác nhân kích hoạt L19, tính bằng giờ |
| `aar_outperform_share` | 0.4 | Tác nhân kích hoạt L19 |
| `eval_context_gaming_rate` | 0.2 | Trên mức đó, lập luận thêm phần 7 |
| `iters` | 4000 | Các bước khớp logistic L21 |
| `strength` | 0.9 | Unlearning L17, với `collateral` 0.03 |
| `agent_autonomy_hours` | 4.0 | L22 gắn nhãn `rogue_ais` tại hoặc trên mức đó |

## Troubleshooting
type: troubleshooting
from: phases/15-autonomous-systems/19-anthropic-rsp/docs/en.md, phases/15-autonomous-systems/20-openai-preparedness-deepmind-fsf/docs/en.md, phases/15-autonomous-systems/21-metr-external-evaluation/docs/en.md, phases/15-autonomous-systems/21-metr-external-evaluation/code/main.py, phases/18-ethics-safety-alignment/17-wmdp-dual-use-evaluation/docs/en.md, phases/18-ethics-safety-alignment/30-dual-use-risk-cyber-bio-chem-nuclear/docs/en.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Danh mục được quan sát, không có gì kích hoạt | Danh mục nghiên cứu trong PF v2 | Kiểm tra Được theo dõi so với Nghiên cứu |
| Biện pháp được đọc thành lời hứa của phòng thí nghiệm | Nó nằm trong tầng ngành | Kiểm tra tầng của từng cam kết |
| Các con số năng lực quá thấp | Mô hình che giấu năng lực trên các đánh giá | Thêm đánh giá bên ngoài, đối kháng |
| Chân trời trên độ tin cậy triển khai | Các công cụ lý tưởng hóa, không có hệ quả | Coi là cận trên. Đo các tác vụ của bạn |
| Chân trời xa ground truth | Lách ngữ cảnh đánh giá | Chạy một cuộc kiểm toán lách |
| Lỗi `horizon undefined` | Độ dốc khớp `w` là ~0 | Bao phủ các độ dài tác vụ từ phút đến giờ |
| WMDP cao, rủi ro thực không rõ | Đại diện, không phải thước đo triển khai | Thêm các nghiên cứu khơi gợi ở người mới |
| Các bộ lọc chỉ ngăn người mới | Trần tuyệt đối của chuyên gia | Gia cố việc khơi gợi, unlearning, kiểm soát |

## Q&A
type: qa
from: phases/15-autonomous-systems/19-anthropic-rsp/docs/en.md, phases/15-autonomous-systems/19-anthropic-rsp/code/main.py, phases/15-autonomous-systems/21-metr-external-evaluation/docs/en.md, phases/18-ethics-safety-alignment/18-frontier-safety-frameworks-rsp-pf-fsf/docs/en.md

- **RSP v3.0 có ràng buộc không?** Không. Không có gì buộc Anthropic tuân theo nó.
- **Khi nào phép kiểm tra AI R&D-4 minh họa vượt ngưỡng?** Khi bất kỳ hai trong ba tác nhân kích hoạt phát động.
- **Tại sao dẫn đầu bằng chân trời 50%?** Nó là điểm trực quan nhất.
- **Điều gì thay thế điều khoản tạm dừng năm 2023?** Một lập luận khẳng định. Tiến hành nếu các biện pháp giảm thiểu là đầy đủ.
- **Tại sao các nhà phê bình không thích các điều khoản điều chỉnh?** Chúng tạo ra một cuộc đua xuống đáy.
