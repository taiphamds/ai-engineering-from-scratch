---
id: sre-for-ai
title: SRE, Incidents and Postmortems for AI
code: IP
subtitle: Triage các sự cố LLM với các agent, gate mọi bản sửa, viết các postmortem gắn với bằng chứng và nén log cho một trợ lý.
hue: 352
sources: phases/17-infrastructure-and-production/23-sre-for-ai, phases/17-infrastructure-and-production/24-chaos-engineering-llm, phases/19-capstone-projects/06-devops-troubleshooting-agent, projects/postmortem-writer, projects/log-volume-reduction-lab
source_hash: 3245264d2ae57f3e
---

## Incident symptoms
type: troubleshooting
from: phases/17-infrastructure-and-production/23-sre-for-ai/code/main.py, phases/17-infrastructure-and-production/23-sre-for-ai/docs/en.md, phases/19-capstone-projects/06-devops-troubleshooting-agent/code/ts/src/agent.ts, phases/19-capstone-projects/06-devops-troubleshooting-agent/docs/en.md, phases/19-capstone-projects/06-devops-troubleshooting-agent/code/main.py, projects/log-volume-reduction-lab/README.md

| Triệu chứng | Nguyên nhân | Cách khắc phục |
|---|---|---|
| Tỷ lệ lỗi cao trong checkout | OOM vLLM từ đột biến KV cache | Khởi động lại pod. Giảm `--gpu-memory-utilization` xuống 0.85 |
| Bộ nhớ GPU tại 98% trước đột biến | OOM KV cache dưới mức đồng thời tăng đột biến | Áp dụng runbook RB-017 |
| Hai mô hình bất đồng về nguyên nhân gốc | Nguyên nhân gốc có thể bị ảo giác | Chuyển cấp với cả hai giả thuyết nhìn thấy được |
| Pod OOMKilled hai lần trong 10m | Yêu cầu bộ nhớ 256Mi quá thấp | Yêu cầu 512Mi, giới hạn 1Gi |
| CrashLoopBackOff trên auth-svc | Đường dẫn probe đổi thành /ready | Hoàn nguyên đường dẫn probe về /healthz |
| Image `checkout-api:v2.41` thất bại /healthz | Rollout không hợp lệ 14m trước | Rollback về v2.40 sau phê duyệt |
| `blocked: no slack approval` | Công cụ phá hủy không có người phê duyệt | Lấy phê duyệt thẻ Slack |
| Dòng disk-full hiếm bị mất khỏi ngữ cảnh | Lấy mẫu đồng đều với ngân sách 8 | Sử dụng chính sách `rarity` |

## Multi-agent triage
type: flow
from: phases/17-infrastructure-and-production/23-sre-for-ai/docs/en.md, phases/17-infrastructure-and-production/23-sre-for-ai/code/main.py

1. **Supervisor**: chia sự cố thành các truy vấn phụ.
2. **Agent log**: tìm kiếm log. Tìm mẫu lỗi phổ biến nhất.
3. **Agent chỉ số**: PromQL. Tìm đột biến bộ nhớ GPU trước các lỗi.
4. **Agent runbook**: truy xuất tài liệu. Khớp một runbook đã biết.
5. **Supervisor**: nhóm các nguyên nhân gốc. Hai hoặc nhiều agent đồng thuận nghĩa là có độ tin cậy.
6. **Con người**: phê duyệt hoặc chuyển hướng giả thuyết và bằng chứng.
7. **Hành động**: chỉ một hành động an toàn hẹp, ví dụ khởi động lại pod.

## K8s troubleshooting agent
type: architecture
from: phases/19-capstone-projects/06-devops-troubleshooting-agent/docs/en.md

```arch
node | hook | 1,1 | Alert webhook | PagerDuty or Alertmanager | client
node | recv | 2,1 | FastAPI receiver | affected object, SLO breach | process
node | agent | 3,1 | Root-cause agent | sample, walk, hypothesize | model
node | graph | 2,2 | K8s knowledge graph | ownership, scheduling | store
node | tele | 3,2 | Telemetry slices | Prometheus, Loki, Tempo | store
node | slack | 4,1 | Slack brief | top-3, approval buttons | client
node | argo | 4,2 | ArgoCD rollback hook | after approval | process
node | audit | 4,3 | Audit log | considered vs executed | store
edge | hook | recv | webhook
edge | recv | agent | alert
edge | agent | graph | walk
edge | agent | tele | last 15m
edge | agent | slack | ranked hypotheses
edge | slack | argo | approved
edge | argo | audit | append
```

## Remediation scope
type: comparison
from: phases/17-infrastructure-and-production/23-sre-for-ai/docs/en.md, phases/19-capstone-projects/06-devops-troubleshooting-agent/code/main.py, phases/19-capstone-projects/06-devops-troubleshooting-agent/docs/en.md

| Yếu tố | An toàn, hẹp | Không an toàn, rộng |
|---|---|---|
| Pod và mã | Khởi động lại pod | Triển khai mã mới |
| Các lần triển khai | Hoàn nguyên một lần triển khai cụ thể | Thay đổi cấu trúc liên kết dịch vụ |
| Dung lượng | Scale trong các giới hạn đã phê duyệt trước | Sửa các giới hạn tài nguyên |
| Cấu hình và truy cập | Bật một feature flag đã phê duyệt trước | Thay đổi IAM, sửa các cơ sở dữ liệu |
| Các động từ RBAC | get, list, describe | delete, exec, scale |
| Các công cụ capstone | `kubectl_get`, `promql`, `logql` | `kubectl_delete`, `argocd_rollback` |
| Gate | Chạy ngay | Cần phê duyệt Slack |

## Hypothesis score
type: annotated-code
lang: python
from: phases/19-capstone-projects/06-devops-troubleshooting-agent/code/main.py

```python
def score(self) -> float:
    recency_w = max(0.0, 1.0 - self.recency_mins / 60.0)  # 0 after 60 min
    path_w = 1.0 / (1 + self.path_len)  # short graph path wins
    return (recency_w * 0.35 +
            self.specificity * 0.35 +  # 0..1
            min(len(self.citations), 5) / 5 * 0.2 +  # caps at 5 citations
            path_w * 0.1)
```

## Run the labs
type: task-table
span: 2
from: phases/17-infrastructure-and-production/23-sre-for-ai/docs/en.md, phases/19-capstone-projects/06-devops-troubleshooting-agent/code/main.py, phases/19-capstone-projects/06-devops-troubleshooting-agent/code/ts/README.md, projects/postmortem-writer/README.md, projects/log-volume-reduction-lab/README.md

| Tác vụ | Mã |
|---|---|
| Bộ mô phỏng triage đa agent, bài học 23 | `code/main.py` |
| Agent đồ thị K8s với gate phê duyệt | `python main.py` |
| Tự kiểm tra khung Slack, rồi các kiểm thử | `npm start` và `npm test` |
| Máy chủ tương tác Slack | `npm run serve` |
| Gói postmortem từ các ví dụ | `go run . --events ../examples/events.jsonl --review ../examples/review.json --out /tmp/incident-packet` |
| Build công cụ ngữ cảnh log | `rustc --edition 2021 main.rs -o /tmp/log-context` |
| Nén log, ngân sách 8, rarity | `/tmp/log-context fixtures/burst.log 8 rarity /tmp/context.jsonl` |
| Báo cáo độ bao phủ mẫu hiếm | `python3 main.py fixtures/burst.log /tmp/context.jsonl --out /tmp/coverage.json` |

## Limits in the code
type: defaults
from: phases/19-capstone-projects/06-devops-troubleshooting-agent/code/ts/src/slack_verify.ts, projects/log-volume-reduction-lab/solution/main.rs, projects/log-volume-reduction-lab/solution/main.py, projects/postmortem-writer/solution/integration.go

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `REPLAY_WINDOW_SECONDS` | 60 * 5 | Các yêu cầu Slack cũ hơn là lỗi thời |
| `SIGNATURE_VERSION` | v0 | HMAC sha256 trên v0:ts:body |
| `rare_max` | 2 | Tần suất mẫu hiếm |
| Kích thước đầu vào log | 1_048_576 | Byte, một MiB |
| Các bản ghi log | 10_000 | Các dòng mỗi đầu vào |
| Độ dài dòng log | 4096 | Byte mỗi dòng |
| Kích thước JSONL sự kiện | 2<<20 | Các sự kiện postmortem |
| Các tuyên bố và hành động | 100 | Mỗi loại, mỗi lần đánh giá |

## Postmortem packet rules
type: concepts
from: projects/postmortem-writer/solution/stage1.go, projects/postmortem-writer/solution/stage2.go, projects/postmortem-writer/solution/stage3.go, projects/postmortem-writer/solution/integration.go, projects/postmortem-writer/solution/main.go, projects/postmortem-writer/README.md

- **Sự kiện**: một hàng JSONL với `id`, `second`, `kind` và `message`.
- **Dòng thời gian**: sắp xếp theo giây. Các trường hợp bằng nhau sắp xếp theo ID.
- **Tuyên bố**: văn bản không trống và ít nhất một ID sự kiện đã biết riêng biệt.
- **Trích dẫn**: mỗi ID bằng chứng cần một chuỗi con chính xác của thông điệp của nó.
- **Phê duyệt**: `approved` cần một `sourceSHA256` khớp và một người đánh giá.
- **Hành động**: trạng thái `open`, `doing` hoặc `done`. Chỉ `open` có thể không có người phụ trách.
- **Đầu ra**: index.html, packet.json và packet.txt, được ghi với `0600`.

## Error strings
type: command-table
from: projects/postmortem-writer/solution/integration.go, projects/postmortem-writer/solution/types.go, projects/log-volume-reduction-lab/solution/main.rs, projects/log-volume-reduction-lab/solution/main.py

| Lệnh | Chức năng |
|---|---|
| `review source changed` | Hash đánh giá khác file sự kiện |
| `approval requires matching source and reviewer` | Tuyên bố đã phê duyệt không có hash hoặc người đánh giá |
| `quote for <id>` | Trích dẫn trống hoặc không trong thông điệp |
| `budget exceeded` | Quá nhiều sự kiện, tuyên bố hoặc byte |
| `conflict` | ID sự kiện hoặc ID bằng chứng trùng lặp |
| `expected LEVEL<TAB>message` | Dòng log không có tab |
| `group count mismatch` | Số đếm ngữ cảnh khác nguồn |
| `invalid locator` | firstLine hoặc lastLine ngoài phạm vi |

## Q&A
type: qa
from: phases/17-infrastructure-and-production/23-sre-for-ai/docs/en.md, phases/19-capstone-projects/06-devops-troubleshooting-agent/docs/en.md, projects/postmortem-writer/solution/stage4.go, projects/log-volume-reduction-lab/README.md

- **Log kiểm toán ghi lại gì?** Mọi lệnh được cân nhắc, thực thi hoặc phê duyệt, và ai đã phê duyệt nó.
- **Tiêu chuẩn capstone là gì?** Ít nhất 80% nguyên nhân gốc đúng trên 20 sự cố tổng hợp.
- **Một giả thuyết nhanh đến đâu?** p50 dưới 5 phút từ cảnh báo đến bản tóm lược Slack.
- **Chỉ dự đoán có giúp không?** Không. Các dự đoán không có hành động là các dashboard.
- **Gói có chứng minh nguyên nhân không?** Không. Nguồn gốc được kiểm tra. Quan hệ nhân quả yêu cầu đánh giá.
- **Lấy mẫu đồng đều hay rarity?** Rarity. Đồng đều với ngân sách 8 bỏ lỡ dòng 138.

## Tips
type: tips
from: phases/17-infrastructure-and-production/23-sre-for-ai/docs/en.md, phases/17-infrastructure-and-production/24-chaos-engineering-llm/docs/en.md, projects/log-volume-reduction-lab/README.md

- Viết các runbook với các phần triệu chứng, giả thuyết, xác minh và hành động.
- Lưu các runbook và postmortem trong một DB vector để truy xuất.
- Trước chaos, có SLI/SLO, khả năng quan sát, rollback tự động, các runbook và trực.
- Tổ chức một game day hằng tháng. Kết thúc nó với một postmortem.
- Che giấu trước các log trước khi bạn gửi ngữ cảnh đến một trợ lý.
