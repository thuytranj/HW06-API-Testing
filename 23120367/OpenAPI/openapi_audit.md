# Kiểm toán Đặc tả OpenAPI (`23120367/OpenAPI/eshop_openapi.yaml`)

Tài liệu này thực hiện kiểm toán (human-style audit) đối với file OpenAPI 3.0.3 do AI sinh ra tại [eshop_openapi.yaml](eshop_openapi.yaml), đối chiếu trực tiếp với:
- Đặc tả API: `api_specification.md`
- Đặc tả yêu cầu hệ thống (SRS): `README.md`
- Mã nguồn hệ thống thực (SUT): `backend/server.js`

---

## Quy ước phân loại

- **`SPEC-BACKED`**: Được mô tả rõ ràng trong `api_specification.md` và/hoặc `README.md`, khớp với hành vi mong đợi.
- **`AI-INFERRED (Undocumented in spec)`**: Do AI suy luận để hoàn chỉnh chuẩn OpenAPI 3.0.3 (ví dụ: ràng buộc `required`, `format`, `type: integer`, hoặc mã lỗi `400` chưa được ghi tường minh trong `api_specification.md`).
- **`SUT-DISCREPANCY`**: Có sự sai lệch giữa đặc tả (`api_specification.md` / `README.md`) và mã nguồn thực tế (`backend/server.js`), hoặc lộ ra lỗi bảo mật/nghiệp vụ thật trên SUT.

---

## Bảng Kiểm Toán Chi Tiết (Audit Table)

| Nhóm | Thành phần / Endpoint | Chi tiết kiểm toán | Phân loại | Đối chiếu (`api_specification.md`, `README.md`, `backend/server.js`) |
| --- | --- | --- | --- | --- |
| **Path** | `POST /api/login` | Đường dẫn và phương thức đăng nhập | `SPEC-BACKED` | `api_specification.md` (1.2), `README.md` (FR-02), `backend/server.js` (L32). |
| **Path** | `POST /api/apply-coupon` | Đường dẫn và phương thức áp dụng mã giảm giá | `SPEC-BACKED` | `api_specification.md` (5.1), `README.md` (FR-09), `backend/server.js` (L363). |
| **Path** | `PUT /api/admin/orders/{id}/status` | Đường dẫn và phương thức cập nhật trạng thái đơn hàng | `SPEC-BACKED` | `api_specification.md` (6.2), `README.md` (FR-10, FR-18), `backend/server.js` (L525). |
| **Request Schema** | `LoginRequest` (`email`, `password`) | Kiểu `string`, `email` có `format: email` | `SPEC-BACKED` | `api_specification.md` (1.2) và `README.md` (FR-02 yêu cầu validate format email). |
| **Request Schema** | `LoginRequest.required` | Bắt buộc `["email", "password"]` | `AI-INFERRED (Undocumented in spec)` | `api_specification.md` chỉ cung cấp JSON mẫu, không khai báo `required`. `backend/server.js` (L33) không validate thiếu trường. |
| **Request Schema** | `ApplyCouponRequest` (`code`, `total_amount`, `user_id`) | Tên các trường trong JSON body | `SPEC-BACKED` | `api_specification.md` (5.1) mô tả đủ 3 trường này. |
| **Request Schema** | `ApplyCouponRequest.required` & `minimum: 0` | Bắt buộc `code`, `total_amount`; `total_amount >= 0` | `AI-INFERRED (Undocumented in spec)` | `api_specification.md` không ghi ràng buộc `minimum: 0` hay `required`. `backend/server.js` (L366) chỉ kiểm tra `if (!code)`. |
| **Request Schema** | `UpdateOrderStatusRequest` (`status`) + param `id` | Enum 5 trạng thái (`pending`, `confirmed`, `shipping`, `delivered`, `canceled`) | `SPEC-BACKED` | `api_specification.md` (6.2) và `README.md` (FR-10) liệt kê đủ 5 trạng thái. |
| **Request Schema** | `id` (`type: integer`) & `status` (`required`) | Kiểu `integer` cho path param `id` và `required: [status]` | `AI-INFERRED (Undocumented in spec)` | `api_specification.md` ghi `:id` nhưng không nêu kiểu dữ liệu tường minh. |
| **Security Scheme** | `POST /api/login` (`security: []`) | Endpoint công khai không yêu cầu JWT | `SPEC-BACKED` | `api_specification.md` (1.2), `README.md` (FR-02). |
| **Security Scheme** | `POST /api/apply-coupon` (`bearerAuth`) | Yêu cầu JWT Bearer token (FR-09 C4) | `SUT-DISCREPANCY` | `README.md` (FR-09 C4) yêu cầu user phải có JWT hợp lệ, nhưng `api_specification.md` (5.1) không ghi Header `Authorization` và `backend/server.js` (L363) **thiếu middleware `authenticateToken`**, tin tưởng `user_id` từ body. |
| **Security Scheme** | `PUT /api/admin/orders/{id}/status` (`bearerAuth` + Admin role) | Yêu cầu JWT Bearer token và `role = 'admin'` | `SUT-DISCREPANCY` | `api_specification.md` (6), `README.md` (FR-12, SEC-03) yêu cầu kiểm tra `role = 'admin'`, nhưng `backend/server.js` (L525) chỉ gắn `authenticateToken` mà **không kiểm tra `req.user.role === 'admin'`**. |
| **Response** | `POST /api/login` → `200` | Trả về `token` và thông tin `user` | `SUT-DISCREPANCY` | `api_specification.md` (1.2) yêu cầu trả `token` và `user`; nhưng `backend/server.js` (L35, L52) `SELECT * FROM users` và trả nguyên `user` ra response, gây **rò rỉ mật khẩu plaintext (`user.password`)**, `login_attempts`, `locked_until`, `reset_token` (vi phạm SEC-01). |
| **Response** | `POST /api/login` → `400` | Lỗi đầu vào thiếu/sai định dạng email/password | `AI-INFERRED (Undocumented in spec)` | `api_specification.md` không định nghĩa mã `400` cho login; `backend/server.js` (L32–66) không trả `400` mà rơi vào `401`. |
| **Response** | `POST /api/login` → `401` | Sai email hoặc mật khẩu | `SPEC-BACKED` | `README.md` (FR-02) và `backend/server.js` (L38, L63). |
| **Response** | `POST /api/login` → `403` | Tài khoản bị tạm khóa khi đăng nhập sai >= 3 lần | `SUT-DISCREPANCY` | `README.md` (FR-02) yêu cầu tăng bộ đếm **+1** và khóa **30 giây**; nhưng `backend/server.js` (L54–57) tăng **`+2`** (`login_attempts + 2`) và khóa **180 giây** (`180000` ms) trước khi trả `403`. |
| **Response** | `POST /api/login` → `404` | (Không khai báo trên `/api/login`) | `SPEC-BACKED` | `README.md` (FR-02) không cho lộ nguyên nhân; SUT cũng trả `401` khi email không tồn tại (L38). |
| **Response** | `POST /api/apply-coupon` → `200` | Trả về `discount_amount` và `final_amount` | `SUT-DISCREPANCY` | `api_specification.md` (5.1) và `README.md` (FR-09) quy định loại `percent` tính `total * discount_value / 100`, nhưng `backend/server.js` (L399–401, L419–421) tính sai thành `Math.floor(total_amount * (1 - coupon.discount_value))` (ra số âm). Đồng thời L379 dùng `>` thay vì `>=` như FR-09 C3. |
| **Response** | `POST /api/apply-coupon` → `400` | Thiếu `code`, hết hạn, chưa đủ ngưỡng tối thiểu, hết lượt | `SPEC-BACKED` / `SUT-DISCREPANCY` | Khớp FR-09 C2, C3, C5 và `backend/server.js` (L367, L383, L392, L435), nhưng điều kiện biên `total_amount == min_order_amount` bị SUT từ chối sai (`400`) do dùng `>` thay vì `>=`. |
| **Response** | `POST /api/apply-coupon` → `401` | Thiếu JWT token (FR-09 C4) | `SUT-DISCREPANCY` | `README.md` (FR-09 C4) yêu cầu đã đăng nhập, nhưng `backend/server.js` (L363) không gọi `authenticateToken` nên không bao giờ trả `401`. |
| **Response** | `POST /api/apply-coupon` → `403` | JWT token không hợp lệ / hết hạn | `SUT-DISCREPANCY` | Tương tự `401`, do `backend/server.js` (L363) thiếu `authenticateToken` nên không bao giờ trả `403`. |
| **Response** | `POST /api/apply-coupon` → `404` | Mã giảm giá không tồn tại hoặc không hoạt động | `SPEC-BACKED` | `README.md` (FR-09 C1) và `backend/server.js` (L375). |
| **Response** | `PUT /api/admin/orders/{id}/status` → `200` | Cập nhật trạng thái đơn hàng thành công | `SPEC-BACKED` | `api_specification.md` (6.2) và `backend/server.js` (L563). |
| **Response** | `PUT /api/admin/orders/{id}/status` → `400` | Chuyển đổi trạng thái không hợp lệ | `SUT-DISCREPANCY` | `README.md` (FR-10) quy định `canceled` là trạng thái kết thúc, nhưng `backend/server.js` (L550–551) lại cho phép chuyển **`canceled -> delivered`** (trả `200` thay vì `400`). |
| **Response** | `PUT /api/admin/orders/{id}/status` → `401` | Thiếu JWT token | `SPEC-BACKED` | `api_specification.md` (6), `README.md` (FR-12, SEC-02), `backend/server.js` (L103). |
| **Response** | `PUT /api/admin/orders/{id}/status` → `403` | Token sai hoặc không có quyền Admin | `SUT-DISCREPANCY` | `backend/server.js` (L106) chỉ trả `403` khi JWT verify lỗi; **không trả `403` cho tài khoản `role = 'user'`** vì thiếu kiểm tra `req.user.role === 'admin'` (vi phạm FR-12, SEC-03). |
| **Response** | `PUT /api/admin/orders/{id}/status` → `404` | Không tìm thấy đơn hàng | `SPEC-BACKED` | `backend/server.js` (L532) trả `404` (`Order not found`). |

---

## Tóm tắt các lỗi nghiêm trọng phát hiện trên SUT (`backend/server.js`)

1. **Rò rỉ mật khẩu plaintext (`POST /api/login`, L35 & L52):** `SELECT * FROM users` trả toàn bộ bản ghi `user` (bao gồm `password`, `reset_token`) về client; mật khẩu cũng được lưu và so sánh dạng plaintext (vi phạm `SEC-01`).
2. **Thiếu kiểm tra quyền Admin (`PUT /api/admin/orders/:id/status`, L525):** Chỉ dùng `authenticateToken`, không kiểm tra `req.user.role === 'admin'` (vi phạm `FR-12`, `SEC-03`).
3. **Thiếu xác thực JWT trên `/api/apply-coupon` (L363):** Cho phép gửi `user_id` tùy ý trong body mà không qua `authenticateToken` (vi phạm `FR-09` C4).
4. **Sai logic State Machine (`PUT /api/admin/orders/:id/status`, L550–551):** Cho phép chuyển trạng thái từ `canceled` sang `delivered` (vi phạm `FR-10`).
5. **Sai công thức tính giảm giá & ngưỡng biên (`POST /api/apply-coupon`, L379, L399–401):** Dùng `total_amount > min_order_amount` thay vì `>=`, và tính `total_amount * (1 - discount_value)` thay vì `total_amount * discount_value / 100`.
6. **Sai logic đếm số lần đăng nhập sai & thời gian khóa (`POST /api/login`, L54–57):** Tăng `login_attempts + 2` (thay vì `+ 1`) và khóa `180000` ms = 180 giây (thay vì 30 giây theo `FR-02`).
