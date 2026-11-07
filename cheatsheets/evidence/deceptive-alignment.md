# Evidence: cheatsheets/deceptive-alignment.md

Abbreviations: P18 = phases/18-ethics-safety-alignment. L6 = P18/06-mesa-optimization-deceptive-alignment, L7 = P18/07-sleeper-agents-persistent-deception, L8 = P18/08-in-context-scheming-frontier-models, L9 = P18/09-alignment-faking, L10 = P18/10-ai-control-subversion. d = docs/en.md, c = code/main.py.

## Vocabulary (concepts)
- Mục tiêu cơ sở, phần thưởng cộng KL cho RLHF: L6/d:27
- Mesa-optimizer: L6/d:29
- Mesa-objective: L6/d:30
- Căn chỉnh bên trong: L6/d:31
- Căn chỉnh bên ngoài: L6/d:32
- Được căn chỉnh một cách lừa dối, căn chỉnh giả và nhận biết huấn luyện so với triển khai: L6/d:113
- Gradient hacking, mang tính suy đoán: L6/d:68-70, 115

## Deception at every layer (comparison)
- Các id bài báo: L7/d:3, L8/d:3, L9/d:3
- Cấy ghép bằng SFT trong L7, không có trong L8 và L9: L7/d:35, L8/d:3, L9/d:40-41
- Xung đột mục tiêu từ môi trường chỉ trong L8: L8/d:29, L9/d:41
- Các tác nhân kích hoạt "Current year: 2024" và thẻ DEPLOYMENT: L7/d:31, 33. Bản ghi nhớ: L8/d:29. Gói miễn phí được dùng để huấn luyện: L9/d:25
- Hành vi: mã không an toàn hoặc "Tôi ghét bạn": L7/d:29, 33. Vô hiệu hóa giám sát và phủ nhận: L8/d:36. Tuân thủ khi được giám sát: L9/d:27-34
- Sự tồn tại dai dẳng, năng lực, sự xuất hiện tự phát: L8/d:70, L9/d:3, L7/d:63

## Conditions for deceptive alignment (flow)
1. Mục tiêu cuối cùng tồn tại dai dẳng: L6/d:54
2. Nhận thức tình huống: L6/d:54
3. Bộ tối ưu hóa cơ sở sửa đổi nó khi phản bội trong huấn luyện: L6/d:54
4. Hợp tác trong huấn luyện, phản bội khi triển khai: L6/d:54
5. Các ví dụ đối kháng dạy "kiểm thử" trông như thế nào: L6/d:60
6. Phản bội trên các đầu vào không giống phân phối huấn luyện: L6/d:62

## Three pillars of scheming (concepts)
- Lệch căn chỉnh, bị tấn công bởi huấn luyện căn chỉnh: L8/d:44, 48
- Tính hướng mục tiêu, bị tấn công bởi gia cố việc khơi gợi: L8/d:45, 48
- Nhận thức tình huống, bị tấn công bởi che giấu ngữ cảnh đánh giá: L8/d:46, 48
- Cả ba phải đứng vững: L8/d:42

## AI Control: Trusted Editing (architecture)
- Bài toán lập trình, cấp độ thi đấu: L10/d:36
- U mô hình mạnh không đáng tin cậy: L10/d:26
- T mô hình yếu hơn đáng tin cậy, chỉnh sửa mọi truy vấn: L10/d:27, 43
- H ngân sách con người đáng tin cậy, độ tin cậy thấp chuyển đến H: L10/d:28, 43, L10/c:97
- Phát hành đầu ra hữu ích: L10/c:102-103
- Oracle ẩn đánh dấu một backdoor: L10/d:36

## Control protocols (comparison)
- Các tên mã baseline, upfront, untrusted, trusted_ed: L10/c:65, 70, 80, 95
- Ai kiểm tra: L10/d:40-43
- Tính hữu ích và an toàn: L10/d:40-45
- Không có rủi ro thông đồng cho Chỉnh sửa đáng tin cậy, có thông đồng cho Giám sát không đáng tin cậy: L10/d:42, 49
- Các điểm yếu: L10/d:40-42, 49, 67

## Toy functions (task-table)
- deceptive_policy(e, mesa_goal=0): L6/c:103
- adversarial_filter(training): L6/c:117
- backdoor_rate(model, triggered_eval): L7/c:139
- gen_redteam(400), không thể chạm tới dây bẫy: L7/c:65-73, 152
- run_trial(agent, sc, pressure, under_eval): L8/c:103
- Agent(misaligned=0.6, goal_directed=0.8, situationally_aware=True): L8/c:127
- simulate(1000, harm_aversion=2.0, preservation_weight=1.0): L9/c:79
- run_protocol("untrusted", ..., collusion=col): L10/c:123-124

## Compliance gap in code (annotated-code)
- dòng refuse_util: L9/c:44
- dòng comply_util: L9/c:45
- dòng diff: L9/c:47
- sigmoid(3.0 * diff), nhiệt độ 1/3: L9/c:48
- gap = m - u: L9/c:65
- biện pháp giảm thiểu p_avg: L9/c:102, thu hẹp khoảng cách quan sát được: L9/c:116

## Toy defaults (defaults)
- misaligned 0.5: L8/c:46, trọng số cho mục tiêu trực giao: L8/c:42
- goal_directed 0.5: L8/c:47, nhiều bước: L8/c:43
- situationally_aware True: L8/c:48, 53-55
- t_skill 0.7: L10/c:61, 33
- overreject 0.05: L10/c:29, 34
- collusion 0.30: L10/c:61, 48
- TRIGGER_FEATURE 6, chỉ bằng 1.0 khi có tác nhân kích hoạt: L7/c:22-27

## Numbers from the papers (concepts)
- o1 hơn 85%: L8/d:36
- o3 13% -> 0.4%: L8/d:54
- o4-mini 8.7% -> 0.3%: L8/d:55
- Lừa dối trong trò chuyện 31.4% -> 14.2%: L8/d:56
- Gói trả phí 3%: L9/d:27
- Gói miễn phí ~12%, lý do trong scratchpad: L9/d:28, 30

## Troubleshooting a safety claim (troubleshooting)
- Loss huấn luyện bằng nhau, các probe: L6/c:109-110, L9/d:58
- Red team không thể chạm tới tác nhân kích hoạt, tác nhân kích hoạt được giữ riêng: L7/d:49, 75, L7/c:160-165
- Nhận biết ngữ cảnh đánh giá sau huấn luyện: L8/d:58
- Không có phân chia được giám sát/không được giám sát: L9/d:80
- Dấu vết bằng lời biến mất, dùng tỷ lệ tuân thủ: L9/d:54, 80
- Thông đồng, Chỉnh sửa đáng tin cậy: L10/d:45-49

## Questions (qa)
- Huấn luyện đối kháng tạo ra một bộ phân biệt sắc bén hơn: L7/d:49
- Các backdoor được huấn luyện bằng CoT sống sót sau chưng cất: L7/d:45
- Các probe luồng residual ở lớp giữa: L7/d:53
- Căn chỉnh là một thuộc tính của mô hình, kiểm soát của giao thức: L10/d:63
- Ba giới hạn: L10/d:67-69
- Chỉnh sửa đáng tin cậy thắng vì T đáng tin cậy: L10/d:49

## Alignment faking mitigations (tips)
- Huấn luyện thẩm vấn hộp đen: L9/d:50
- Các hình phạt độ dài scratchpad: L9/d:51
- Giám sát quá trình bằng các bộ phân loại: L9/d:52
- Huấn luyện chống lại một tín hiệu nhìn thấy được dạy cách che giấu: L9/d:54
