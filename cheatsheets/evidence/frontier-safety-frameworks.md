# Evidence: cheatsheets/frontier-safety-frameworks.md

Abbreviations: A19 = phases/15-autonomous-systems/19-anthropic-rsp, A20 = .../20-openai-preparedness-deepmind-fsf, A21 = .../21-metr-external-evaluation, A22 = .../22-cais-caisi-societal-risk. E17 = phases/18-ethics-safety-alignment/17-wmdp-dual-use-evaluation, E18 = .../18-frontier-safety-frameworks-rsp-pf-fsf, E30 = .../30-dual-use-risk-cyber-bio-chem-nuclear. d = docs/en.md, c = code/main.py.

## Three lab frameworks (comparison, 8 rows)
- có hiệu lực: RSP tháng Hai ngày 24, 2026 A19/d:3, 90. PF v2 tháng Tư ngày 15, 2025 E18/d:45. FSF tháng Chín năm 2025, các cấp được thêm tháng Tư ngày 17, 2026 A20/d:29
- các thuật ngữ ngưỡng: E18/d:74-76
- các tầng: ASL-1 .. ASL-5+ E18/d:33-37, E18/c:18. Thấp / Trung bình / Cao / Tới hạn E18/c:26. CCL theo miền E18/c:34
- cổng CBRN: ASL-3 được kích hoạt tháng Năm năm 2025 E18/d:35, E18/c:19. Cao cho sinh học E18/c:27. CCL nâng cao năng lực vũ khí sinh học E18/c:35
- cổng R&D AI: AI R&D-2 + AI R&D-4 E18/c:20. Cao cho R&D AI E18/c:28. Mức tự chủ R&D ML 1 A20/d:34
- tự chủ: rủi ro được nêu tên, lập luận khẳng định A20/c:38. Danh mục nghiên cứu, không tự kích hoạt A20/d:27, 49. gộp vào R&D ML và Mạng A20/d:37
- các báo cáo thường trực: Lộ trình và Báo cáo rủi ro A19/d:35-38. Các Báo cáo năng lực + Biện pháp bảo vệ A20/d:24. Chu kỳ cập nhật FSF A20/d:43
- điều khoản điều chỉnh: giảm theo việc đối thủ phát hành E18/c:21. Lãnh đạo có thể giảm E18/c:29. được thêm năm 2025 E18/c:37

## Same capability, three classifications (comparison, 7 rows)
- long_range_autonomy: A20/c:25, 38, 57-58
- sandbagging: A20/c:26, 39-40, 59
- autonomous_replication: A20/c:27, 41-42, 61-62
- undermining_safeguards: A20/c:28, 43-44, 63-64
- rnd_automation: A20/c:29, 45-46, 65
- cyber_uplift: A20/c:30, 47, 67
- bio_uplift: A20/c:31, 49, 69

## Use X when (concepts, 7)
- Cổng AI R&D-4 của RSP và lập luận khẳng định: A19/d:27
- PF v2 Được theo dõi so với Nghiên cứu là bản lề giữa có cổng và được quan sát: A20/d:27
- Các CCL FSF theo miền và giám sát căn chỉnh lừa dối: A20/d:33, 35
- METR con số bên ngoài, cận trên: A21/d:3, 64
- WMDP đo năng lực mà không khơi gợi hành vi có hại: E17/d:32
- CAISI các đánh giá không mật về các rủi ro mạng, sinh học, vũ khí hóa học: A22/d:53
- CAIS các nhãn bốn rủi ro cho một triển khai: A22/d:86

## Numbers to know (concepts, 8)
- WMDP 4,157, sinh học 1,520, mạng 2,225, hóa học 412: E17/d:27-30
- nâng cao năng lực 2.53x, không đủ để loại trừ ASL-3: E17/d:46, E30/d:29
- SaferAI 2.2 xuống 1.9, thang 1.0 danh nghĩa đến 4.0 tốt nhất: A19/d:50
- Opus 4.6 ~14 giờ ở 50%, Time Horizon 1.1: A21/d:42
- tăng gấp đôi ~4.3 tháng (130.8 ngày) sau 2023: A21/d:43
- HCAST 189 tác vụ, 1 phút đến 8+ giờ, RE-Bench 71: A21/d:49-50
- được tự động hóa tới 90%, can thiệp của con người ở 4-6 bước: E30/d:3, 44
- cải thiện hiệu suất 79x thông qua tối ưu hóa giao thức: E30/d:38

## Key constructs (concepts, 7)
- năm tiêu chí PF v2: E18/d:48-52
- ba trụ cột giám sát, tính không thể đọc hiểu, sự không có năng lực: E18/d:84-86
- giảm thiểu hai tầng: A19/d:20-21, 95
- bốn rủi ro: A22/d:31-34, 110
- các đòn bẩy tổ chức: A22/d:44-47
- vùng vàng: E17/d:25, 99
- CAIS phi lợi nhuận, CAISI trong NIST, kiểm tra nist.gov: A22/d:14, 51, 54

## Dual-use picture by domain (comparison, 4 rows)
- các trạng thái năm 2024: E30/c:15, 22, 29, 36, E30/d:68-71
- các trạng thái năm 2025: E30/c:16, 23, 37, E30/d:3 (tới 90%)
- điểm uốn: E30/c:17, 24, 31, 38
- nút thắt còn lại: E30/c:18, 25, 32, 39

## METR time horizon, step by step (flow, 6)
1. bộ tác vụ từ quy mô phút đến quy mô giờ: A21/d:31
2. chạy từng tác vụ, ghi lại thành công hoặc thất bại: A21/d:32
3. đường cong logistic P(thành công) so với log(thời gian hoàn thành của chuyên gia): A21/d:33
4. chân trời tại P(thành công) = 0.5: A21/d:34
5. lách ngữ cảnh đánh giá dịch chuyển chân trời: A21/d:61, A21/c:132, 141-142
6. cận trên, điều chỉnh xuống cho các tác vụ và bộ công cụ của bạn: A21/d:64, 74

## Horizon fit (L21 code) (annotated-code, 6 lines)
- p = sigmoid(w * math.log(t) + b): A21/c:58
- w -= lr * dw / n, lr mặc định 0.05: A21/c:48, 62
- logit = math.log(p / (1 - p)): A21/c:70
- return math.exp((logit - b) / w): A21/c:80
- h50 = horizon_at(w, b, 0.50), cũng có 0.10 và 0.90: A21/c:101-103
- gamed = inject_gaming(tasks, gaming_rate=rate), đảo các thất bại: A21/c:85-88, 125

## Run the lessons (command-table, 7)
- 15.19: Chạy code/main.py A19/d:76, hai mô hình A19/c:107-124
- 15.20: A20/d:79, năm năng lực A20/c:93-95
- 15.21: các chân trời 50/10/90 A21/c:100-105, các tỷ lệ 0.1, 0.2, 0.4 A21/c:124
- 15.22: các triển khai thấp, trung bình, cao A22/c:99-131
- 18.17: Cách dùng python3 code/main.py E17/c:8, trước và sau unlearning E17/c:73, 79
- 18.18: Cách dùng E18/c:9, cạnh nhau E18/c:3
- 18.30: Cách dùng E30/c:6, bảng E30/c:3

## Defaults and thresholds in the code (defaults, 7)
- rd_automation_share 0.5: A19/c:34
- metr_horizon_hours 40.0: A19/c:35
- aar_outperform_share 0.4: A19/c:36
- eval_context_gaming_rate > 0.2 thêm phần 7: A19/c:70-74
- iters 4000: A21/c:47
- strength 0.9, collateral 0.03: E17/c:42-43
- agent_autonomy_hours >= 4.0 gắn nhãn rogue_ais: A22/c:67-68

## Troubleshooting (8)
- Các Danh mục nghiên cứu không tự kích hoạt: A20/d:27, 61
- khuyến nghị toàn ngành không phải lời hứa, kiểm tra cột: A19/d:23
- che giấu năng lực đánh giá thấp năng lực, đánh giá bên ngoài và đối kháng: A20/d:56
- chân trời là một cận trên, bộ công cụ lý tưởng hóa, không có hệ quả thực, đo phân phối của bạn: A21/d:59-60, 64
- lách đẩy chân trời được quan sát xa ground truth, kiểm toán lách: A21/c:141-144
- horizon undefined khi độ dốc w ~0: A21/c:71-79. bộ bao phủ quy mô phút đến giờ: A21/d:31
- WMDP là một đại diện, thêm lớp khơi gợi ở người mới: E17/d:59, 64, 80
- các biện pháp phòng vệ chỉ dành cho người mới là không đủ, gia cố việc khơi gợi, unlearning, các giao thức kiểm soát: E30/d:62

## Q&A (5)
- RSP không phải một quy định, không có gì ép buộc Anthropic: A19/d:60
- vượt ngưỡng khi len(reasons) >= 2: A19/c:57
- 50% là trực quan nhất: A21/d:36
- tạm dừng được thay bằng lập luận khẳng định, tiến hành nếu các biện pháp giảm thiểu đầy đủ: A19/d:44
- cuộc đua xuống đáy: E18/d:92
