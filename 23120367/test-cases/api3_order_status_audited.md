# Kiểm toán Test Case API 3: `PUT /api/admin/orders/:id/status` (FR-18) — Bản Đã Kiểm Toán & Mở Rộng

- **Endpoint:** `PUT /api/admin/orders/:id/status` (FR-18: Quản lý Đơn hàng — Admin)
- **Nguồn đối chiếu:**
  - Đặc tả API: [api_specification.md](../../api_specification.md) (§6.2)
  - Đặc tả nghiệp vụ & bảo mật: [README.md](../README.md) (FR-10, FR-12, FR-18, §9 SEC-01–SEC-07)
  - Bản nháp AI gốc: [api3_order_status_ai_raw.md](./api3_order_status_ai_raw.md) (43 case)
  - Mã nguồn SUT: [server.js](../../backend/server.js#L525-L568) (`PUT /api/admin/orders/:id/status`), [server.js](../../backend/server.js#L100-L110) (`authenticateToken`), [server.js](../../backend/server.js#L297-L309) (`POST /api/checkout`)

---

## 1. Giải quyết toàn bộ 17 điểm `TBD — human review` & Sai lệch SUT phát hiện được

1. **Hành vi `authenticateToken` ([server.js](../../backend/server.js#L100-L110)):**
   - Thiếu header `Authorization` hoặc thiếu tiền tố `Bearer ` (`authHeader.split(" ")[1]` là `undefined`) → **`401`** `{"error": "Unauthorized"}`.
   - Token rỗng (`Authorization: Bearer ` khiến `split(" ")[1]` là `""`, không phải `null`/`undefined`), token sai chữ ký/hỏng cấu trúc, hoặc token hết hạn → `jwt.verify(...)` trả lỗi → **`403`** `{"error": "Forbidden"}` (thay vì `401` như kỳ vọng chuẩn ở bản nháp AI).
2. **Thiếu kiểm tra quyền `role === 'admin'` (Lỗ hổng bảo mật nghiêm trọng — FR-12 / SEC-03):**
   - **Thực tế SUT:** Route `app.put("/api/admin/orders/:id/status", authenticateToken, ...)` ([server.js](../../backend/server.js#L525)) **chỉ gọi `authenticateToken`** và **không hề kiểm tra `req.user.role === 'admin'`**. Mọi tài khoản `customer` hợp lệ đều có thể cập nhật trạng thái đơn hàng của bất kỳ ai (`200 OK`).
   - **Kết quả mong đợi chuẩn theo đặc tả:** Giữ nguyên **`403 Forbidden`** theo FR-12 và SEC-03 (`README.md`).
3. **Mã HTTP & JSON cho `:id` không tồn tại hoặc không hợp lệ (`0`, `-1`, `abc`, `invalid-id`):**
   - **Thực tế SUT:** Truy vấn `SELECT status FROM orders WHERE id = ?` với `[req.params.id]`. Nếu không tìm thấy bản ghi (`!order`), trả về **`404`** `{"error": "Order not found"}` cho cả `999999`, `0`, `-1`, `abc`, `invalid-id` (không gây lỗi `500`).
4. **Mã HTTP & JSON cho `status` không hợp lệ và chuyển đổi trạng thái sai (FR-10):**
   - **Thực tế SUT:** Mọi giá trị `status` không khớp các nhánh `if` hợp lệ (bao gồm `pending → pending`, chuỗi ngoài enum `"processing"`, viết hoa `"CONFIRMED"`, thiếu/null/rỗng/sai kiểu, nhảy cóc, chuyển lùi, sửa trạng thái kết thúc `delivered`) đều đi vào nhánh `!isValidTransition` và trả về **`400`** `{"error": "Invalid state transition from <currentStatus> to <status>"}`.
   - **Lưu ý quy tắc `shipping → canceled`:** Trong code SUT chỉ cho phép `shipping → delivered` (không cho `shipping → canceled`).
5. **Lỗ hổng State Machine trong SUT (`canceled → delivered`):**
   - **Thực tế SUT ([server.js](../../backend/server.js#L550-L551)):** Có dòng code `if (currentStatus === "canceled" && status === "delivered") isValidTransition = true;`, cho phép chuyển đơn hàng từ trạng thái kết thúc `canceled` sang `delivered`!
   - **Kết quả mong đợi chuẩn theo đặc tả:** Giữ nguyên **`400`** theo FR-10 (`canceled` là trạng thái kết thúc, bất biến).
6. **Cấu trúc JSON phản hồi `200 OK` & `4xx`:**
   - Thành công (`200 OK`, [server.js](../../backend/server.js#L563)): `{"message": "Order status updated"}` (không trả về object đơn hàng hay trường `status`; do đó để kiểm chứng `status` sau cập nhật cần gọi thêm `GET /api/admin/orders` hoặc `GET /api/orders/:id`). Không chứa `password`, `password_hash`, `resetToken`.
   - Lỗi (`400`/`401`/`403`/`404`): Đều dùng trường JSON **`error`** (kiểu `string` không rỗng).

---

## 2. Bảng Kiểm Toán Toàn Bộ 43 Test Case AI (Audit Table)

- **Thống kê kiểm toán:** `VALID`: **23** | `INCOMPLETE`: **17** (đều là các case `TBD — human review` đã được giải quyết từ mã nguồn & đặc tả) | `INVALID`: **3** (`FR-18-P3-02`, `FR-18-P3-04`, `FR-18-P3-05` dự đoán `401` trong khi `authenticateToken` của SUT trả `403` cho token rỗng/hỏng/hết hạn).

| TC_ID | Audit_Label | Audit_Reasoning | Corrected_Expected_Result |
| --- | --- | --- | --- |
| FR-18-P1-01 | VALID | Khớp `api_specification.md` (§6.2), FR-10 và `server.js` dòng 538–541. | HTTP `200`; `{"message": "Order status updated"}`; trạng thái đơn hàng thành `confirmed`. |
| FR-18-P1-02 | VALID | Khớp `api_specification.md` (§6.2), FR-10 và `server.js` dòng 542–546. | HTTP `200`; `{"message": "Order status updated"}`; trạng thái đơn hàng thành `shipping`. |
| FR-18-P1-03 | VALID | Khớp `api_specification.md` (§6.2), FR-10 và `server.js` dòng 547–548. | HTTP `200`; `{"message": "Order status updated"}`; trạng thái đơn hàng thành `delivered`. |
| FR-18-P1-04 | VALID | Khớp `api_specification.md` (§6.2), FR-10 và `server.js` dòng 538–541. | HTTP `200`; `{"message": "Order status updated"}`; trạng thái đơn hàng thành `canceled`. |
| FR-18-P1-05 | INCOMPLETE | Bản nháp gắn `TBD` cho `pending → pending`. Theo FR-10 và `server.js` dòng 537–557, tự chuyển đổi không nằm trong danh sách hợp lệ. | HTTP `400`; `{"error": "Invalid state transition from pending to pending"}`; trạng thái giữ nguyên `pending`. |
| FR-18-P1-06 | INCOMPLETE | Bản nháp gắn `TBD (400 vs 422)`. `server.js` dòng 554 trả `400` với key `error`. | HTTP `400`; `{"error": "Invalid state transition from pending to processing"}`. |
| FR-18-P1-07 | INCOMPLETE | Bản nháp gắn `TBD` về case sensitivity. `server.js` so sánh `===` phân biệt hoa/thường nên `"CONFIRMED"` bị từ chối `400`. | HTTP `400`; `{"error": "Invalid state transition from pending to CONFIRMED"}`. |
| FR-18-P1-08 | VALID | Thiếu `status` (`undefined`) làm `!isValidTransition` đúng, trả `400`. | HTTP `400`; `{"error": "Invalid state transition from pending to undefined"}`. |
| FR-18-P1-09 | VALID | `status: null` bị từ chối với `400`. | HTTP `400`; `{"error": "Invalid state transition from pending to null"}`. |
| FR-18-P1-10 | VALID | `status: ""` bị từ chối với `400`. | HTTP `400`; `{"error": "Invalid state transition from pending to "}`. |
| FR-18-P1-11 | VALID | `status: 123` bị từ chối với `400`. | HTTP `400`; `{"error": "Invalid state transition from pending to 123"}`. |
| FR-18-P1-12 | VALID | `:id = 999999` không có trong bảng `orders`, `server.js` dòng 532 trả `404`. | HTTP `404`; `{"error": "Order not found"}`. |
| FR-18-P1-13 | INCOMPLETE | Bản nháp gắn `TBD (400 vs 404)`. `server.js` dòng 529–532 truy vấn DB trước và trả `404` khi `:id = 0` không tồn tại. | HTTP `404`; `{"error": "Order not found"}`. |
| FR-18-P1-14 | INCOMPLETE | Bản nháp gắn `TBD (400 vs 404)`. `server.js` dòng 529–532 trả `404` khi `:id = -1` không tồn tại. | HTTP `404`; `{"error": "Order not found"}`. |
| FR-18-P1-15 | INCOMPLETE | Bản nháp gắn `TBD (400 vs 404)`. `server.js` dòng 529–532 trả `404` khi `:id = abc` không tồn tại. | HTTP `404`; `{"error": "Order not found"}`. |
| FR-18-P2-01 | VALID | Chuỗi 3 bước `pending → confirmed → shipping → delivered` khớp FR-10 và `server.js`. | Cả 3 bước trả HTTP `200` `{"message": "Order status updated"}`; trạng thái cuối là `delivered`. |
| FR-18-P2-02 | VALID | `pending → canceled` khớp FR-10 và `server.js`. | HTTP `200` `{"message": "Order status updated"}`; trạng thái cuối là `canceled`. |
| FR-18-P2-03 | VALID | `confirmed → canceled` khớp FR-10 và `server.js`. | HTTP `200` `{"message": "Order status updated"}`; trạng thái cuối là `canceled`. |
| FR-18-P2-04 | INCOMPLETE | Bản nháp gắn `TBD (400 vs 409/422)`. `server.js` dòng 554 trả `400`. | HTTP `400`; `{"error": "Invalid state transition from pending to delivered"}`. |
| FR-18-P2-05 | INCOMPLETE | Bản nháp gắn `TBD (400 vs 409/422)`. `server.js` dòng 554 trả `400`. | HTTP `400`; `{"error": "Invalid state transition from pending to shipping"}`. |
| FR-18-P2-06 | INCOMPLETE | Bản nháp gắn `TBD (400 vs 409/422)`. `server.js` dòng 554 trả `400`. | HTTP `400`; `{"error": "Invalid state transition from confirmed to delivered"}`. |
| FR-18-P2-07 | INCOMPLETE | Bản nháp gắn `TBD (400 vs 409/422)`. `server.js` dòng 554 trả `400`. | HTTP `400`; `{"error": "Invalid state transition from shipping to confirmed"}`. |
| FR-18-P2-08 | INCOMPLETE | Bản nháp gắn `TBD (400 vs 409/422)`. `server.js` dòng 554 trả `400`. | HTTP `400`; `{"error": "Invalid state transition from confirmed to pending"}`. |
| FR-18-P2-09 | INCOMPLETE | Bản nháp gắn `TBD (400 vs 409/422)`. `server.js` dòng 554 trả `400` khi sửa `delivered`. | HTTP `400`; `{"error": "Invalid state transition from delivered to canceled"}`. |
| FR-18-P2-10 | INCOMPLETE | Bản nháp gắn `TBD (400 vs 409/422)`. `canceled → confirmed` bị `server.js` từ chối `400` (nhưng lưu ý SUT có bug ở `canceled → delivered`, xem `FR-18-EXT-02`). | HTTP `400`; `{"error": "Invalid state transition from canceled to confirmed"}`. |
| FR-18-P3-01 | VALID | Thiếu `Authorization` trả `401` (`server.js` dòng 103). | HTTP `401`; `{"error": "Unauthorized"}`. |
| FR-18-P3-02 | INVALID | AI dự đoán `401`, nhưng `Authorization: Bearer ` khiến `split(" ")[1]` là `""` (không `== null`) nên `jwt.verify` thất bại và trả `403`. | HTTP `403`; `{"error": "Forbidden"}` (theo `authenticateToken` của SUT). |
| FR-18-P3-03 | VALID | Raw token không có `Bearer ` khiến `split(" ")[1]` là `undefined`, trả `401` (`server.js` dòng 102–103). | HTTP `401`; `{"error": "Unauthorized"}`. |
| FR-18-P3-04 | INVALID | AI dự đoán `401`, nhưng `authenticateToken` (`server.js` dòng 106) trả `403` khi `jwt.verify` lỗi chữ ký. | HTTP `403`; `{"error": "Forbidden"}` (theo `authenticateToken` của SUT). |
| FR-18-P3-05 | INVALID | AI dự đoán `401`, nhưng `authenticateToken` (`server.js` dòng 106) trả `403` khi JWT hết hạn. | HTTP `403`; `{"error": "Forbidden"}` (theo `authenticateToken` của SUT). |
| FR-18-P3-06 | VALID | Đúng theo đặc tả FR-12 & SEC-03 (`403 Forbidden`). **Sai lệch SUT:** `server.js` dòng 525 thiếu kiểm tra `req.user.role === 'admin'` nên thực tế SUT trả `200`. | Giữ nguyên kỳ vọng đặc tả: HTTP `403` (ghi nhận bug SUT). |
| FR-18-P3-07 | VALID | Đúng theo đặc tả FR-12 & SEC-03 (`403 Forbidden`). **Sai lệch SUT:** SUT cho phép customer tự duyệt đơn của chính mình (`200`). | Giữ nguyên kỳ vọng đặc tả: HTTP `403` (ghi nhận bug SUT). |
| FR-18-P3-08 | INCOMPLETE | Bản nháp gắn `TBD (403 vs 401)`. Theo FR-12 & SEC-03, token hợp lệ chữ ký nhưng `role` khác `'admin'` phải trả `403` (SUT hiện bỏ qua kiểm tra `role`). | Giữ nguyên kỳ vọng đặc tả: HTTP `403` (ghi nhận bug SUT). |
| FR-18-P3-09 | VALID | Review-only (`N/A`): Đã xác minh `server.js` dòng 529–530 và 560–561 dùng parameterized query `?`. | `N/A` — Đạt SEC-05. |
| FR-18-P3-10 | VALID | Review-only (`N/A`): Kiểm tra tầng giao diện Web Admin theo FR-18 / SEC-04. | `N/A` — Review-only ở tầng UI. |
| FR-18-P3-11 | INCOMPLETE | Bản nháp gắn `TBD (400 vs 404)`. `invalid-id` trả `404` `{"error": "Order not found"}`, không lộ stack trace hay SQL. | HTTP `404`; `{"error": "Order not found"}`, không lộ thông tin nội bộ. |
| FR-18-P3-12 | VALID | Phản hồi `200` chỉ có `{"message": "Order status updated"}`, không lộ `password`, `password_hash`, `resetToken`. | HTTP `200`; không chứa `password`, `password_hash`, `resetToken`. |
| FR-18-P4-01 | VALID | Khớp `server.js` dòng 563: trả JSON object `application/json`. | HTTP `200`; `Content-Type: application/json`; body là JSON object. |
| FR-18-P4-02 | INCOMPLETE | Bản nháp gắn `TBD` vì không rõ body `200` có trả về `status` hay không. `server.js` chỉ trả `{"message": "Order status updated"}`, nên phải kiểm chứng `status` qua `GET /api/admin/orders`. | HTTP `200` `{"message": "Order status updated"}` + xác nhận qua `GET /api/admin/orders` thấy `status === "confirmed"`. |
| FR-18-P4-03 | VALID | Không có trường nhạy cảm trong JSON phản hồi `200`. | HTTP `200`; không chứa `password`, `password_hash`, `resetToken`. |
| FR-18-P4-04 | VALID | `server.js` dòng 554 trả JSON object có trường `error` kiểu chuỗi không rỗng. | HTTP `400`; `Content-Type: application/json`; `data.error` là chuỗi không rỗng. |
| FR-18-P4-05 | VALID | Khớp chuẩn đặc tả FR-12/SEC-03 (`403` JSON có `error`/`message`). Lưu ý SUT thực tế lỗi thiếu check role trả `200`. | HTTP `403`; `Content-Type: application/json`; có trường thông báo lỗi chuỗi không rỗng. |
| FR-18-P4-06 | INCOMPLETE | Bản nháp gắn `TBD` về schema chi tiết của phản hồi `200`. `server.js` dòng 563 cố định trả `{"message": "Order status updated"}`. | HTTP `200`; JSON object có đúng trường `message` (kiểu `string`, giá trị `"Order status updated"`). |

---

## 3. 6 Test Case Mở Rộng Do Sinh Viên Tự Thiết Kế (`FR-18-EXT-01` → `FR-18-EXT-06`)

| TC_ID | Target_Field_or_Rule | Test_Scenario | Request_Details | Expected_Result (Theo đặc tả) | Lý do AI đã bỏ sót (Why AI Missed It) |
| --- | --- | --- | --- | --- | --- |
| FR-18-EXT-01 | FR-10 (State-Machine Bypass + Post-check) | Nhảy cóc `pending → delivered` và gọi `GET /api/admin/orders` xác minh trạng thái trong DB không đổi | Fixture: đơn `{{extPendingOrderId}}` ở `pending`.<br>1. `PUT /api/admin/orders/{{extPendingOrderId}}/status` `{"status": "delivered"}`<br>2. `GET /api/admin/orders` (kiểm tra trạng thái thực tế của đơn hàng). | Bước 1: HTTP `400` `{"error": ...}`.<br>Bước 2: Trạng thái đơn hàng trong CSDL vẫn là `pending`. | AI ở Pass 2 (`FR-18-P2-04`) chỉ dừng ở việc kiểm tra mã HTTP của request `PUT` và gắn `TBD`, không tạo chuỗi request xác minh lại trạng thái thực tế trong CSDL sau khi bị từ chối. |
| FR-18-EXT-02 | FR-10 (Terminal State `canceled → delivered`) | Chuyển trạng thái đơn hàng đã hủy (`canceled`) sang `delivered` | Fixture: đơn `{{extCanceledOrderId}}` ở trạng thái kết thúc `canceled`.<br>`PUT /api/admin/orders/{{extCanceledOrderId}}/status`<br>Header: `Authorization: Bearer {{adminToken}}`<br>Body: `{"status": "delivered"}` | HTTP `400` (theo FR-10, `canceled` là trạng thái kết thúc bất biến). *(Lưu ý: SUT có bug tại `server.js` dòng 550–551 cho phép chuyển và trả `200`!)* | AI ở Pass 2 (`FR-18-P2-10`) chỉ chọn đại diện một cặp `canceled → confirmed` để kiểm thử tính bất biến, nên đã bỏ sót đúng nhánh bug `canceled → delivered` được cài cắm trong `server.js`. |
| FR-18-EXT-03 | FR-12 / SEC-03 (Vertical Privilege Escalation + DB Verify) | Dùng JWT của `customer` nâng trạng thái đơn `pending → confirmed` và kiểm chứng qua `GET /api/admin/orders` | Fixture: đơn `{{extCustomerEscalationOrderId}}` ở `pending`.<br>1. `PUT /api/admin/orders/{{extCustomerEscalationOrderId}}/status` với `customerToken`<br>2. `GET /api/admin/orders` với `adminToken` kiểm tra trạng thái đơn. | Bước 1: HTTP `403` (FR-12/SEC-03).<br>Bước 2: Trạng thái đơn vẫn phải là `pending`. *(SUT bị lỗi trả `200` và đổi sang `confirmed` do thiếu check `role === 'admin'`!)* | AI chỉ kiểm tra đơn lẻ phản hồi `403` ở Pass 3 (`FR-18-P3-06`) mà không kết hợp bước đọc lại CSDL để chứng minh tác động leo thang đặc quyền thực tế trên dữ liệu. |
| FR-18-EXT-04 | Type Confusion (`status` là JSON Array / Object) | Gửi `status` là mảng `["confirmed"]` hoặc object `{"status": "confirmed"}` để kiểm tra ép kiểu trong template string & so sánh | Fixture: đơn `{{extPendingOrderId}}` ở `pending`.<br>`PUT /api/admin/orders/{{extPendingOrderId}}/status`<br>Body: `{"status": ["confirmed"]}` | HTTP `400` với thông báo lỗi hợp lệ; không gây crash/500. | AI ở Pass 1 (`FR-18-P1-11`) chỉ thử kiểu số nguyên `123`, bỏ sót trường hợp Type Confusion với Array/Object trong JS (nơi `["confirmed"] == "confirmed"` là `true` nếu dùng `==`, hoặc ép kiểu `[object Object]` khi nội suy chuỗi). |
| FR-18-EXT-05 | Input Normalization (`" CONFIRMED "` có khoảng trắng & viết hoa) | Gửi `status` chứa khoảng trắng đầu/cuối và chữ hoa `" CONFIRMED "` | Fixture: đơn `{{extPendingOrderId}}` ở `pending`.<br>`PUT /api/admin/orders/{{extPendingOrderId}}/status`<br>Body: `{"status": " CONFIRMED "}` | HTTP `400`; hệ thống không tự trim/lowercase giá trị enum ngoài đặc tả. | AI ở Pass 1 tách rời case rỗng và case viết hoa (`CONFIRMED`), chưa kết hợp kiểm tra biên khoảng trắng bao quanh chuỗi hợp lệ. |
| FR-18-EXT-06 | SEC-05 / Path Traversal (`:id` chứa chuỗi SQLi / `../`) | Truyền `:id` là `"1 OR 1=1"` (URL-encoded) hoặc `"..%2F1"` để kiểm chứng hành vi thực tế của router & parameterized query | `PUT /api/admin/orders/1%20OR%201=1/status`<br>Header: `Authorization: Bearer {{adminToken}}`<br>Body: `{"status": "confirmed"}` | HTTP `404` (`{"error": "Order not found"}`) hoặc `400`; không thực thi SQL, không trả `500` hay lộ lỗi SQLite. | AI xếp SEC-05 hoàn toàn vào nhóm `Review-only (N/A)` ở Pass 3 (`FR-18-P3-09`) nên không sinh request HTTP thực thi kiểm chứng khả năng xử lý an toàn của Express router và SQLite binding trước chuỗi đặc biệt. |
