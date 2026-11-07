---
id: a2a-and-agent-messaging
title: A2A and Agent Communication Protocols
code: A2
subtitle: MCP, A2A, ACP, ANP và FIPA-ACL đặt cạnh nhau. Agent Card, tác vụ, tên trên đường truyền và lỗi. A2A 1.0.1.
hue: 165
sources: phases/13-tools-and-protocols/19-a2a-protocol, phases/16-multi-agent-and-swarms/02-fipa-acl-heritage, phases/16-multi-agent-and-swarms/03-communication-protocols, phases/16-multi-agent-and-swarms/12-a2a-protocol
source_hash: 67d717f0e4fbfde7
---

## Four protocols side by side
type: comparison
span: 2
from: phases/16-multi-agent-and-swarms/03-communication-protocols/docs/en.md

| Yếu tố | MCP | A2A | ACP | ANP |
|---|---|---|---|---|
| Công dụng chính | Agent đến công cụ | Agent đến agent | Agent đến agent | Agent đến agent |
| Định dạng đặc tả | JSON-RPC | JSON-RPC / REST / gRPC | OpenAPI 3.1 (REST) | JSON-RPC |
| Khám phá | Liệt kê công cụ | `/.well-known/agent-card.json` | `GET /agents`, `/.well-known/agent.yml` | `/.well-known/agent-descriptions` |
| Danh tính | Ngầm định (cục bộ) | Các cơ chế bảo mật (OAuth, mTLS) | Cấp máy chủ | W3C DID (`did:wba`) với E2EE |
| Dấu vết kiểm toán | N/A | Cơ bản (lịch sử tác vụ) | TrajectoryMetadata | Chưa được đặc tả chính thức |
| Streaming | N/A | SSE | SSE | Không phụ thuộc transport |
| Tính năng riêng | Schema công cụ | Agent Card + Skill | Dấu vết kiểm toán quỹ đạo | Thương lượng siêu giao thức |
| Trạng thái | Ổn định | Ổn định (v1.0) | Đang gộp vào A2A | Đang phát triển tích cực |

## Use X when
type: concepts
from: phases/16-multi-agent-and-swarms/03-communication-protocols/docs/en.md, phases/13-tools-and-protocols/19-a2a-protocol/docs/en.md, phases/16-multi-agent-and-swarms/12-a2a-protocol/docs/en.md

- **MCP**: bạn muốn gọi một công cụ cụ thể. Agent đến công cụ.
- **A2A**: bạn muốn giao toàn bộ tác vụ cho một agent khác.
- **Các mẫu A2A + ACP**: bạn cần dấu vết kiểm toán để tuân thủ.
- **ANP + A2A**: các agent ở ngoài tổ chức của bạn và không chia sẻ hạ tầng.
- **A2A + message broker**: các agent bên ngoài trên hạ tầng dùng chung.
- **RPC trực tiếp**: các lời gọi nhỏ nhạy cảm về độ trễ. Vòng đời của A2A là bất đồng bộ.
- **Không giao thức**: các agent không cần nói chuyện với nhau.

## A2A call over HTTP+JSON
type: architecture
from: phases/16-multi-agent-and-swarms/12-a2a-protocol/docs/en.md, phases/16-multi-agent-and-swarms/12-a2a-protocol/code/main.py

```arch
node | client | 1,1 | Client agent | sends A2A-Version: 1.0 | client
node | card | 2,1 | Agent Card | /.well-known/agent-card.json | store
node | send | 1,2 | POST /message:send | returnImmediately | process
node | store | 2,2 | TaskStore | state + artifacts | store
node | poll | 3,2 | GET /tasks/{id} | until a terminal state | process
edge | client | card | discover
edge | client | send | message
edge | send | store | create task
edge | store | poll | task
```

## Task lifecycle with a pause
type: flow
from: phases/13-tools-and-protocols/19-a2a-protocol/docs/en.md, phases/13-tools-and-protocols/19-a2a-protocol/code/main.py, phases/16-multi-agent-and-swarms/03-communication-protocols/docs/en.md

1. **Client**: gửi `SendMessage` không có `taskId`. Máy chủ tạo Task.
2. **Máy chủ**: đặt `TASK_STATE_SUBMITTED`, rồi `TASK_STATE_WORKING`.
3. **Máy chủ**: dữ liệu bị thiếu. Nó đặt `TASK_STATE_INPUT_REQUIRED` với thông điệp `ROLE_AGENT`.
4. **Client**: gửi thông điệp mới với cùng `taskId` và một phần `data`.
5. **Máy chủ**: quay lại `TASK_STATE_WORKING` và thêm Artifact.
6. **Máy chủ**: đặt `TASK_STATE_COMPLETED`. Các trạng thái kết thúc là bất biến.
7. **Client**: một yêu cầu tiếp nối tạo tác vụ mới trong cùng `contextId`.

## A2A tasks on the wire
type: task-table
span: 2
from: phases/13-tools-and-protocols/19-a2a-protocol/docs/en.md, phases/16-multi-agent-and-swarms/12-a2a-protocol/docs/en.md, phases/16-multi-agent-and-swarms/12-a2a-protocol/code/main.py

| Tác vụ | Mã |
|---|---|
| Khám phá agent | `GET /.well-known/agent-card.json` |
| Gửi và chờ (JSON-RPC) | `"method": "SendMessage"` |
| Gửi, trả về ngay (HTTP+JSON) | `POST /message:send` với `configuration.returnImmediately` |
| Thăm dò tác vụ | `GetTask` hoặc `GET /tasks/{id}` |
| Stream tác vụ qua SSE | `SendStreamingMessage` hoặc `POST /message:stream` |
| Gắn lại vào tác vụ đang chạy | `SubscribeToTask` hoặc `/tasks/{id}:subscribe` |
| Hủy hoặc liệt kê tác vụ | `CancelTask`, `ListTasks` |
| Chạy máy chủ và client demo | `python3 code/main.py` |

## Agent Card and Message shape
type: annotated-code
lang: json
from: phases/13-tools-and-protocols/19-a2a-protocol/docs/en.md

```json
{"name": "research-agent", "version": "1.2.0",
 "supportedInterfaces": [{"url": "<url>",           // pick the first binding you speak
   "protocolBinding": "JSONRPC", "protocolVersion": "1.0"}],
 "capabilities": {"streaming": true, "pushNotifications": true},
 "securitySchemes": {"bearer": {"httpAuthSecurityScheme": {"scheme": "Bearer"}}},
 "securityRequirements": [{"schemes": {"bearer": {"list": []}}}],
 "defaultInputModes": ["text/plain"],               // media types
 "skills": [{"id": "summarize_paper", "tags": ["research"]}]}
{"messageId": "msg-001", "role": "ROLE_USER",       // or ROLE_AGENT
 "parts": [{"text": "Summarize this paper."},       // one content field per Part
   {"raw": "...", "filename": "paper.pdf", "mediaType": "application/pdf"},
   {"data": {"targetLength": "3 paragraphs"}}]}     // no kind field
```

## Defaults and numbers
type: defaults
from: phases/13-tools-and-protocols/19-a2a-protocol/docs/en.md, phases/16-multi-agent-and-swarms/12-a2a-protocol/docs/en.md, phases/16-multi-agent-and-swarms/12-a2a-protocol/code/main.py, phases/16-multi-agent-and-swarms/03-communication-protocols/docs/en.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `A2A_VERSION` | "1.0" | Gửi `A2A-Version: 1.0` trên mọi yêu cầu |
| Không có header `A2A-Version` | 0.3 | Máy chủ đọc yêu cầu dưới dạng phiên bản 0.3 |
| `returnImmediately` | False | `SendMessage` chặn cho đến khi kết thúc hoặc bị gián đoạn |
| `A2A_MEDIA_TYPE` | "application/a2a+json" | Kiểu nội dung của binding HTTP+JSON |
| `PORT` | 8765 | Máy chủ demo của bài học 16.12 |
| Thương lượng ANP | tối đa 10 vòng | Sau đó hết thời gian chờ |

## FIPA-ACL heritage
type: comparison
from: phases/16-multi-agent-and-swarms/02-fipa-acl-heritage/docs/en.md

| Đặc tả hiện đại | Tương ứng FIPA | Giữ | Bỏ |
|---|---|---|---|
| MCP `tools/call` | `request` | ý định, id tương quan | ngữ nghĩa, ontology |
| MCP `resources/read` | `query-ref` | ý định, id tương quan | ngữ nghĩa hình thức |
| Vòng đời Task A2A | contract-net + request-when | vòng đời bất đồng bộ | bảo đảm tính đầy đủ |
| Các sự kiện streaming A2A | subscribe/notify | push bất đồng bộ | đăng ký vị từ có kiểu |
| NLIP | nội dung ngôn ngữ tự nhiên | LLM-native | schema |

## Troubleshooting
type: troubleshooting
from: phases/13-tools-and-protocols/19-a2a-protocol/code/main.py, phases/16-multi-agent-and-swarms/12-a2a-protocol/code/main.py, phases/16-multi-agent-and-swarms/03-communication-protocols/docs/en.md, phases/16-multi-agent-and-swarms/02-fipa-acl-heritage/docs/en.md, phases/16-multi-agent-and-swarms/12-a2a-protocol/docs/en.md

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| Lỗi JSON-RPC `-32009` | Thiếu hoặc sai `A2A-Version` | Gửi `A2A-Version: 1.0` |
| Lỗi JSON-RPC `-32601` | Tên phương thức không xác định | Dùng tên PascalCase như `SendMessage` |
| HTTP 400 `VERSION_NOT_SUPPORTED` | Lời gọi HTTP+JSON không có header | Thêm header vào mọi yêu cầu |
| HTTP 404 `TASK_NOT_FOUND` | Id tác vụ không xác định trên `GET /tasks/{id}` | Dùng id từ phản hồi `task` |
| Cập nhật sau hoàn thành bị mất | Tác vụ bất biến khi đã kết thúc | Kiểm tra trạng thái kết thúc trước khi yield |
| Dữ liệu rác sau cập nhật card | Schema lệch giữa các phiên bản | Đặt phiên bản cho skill và schema đầu ra |
| Cùng từ, sai hành động | Lệch ngữ nghĩa khi không có ontology | JSON Schema trên `content`, artifact có kiểu |
| 50 agent gọi `GET /agents` | Dồn dập khám phá đồng thời | Cache Agent Card với TTL |

## Abbreviations
type: glossary
from: phases/16-multi-agent-and-swarms/03-communication-protocols/docs/en.md, phases/16-multi-agent-and-swarms/02-fipa-acl-heritage/docs/en.md, phases/16-multi-agent-and-swarms/12-a2a-protocol/docs/en.md

- **A2A**: Agent2Agent. Giao thức ngang hàng với Agent Card và tác vụ.
- **ACP**: Agent Communication Protocol. Các lượt chạy REST với TrajectoryMetadata.
- **ANP**: Agent Network Protocol. Danh tính `did:wba` và HPKE E2EE.
- **DID**: Decentralized Identifier. Danh tính W3C trên miền riêng của agent.
- **NLIP**: Ecma Natural Language Interaction Protocol. Kiểu nội dung ngôn ngữ tự nhiên.
- **FIPA**: Foundation for Intelligent Physical Agents. Chuẩn hóa ACL năm 2000.
- **ACL**: Agent Communication Language. Performative cộng nội dung cộng metadata.
- **KQML**: Knowledge Query and Manipulation Language (1993). Tiền thân của FIPA.

## Questions
type: qa
from: phases/13-tools-and-protocols/19-a2a-protocol/docs/en.md, phases/16-multi-agent-and-swarms/12-a2a-protocol/docs/en.md, phases/16-multi-agent-and-swarms/03-communication-protocols/docs/en.md, phases/16-multi-agent-and-swarms/02-fipa-acl-heritage/docs/en.md

- **Bên gọi thấy gì trong A2A?** Trạng thái tác vụ và artifact. Nội bộ của agent được gọi vẫn không thể nhìn thấy.
- **Làm sao ngăn tác vụ trùng khi thử lại?** Khử trùng lặp theo `messageId` của client.
- **Agent Card được ký thế nào?** JWS trong `signatures` trên JSON chuẩn tắc RFC 8785, không có `signatures`.
- **ACP thêm gì?** Mỗi phần có thể mang metadata `tool_name`, `tool_input` và `tool_output`.
- **Tải DID thất bại. Mở hay đóng?** Đóng khi lỗi theo nguyên tắc tin cậy tối thiểu.
- **Những giao thức FIPA nào đáng chuyển sang?** Contract Net, Subscribe/Notify và Request-When.
