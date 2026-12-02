# Báo Cáo Lỗi Hệ Thống EShop (HW06 Bug Report)

- **Sinh viên thực hiện:** `23120367`
- **Repository:** [thuytranj/HW06-API-Testing](https://github.com/thuytranj/HW06-API-Testing)
- **Danh sách GitHub Issues:** [https://github.com/thuytranj/HW06-API-Testing/issues](https://github.com/thuytranj/HW06-API-Testing/issues)
- **Minh chứng danh sách Issues:** ![GitHub Issues](screenshots/github_issues.png)
- **Bộ test thực thi:** [eshop_hw06.postman_collection.json](../postman/eshop_hw06.postman_collection.json) (Newman CLI: 220 requests, 361 assertions — 281 passed, 80 failed).

---

## Tổng Hợp 6 Lỗi Thực Tế Phát Hiện Trên SUT

| Bug ID | Endpoint | Mức độ | Tóm tắt lỗi | TC_ID liên quan | GitHub Issue |
| --- | --- | --- | --- | --- | --- |
| **BUG-01** | `POST /api/login` | High (`SEC-01`) | Lộ `password` plaintext và `reset_token` trong phản hồi `200 OK` | `FR-02-P1-01`, `FR-02-P1-02`, `FR-02-P2-01`, `FR-02-P2-09`, `FR-02-P3-01`, `FR-02-P4-02` | [Issue #1](https://github.com/thuytranj/HW06-API-Testing/issues/1) |
| **BUG-02** | `POST /api/login` | High (`FR-02`) | Khóa tài khoản sau **2** lần sai trong **180 giây** thay vì **3** lần sai trong **30 giây** | `FR-02-P2-02`, `FR-02-P2-06`, `FR-02-P2-07`, `FR-02-P2-08` | [Issue #2](https://github.com/thuytranj/HW06-API-Testing/issues/2) |
| **BUG-03** | `POST /api/apply-coupon` | Critical (`FR-09`, `SEC-02`) | Thiếu middleware `authenticateToken` và tin tưởng mù quáng `req.body.user_id` (IDOR & bypass giới hạn lượt dùng) | `FR-09-P1-14`, `FR-09-P1-15`, `FR-09-P2-10`, `FR-09-P3-01`–`05`, `FR-09-EXT-01` | [Issue #3](https://github.com/thuytranj/HW06-API-Testing/issues/3) |
| **BUG-04** | `POST /api/apply-coupon` | Critical (`FR-09`) | Sai công thức phần trăm `total * (1 - discount_value)`, sai toán tử biên `>`, và thiếu chặn sàn `final_amount >= 0` | `FR-09-P1-01`, `FR-09-P1-03`, `FR-09-P1-05`, `FR-09-P2-01`, `FR-09-P2-05`, `FR-09-P4-03`, `FR-09-EXT-06` | [Issue #4](https://github.com/thuytranj/HW06-API-Testing/issues/4) |
| **BUG-05** | `PUT /api/admin/orders/:id/status`, `GET /api/admin/users` | Critical (`FR-12`, `SEC-03`) | Thiếu kiểm tra `req.user.role === 'admin'`, cho phép `customer` leo thang đặc quyền dọc | `FR-02-P3-05`, `FR-18-P3-06`, `FR-18-P3-07`, `FR-18-P3-08`, `FR-18-P4-05`, `FR-18-EXT-03` | [Issue #5](https://github.com/thuytranj/HW06-API-Testing/issues/5) |
| **BUG-06** | `PUT /api/admin/orders/:id/status` | High (`FR-10`) | State machine cho phép chuyển từ trạng thái kết thúc `canceled` sang `delivered` | `FR-18-EXT-02` | [Issue #6](https://github.com/thuytranj/HW06-API-Testing/issues/6) |

---

## Chi Tiết Từng Lỗi & Phân Tích Lý Do AI Bỏ Sót

### 1. BUG-01 — `POST /api/login`: Lộ `password` plaintext và `reset_token` trong phản hồi `200 OK`
- **GitHub Issue:** [https://github.com/thuytranj/HW06-API-Testing/issues/1](https://github.com/thuytranj/HW06-API-Testing/issues/1)
- **TC_ID liên quan:** `FR-02-P1-01`, `FR-02-P1-02`, `FR-02-P2-01`, `FR-02-P2-09`, `FR-02-P3-01`, `FR-02-P4-02`
- **Các bước tái hiện (Steps to Reproduce):**
  1. Gửi `POST http://localhost:3000/api/login` với header `Content-Type: application/json` và body `{"email": "test@eshop.com", "password": "Test1234!"}`.
  2. Kiểm tra đối tượng `user` trong JSON trả về.
- **Kết quả mong đợi (Expected):** Không được trả về `password`, `password_hash`, `reset_token`; mật khẩu phải được băm bằng `bcrypt`/`argon2` trước khi lưu (`SEC-01`).
- **Kết quả thực tế (Actual):** `backend/server.js:35,52` dùng `SELECT * FROM users` và trả về toàn bộ bản ghi `user`, làm lộ `"password": "Test1234!"` và `"reset_token": null`.
- **Vì sao AI bỏ sót / xử lý chưa đủ:** AI đã sinh `FR-02-P3-01` và `FR-02-P4-02` kiểm tra vắng mặt `password`, nhưng ở các case khác (như `FR-02-P1-02`) lại để `TBD — human review` cho danh sách trường của `user` và tách việc lưu mật khẩu plaintext (`FR-02-P3-08`) thành `Review-only (N/A)`.

### 2. BUG-02 — `POST /api/login`: Khóa tài khoản sau 2 lần sai trong 180 giây thay vì 3 lần sai trong 30 giây
- **GitHub Issue:** [https://github.com/thuytranj/HW06-API-Testing/issues/2](https://github.com/thuytranj/HW06-API-Testing/issues/2)
- **TC_ID liên quan:** `FR-02-P2-02`, `FR-02-P2-06`, `FR-02-P2-07`, `FR-02-P2-08`
- **Các bước tái hiện (Steps to Reproduce):**
  1. Đăng ký một tài khoản mới qua `POST /api/register`.
  2. Gửi liên tiếp 2 lần `POST /api/login` với mật khẩu sai.
  3. Gửi lần thứ 3 `POST /api/login` với mật khẩu **đúng**.
- **Kết quả mong đợi (Expected):** Theo `FR-02`, mới sai 2 lần (< 3) nên lần thứ 3 với mật khẩu đúng phải trả về `200 OK` kèm JWT `token`; chỉ khóa khi sai từ 3 lần trở lên và khóa trong **30 giây**.
- **Kết quả thực tế (Actual):** `backend/server.js:54-58` cộng `login_attempts + 2` mỗi lần sai nên sau 2 lần sai bộ đếm thành `4 >= 3` và khóa tài khoản **180 giây** (`180000ms`), khiến lần thứ 3 bị từ chối `403 Forbidden`.
- **Vì sao AI bỏ sót / xử lý chưa đủ:** AI chỉ mô hình hóa state machine tuần tự từ đặc tả (`FR-02`) mà chưa đối chiếu mã nguồn thực tế (`server.js`), đồng thời bỏ qua kịch bản tranh chấp đồng thời (`FR-02-EXT-03`) khi nhiều request sai đến cùng lúc.

### 3. BUG-03 — `POST /api/apply-coupon`: Thiếu xác thực JWT (`authenticateToken`) và tin tưởng `req.body.user_id` (IDOR & bypass giới hạn)
- **GitHub Issue:** [https://github.com/thuytranj/HW06-API-Testing/issues/3](https://github.com/thuytranj/HW06-API-Testing/issues/3)
- **TC_ID liên quan:** `FR-09-P1-14`, `FR-09-P1-15`, `FR-09-P2-10`, `FR-09-P3-01`–`05`, `FR-09-EXT-01`
- **Các bước tái hiện (Steps to Reproduce):**
  1. Gửi `POST http://localhost:3000/api/apply-coupon` **không có** header `Authorization` (hoặc dùng token của User A nhưng truyền `"user_id"` của User B, hoặc bỏ hẳn `"user_id"`).
  2. Body: `{"code": "SAVE10", "total_amount": 500000, "user_id": 2}`.
- **Kết quả mong đợi (Expected):** Không có JWT phải trả `401 Unauthorized` (`FR-09` C4, `SEC-02`); `user_id` lệch với JWT phải trả `403 Forbidden` hoặc hệ thống phải lấy `req.user.id` từ JWT.
- **Kết quả thực tế (Actual):** `backend/server.js:363` không gắn `authenticateToken` và đọc trực tiếp `req.body.user_id`; nếu thiếu/null `user_id` còn rơi vào nhánh `else` (dòng 416) bỏ qua hoàn toàn kiểm tra `max_uses_per_user`, trả về `200 OK`.
- **Vì sao AI bỏ sót / xử lý chưa đủ:** AI tách phần kiểm tra IDOR mã nguồn (`FR-09-P3-06`) sang `Review-only (N/A)` và dự đoán sai mã `401` thay vì `403` cho `authenticateToken` (`FR-09-P3-01`, `P3-03`, `P3-04`), không tạo ca khai thác chủ động khi User A mượn `user_id` của User B (`FR-09-EXT-01`).

### 4. BUG-04 — `POST /api/apply-coupon`: Sai công thức giảm giá phần trăm, sai toán tử biên `>`, và thiếu chặn sàn `final_amount >= 0`
- **GitHub Issue:** [https://github.com/thuytranj/HW06-API-Testing/issues/4](https://github.com/thuytranj/HW06-API-Testing/issues/4)
- **TC_ID liên quan:** `FR-09-P1-01`, `FR-09-P1-03`, `FR-09-P1-05`, `FR-09-P2-01`, `FR-09-P2-05`, `FR-09-P4-03`, `FR-09-EXT-06`
- **Các bước tái hiện (Steps to Reproduce):**
  1. Gửi `POST /api/apply-coupon` với `{"code": "SAVE10", "total_amount": 500000, "user_id": 1}`.
  2. Gửi tại đúng biên `{"code": "SAVE10", "total_amount": 300000, "user_id": 1}`.
  3. Gửi với `FIXED_OVER` (`discount_value = 100000`, `min_order_amount = 50000`) và `total_amount = 60000`.
- **Kết quả mong đợi (Expected):**
  - `SAVE10` với `500000`: `discount_amount = 50000`, `final_amount = 450000`.
  - `total_amount = 300000`: hợp lệ (`>= min_order_amount`), trả `200 OK`.
  - `FIXED_OVER` với `60000`: `final_amount >= 0` (chặn sàn `0`).
- **Kết quả thực tế (Actual):**
  - `backend/server.js:400` tính `Math.floor(total_amount * (1 - coupon.discount_value))` → `discount_amount = -4500000`, `final_amount = 5000000`.
  - `backend/server.js:379` dùng `total_amount > coupon.min_order_amount` → từ chối `300000` với `400`.
  - `backend/server.js:406,425` không chặn sàn `0` → `FIXED_OVER` trả `final_amount = -40000`.
- **Vì sao AI bỏ sót / xử lý chưa đủ:** AI đặt `TBD` cho `FR-09-P4-03` (trường hợp `discount_value > total_amount`) và loại khỏi collection tự động ban đầu, đồng thời không kiểm tra số thập phân (`FR-09-EXT-05`) hay ép kiểu mảng JSON (`FR-09-EXT-04`). Sinh viên phải bổ sung `FR-09-EXT-06` với fixture `FIXED_OVER` để bắt buộc kiểm tra bất biến `final_amount >= 0`.

### 5. BUG-05 — `PUT /api/admin/orders/:id/status` & `GET /api/admin/users`: Thiếu kiểm tra `role === 'admin'` (Leo thang đặc quyền dọc)
- **GitHub Issue:** [https://github.com/thuytranj/HW06-API-Testing/issues/5](https://github.com/thuytranj/HW06-API-Testing/issues/5)
- **TC_ID liên quan:** `FR-02-P3-05`, `FR-18-P3-06`, `FR-18-P3-07`, `FR-18-P3-08`, `FR-18-P4-05`, `FR-18-EXT-03`
- **Các bước tái hiện (Steps to Reproduce):**
  1. Đăng nhập bằng tài khoản khách hàng (`test@eshop.com` / `Test1234!`) để lấy `customerToken`.
  2. Gọi `GET /api/admin/users` hoặc `PUT /api/admin/orders/:id/status` (`{"status": "confirmed"}`) với `Authorization: Bearer {{customerToken}}`.
- **Kết quả mong đợi (Expected):** Theo `FR-12` và `SEC-03`, mọi tài khoản không có `role === 'admin'` đều phải bị từ chối với `403 Forbidden`.
- **Kết quả thực tế (Actual):** `backend/server.js:494,525` chỉ gắn `authenticateToken` mà không kiểm tra `req.user.role === 'admin'`, nên trả về `200 OK` và cho phép khách hàng xem danh sách toàn bộ người dùng cũng như tự ý đổi trạng thái đơn hàng.
- **Vì sao AI bỏ sót / xử lý chưa đủ:** AI ở Pass 3 chỉ kiểm tra đơn lẻ phản hồi `403` mà không kết hợp bước đọc lại CSDL (`GET /api/admin/orders`) để chứng minh tác động leo thang đặc quyền làm thay đổi dữ liệu thật (`FR-18-EXT-03`).

### 6. BUG-06 — `PUT /api/admin/orders/:id/status`: State machine cho phép chuyển từ `canceled` sang `delivered`
- **GitHub Issue:** [https://github.com/thuytranj/HW06-API-Testing/issues/6](https://github.com/thuytranj/HW06-API-Testing/issues/6)
- **TC_ID liên quan:** `FR-18-EXT-02`
- **Các bước tái hiện (Steps to Reproduce):**
  1. Tạo một đơn hàng và chuyển sang trạng thái kết thúc `canceled`.
  2. Gửi `PUT /api/admin/orders/:id/status` với token Admin và body `{"status": "delivered"}`.
- **Kết quả mong đợi (Expected):** Theo `FR-10`, `canceled` là trạng thái kết thúc bất biến, phải trả về `400 Bad Request` (`Invalid state transition from canceled to delivered`).
- **Kết quả thực tế (Actual):** `backend/server.js:550-551` có nhánh `if (currentStatus === "canceled" && status === "delivered") isValidTransition = true;`, trả về `200 OK` và đổi đơn đã hủy thành `delivered`.
- **Vì sao AI bỏ sót / xử lý chưa đủ:** Trong Pass 2 (`FR-18-P2-10`), AI chỉ chọn đại diện một cặp `canceled -> confirmed` để kiểm tra tính bất biến của trạng thái `canceled`, nên đã bỏ sót đúng nhánh lỗi `canceled -> delivered` được cài cắm trong `server.js` (chỉ được phát hiện khi sinh viên thiết kế `FR-18-EXT-02`).
