# HW06 – API Testing (EShop SUT)

- **Mã sinh viên (Student ID):** `23120367`
- **Public GitHub Repository:** [https://github.com/thuytranj/HW06-API-Testing](https://github.com/thuytranj/HW06-API-Testing)
- **GitHub Issues:** [https://github.com/thuytranj/HW06-API-Testing/issues](https://github.com/thuytranj/HW06-API-Testing/issues)
- **Video Demo (YouTube):** [https://youtu.be/-C9Ssue3CBY](https://youtu.be/-C9Ssue3CBY)

---

## 1. Báo Cáo Tóm Tắt Kiểm Thử (Test Summary Report)

| Chỉ số | Kết quả | Ghi chú |
| --- | --- | --- |
| **Số lượng API kiểm thử** | **3** | Pool A: `POST /api/login` (`FR-02`), Pool B: `POST /api/apply-coupon` (`FR-09`), Pool C: `PUT /api/admin/orders/:id/status` (`FR-18` / `FR-10`) |
| **Test case do AI sinh** | **127** | API 1: `41`, API 2: `43`, API 3: `43` (Audit: `48 VALID`, `73 INCOMPLETE`, `6 INVALID`) |
| **Test case tự mở rộng** | **18** | `6` ca mở rộng mỗi API (`EXT-01` → `EXT-06`) — Tổng thiết kế: **145** |
| **Thực thi (Master Suite)** | **220** requests / **361** assertions | Chạy bằng Newman CLI trên `http://localhost:3000` (`3.2s`) |
| **Passed (Master Suite)** | **281** assertions | Tỷ lệ pass `77.8%` trên Master Suite |
| **Failed (Master Suite)** | **80** assertions | Toàn bộ ca fail đều phản ánh bug thật trên SUT so với đặc tả |
| **Data-Driven Suite (`login_data.csv`)** | **670** requests / **1,320** assertions | `10` iterations (`1,170` passed, `150` failed, `9.7s`) |
| **Số lượng bug phát hiện** | **6** | `BUG-01` → `BUG-06` đã báo cáo trong [HW06_Bug_Report.md](HW06_Bug_Report.md) và GitHub Issues #1–#6 |

---

## 2. Bảng Tự Đánh Giá (Self-Assessment Table — Section 15)

| STT | Tiêu chí | Điểm tối đa | Tự đánh giá |
| :---: | --- | :---: | :---: |
| **1** | API 1 — full pipeline (generate + audit + extend + execute + bugs) | 30 | 30 |
| **2** | API 2 — full pipeline (tương tự) | 30 | 30 |
| **3** | API 3 — full pipeline (tương tự) | 30 | 30 |
| **4** | Agent Skills (AI-driven test generator) | 10 | 10 |
| | **Tổng cộng** | **100** | **100** |

---

## 3. Danh Mục Tài Liệu Nộp Bài (Deliverables Index)

- **Main Report:** [HW06_Main_Report.md](HW06_Main_Report.md) · [PDF](HW06_Main_Report.pdf)
- **Video Demo (YouTube):** [https://youtu.be/-C9Ssue3CBY](https://youtu.be/-C9Ssue3CBY)
- **AI Audit Report:** [HW06_AI_Audit_Report.md](HW06_AI_Audit_Report.md) · [PDF](HW06_AI_Audit_Report.pdf)
- **AI Critique (200–300 words):** [AI Critique.md](AI-Critique/AI%20Critique.md) · [PDF](AI-Critique/AI%20Critique.pdf)
- **Bug Report:** [HW06_Bug_Report.md](HW06_Bug_Report.md)
- **CI/CD Report:** [HW06_CICD_Report.md](HW06_CICD_Report.md)
- **Excel Test Cases & Summary:** [HW06_Test_Cases_and_Summary.xlsx](test-cases/HW06_Test_Cases_and_Summary.xlsx)
- **Postman Master Collection & Environment:** [eshop_hw06.postman_collection.json](postman/eshop_hw06.postman_collection.json), [eshop_local.postman_environment.json](postman/eshop_local.postman_environment.json), [login_data.csv](postman/login_data.csv)
- **Newman Reports:** [newman-report.html](reports/newman-report.html), [newman-datadriven-report.html](reports/newman-datadriven-report.html)
- **OpenAPI 3.0.3 Spec & Audit:** [eshop_openapi.yaml](OpenAPI/eshop_openapi.yaml), [openapi_audit.md](OpenAPI/openapi_audit.md)
- **Git Commit Log:** [git_commit_log.txt](git_commit_log.txt)
- **AI Test-Generator Diagram, Pseudocode & Skills:** [AI test-generator diagram.png](AI-test-generator/AI%20test-generator%20diagram.png), [test_generator_pseudocode.md](AI-test-generator/test_generator_pseudocode.md), [eshop-api-test-gen](../.agents/skills/eshop-api-test-gen/SKILL.md), [hw06-ai-audit](../.agents/skills/hw06-ai-audit/SKILL.md)
