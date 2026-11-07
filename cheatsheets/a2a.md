---
id: a2a
title: A2A Protocol
code: AP
subtitle: Card, thông điệp, tác vụ, trạng thái, ba binding, lỗi và lớp 0.3 của A2A 1.0.1. Dữ kiện từ tài liệu hướng dẫn.
hue: 200
sources: manuals/a2a-101
source_hash: ad21d385000c4e28
---

## Protocol architecture
type: architecture
from: manuals/a2a-101/sections/1-1-what-a2a-standardizes.md, manuals/a2a-101/sections/2-1-agentcard-fields.md, manuals/a2a-101/sections/2-2-discovery-and-supported-interfaces.md, manuals/a2a-101/sections/5-1-json-rpc.md, manuals/a2a-101/sections/5-2-http-json.md, manuals/a2a-101/sections/7-2-a-server.md

```arch
node | planner | 1,1 | Planner | client, reads cards | client
node | card | 1,2 | AgentCard | /.well-known/agent-card.json | client
node | jsonrpc | 2,1 | JSON-RPC | /a2a/jsonrpc | process
node | handler | 3,1 | Handler | checks, then executor | process
node | rest | 3,2 | HTTP+JSON | /a2a/rest | process
node | store | 4,1 | Task store | record of each task | store
edge | planner | card | GET
edge | planner | jsonrpc | POST
edge | jsonrpc | handler | method
edge | rest | handler | route
edge | handler | store | task
```

## Send and read a task
type: task-table
from: manuals/a2a-101/sections/2-2-discovery-and-supported-interfaces.md, manuals/a2a-101/sections/4-1-send-message.md, manuals/a2a-101/sections/5-1-json-rpc.md, manuals/a2a-101/sections/5-4-version-and-extension-headers.md, manuals/a2a-101/capture/out/01-agent-cards.http

| Tác vụ | Mã |
|---|---|
| Đọc agent card | `GET /.well-known/agent-card.json HTTP/1.1` |
| Gửi một thông điệp | `"method": "SendMessage"` được POST đến `/a2a/jsonrpc` |
| Gửi phiên bản | `A2A-Version: 1.0` |
| Gửi và trả về ngay | `"returnImmediately": true` trong `configuration` |
| Mở stream | `"method": "SendStreamingMessage"` |

## Commands over HTTP+JSON
type: command-table
from: manuals/a2a-101/sections/5-2-http-json.md, manuals/a2a-101/sections/4-4-cancel-task-and-terminal-states.md, manuals/a2a-101/capture/out/16-rest-binding.http

| Lệnh | Chức năng |
|---|---|
| `POST /a2a/rest/message:send` | Gửi thông điệp. Phản hồi là tác vụ hoặc thông điệp. |
| `POST /a2a/rest/tasks/<task id>:cancel` | Yêu cầu máy chủ dừng tác vụ chưa kết thúc. |
| `GET /.well-known/agent-card.json` | Đọc agent card từ đường dẫn well-known. |
| `POST /a2a/rest/tasks/<task id>:cancel` | Trả về lỗi tác vụ khi tác vụ đã kết thúc. |

## Settings and defaults
type: defaults
from: manuals/a2a-101/sections/4-1-send-message.md, manuals/a2a-101/sections/4-3-get-task-and-list-tasks.md, manuals/a2a-101/sections/2-1-agentcard-fields.md, manuals/a2a-101/sections/5-4-version-and-extension-headers.md

| Thiết lập | Mặc định | Ghi chú |
|---|---|---|
| `returnImmediately` | false | Một lần gửi chờ trạng thái kết thúc hoặc bị gián đoạn |
| `historyLength` | chưa đặt | Máy chủ quyết định trả về bao nhiêu lịch sử. `0` không trả về lịch sử. |
| `pageSize` | 50 | Giá trị tối đa trong `ListTasks` là 100 |
| `includeArtifacts` | false | Artifact bị bỏ khỏi kết quả liệt kê |
| `A2A-Version` | 1.0 | Bắt buộc trên mọi yêu cầu, không có số bản vá |

## Compare the bindings
type: comparison
from: manuals/a2a-101/sections/5-1-json-rpc.md, manuals/a2a-101/sections/5-2-http-json.md, manuals/a2a-101/sections/5-3-grpc.md, manuals/a2a-101/sections/5-5-errors.md, manuals/a2a-101/sections/5-4-version-and-extension-headers.md

| Yếu tố | JSON-RPC | HTTP+JSON | gRPC |
|---|---|---|---|
| Thao tác được đặt tên bằng | `method`, như `SendMessage` | route, như `POST /message:send` | rpc `SendMessage` trong `A2AService` |
| Nơi được gửi đến | một URL, `/a2a/jsonrpc` trong bộ kit | một route mỗi thao tác | `lf.a2a.v1.A2AService` qua HTTP/2 với TLS |
| Khung stream | một dòng `data:` với phản hồi JSON-RPC đầy đủ | một dòng `data:` chỉ với `StreamResponse` | một rpc streaming từ máy chủ của `StreamResponse` |
| `TaskNotFoundError` | `-32001` với HTTP 200 | HTTP 404 | `NOT_FOUND` |
| Header phiên bản | header `A2A-Version` | header `A2A-Version` | khóa metadata `a2a-version` |

## Task states
type: concepts
from: manuals/a2a-101/sections/3-4-task-and-task-state.md, manuals/a2a-101/sections/4-2-input-required-and-auth-required.md, manuals/a2a-101/sections/4-4-cancel-task-and-terminal-states.md

- **Hoạt động**: `TASK_STATE_SUBMITTED` và `TASK_STATE_WORKING`. Agent vẫn đang làm việc.
- **Bị gián đoạn**: `TASK_STATE_INPUT_REQUIRED` và `TASK_STATE_AUTH_REQUIRED`. Tác vụ chờ bạn.
- **Kết thúc**: `TASK_STATE_COMPLETED`, `TASK_STATE_FAILED`, `TASK_STATE_CANCELED`, `TASK_STATE_REJECTED`. Tác vụ không bao giờ thay đổi nữa.
- **TASK_STATE_UNSPECIFIED**: không bao giờ được bộ kit gửi. Xem nó là lỗi.

## One task, step by step
type: flow
from: manuals/a2a-101/sections/1-1-what-a2a-standardizes.md, manuals/a2a-101/sections/3-1-message.md, manuals/a2a-101/sections/4-1-send-message.md, manuals/a2a-101/sections/4-2-input-required-and-auth-required.md, manuals/a2a-101/sections/4-3-get-task-and-list-tasks.md

1. **Client**: gửi `SendMessage` chặn với `messageId` mới và không có `taskId`.
2. **Máy chủ**: tạo tác vụ và sinh `taskId` cùng `contextId` của nó.
3. **Agent**: dừng ở `TASK_STATE_INPUT_REQUIRED`, và lời gọi trả về tác vụ cùng câu hỏi của nó.
4. **Client**: trả lời bằng `SendMessage` thứ hai với cùng `taskId` và `contextId`.
5. **Máy chủ**: trả về cùng tác vụ ở `TASK_STATE_COMPLETED`, với artifact của nó.
6. **Client**: gọi `GetTask` với `taskId` để đọc lại tác vụ được lưu.

## JSON-RPC request
type: annotated-code
lang: bash
from: manuals/a2a-101/sections/5-1-json-rpc.md, manuals/a2a-101/sections/3-1-message.md, manuals/a2a-101/sections/5-4-version-and-extension-headers.md, manuals/a2a-101/capture/out/02-message-reply.http

```bash
curl -s http://localhost:41242/a2a/jsonrpc \  # one URL for every operation
  -H 'Content-Type: application/json' \  # JSON body
  -H 'A2A-Version: 1.0' \  # required on every request
  -d '{
    "jsonrpc": "2.0",  # envelope version, always 2.0
    "id": 1,  # the reply repeats this id
    "method": "SendMessage",  # PascalCase operation name
    "params": {"message": {
      "messageId": "d95bafc8-f2a4-427b-9cf4-bb99f4bea973",  # minted by the client
      "role": "ROLE_USER",  # the client always sends ROLE_USER
      "parts": [{"text": "What languages can you review?"}]  # at least one part
    }}
  }'
```

## Troubleshooting
type: troubleshooting
from: manuals/a2a-101/sections/5-4-version-and-extension-headers.md, manuals/a2a-101/sections/5-5-errors.md, manuals/a2a-101/sections/4-4-cancel-task-and-terminal-states.md, manuals/a2a-101/sections/7-4-from-0-3-to-1-0.md, manuals/a2a-101/sections/3-5-context-id.md

| Triệu chứng | Nguyên nhân | Cách sửa |
|---|---|---|
| `-32009` trên mọi lời gọi | Không có header `A2A-Version` | Gửi `A2A-Version: 1.0` |
| `-32601` với `message/send` | Tên phương thức 0.3 | Gửi `SendMessage` |
| `-32004` trên tác vụ đã xong | Tác vụ đã kết thúc | Bắt đầu tác vụ với `referenceTaskIds` trong cùng ngữ cảnh |
| `-32003` trên lời gọi cấu hình push | Card không có cờ `pushNotifications` | Đọc card trước lời gọi |
| `-32602` với chi tiết `BadRequest` | Thiếu `message.messageId` | Sinh `messageId` cho mọi thông điệp |
| `-32001` hoặc HTTP 404 | Id không xác định, đã bị xóa, hoặc bị ẩn | Kiểm tra id, rồi dừng |

## Questions and answers
type: qa
from: manuals/a2a-101/sections/4-1-send-message.md, manuals/a2a-101/sections/3-1-message.md, manuals/a2a-101/sections/3-3-artifact-and-chunks.md, manuals/a2a-101/sections/6-1-security-schemes-and-in-task-authorization.md

- **Tại sao một lần gửi chờ?** `returnImmediately` mặc định là false. Lời gọi giữ cho đến trạng thái kết thúc hoặc bị gián đoạn.
- **Kết quả ở đâu?** Trong `artifacts`. Thông điệp không nên mang đầu ra của tác vụ.
- **Tại sao trả lời `TaskNotFoundError` cho tác vụ của bên gọi khác?** Đặc tả cấm tiết lộ rằng tài nguyên tồn tại.

## Tips
type: tips
from: manuals/a2a-101/sections/3-1-message.md, manuals/a2a-101/sections/3-2-part.md, manuals/a2a-101/sections/4-3-get-task-and-list-tasks.md, manuals/a2a-101/sections/2-2-discovery-and-supported-interfaces.md

- Sinh `messageId` mới cho mỗi thông điệp mới. Chỉ dùng lại nó để thử lại.
- Gửi `ROLE_USER` từ client và `ROLE_AGENT` từ máy chủ.
- Gửi `historyLength` 0 để kiểm tra trạng thái.
- Đọc card và kiểm tra các cờ khả năng của nó trước lời gọi tùy chọn.
