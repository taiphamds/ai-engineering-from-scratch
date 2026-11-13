# Evidence: cheatsheets/marl-sim-to-real.md

Abbreviations: MA = phases/09-reinforcement-learning/10-multi-agent-rl, S2R = phases/09-reinforcement-learning/11-sim-to-real-transfer, MX = phases/16-multi-agent-and-swarms/20-marl-maddpg-qmix-mappo, VLA = phases/12-multimodal-ai/21-embodied-vlas-openvla-pi0-groot. d = docs/en.md, c = code/main.py.

## Core ideas and formulas (concepts, 8)
- Bộ trò chơi Markov, phần thưởng riêng: MA/d:170, MA/d:24
- hợp tác, đối kháng, tổng quát: MA/d:24
- tính không dừng phụ thuộc vào pi_-i: MA/d:28
- CTDE critic Q(s, a_1..a_n), chính sách trên o_i: MA/d:38
- QMIX đơn điệu, df/dQ_i >= 0: MX/d:47-48
- advantage COMA: MA/d:175
- khoảng cách thực tế: S2R/d:14, S2R/d:139
- vòng lặp 30 Hz, 33ms mỗi hành động: VLA/d:25

## MADDPG, QMIX, MAPPO (comparison, 7 rows)
- Năm 2017, 2018, 2022: MX/d:3
- Ý tưởng: critic theo agent thấy tất cả MX/d:32, trộn đơn điệu MX/d:153, hàm giá trị tập trung MX/d:59
- Bối cảnh: hợp tác, cạnh tranh, hỗn hợp MX/d:3, chỉ hợp tác MX/d:45, hợp tác MX/d:65
- Môi trường thử nghiệm: Particle World MX/d:24, SMAC MX/d:25, MAPPO năm benchmark MX/d:61
- Học: off-policy DDPG và on-policy PPO MX/d:157, phân rã giá trị MX/d:43
- Đặc điểm chính: ~10 agent MX/d:41, đơn điệu hạn chế MX/d:55, tinh chỉnh tối thiểu và ổn định MX/d:62-63
- Trạng thái: MADDPG giới thiệu CTDE MX/d:3, QMIX thống trị trên SMAC MX/d:3, MAPPO đường cơ sở mặc định MX/d:65

## CTDE: train central, act local (architecture, 6 nodes)
- Quan sát Agent 1, chỉ cục bộ khi triển khai: MX/d:39, MX/d:82
- Quan sát Agent 2, chỉ cục bộ khi triển khai: MX/d:82
- Actor 1 mu_i(o_i) ánh xạ quan sát riêng thành hành động: MX/d:32
- Actor 2 mu_i(o_i) ánh xạ quan sát riêng thành hành động: MX/d:39
- môi trường, hành động chung, phần thưởng chung: MA/d:56, MA/d:78
- critic tập trung thấy mọi quan sát và hành động trong huấn luyện: MX/d:3, MX/d:32

## Sim-to-real recipe (flow, 6 steps)
1. mô phỏng song song với trọng lực, ma sát, hệ số khuếch đại động cơ, tải trọng được ngẫu nhiên hóa: S2R/d:43
2. giáo viên với thông tin đặc quyền: S2R/d:44
3. học sinh từ cảm nhận bản thể: S2R/d:45
4. thích nghi quan sát autoencoder tùy chọn: S2R/d:46
5. zero-shot trên 10+ môi trường: S2R/d:47
6. vài phút fine-tuning thực với PPO có ràng buộc an toàn: S2R/d:47

## Independent against joint Q (annotated-code, 8 lines)
- a1, a2 epsilon_greedy: MA/c:50-51
- bước chung với (a1, a2): MA/c:52
- target1 và cập nhật Q1: MA/c:58, MA/c:60
- reward = 10.0 if done else -1.0: MA/c:26
- danh sách joint_actions, 16 cặp: MA/c:69, MA/d:78
- ja = max(joint_actions, key=...): MA/c:79

## Domain randomization in code (annotated-code, 7 lines)
- slip_ep = rng.uniform(slip_low, slip_high): S2R/c:56
- step với slip_ep, trượt vuông góc: S2R/c:14-16, S2R/c:60
- Q_fixed = train_fixed(0.0, rng=rng): S2R/c:97
- Q_dr = train_dr(0.0, 0.3, rng=rng): S2R/c:99
- quét slip và các lần gọi evaluate, nhãn OOD trên 0.3: S2R/c:103-110

## Four VLAs side by side (comparison, 5 rows)
- Định dạng hành động: RT-2 256 bin VLA/d:32, OpenVLA 256 bin VLA/d:45, pi0 chuyên gia flow-matching VLA/d:59, GR00T head hành động Hệ thống 1 VLA/d:74
- Backbone: PaLM-X VLA/d:34, 7B Llama + DINOv2 + SigLIP VLA/d:45, transformer hành động nhỏ VLA/d:61, VLM lớn + head hành động nhỏ VLA/d:73-74
- Tốc độ: 3-5 Hz VLA/d:41, 4-5 Hz trên một A100 VLA/d:49, ~5 bước khử nhiễu, 50 Hz VLA/d:63, 50-100 Hz và ~1 Hz VLA/d:73-74
- Chi tiết: 10 token mỗi bước VLA/d:32, fine-tuning LoRA VLA/d:47, 50-chuỗi bước VLA/d:61, >30 DOF VLA/d:71
- Dữ liệu: ~1:1 VLA/d:94, Open X-Embodiment VLA/d:47, VLA/d:88, ~0.5:1 VLA/d:94, tương tự VLA/d:94, Omniverse sim-to-real VLA/d:78

## Tasks in code (task-table, 8)
- independent_q(episodes=1500, ...): MA/c:41, MA/c:131
- joint_q_learning(episodes=1500, ...): MA/c:67, MA/c:132
- train_dr(0.0, 0.3, rng=rng): S2R/c:99
- evaluate(Q_dr, slip): S2R/c:105
- bench(label, runner) với run_mappo_style: MX/c:131, MX/c:148
- python3 code/main.py: MX/d:119
- discretize(action, bins=256): VLA/c:15, VLA/c:86
- fast_compress(trajectory, keep_coeff=4): VLA/c:41, VLA/c:69

## Defaults in the lesson code (defaults, 8)
- alpha 0.1: MA/c:41, S2R/c:35
- gamma 0.95: MA/c:41, S2R/c:35
- epsilon / eps 0.15: MA/c:41, S2R/c:35
- episodes 1500, 3000 trong DR: MA/c:41, S2R/c:35, S2R/c:52
- Uniform[0.0, 0.3]: S2R/c:93, S2R/c:99
- max_steps 50, 500 lần thử: MX/c:69, MX/c:133
- bins 256, độ rộng bin 2/255: VLA/c:15, VLA/c:92
- keep_coeff 4: VLA/c:41, VLA/c:69

## Troubleshooting (troubleshooting, 8)
- drift chính sách / đuổi theo, critic tập trung, LR chậm, đóng băng từng agent một: MA/d:114
- replay không dừng, gắn nhãn lại hoặc đặt trọng số theo độ gần đây: MA/d:112
- phân bổ đóng góp, COMA hoặc shaping theo agent: MA/d:113
- các chu kỳ giải đấu, chơi giải đấu: MA/d:117
- quá nhiều ngẫu nhiên hóa, khớp phân phối thực dự kiến: S2R/d:82
- không gian tham số bị nhận dạng sai, đo hồ sơ robot thực: S2R/d:84
- rò rỉ thông tin đặc quyền, giáo viên có thể hiện thực hóa bởi học sinh: S2R/d:85
- không có miền an toàn, các giới hạn tốc độ, mô-men xoắn, khớp trong một bộ điều khiển không học: S2R/d:87

## Abbreviations (glossary, 8)
- CTDE: MA/d:171
- IPPO: MA/d:172
- COMA: MA/d:40, MA/d:175
- DR: S2R/d:140
- SI: S2R/d:141
- ADR: S2R/d:145
- VLA: VLA/d:142
- FAST: VLA/d:53

## Rules of thumb (tips, 7)
- bắt đầu với MAPPO: MX/d:132
- Q độc lập chỉ cho các tác vụ liên kết lỏng: MA/d:36, MA/d:157
- tự chơi cho tổng bằng không, giải đấu cho các chu kỳ: MA/d:44, MA/d:46
- ghi nhật ký luồng của mọi agent: MX/d:133
- kiểm thử biến thể mô phỏng giữ riêng: S2R/d:86
- khoảng DR rộng hơn 3x độ biến thiên đo được: S2R/d:126
- LoRA trên 100-1000 bản minh họa: VLA/d:88

## Questions (qa, 5)
- Q độc lập thất bại trên các tác vụ liên kết chặt: MA/d:100
- bộ trộn đơn điệu cho phép từng agent argmax: MX/d:51
- huấn luyện slip 0.0 suy giảm khi slip thực > 0: S2R/d:78
- chỉ dùng robot thất bại trên các chỉ dẫn mới: VLA/d:96
- lập kế hoạch chậm không chặn điều khiển nhanh: VLA/d:76
