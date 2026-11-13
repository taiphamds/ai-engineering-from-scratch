# Evidence: cheatsheets/mcp-gateways-operations.md

Abbreviations: P = phases/13-tools-and-protocols. L17 = P/17-mcp-gateways-and-registries, L23 = P/23-capstone-tool-ecosystem, L30 = P/30-mcp-registry-supply-chain-and-drift, L31 = P/31-mcp-conformance-versioning-and-operations. d = docs/en.md, c = code/main.py.

## Gateway request path (architecture, 8 nodes)
- Client gửi bearer và _meta qua POST: L17/d:62-69, 109-120
- validate_wire, sự bằng nhau của header và nội dung, -32020 trước tra cứu backend: L17/c:160, L17/d:73
- RBAC và TokenBucket theo principal: L17/c:39-42, 231-245, 383-394
- ghim descriptor bằng descriptor_digest: L17/c:126-128, 290-294, 397-404
- Bản ghi registry chỉ là metadata xuất bản: L17/d:156-175
- trạng thái tiếp nhận với nhà phát hành đã xác minh, được kết hợp với bản ghi: L17/d:177-190, L17/c:131-157
- các backend notes và issues nhận một id yêu cầu mới: L17/c:248-289, L17/d:332
- các tên công khai notes.search, issues.list: L17/d:128-133

## Run and verify (command-table, 5)
- python3 code/main.py: L17/d:328, L23/d:205, L30/d:165, L31/d:267
- python3 -m unittest discover code/tests -v: L17/d:329
- python3 -m unittest discover -s code/tests -v: L30/d:291, L31/d:398
- python3 -q từ code/: L30/d:224-225, L31/d:320-321
- from main import *: L30/d:241, L31/d:327

## Gateway tasks in code (task-table, 7)
- make_request(method, request_id, params): L17/c:116
- gateway.handle("bearer-alice", body, headers): L17/c:463
- validate_wire(body, headers): L17/c:160
- descriptor_digest(tool): L17/c:126
- TokenBucket().consume(): L17/c:231-245, 386-387
- registry_record_is_admissible: L17/c:131
- gateway_call(token, tool_name, args, ...): L23/c:224

## Registry admission, drift, rollback (annotated-code, 11 lines)
- RegistryAdmissionController(clock=lambda: next(ticks)), active_meta: L30/c:515-516
- controller.admit với namespace_for_domain("example.com"), evidence_for, sample_live: L30/c:518-530
- namespace_for_domain đảo các nhãn thành com.example: L30/c:32-36
- controller.check_live với công cụ bổ sung dẫn đến cách ly: L30/c:532, L30/d:121, 249
- observe_registry_status deprecated: L30/c:533
- hoàn tác về 1.0.0 "unexpected delete tool": L30/c:534
- controller.ledger.verify, các chỉnh sửa phá xác minh: L30/c:543, L30/d:153
- namespace_matches com.exampleevil là False: L30/d:232-236, L30/c:39-41

## Conformance harness (annotated-code, 12 lines)
- validate_result legacy suy ra complete, hiện đại gây ProtocolViolation: L31/d:328-332
- select_era hết thời gian chờ thất bại theo hướng đóng, -32021 chứng minh hiện đại: L31/d:335-345
- cases = [run_transcript(case) for case in transcript_suite()], 15 trường hợp: L31/c:884, L31/d:270
- compare_sdk_view báo cáo droppedFields futureHint: L31/d:278, 358-362
- inspect_proxy(exchange) tìm ra việc gộp 400 thành 500: L31/c:750, L31/d:217, 280
- redact(value) trước băm: L31/c:116, L31/d:224
- evaluate_health(healthy_window()) các mẫu, tỷ lệ lỗi, p95: L31/c:782-790, 873-880
- ReleaseGate(...).evaluate(cases, [sdk_report], [proxy_report], healthy_window(), rollback): L31/c:921-923, L31/d:283

## Seven admission controls (flow, 7)
1. so sánh đoạn namespace chính xác, đầu vào đã xác minh: L30/d:61-67
2. các trường kết hợp nguồn gốc: L30/d:73-79
3. ghim các digest, không phải ^1.4 hoặc latest: L30/d:91-104
4. drift trực tiếp qua server/discover, thay đổi digest dẫn đến cách ly: L30/d:110-121
5. trạng thái _meta chính thức, deprecated hoặc deleted dẫn đến cách ly: L30/d:125-131
6. hoàn tác về bản ghim đã tiếp nhận, đang hoạt động, không bị cách ly: L30/d:137-145
7. sổ với hàm băm trước và hàm băm riêng: L30/d:153

## Gateway errors (troubleshooting, 8)
- 401 -32001 Unauthenticated: L17/c:358-364
- 403 -32003 Forbidden từ RBAC: L17/c:383-385, 445
- 429 -32029 Rate limited: L17/c:386-394
- 409 -32010 Descriptor changed; phê duyệt lại trước cập nhật bản ghim: L17/c:397-404, L17/d:145-150
- 400 -32020 header không khớp: L17/d:73-75
- 400 -32022 phiên bản không được hỗ trợ với dữ liệu supported: L17/d:75
- 406 subscriptions/listen không có text/event-stream: L17/c:408-415
- 405 GET và DELETE: L17/c:354-355, L17/d:71

## Defaults and numbers (defaults, 8)
- discover ttlMs 30_000 cacheScope private: L17/c:372-373
- tools/list ttlMs 10_000 private, được lọc theo người dùng: L17/c:376-380, L17/d:137
- TokenBucket capacity 5, refill_per_second 1.0: L17/c:232-233
- maxErrorRate 0.01: L31/c:786
- maxP95Ms 500: L31/c:788
- MODERN_VERSION 2026-07-28, resultType bắt buộc: L31/c:17, L31/d:42
- LEGACY_VERSION 2025-11-25, danh sách cho phép cộng initialize hợp lệ: L31/c:18, L31/d:61
- Lược đồ registry 2025-12-11 độc lập với phiên bản giao thức: L30/d:49

## Release failures (troubleshooting, 6)
- hạ cấp sau -32021: L31/d:426, 63
- SDK tổng hợp discriminator: L31/d:425
- proxy 400 thành 500: L31/d:430
- canary không mẫu: L31/d:435, L31/c:784
- công cụ mới sau phê duyệt: L30/d:315
- đích hoàn tác chưa bao giờ được tiếp nhận: L30/d:318

## Rules (tips, 7)
- không bao giờ truyền token gateway bên ngoài: L17/d:217
- không sao chép các capability bên ngoài: L17/d:122
- các khóa giới hạn tốc độ: L17/d:221
- bảo toàn requestState, cấp quyền lại lần thử lại: L17/d:289-291
- định tuyến tác vụ theo params.taskId trong Mcp-Name: L17/d:299
- tiếp nhận trước tools/list: L30/d:213
- che thông tin trước tuần tự hóa, băm, ghi nhật ký, tải lên: L31/d:224

## Questions (qa, 5)
- hiện diện trong registry không phải phê duyệt: L17/d:190, 202
- serverInfo chỉ chẩn đoán: L17/d:105, L30/d:117
- trường không rõ so với resultType không rõ: L31/d:164-176
- hoàn tác thay đổi tuyến, không phải bản ghi: L30/d:137
- lượt chạy cục bộ xanh chỉ xác thực mô phỏng: L23/d:181
