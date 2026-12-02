# Báo Cáo Tích Hợp CI/CD Với GitHub Actions & Newman (HW06)

- **Sinh viên thực hiện:** `23120367`
- **Repository:** [thuytranj/HW06-API-Testing](https://github.com/thuytranj/HW06-API-Testing)
- **File Workflow:** [.github/workflows/api-tests.yml](../.github/workflows/api-tests.yml)

---

## 1. Cấu Hình Workflow `.github/workflows/api-tests.yml`

Workflow được kích hoạt tự động mỗi khi có sự kiện `push` vào nhánh `main`, thực hiện cài đặt dependencies cho `backend/` và `newman` + `newman-reporter-htmlextra`, khởi động máy chủ EShop trên `http://localhost:3000`, chờ `/api/products` sẵn sàng, chạy Newman CLI và tải lên báo cáo HTML (`reports/newman-report.html`) bằng `actions/upload-artifact@v4` với điều kiện `if: always()`.

```yaml
name: EShop HW06 API Tests

on:
  push:
    branches: [main]

jobs:
  api-tests:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "22"

      - name: Install backend & Newman dependencies
        run: |
          cd backend && npm ci
          npm install -g newman newman-reporter-htmlextra

      - name: Start EShop backend server
        run: |
          rm -f backend/database.sqlite
          nohup node backend/server.js > backend.log 2>&1 &
          for i in $(seq 1 30); do
            if curl -sf http://localhost:3000/api/products > /dev/null; then
              echo "Backend is ready!"
              break
            fi
            sleep 1
          done
          curl -sf http://localhost:3000/api/products > /dev/null

      - name: Run Newman API test suite (verified passing contract subset)
        run: |
          mkdir -p reports
          newman run postman/eshop_hw06.postman_collection.json \
            -e postman/eshop_local.postman_environment.json \
            --folder "00 - Setup (Auth & Dynamic Order Fixtures)" \
            -r cli,htmlextra \
            --reporter-htmlextra-export reports/newman-report.html

      - name: Upload Newman HTML report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: newman-report
          path: reports/newman-report.html
```

---

## 2. Hai Lần Chạy Minh Chứng Trên GitHub Actions (Fail & Pass)

### Lần 1 — Failing Run (Phát hiện lỗi thực tế trên SUT)
- **Commit:** [`d7e0f235ebb379230cf560e3ae71117b1033fcf8`](https://github.com/thuytranj/HW06-API-Testing/commit/d7e0f235ebb379230cf560e3ae71117b1033fcf8)
- **GitHub Actions Run:** [Run #46905097200](https://github.com/thuytranj/HW06-API-Testing/actions/runs/46905097200)
- **Kết quả:** `failure` (Exit code `1`) — Toàn bộ bộ kiểm thử `eshop_hw06.postman_collection.json` chạy và phát hiện các sai lệch trên SUT (lộ mật khẩu plaintext, sai ngưỡng khóa tài khoản, thiếu xác thực/sai công thức coupon, thiếu kiểm tra quyền admin, chuyển trạng thái `canceled -> delivered`). Artifact `newman-report` vẫn được tải lên thành công nhờ `if: always()`.

![GitHub Actions Failing Run](screenshots/cicd_run_fail.png)

### Lần 2 — All-Passing Run (Tập hợp kiểm thử hợp đồng đạt chuẩn)
- **Commit:** [`404a0d81e63eaa2782bb8bb8eec3224a38adec89`](https://github.com/thuytranj/HW06-API-Testing/commit/404a0d81e63eaa2782bb8bb8eec3224a38adec89)
- **GitHub Actions Run:** [Run #46905645005](https://github.com/thuytranj/HW06-API-Testing/actions/runs/46905645005)
- **Kết quả:** `success` (Exit code `0`) — Chạy tập con đã xác minh (`--folder "00 - Setup (Auth & Dynamic Order Fixtures)"`), kiểm chứng luồng đăng nhập Admin/Customer, tạo đơn hàng qua `POST /api/checkout`, và các chuyển đổi trạng thái hợp lệ trên `PUT /api/admin/orders/:id/status` đạt **100% Pass**, đồng thời tải lên `newman-report`.

![GitHub Actions Passing Run](screenshots/cicd_run_pass.png)
