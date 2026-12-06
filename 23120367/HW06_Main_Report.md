# Báo Cáo Chính — HW06: API Testing (EShop SUT)

- **Mã bài tập:** `HW06-AI`
- **Sinh viên thực hiện (Student ID):** `23120367`
- **Hệ thống kiểm thử (SUT):** EShop (`Node.js + Express + SQLite`, chạy tại `http://localhost:3000`)
- **Public GitHub Repository:** [https://github.com/thuytranj/HW06-API-Testing](https://github.com/thuytranj/HW06-API-Testing)
- **Video Demo (YouTube):** [https://youtu.be/-C9Ssue3CBY](https://youtu.be/-C9Ssue3CBY)
- **Tài liệu đặc tả tham chiếu:** [api_specification.md](../api_specification.md), [README.md](../README.md)

---

## 1. Mục Tiêu & Lựa Chọn 3 API Kiểm Thử (API Selection)

Bài tập áp dụng chiến lược **AI-First có kiểm soát** (Bloom-AI G9.2–G9.5) để thiết kế, kiểm định, mở rộng và tự động hóa kiểm thử cho 3 API thuộc 3 nhóm chức năng độc lập (**Pool A**, **Pool B**, **Pool C**) của hệ thống EShop:

| STT | Pool | Feature (FR) | Endpoint | Yêu cầu đặc tả & Bảo mật trọng tâm |
| --- | --- | --- | --- | --- |
| **API 1** | Pool A | `FR-02` | `POST /api/login` | Xác thực Email/Password, trả JWT token, khóa tài khoản **30 giây** sau **3 lần** sai liên tiếp; tuân thủ `SEC-01` (không lộ `password`/`reset_token`, băm mật khẩu), `SEC-05` (chống SQLi). |
| **API 2** | Pool B | `FR-09` | `POST /api/apply-coupon` | Kiểm tra đủ 5 điều kiện C1–C5 (tồn tại & active, còn hạn, `total_amount >= min_order_amount`, đã đăng nhập JWT `SEC-02`, chưa vượt `max_uses_per_user`), tính đúng công thức `percent`/`fixed` và đảm bảo `final_amount >= 0`. |
| **API 3** | Pool C | `FR-18` / `FR-10` | `PUT /api/admin/orders/:id/status` | Cập nhật trạng thái đơn hàng tuân thủ Order State Machine (`pending -> confirmed -> shipping -> delivered` hoặc `canceled` từ `pending`/`confirmed`, trạng thái kết thúc bất biến); bắt buộc quyền Admin (`FR-12`, `SEC-03`). |

---

## 2. Quy Trình Thực Hiện (AI-First 4-Pass Pipeline)

Thay vì dùng một prompt chung duy nhất, quá trình làm việc được chia thành các bước tuần tự có sự giám sát và phản biện của sinh viên:

1. **Generate with AI (4-Pass Step-by-Step):**
   - **Pass 1 — Domain Partitions:** Phân vùng tương đương (EP) và phân tích giá trị biên (BVA) trên từng tham số đầu vào (kiểu dữ liệu, rỗng/null, độ dài, giá trị biên số học).
   - **Pass 2 — State Transitions:** Mô hình hóa các chuyển đổi trạng thái hợp lệ và bất hợp lệ (bộ đếm khóa tài khoản `FR-02`, vòng đời kích hoạt/hết hạn/hết lượt coupon `FR-09`, và Order State Machine `FR-10`).
   - **Pass 3 — Security Testing (`SEC-01`–`SEC-07`):** Sinh ca kiểm thử rò rỉ dữ liệu nhạy cảm, thiếu/sai JWT, IDOR, leo thang đặc quyền dọc (`customer` gọi API admin), và SQL injection.
   - **Pass 4 — Schema Validation & Postman v2.1 Export:** Xác minh cấu trúc JSON phản hồi khớp đặc tả và đóng gói thành Postman collection ban đầu.
2. **Human Audit (Kiểm định thủ công):**
   - Đối chiếu 100% test case AI sinh ra với đặc tả ([api_specification.md](../api_specification.md), [README.md](../README.md)) và mã nguồn thực tế ([backend/server.js](../backend/server.js), [backend/database.js](../backend/database.js)).
   - Gắn nhãn **`VALID`**, **`INCOMPLETE`**, hoặc **`INVALID`** kèm lý do chi tiết; giải quyết toàn bộ các điểm `TBD — human review` và giữ nguyên kỳ vọng chuẩn của đặc tả khi phát hiện SUT triển khai sai.
3. **Manual Extension (Mở rộng thủ công):**
   - Tự thiết kế thêm **6 test case mở rộng (`EXT-01` → `EXT-06`) cho mỗi API** (tổng **18** ca) nhắm vào các kịch bản AI thường bỏ sót: khai thác IDOR chủ động, race condition/TOCTOU, type confusion với mảng/object JSON, chuẩn hóa khoảng trắng/chữ hoa, bất biến `final_amount >= 0`, và kiểm chứng thay đổi trạng thái trong CSDL.
4. **Execute (Postman + Newman):**
   - Gộp 3 collection đã kiểm định thành Master Collection [eshop_hw06.postman_collection.json](postman/eshop_hw06.postman_collection.json), tự động gắn header `X-Student-Id: 23120367` ở cấp collection, chạy Newman CLI + Data-driven CSV và đồng bộ lên Postman Workspace / Mock Server.
5. **Report Bugs & CI/CD:**
   - Báo cáo chi tiết 6 lỗi phát hiện được lên GitHub Issues (#1–#6) và [HW06_Bug_Report.md](HW06_Bug_Report.md); thiết lập GitHub Actions chạy Newman tự động với 2 commit minh chứng (Fail & Pass).

---

## 3. Kết Quả Thiết Kế, Kiểm Định & Mở Rộng Theo Từng API

### 3.1. Bảng tổng hợp số liệu test case

| API | AI Generated | `VALID` | `INCOMPLETE` | `INVALID` | Student Extensions | Tổng số Test Case | Tài liệu chi tiết |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | --- |
| **API 1:** `POST /api/login` | 41 | 10 | 31 | 0 | 6 | **47** | [Raw](test-cases/api1_login_ai_raw.md) · [Audited](test-cases/api1_login_audited.md) · [Collection](postman/api1_login.postman_collection.json) |
| **API 2:** `POST /api/apply-coupon` | 43 | 15 | 25 | 3 | 6 | **49** | [Raw](test-cases/api2_coupon_ai_raw.md) · [Audited](test-cases/api2_coupon_audited.md) · [Collection](postman/api2_coupon.postman_collection.json) |
| **API 3:** `PUT /api/admin/orders/:id/status` | 43 | 23 | 17 | 3 | 6 | **49** | [Raw](test-cases/api3_order_status_ai_raw.md) · [Audited](test-cases/api3_order_status_audited.md) · [Collection](postman/api3_order_status.postman_collection.json) |
| **Tổng cộng** | **127** | **48** | **73** | **6** | **18** | **145** | [Excel Summary](test-cases/HW06_Test_Cases_and_Summary.xlsx) |

---

### 3.2. Chi tiết API 1 — `POST /api/login` (`FR-02`)

- **Kết quả kiểm định (`41` ca AI → `10 VALID`, `31 INCOMPLETE`, `0 INVALID`):**
  - 31 ca `INCOMPLETE` chủ yếu do AI để `TBD — human review` về danh sách thuộc tính trong object `user` (chỉ được làm rõ khi đối chiếu `SELECT * FROM users` tại `backend/server.js:35`), mã HTTP trả về cho dữ liệu sai định dạng (`401` do thiếu validation đầu vào thay vì `400`), và tên khóa JSON lỗi (`"error"` thay vì `"message"`).
  - **Sai lệch SUT phát hiện:** (1) Trả về `user.password` plaintext và `user.reset_token` trong `200 OK`; (2) Tăng `login_attempts + 2` mỗi lần sai (`server.js:54-58`) nên khóa ngay sau **2 lần sai** trong **180 giây** thay vì 3 lần / 30 giây.
- **6 ca mở rộng tự thiết kế (`FR-02-EXT-01` → `06`):**

| TC_ID | Kỹ thuật / Mục tiêu | Kịch bản kiểm thử | Lý do AI bỏ sót |
| --- | --- | --- | --- |
| `FR-02-EXT-01` | Type Confusion (JSON Array/Object) | Gửi `email` dạng mảng `["test@eshop.com"]` và `password` dạng object lồng nhau | Pass 1 của AI chỉ thử kiểu nguyên thủy (`12345`), bỏ sót kiểu cấu trúc dễ gây lỗi bind SQLite (`500`). |
| `FR-02-EXT-02` | Whitespace & Case Sensitivity | Gửi `" TEST@ESHOP.COM "` có khoảng trắng đầu/cuối và chữ hoa | AI chỉ kiểm tra chuỗi toàn khoảng trắng `"   "`, bỏ qua tình huống copy-paste thực tế. |
| `FR-02-EXT-03` | Concurrency / Race Condition | Gửi đồng thời 3 request sai mật khẩu cùng lúc, kiểm tra `login_attempts` atomicity | Pass 2 chỉ mô hình hóa tuần tự (1→2→3), bỏ qua lỗi lost update khi request đến song song. |
| `FR-02-EXT-04` | SQLi Black-box HTTP | Gửi payload `' OR '1'='1` vào `email` qua HTTP thực tế | AI xếp `SEC-05` sang mục `Review-only (N/A)`, thiếu request HTTP xác minh parameterized query. |
| `FR-02-EXT-05` | Oversized Payload | Gửi `email` và `password` dài 10.000 ký tự | Đặc tả không ghi `maxLength` nên AI chỉ ghi nhận khoảng trống mà không tạo ca kiểm tra độ bền. |
| `FR-02-EXT-06` | Timing Side-Channel | So sánh thời gian phản hồi giữa email không tồn tại và email tồn tại sai mật khẩu | `FR-02-P3-02` của AI chỉ so sánh HTTP status và JSON lỗi, bỏ qua kênh phụ thời gian. |

---

### 3.3. Chi tiết API 2 — `POST /api/apply-coupon` (`FR-09`)

- **Kết quả kiểm định (`43` ca AI → `15 VALID`, `25 INCOMPLETE`, `3 INVALID`):**
  - 3 ca `INVALID` (`FR-09-P3-01`, `FR-09-P3-03`, `FR-09-P3-04`) do AI dự đoán `authenticateToken` trả `401` cho token rỗng/hết hạn/sai scheme, trong khi thực tế `backend/server.js:102-106` trả **`403`** `{"error": "Forbidden"}` cho mọi lỗi `jwt.verify`.
  - **Sai lệch SUT phát hiện:** (1) Route `server.js:363` hoàn toàn thiếu `authenticateToken` và đọc trực tiếp `req.body.user_id` (nếu bỏ `user_id` còn bỏ qua luôn kiểm tra `max_uses_per_user`); (2) Sai công thức phần trăm `total * (1 - discount_value)` (`server.js:400`); (3) Dùng `>` thay vì `>=` ở biên `min_order_amount` (`server.js:379`); (4) Thiếu chặn sàn `final_amount >= 0`.
- **6 ca mở rộng tự thiết kế (`FR-09-EXT-01` → `06`):**

| TC_ID | Kỹ thuật / Mục tiêu | Kịch bản kiểm thử | Lý do AI bỏ sót |
| --- | --- | --- | --- |
| `FR-09-EXT-01` | Active IDOR Exploitation | Dùng JWT User A nhưng gửi `user_id` của User B (hoặc bỏ hẳn `user_id`) | Pass 3 của AI chỉ nêu khái niệm và tách `review-only`, không tạo ca khai thác trực tiếp lỗ hổng. |
| `FR-09-EXT-02` | Concurrency / TOCTOU | Bắn đồng thời 2 request `apply-coupon` cho mã dùng 1 lần (`SAVE10`) | AI thiết kế đơn luồng tuần tự, bỏ qua tranh chấp Check-then-Act. |
| `FR-09-EXT-03` | Input Normalization | Gửi `code: " save10 "` có khoảng trắng và chữ thường | AI chỉ thử rỗng `""` và chuẩn `"SAVE10"`, thiếu phân vùng chuẩn hóa chuỗi. |
| `FR-09-EXT-04` | Type Confusion (`Array`) | Gửi `total_amount: [500000]` để kiểm tra ép kiểu ngầm `[500000] > 300000 === true` trong JS | AI chỉ thử kiểu đơn giản (`"abc"`, `null`), không lường trước ép kiểu mảng của JavaScript. |
| `FR-09-EXT-05` | IEEE 754 Floating-Point | Gửi `total_amount: 300000.33` với `SAVE10` để kiểm tra làm tròn tiền tệ | AI chỉ kiểm tra số nguyên quanh biên (`299999`, `300000`, `300001`). |
| `FR-09-EXT-06` | Negative Final Invariant | Tạo fixture `FIXED_OVER` (`discount = 100000`, `min = 50000`), áp cho đơn `60000` | Pass 4 của AI đặt `TBD` cho `FR-09-P4-03` và loại khỏi collection; sinh viên khôi phục để bắt lỗi âm tiền. |

---

### 3.4. Chi tiết API 3 — `PUT /api/admin/orders/:id/status` (`FR-18` / `FR-10`)

- **Kết quả kiểm định (`43` ca AI → `23 VALID`, `17 INCOMPLETE`, `3 INVALID`):**
  - Giải quyết 17 điểm `TBD` (cơ chế `401` vs `403` của `authenticateToken`, `:id` không hợp lệ trả `404`, JSON phản hồi `200 OK` chỉ có `{"message": "Order status updated"}` nên cần gọi `GET /api/admin/orders` để xác minh DB).
  - **Sai lệch SUT phát hiện:** (1) `server.js:525` chỉ gắn `authenticateToken` mà không kiểm tra `req.user.role === 'admin'`; (2) `server.js:550-551` cài cắm nhánh `canceled -> delivered` trả `200 OK` vi phạm tính bất biến trạng thái kết thúc `FR-10`.
- **6 ca mở rộng tự thiết kế (`FR-18-EXT-01` → `06`):**

| TC_ID | Kỹ thuật / Mục tiêu | Kịch bản kiểm thử | Lý do AI bỏ sót |
| --- | --- | --- | --- |
| `FR-18-EXT-01` | State Bypass + DB Verify | Nhảy cóc `pending -> delivered` rồi gọi `GET /api/admin/orders` xác minh DB giữ `pending` | Pass 2 của AI chỉ kiểm tra HTTP status của `PUT`, thiếu bước hậu kiểm trạng thái thực trong DB. |
| `FR-18-EXT-02` | Terminal `canceled -> delivered` | Chuyển đơn hàng `canceled` sang `delivered` bằng token Admin | AI chỉ chọn đại diện `canceled -> confirmed` ở `FR-18-P2-10`, bỏ sót đúng nhánh bug `canceled -> delivered`. |
| `FR-18-EXT-03` | Privilege Escalation + DB Verify | Dùng `customerToken` đổi `pending -> confirmed` và đọc lại DB chứng minh dữ liệu bị sửa | Pass 3 của AI chỉ kiểm tra đơn lẻ mã `403`, không chứng minh tác động thay đổi dữ liệu thật. |
| `FR-18-EXT-04` | Type Confusion (`status` Array) | Gửi `status: ["confirmed"]` kiểm tra ép kiểu lỏng và template string | Pass 1 của AI chỉ thử số nguyên `123`, bỏ sót Array/Object trong JS. |
| `FR-18-EXT-05` | Input Normalization | Gửi `status: " CONFIRMED "` có khoảng trắng và viết hoa | AI tách rời case rỗng và viết hoa, chưa kết hợp biên khoảng trắng bao quanh enum. |
| `FR-18-EXT-06` | SQLi / Path Traversal `:id` | Gửi `:id` là `1%20OR%201=1` để kiểm chứng Express router và SQLite binding | AI đưa `SEC-05` vào `Review-only (N/A)`, không có ca HTTP thực thi kiểm chứng. |

---

## 4. Thực Thi Kiểm Thử & Các Tính Năng Postman Đã Sử Dụng

### 4.1. Kiến trúc Master Collection & Pre-request Script

Toàn bộ 3 bộ test sau kiểm định được gộp vào [eshop_hw06.postman_collection.json](postman/eshop_hw06.postman_collection.json) cùng môi trường [eshop_local.postman_environment.json](postman/eshop_local.postman_environment.json). Collection tự động khởi tạo fixture qua folder `00 - Setup` (tạo/xóa coupon `VIP100`, `EXPIRED`, `FIXED_OVER`, `TEMP_DEL`, seed `coupon_usage`, tạo đơn hàng động ở các trạng thái `pending`, `confirmed`, `shipping`, `delivered`, `canceled`) và chuyển `FR-02-P1-14` thành luồng 2 bước tuần tự (`[Setup] Register -> [Step 1] Login`).

Mọi request đều tự động chèn header `X-Student-Id: 23120367` thông qua **Collection-level Pre-request Script**:

```javascript
const studentId = pm.environment.get("studentId") || pm.collectionVariables.get("studentId");
if (!studentId || String(studentId).trim() === "" || studentId === "YOUR_STUDENT_ID") {
    throw new Error("Missing required studentId variable for X-Student-Id header.");
}
pm.request.headers.upsert({ key: "X-Student-Id", value: String(studentId).trim() });
console.log("X-Student-Id:", pm.request.headers.get("X-Student-Id"));
```

### 4.2. Kết quả thực thi Newman CLI (`http://localhost:3000`)

| Bộ kiểm thử | Iterations | Requests | Assertions | Passed | Failed | Thời gian | Báo cáo HTML / Log |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | --- |
| **Master Suite** (`eshop_hw06.postman_collection.json`) | 1 | 220 | 361 | **281** | **80** | 3.2s | [newman-report.html](reports/newman-report.html) · [CLI Log](reports/newman_cli_output.txt) |
| **Data-Driven Suite** (Folder API 1 + `login_data.csv`) | 10 | 670 | 1,320 | **1,170** | **150** | 9.7s | [newman-datadriven-report.html](reports/newman-datadriven-report.html) · [CLI Log](reports/newman_datadriven_cli_output.txt) |

> **Giải thích kết quả:** 80 assertions failed trên Master Suite không phải lỗi kịch bản test mà là minh chứng các ca kiểm thử đã phát hiện chính xác 6 lỗi thực tế trên SUT (lộ `password`/`reset_token`, khóa sai ngưỡng 2 lần/180s, thiếu auth & sai công thức coupon, thiếu kiểm tra `role === 'admin'`, và cho phép `canceled -> delivered`).

![Newman Report Summary](screenshots/newman_report_summary.png)
![Newman Report Failures](screenshots/newman_report_failures.png)

### 4.3. Danh sách 8 tính năng Postman đã sử dụng

1. **Postman Workspace:** Đồng bộ Master Collection và Environment lên Postman Cloud Workspace thông qua Postman MCP.
2. **Collections & Nested Folders:** Phân tầng [eshop_hw06.postman_collection.json](postman/eshop_hw06.postman_collection.json) thành folder Setup động, 3 API chính, và các folder Pass 1–4 + Extensions.
3. **Environments & Dynamic Variables:** Cấu hình [eshop_local.postman_environment.json](postman/eshop_local.postman_environment.json) (`baseUrl`, `studentId`) kết hợp collection variables động (`adminToken`, `customerToken`, `orderId`, `extPendingOrderId`, `extCanceledOrderId`,...).
4. **Collection-level Pre-request Script:** Tự động gắn header `X-Student-Id: 23120367` cho 100% request và ghi log ra Console.
   ![Postman Console X-Student-Id](screenshots/postman_console_student_id.png)
5. **Test Scripts & Assertions:** Dùng `pm.test(...)`, `pm.expect(...)` kiểm chứng status code, schema JSON, tính bất biến nghiệp vụ và chính sách bảo mật.
6. **Collection Runner (Data-driven Testing):** Thực thi lặp 10 bộ dữ liệu từ [login_data.csv](postman/login_data.csv) trên Postman Web Runner và Newman `-d`.
   ![Postman Runner CSV](screenshots/postman_runner_csv.png)
7. **Postman Mock Server:** Triển khai `EShop HW06 Mock Server` tại `https://5111d818-99df-4eb4-887a-53bf9c331898.mock.pstmn.io` phục vụ kiểm thử giả lập độc lập với backend local.
   ![Postman Mock Server](screenshots/postman_mock_server.png)
8. **Newman CLI & `newman-reporter-htmlextra`:** Chạy tự động trên local và CI/CD pipeline, xuất báo cáo HTML chi tiết.

---

## 5. Tổng Hợp Lỗi Phát Hiện (Bug Report)

Quá trình kiểm thử đã phát hiện và xác minh **6 lỗi nghiêm trọng** trên EShop SUT (chi tiết các bước tái hiện xem tại [HW06_Bug_Report.md](HW06_Bug_Report.md)):

| Bug ID | Endpoint | Mức độ | Tóm tắt lỗi & Vị trí mã nguồn (`backend/server.js`) | TC_ID liên quan | GitHub Issue |
| --- | --- | --- | --- | --- | --- |
| **BUG-01** | `POST /api/login` | High (`SEC-01`) | Lộ `password` plaintext và `reset_token` trong `200 OK` (`SELECT * FROM users`, dòng 35, 52) | `FR-02-P1-01`, `P1-02`, `P2-01`, `P2-09`, `P3-01`, `P4-02` | [Issue #1](https://github.com/thuytranj/HW06-API-Testing/issues/1) |
| **BUG-02** | `POST /api/login` | High (`FR-02`) | Khóa tài khoản sau **2** lần sai trong **180 giây** (`login_attempts + 2`, dòng 54–58) | `FR-02-P2-02`, `P2-06`, `P2-07`, `P2-08` | [Issue #2](https://github.com/thuytranj/HW06-API-Testing/issues/2) |
| **BUG-03** | `POST /api/apply-coupon` | Critical (`FR-09`, `SEC-02`) | Thiếu `authenticateToken`, tin tưởng `req.body.user_id` & bỏ qua giới hạn lượt khi thiếu `user_id` (dòng 363, 416) | `FR-09-P1-14`, `P1-15`, `P2-10`, `P3-01`–`05`, `EXT-01` | [Issue #3](https://github.com/thuytranj/HW06-API-Testing/issues/3) |
| **BUG-04** | `POST /api/apply-coupon` | Critical (`FR-09`) | Sai công thức `total * (1 - discount_value)` (dòng 400), sai biên `>` (dòng 379), thiếu sàn `final_amount >= 0` (dòng 406, 425) | `FR-09-P1-01`, `P1-03`, `P1-05`, `P2-01`, `P2-05`, `P4-03`, `EXT-06` | [Issue #4](https://github.com/thuytranj/HW06-API-Testing/issues/4) |
| **BUG-05** | `PUT /api/admin/orders/:id/status`, `GET /api/admin/users` | Critical (`FR-12`, `SEC-03`) | Thiếu kiểm tra `req.user.role === 'admin'`, cho phép `customer` leo thang đặc quyền dọc (dòng 494, 525) | `FR-02-P3-05`, `FR-18-P3-06`–`08`, `P4-05`, `EXT-03` | [Issue #5](https://github.com/thuytranj/HW06-API-Testing/issues/5) |
| **BUG-06** | `PUT /api/admin/orders/:id/status` | High (`FR-10`) | State machine cho phép chuyển từ trạng thái kết thúc `canceled` sang `delivered` (dòng 550–551) | `FR-18-EXT-02` | [Issue #6](https://github.com/thuytranj/HW06-API-Testing/issues/6) |

![GitHub Issues](screenshots/github_issues.png)

---

## 6. Tích Hợp CI/CD (GitHub Actions & Newman)

Pipeline [.github/workflows/api-tests.yml](../.github/workflows/api-tests.yml) tự động chạy khi `push` lên `main`: cài đặt `backend/` + `newman` + `newman-reporter-htmlextra`, xóa DB cũ và khởi động `backend/server.js` trên `http://localhost:3000`, chờ `/api/products` sẵn sàng, thực thi Newman và tải lên artifact `newman-report.html` (`if: always()`). Chi tiết xem tại [HW06_CICD_Report.md](HW06_CICD_Report.md):

- **Lần 1 — Failing Run (Phát hiện lỗi SUT):** Commit [`d7e0f23`](https://github.com/thuytranj/HW06-API-Testing/commit/d7e0f235ebb379230cf560e3ae71117b1033fcf8) · [Run #46905097200](https://github.com/thuytranj/HW06-API-Testing/actions/runs/46905097200) (`failure`, 80 assertions failed).
- **Lần 2 — All-Passing Run (Contract Subset):** Commit [`404a0d8`](https://github.com/thuytranj/HW06-API-Testing/commit/404a0d81e63eaa2782bb8bb8eec3224a38adec89) · [Run #46905645005](https://github.com/thuytranj/HW06-API-Testing/actions/runs/46905645005) (`success`, 100% Pass trên folder `00 - Setup`).

---

## 7. Thiết Kế Agent Skill, OpenAPI 3.0.3 Contract & AI Test Generator (Bloom-AI G9.5)

- **Reusable Agent Skills đã triển khai:**
  - [eshop-api-test-gen](../.agents/skills/eshop-api-test-gen/SKILL.md): Đọc đặc tả `api_specification.md` & `README.md`, điều phối sinh test case theo đúng 4 lượt (Pass 1–4, tối thiểu 35 ca/endpoint), kiểm tra tính duy nhất & độ phủ rồi xuất đồng thời Markdown và Postman v2.1 JSON.
  - [hw06-ai-audit](../.agents/skills/hw06-ai-audit/SKILL.md): Tự động hóa việc ghi nhận lịch sử tương tác AI (công cụ, timestamp `UTC+07:00`, prompt gốc, kết quả) vào `HW06_AI_Audit_Report.md`.
- **OpenAPI 3.0.3 Specification & Human Audit:**
  - [eshop_openapi.yaml](OpenAPI/eshop_openapi.yaml): Chuyển đổi đặc tả 3 API kiểm thử (`POST /api/login`, `POST /api/apply-coupon`, `PUT /api/admin/orders/{id}/status`) sang chuẩn OpenAPI 3.0.3 (đã kiểm tra hợp lệ cú pháp YAML).
  - [openapi_audit.md](OpenAPI/openapi_audit.md): Kiểm toán thủ công (human-style audit) đối chiếu file OpenAPI với `api_specification.md`, `README.md` và `backend/server.js`; phân loại từng path, request schema, security scheme và response status (`200`, `400`, `401`, `403`, `404`) theo 3 nhãn `SPEC-BACKED`, `AI-INFERRED (Undocumented in spec)` và `SUT-DISCREPANCY` (xác nhận lại 6 lỗi thực tế trên SUT như rò rỉ mật khẩu plaintext, thiếu kiểm tra `role === 'admin'`, thiếu `authenticateToken` trên `/api/apply-coupon`, và cho phép `canceled -> delivered`).
  - [HW06_AI_Audit_Report.md](HW06_AI_Audit_Report.md): Nhật ký tương tác AI (bao gồm bước sinh OpenAPI 3.0.3 và kiểm toán).
- **Pseudocode thiết kế:** [test_generator_pseudocode.md](AI-test-generator/test_generator_pseudocode.md).
- **Self-drawn Diagram (Sơ đồ tự vẽ):** [AI test-generator diagram.png](AI-test-generator/AI%20test-generator%20diagram.png)

  ![AI Test-Generator Diagram](AI-test-generator/AI%20test-generator%20diagram.png)

---

## 8. Phụ Lục & Tài Liệu Đính Kèm

- **Main Report (PDF):** [HW06_Main_Report.pdf](HW06_Main_Report.pdf)
- **AI Audit Report (Mandatory Appendix):** [HW06_AI_Audit_Report.md](HW06_AI_Audit_Report.md) · [PDF](HW06_AI_Audit_Report.pdf)
- **OpenAPI 3.0.3 Spec & Audit:** [eshop_openapi.yaml](OpenAPI/eshop_openapi.yaml) · [openapi_audit.md](OpenAPI/openapi_audit.md)
- **AI Critique (200–300 words, Mandatory):** [AI Critique.md](AI-Critique/AI%20Critique.md) · [PDF](AI-Critique/AI%20Critique.pdf)
- **Bug Report:** [HW06_Bug_Report.md](HW06_Bug_Report.md)
- **CI/CD Report:** [HW06_CICD_Report.md](HW06_CICD_Report.md)
- **Video Demo (YouTube):** [https://youtu.be/-C9Ssue3CBY](https://youtu.be/-C9Ssue3CBY)
- **Test Cases & Summary (Excel):** [HW06_Test_Cases_and_Summary.xlsx](test-cases/HW06_Test_Cases_and_Summary.xlsx)
- **Git Commit Log:** `[Xuất bằng lệnh git log --stat > 23120367/git_commit_log.txt]`
