# Báo Cáo Chính — HW06: API Testing (EShop SUT)

- **Mã bài tập:** `HW06-AI`
- **Sinh viên thực hiện (Student ID):** `23120367`
- **Hệ thống kiểm thử (SUT):** EShop (`backend/server.js`, chạy tại `http://localhost:3000`)
- **Public GitHub Repository:** [https://github.com/thuytranj/HW06-API-Testing](https://github.com/thuytranj/HW06-API-Testing)
- **Tài liệu đặc tả tham chiếu:** [api_specification.md](../api_specification.md), [README.md](../README.md)

---

## 1. Lựa Chọn 3 API Kiểm Thử (API Selection)

Theo yêu cầu chọn 3 API thuộc 3 nhóm chức năng khác nhau (**Pool A**, **Pool B**, **Pool C**):

| STT | Pool | Feature (FR) | Endpoint | Mô tả ngắn |
| --- | --- | --- | --- | --- |
| **API 1** | Pool A | `FR-02` | `POST /api/login` | Đăng nhập, cấp JWT token và cơ chế khóa tài khoản khi sai mật khẩu |
| **API 2** | Pool B | `FR-09` | `POST /api/apply-coupon` | Kiểm tra điều kiện (C1–C5) và tính toán giảm giá coupon (`percent` / `fixed`) |
| **API 3** | Pool C | `FR-18` / `FR-10` | `PUT /api/admin/orders/:id/status` | Cập nhật trạng thái đơn hàng theo Order State Machine (yêu cầu quyền Admin) |

---

## 2. Quy Trình Thực Hiện (AI-First Pipeline)

Mỗi API được thực hiện đầy đủ qua 5 bước có kiểm soát, không dùng một prompt chung duy nhất:

1. **Generate with AI (4-Pass Step-by-Step):**
   - **Pass 1:** Domain Partitions & Boundary Value Analysis trên từng tham số.
   - **Pass 2:** State Transitions (bộ đếm khóa tài khoản `FR-02`, vòng đời coupon `FR-09`, Order State Machine `FR-10`).
   - **Pass 3:** Security Testing đối chiếu `SEC-01`–`SEC-07` (lộ dữ liệu nhạy cảm, thiếu auth, IDOR, leo thang đặc quyền, SQLi).
   - **Pass 4:** Schema Validation và xuất Postman v2.1 collection ban đầu.
2. **Human Audit:** Sinh viên đối chiếu từng test case AI sinh ra với đặc tả và mã nguồn SUT (`backend/server.js`, `backend/database.js`), gắn nhãn `VALID` / `INCOMPLETE` / `INVALID`, giải quyết toàn bộ điểm `TBD — human review` và sửa lại kỳ vọng chuẩn.
3. **Manual Extension:** Sinh viên tự thiết kế thêm **6 test case mở rộng (`EXT-01` → `EXT-06`) cho mỗi API** (tổng 18 ca) tập trung vào lỗ hổng bảo mật, state machine, concurrency, type confusion và phân tích nguyên nhân AI bỏ sót.
4. **Execute (Postman + Newman):** Gộp thành master collection [eshop_hw06.postman_collection.json](postman/eshop_hw06.postman_collection.json), tự động chèn header `X-Student-Id: 23120367` qua collection-level pre-request script, chạy Newman CLI + Data-driven CSV và xuất báo cáo HTML.
5. **Report Bugs & CI/CD:** Ghi nhận 6 lỗi thực tế lên GitHub Issues và tích hợp pipeline GitHub Actions tự động chạy Newman.

---

## 3. Kết Quả Thiết Kế, Kiểm Định & Mở Rộng Test Case

### 3.1. Bảng tổng hợp số liệu test case

| API | AI Generated | `VALID` | `INCOMPLETE` | `INVALID` | Student Extensions | Tổng số Test Case | Tài liệu chi tiết |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | --- |
| **API 1:** `POST /api/login` | 41 | 10 | 31 | 0 | 6 | **47** | [Raw](test-cases/api1_login_ai_raw.md) · [Audited](test-cases/api1_login_audited.md) · [Collection](postman/api1_login.postman_collection.json) |
| **API 2:** `POST /api/apply-coupon` | 43 | 15 | 25 | 3 | 6 | **49** | [Raw](test-cases/api2_coupon_ai_raw.md) · [Audited](test-cases/api2_coupon_audited.md) · [Collection](postman/api2_coupon.postman_collection.json) |
| **API 3:** `PUT /api/admin/orders/:id/status` | 43 | 23 | 17 | 3 | 6 | **49** | [Raw](test-cases/api3_order_status_ai_raw.md) · [Audited](test-cases/api3_order_status_audited.md) · [Collection](postman/api3_order_status.postman_collection.json) |
| **Tổng cộng** | **127** | **48** | **73** | **6** | **18** | **145** | [Excel Summary](test-cases/HW06_Test_Cases_and_Summary.xlsx) |

### 3.2. Tóm tắt các ca mở rộng tiêu biểu do sinh viên bổ sung (`EXT-01` → `EXT-06`)

- **API 1 (`FR-02-EXT-01` → `06`):** Type confusion với JSON array/object (`email`/`password`), chuẩn hóa khoảng trắng & chữ hoa, race condition khi gửi 3 request sai đồng thời (`login_attempts` atomicity), kiểm thử SQLi qua HTTP, payload quá khổ 10.000 ký tự, và kiểm tra timing side-channel.
- **API 2 (`FR-09-EXT-01` → `06`):** Khai thác IDOR chủ động (dùng JWT User A nhưng gửi `user_id` của User B), bỏ trống `user_id` để bypass `max_uses_per_user`, `total_amount` âm, type confusion mảng JSON cho `code`/`total_amount`, số thập phân làm tròn, và kiểm tra bất biến `final_amount >= 0` với fixture `FIXED_OVER`.
- **API 3 (`FR-18-EXT-01` → `06`):** Nhảy cóc trạng thái `pending -> delivered` kèm bước đọc lại DB xác minh, kiểm tra nhánh lỗi kết thúc `canceled -> delivered`, leo thang đặc quyền dọc bằng JWT `customer` kèm xác minh DB thay đổi thật, type confusion mảng JSON cho `status`, chuẩn hóa `" CONFIRMED "`, và path/SQLi trên tham số `:id`.

---

## 4. Thực Thi Kiểm Thử & Các Tính Năng Postman Đã Sử Dụng

### 4.1. Kết quả thực thi Newman CLI (`http://localhost:3000`)

| Bộ kiểm thử | Iterations | Requests | Assertions | Passed | Failed | Thời gian | Báo cáo HTML / Log |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | --- |
| **Master Suite** (`eshop_hw06.postman_collection.json`) | 1 | 220 | 361 | **281** | **80** | 3.2s | [newman-report.html](reports/newman-report.html) · [CLI Log](reports/newman_cli_output.txt) |
| **Data-Driven Suite** (Folder API 1 + `login_data.csv`) | 10 | 670 | 1,320 | **1,170** | **150** | 9.7s | [newman-datadriven-report.html](reports/newman-datadriven-report.html) · [CLI Log](reports/newman_datadriven_cli_output.txt) |

> **Lưu ý:** Toàn bộ 80 assertions failed trên Master Suite đều phản ánh các lỗi thật trên SUT (lộ mật khẩu plaintext, sai ngưỡng khóa 2 lần/180s, thiếu auth & sai công thức coupon, thiếu check `role === 'admin'`, cho phép `canceled -> delivered`).

![Newman Report Summary](screenshots/newman_report_summary.png)
![Newman Report Failures](screenshots/newman_report_failures.png)

### 4.2. Danh sách các tính năng Postman đã sử dụng

1. **Postman Workspace:** Đồng bộ Master Collection và Environment lên Postman Workspace qua Postman MCP.
2. **Collections & Nested Folders:** Tổ chức [eshop_hw06.postman_collection.json](postman/eshop_hw06.postman_collection.json) thành các folder Setup động (`00 - Setup`), 3 API chính và các folder Pass 1–4 + Extensions.
3. **Environments & Variables:** Sử dụng [eshop_local.postman_environment.json](postman/eshop_local.postman_environment.json) (`baseUrl`, `studentId = 23120367`) cùng các collection variables động (`adminToken`, `customerToken`, `orderId`, `extPendingOrderId`, `extCanceledOrderId`,...).
4. **Collection-level Pre-request Script:** Tự động gắn header `X-Student-Id: 23120367` cho mọi request và ghi log ra Postman Console.
   ![Postman Console X-Student-Id](screenshots/postman_console_student_id.png)
5. **Test Scripts & Assertions:** Viết `pm.test(...)` và `pm.expect(...)` kiểm tra HTTP status, JSON schema, business rules và security invariants.
6. **Collection Runner (Data-driven Testing):** Chạy lặp 10 dòng dữ liệu từ [login_data.csv](postman/login_data.csv) trên Postman Web Runner và Newman `-d`.
   ![Postman Runner CSV](screenshots/postman_runner_csv.png)
7. **Postman Mock Server:** Triển khai `EShop HW06 Mock Server` tại `https://5111d818-99df-4eb4-887a-53bf9c331898.mock.pstmn.io`.
   ![Postman Mock Server](screenshots/postman_mock_server.png)
8. **Newman CLI & `newman-reporter-htmlextra`:** Chạy tự động trên local và trong GitHub Actions, xuất báo cáo HTML trực quan.

---

## 5. Tổng Hợp Lỗi Phát Hiện (Bug Report)

Quá trình kiểm thử phát hiện **6 lỗi nghiêm trọng** trên EShop SUT (chi tiết bước tái hiện, nguyên nhân mã nguồn và phân tích lý do AI bỏ sót xem tại [HW06_Bug_Report.md](HW06_Bug_Report.md)):

| Bug ID | Endpoint | Mức độ | Tóm tắt lỗi | GitHub Issue |
| --- | --- | --- | --- | --- |
| **BUG-01** | `POST /api/login` | High (`SEC-01`) | Lộ `password` plaintext và `reset_token` trong phản hồi `200 OK` | [Issue #1](https://github.com/thuytranj/HW06-API-Testing/issues/1) |
| **BUG-02** | `POST /api/login` | High (`FR-02`) | Khóa tài khoản sau **2** lần sai trong **180 giây** (đặc tả: 3 lần / 30 giây) | [Issue #2](https://github.com/thuytranj/HW06-API-Testing/issues/2) |
| **BUG-03** | `POST /api/apply-coupon` | Critical (`FR-09`, `SEC-02`) | Thiếu `authenticateToken`, tin tưởng `req.body.user_id` (IDOR & bypass giới hạn) | [Issue #3](https://github.com/thuytranj/HW06-API-Testing/issues/3) |
| **BUG-04** | `POST /api/apply-coupon` | Critical (`FR-09`) | Sai công thức phần trăm `total * (1 - discount_value)`, sai biên `>`, thiếu sàn `>= 0` | [Issue #4](https://github.com/thuytranj/HW06-API-Testing/issues/4) |
| **BUG-05** | `PUT /api/admin/orders/:id/status`, `GET /api/admin/users` | Critical (`FR-12`, `SEC-03`) | Thiếu kiểm tra `req.user.role === 'admin'` (leo thang đặc quyền dọc) | [Issue #5](https://github.com/thuytranj/HW06-API-Testing/issues/5) |
| **BUG-06** | `PUT /api/admin/orders/:id/status` | High (`FR-10`) | State machine cho phép chuyển từ `canceled` sang `delivered` | [Issue #6](https://github.com/thuytranj/HW06-API-Testing/issues/6) |

![GitHub Issues](screenshots/github_issues.png)

---

## 6. Tích Hợp CI/CD (GitHub Actions & Newman)

Workflow [.github/workflows/api-tests.yml](../.github/workflows/api-tests.yml) tự động khởi động EShop backend trên GitHub Actions runner (`ubuntu-latest`), chạy Newman và tải lên artifact `newman-report.html`. Chi tiết xem tại [HW06_CICD_Report.md](HW06_CICD_Report.md):

- **Failing Run (phát hiện bug SUT):** Commit [`d7e0f23`](https://github.com/thuytranj/HW06-API-Testing/commit/d7e0f235ebb379230cf560e3ae71117b1033fcf8) — [Run #46905097200](https://github.com/thuytranj/HW06-API-Testing/actions/runs/46905097200) (`failure`, 80 assertions failed).
- **All-Passing Run (contract subset):** Commit [`404a0d8`](https://github.com/thuytranj/HW06-API-Testing/commit/404a0d81e63eaa2782bb8bb8eec3224a38adec89) — [Run #46905645005](https://github.com/thuytranj/HW06-API-Testing/actions/runs/46905645005) (`success`, 100% Pass).

---

## 7. Thiết Kế Agent Skill & AI Test Generator (Bloom-AI G9.5)

- **Reusable Agent Skills đã xây dựng:**
  - [eshop-api-test-gen](../.agents/skills/eshop-api-test-gen/SKILL.md): Tự động hóa quy trình sinh 4-pass (`>= 35` test case/API) theo chuẩn Domain Partitions, State Transitions, `SEC-01`–`SEC-07`, Schema Validation và xuất Postman v2.1.
  - [hw06-ai-audit](../.agents/skills/hw06-ai-audit/SKILL.md): Chuẩn hóa việc ghi log AI Audit Report theo định dạng bắt buộc của HW06.
- **Pseudocode thiết kế:** [test_generator_pseudocode.md](test_generator_pseudocode.md).
- **Self-drawn Diagram (Sơ đồ tự vẽ):** `[Chưa đính kèm — Sinh viên bổ sung file ảnh sơ đồ tự vẽ tại 23120367/test_generator_diagram.png theo quy định Anti-AI-Cheat]`.

---

## 8. Phụ Lục & Tài Liệu Đính Kèm

- **AI Audit Report (Mandatory Appendix):** [HW06_AI_Audit_Report.md](HW06_AI_Audit_Report.md)
- **AI Critique (200–300 words, Mandatory):** `[Sinh viên tự viết đoạn phê bình 200–300 từ theo Mục 10 của đề bài]`
- **Bug Report:** [HW06_Bug_Report.md](HW06_Bug_Report.md)
- **CI/CD Report:** [HW06_CICD_Report.md](HW06_CICD_Report.md)
- **Test Cases & Summary (Excel):** [HW06_Test_Cases_and_Summary.xlsx](test-cases/HW06_Test_Cases_and_Summary.xlsx)
- **Git Commit Log:** `[Xuất bằng lệnh git log --stat > 23120367/git_commit_log.txt]`
