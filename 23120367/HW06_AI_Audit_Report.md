I use AI tools for the following tasks:

| Task | AI tool |
| --- | --- |
| API 1 (`POST /api/login`) Pass 1 — Domain Partitions test generation | Antigravity (Gemini) |
| API 1 (`POST /api/login`) Pass 2 — State Transitions test generation | Antigravity (Gemini) |
| API 1 (`POST /api/login`) Pass 3 — Security Testing & SEC-01–SEC-07 mapping | Antigravity (Gemini) |
| API 1 (`POST /api/login`) Pass 4 — Schema Validation & Postman v2.1 Export | Antigravity (Gemini) |
| API 2 (`POST /api/apply-coupon`) Pass 1 — Domain Partitions test generation | Antigravity (Gemini) |
| API 2 (`POST /api/apply-coupon`) Pass 2 — State Transitions test generation | Antigravity (Gemini) |
| API 2 (`POST /api/apply-coupon`) Pass 3 — Security Testing & SEC-01–SEC-07 mapping | Antigravity (Gemini) |
| API 2 (`POST /api/apply-coupon`) Pass 4 — Schema Validation & Postman v2.1 Export | Antigravity (Gemini) |
| API 3 (`PUT /api/admin/orders/:id/status`) Pass 1 — Domain Partitions test generation | Antigravity (Gemini) |
| API 3 (`PUT /api/admin/orders/:id/status`) Pass 2 — State Transitions test generation | Antigravity (Gemini) |
| API 3 (`PUT /api/admin/orders/:id/status`) Pass 3 — Security Testing & SEC-01–SEC-07 mapping | Antigravity (Gemini) |
| API 3 (`PUT /api/admin/orders/:id/status`) Pass 4 — Schema Validation & Postman v2.1 Export | Antigravity (Gemini) |
| Master Postman Collection Merge, Environment/CSV & Excel Summary Generation | Antigravity (Gemini) |
| Newman CLI Execution, Postman Workspace Sync, Mock Server & Screenshot Capture | Antigravity (Gemini) |
| OpenAPI 3.0.3 Generation & Human-Style Spec/SUT Audit | Antigravity (Gemini 4 Hydrogen) |


*Time zone for all timestamps: `UTC+07:00`.*

---

### Interaction #1 — API 1 (`POST /api/login`) Pass 1 — Domain Partitions test generation

- **AI Tool:** Antigravity (Gemini)
- **Date & Time:** 2026-12-01 22:32:59
- **Prompt:**

```text
Use the `eshop-api-test-gen` skill to start Pass 1 (Domain Partitions) ONLY for API 1: `POST /api/login` (FR-02). Read `api_specification.md` and `README.md` in the repository root first, generate 12–15 test cases with `FR-02-P1-xx` IDs, show the checkpoint table, and stop for my review.
```

- **AI Output:**

Generated the Pass 1 checkpoint table for `POST /api/login` (FR-02) with **15 test cases** (`FR-02-P1-01` to `FR-02-P1-15`) covering valid customer/admin credentials and invalid `email`/`password` partitions (missing, `null`, empty, whitespace, invalid format, wrong types, unregistered email, wrong password, empty body `{}`), documented 4 `TBD — human review` contract gaps (4xx status codes, error JSON schema, `user` subfields, field length limits), and stopped for user review.

---

### Interaction #2 — API 1 (`POST /api/login`) Pass 2 — State Transitions test generation

- **AI Tool:** Antigravity (Gemini)
- **Date & Time:** 2026-12-01 22:38:16
- **Prompt:**

```text
Continue with `eshop-api-test-gen` Pass 2 (State Transitions) ONLY for `POST /api/login` (FR-02). Cover the 3-failure lockout threshold, lockout window, counter reset on successful login, and locked-account rejection with 8–10 cases (`FR-02-P2-xx`), then stop at the checkpoint.
```

- **AI Output:**

Generated the Pass 2 checkpoint table for `POST /api/login` (FR-02) with **9 state-transition test cases** (`FR-02-P2-01` to `FR-02-P2-09`) using independent per-case fixtures, covering 0→1→2→3 failure lockout threshold, locked-account rejection for valid and 4th invalid attempts within the 30-second window, counter reset on successful login, 30s lockout expiry, post-expiry 1st failure, and unknown-email state isolation, plus 3 `TBD — human review` points, and stopped at the checkpoint.

---

### Interaction #3 — API 1 (`POST /api/login`) Pass 3 — Security Testing & SEC-01–SEC-07 mapping

- **AI Tool:** Antigravity (Gemini)
- **Date & Time:** 2026-12-01 22:40:02
- **Prompt:**

```text
Continue with `eshop-api-test-gen` Pass 3 (Security Testing) ONLY for `POST /api/login` (FR-02). Map SEC-01 through SEC-07 using the applicability ledger, generate 10–12 cases (`FR-02-P3-xx`), separate HTTP contract checks from review-only items (`N/A` status), and stop at the checkpoint.
```

- **AI Output:**

Generated the Pass 3 checkpoint for `POST /api/login` (FR-02) including the `SEC-01`–`SEC-07` applicability ledger and **11 distinct applicable test cases** (`FR-02-P3-01` to `FR-02-P3-11`), separated into **7 HTTP contract checks** (data minimization, anti-enumeration parity, JWT issuance/fail-closed behavior, customer/admin role claim policy, locked-account error hygiene) and **4 review-only items** (`N/A` HTTP status for `SEC-01` password hashing, `SEC-05` parameterized queries, `SEC-02` JWT signing/expiry, and `SEC-04` output escaping boundary), and stopped at the checkpoint.

---

### Interaction #4 — API 1 (`POST /api/login`) Pass 4 — Schema Validation & Postman v2.1 Export

- **AI Tool:** Antigravity (Gemini)
- **Date & Time:** 2026-12-01 22:45:27
- **Prompt:**

```text
Complete `eshop-api-test-gen` Pass 4 (Schema Validation & Export) for `POST /api/login` (FR-02).

1. Generate 5–6 schema validation test cases (`FR-02-P4-01` to `FR-02-P4-06`).
2. Combine all 4 passes (>= 35 cases total) into `test-cases/api1_login_ai_raw.md`. **Write all descriptive text in the Markdown file in Vietnamese** (including section headings, `Technique`, `Test_Scenario`, `Expected_Response_Assertion`, and summary/unresolved contract notes), while keeping the exact table header names (`TC_ID`, `Technique`, `Target_Field_or_Rule`, `Test_Scenario`, `Request_Details`, `Expected_HTTP_Status`, `Expected_Response_Assertion`), `TC_ID` codes, JSON field names, and HTTP status codes intact.
3. Export the initial runnable Postman v2.1 JSON collection to `postman/api1_login.postman_collection.json` with the collection-level `X-Student-Id: 23120367` pre-request script and `pm.test` assertions.
```

- **AI Output:**

Generated 6 Pass 4 schema validation cases (`FR-02-P4-01` to `FR-02-P4-06`) and delivered:
- `test-cases/api1_login_ai_raw.md`: Full Vietnamese specification of all **41 AI-generated cases** across Passes 1–4, `SEC-01`–`SEC-07` mapping, `TBD — human review` list, and human review checklist.
- `postman/api1_login.postman_collection.json`: Initial runnable Postman v2.1 JSON collection containing the 7 resolved cases (`FR-02-P1-01`, `FR-02-P1-02`, `FR-02-P3-01`, `FR-02-P3-03`, `FR-02-P3-06`, `FR-02-P4-01`, `FR-02-P4-02`) with `pm.test` assertions and collection-level `X-Student-Id: 23120367` pre-request script.

---

### Interaction #5 — API 2 (`POST /api/apply-coupon`) Pass 1 — Domain Partitions test generation

- **AI Tool:** Antigravity (Gemini)
- **Date & Time:** 2026-12-02 01:42:45
- **Prompt:**

```text
Use the `eshop-api-test-gen` skill to start Pass 1 (Domain Partitions) ONLY for API 2: `POST /api/apply-coupon` (FR-09). Read `api_specification.md` and `README.md` first, write all descriptive text in Vietnamese, generate 12–15 test cases (`FR-09-P1-01` to `FR-09-P1-15`) covering `code`, `total_amount`, and `user_id` (valid values, boundary `min_order_amount`, `total_amount <= 0`, missing/null/empty/wrong types), show the checkpoint table, and stop.
```

- **AI Output:**

Generated the Pass 1 checkpoint table in Vietnamese for `POST /api/apply-coupon` (FR-09) with **15 test cases** (`FR-09-P1-01` to `FR-09-P1-15`) covering valid `percent`/`fixed` coupons (`SAVE10`, `BIGBUY`), `min_order_amount` boundary values (`299999`, `300000`, `300001`), `total_amount <= 0` (`0`, `-100000`), and missing/null/empty/wrong-type/non-existent partitions for `code`, `total_amount`, and `user_id`, documented 4 `TBD — human review` contract gaps, and stopped for user review.

---

### Interaction #6 — API 2 (`POST /api/apply-coupon`) Pass 2 — State Transitions test generation

- **AI Tool:** Antigravity (Gemini)
- **Date & Time:** 2026-12-02 01:44:57
- **Prompt:**

```text
Continue with `eshop-api-test-gen` Pass 2 (State Transitions) ONLY for `POST /api/apply-coupon` (FR-09) in Vietnamese. Generate 8–10 cases (`FR-09-P2-01` to `FR-09-P2-10`) covering active coupon -> used below limit -> reaching `max_uses_per_user` limit, expired coupon (`expired_at`), deleted/non-existent coupon, and precondition failures (`total_amount < min_order_amount`), then stop at the checkpoint.
```

- **AI Output:**

Generated the Pass 2 checkpoint table in Vietnamese for `POST /api/apply-coupon` (FR-09) with **10 state-transition test cases** (`FR-09-P2-01` to `FR-09-P2-10`) using independent per-case fixtures, covering active coupon (`used_count = 0`), below-limit (`1 < 2`), reaching `max_uses_per_user` (`2/2` and `1/1`), per-user usage isolation, expired coupon (`EXPIRED`), inactive coupon (`is_active = 0`), deleted coupon (`DELETE /api/admin/coupons/:id`), and failed preconditions (`total_amount < min_order_amount` and unauthenticated request) leaving state unchanged, plus 2 `TBD — human review` points, and stopped at the checkpoint.

---

### Interaction #7 — API 2 (`POST /api/apply-coupon`) Pass 3 — Security Testing & SEC-01–SEC-07 mapping

- **AI Tool:** Antigravity (Gemini)
- **Date & Time:** 2026-12-02 01:45:36
- **Prompt:**

```text
Continue with `eshop-api-test-gen` Pass 3 (Security Testing) ONLY for `POST /api/apply-coupon` (FR-09) in Vietnamese. Map SEC-01 through SEC-07 using the applicability ledger, generate 10–12 cases (`FR-09-P3-01` to `FR-09-P3-12`) covering missing/invalid JWT token, IDOR (`user_id` mismatch between JWT and request body), parameterization review (`N/A`), and error hygiene, then stop at the checkpoint.
```

- **AI Output:**

Generated the Pass 3 checkpoint in Vietnamese for `POST /api/apply-coupon` (FR-09) including the `SEC-01`–`SEC-07` applicability ledger and **12 distinct test cases** (`FR-09-P3-01` to `FR-09-P3-12`), separated into **9 HTTP contract checks** (empty Bearer, malformed JWT, expired JWT, wrong auth scheme, `user_id` mismatch IDOR, customer role policy, data minimization, error hygiene, server-side calculation integrity) and **3 review-only items** (`N/A` HTTP status for `SEC-02` ownership check, `SEC-05` parameterized queries, and `SEC-04` output escaping), plus 3 `TBD — human review` points, and stopped at the checkpoint.

---

### Interaction #8 — API 2 (`POST /api/apply-coupon`) Pass 4 — Schema Validation & Postman v2.1 Export

- **AI Tool:** Antigravity (Gemini)
- **Date & Time:** 2026-12-02 01:46:43
- **Prompt:**

```text
Complete `eshop-api-test-gen` Pass 4 (Schema Validation & Export) for `POST /api/apply-coupon` (FR-09) in Vietnamese. Generate 5–6 schema cases (`FR-09-P4-01` to `FR-09-P4-06`) checking `discount_amount`, `final_amount`, and non-negative total guarantees, combine all 4 passes (>= 35 cases) into `test-cases/api2_coupon_ai_raw.md`, and export the runnable Postman v2.1 JSON collection to `postman/api2_coupon.postman_collection.json`.
```

- **AI Output:**

Generated 6 Pass 4 schema validation cases (`FR-09-P4-01` to `FR-09-P4-06`) in Vietnamese and delivered:
- `test-cases/api2_coupon_ai_raw.md`: Full Vietnamese specification of all **43 AI-generated cases** across Passes 1–4, `SEC-01`–`SEC-07` applicability ledger, `TBD — human review` summary, and human review checklist.
- `postman/api2_coupon.postman_collection.json`: Initial runnable Postman v2.1 JSON collection containing the 15 resolved cases plus `Setup - Login Customer`, with `pm.test` assertions and collection-level `X-Student-Id` pre-request script.

---

### Interaction #9 — API 3 (`PUT /api/admin/orders/:id/status`) Pass 1 — Domain Partitions test generation

- **AI Tool:** Antigravity (Gemini)
- **Date & Time:** 2026-12-02 13:09:19
- **Prompt:**

```text
Use the `eshop-api-test-gen` skill to start Pass 1 (Domain Partitions) ONLY for API 3: `PUT /api/admin/orders/:id/status` (FR-18). Read `api_specification.md` and `README.md` first, write all descriptive text in Vietnamese, generate 12–15 test cases (`FR-18-P1-01` to `FR-18-P1-15`) covering path parameter `:id` and JSON body field `status` (valid enum values `pending`, `confirmed`, `shipping`, `delivered`, `canceled`; invalid status strings/case sensitivity; missing/null/empty/wrong types for `status`; non-existent, zero, negative, and non-numeric `:id`), show the checkpoint table, and stop.
```

- **AI Output:**

Generated the Pass 1 checkpoint table in Vietnamese for `PUT /api/admin/orders/:id/status` (FR-18) with **15 test cases** (`FR-18-P1-01` to `FR-18-P1-15`) covering valid enum values (`confirmed`, `shipping`, `delivered`, `canceled`, and `pending` self-transition ambiguity), invalid/case-sensitive/missing/null/empty/wrong-type `status` partitions, and non-existent (`999999`), zero (`0`), negative (`-1`), and non-numeric (`abc`) `:id` partitions, documented 4 `TBD — human review` contract gaps, and stopped for user review.

---

### Interaction #10 — API 3 (`PUT /api/admin/orders/:id/status`) Pass 2 — State Transitions test generation

- **AI Tool:** Antigravity (Gemini)
- **Date & Time:** 2026-12-02 13:13:13
- **Prompt:**

```text
Continue with `eshop-api-test-gen` Pass 2 (State Transitions) ONLY for `PUT /api/admin/orders/:id/status` (FR-18) in Vietnamese. Generate 8–10 cases (`FR-18-P2-01` to `FR-18-P2-10`) covering the full valid lifecycle (`pending -> confirmed -> shipping -> delivered`), valid cancellation paths (`pending -> canceled`, `confirmed -> canceled`), invalid state jumps (`pending -> delivered`, `pending -> shipping`), backward transitions (`shipping -> confirmed`), and terminal-state immutability (modifying `delivered` or `canceled` orders), then stop at the checkpoint.
```

- **AI Output:**

Generated the Pass 2 checkpoint table in Vietnamese for `PUT /api/admin/orders/:id/status` (FR-18) with **10 state-transition test cases** (`FR-18-P2-01` to `FR-18-P2-10`) using independent per-case fixtures, covering the 3-step valid lifecycle (`pending → confirmed → shipping → delivered`), valid cancellations (`pending → canceled`, `confirmed → canceled`), invalid jumps (`pending → delivered`, `pending → shipping`, `confirmed → delivered`), backward transitions (`shipping → confirmed`, `confirmed → pending`), and terminal-state immutability (`delivered` and `canceled`), documented 2 `TBD — human review` points, and stopped at the checkpoint.

---

### Interaction #11 — API 3 (`PUT /api/admin/orders/:id/status`) Pass 3 — Security Testing & SEC-01–SEC-07 mapping

- **AI Tool:** Antigravity (Gemini)
- **Date & Time:** 2026-12-02 13:30:00
- **Prompt:**

```text
Continue with `eshop-api-test-gen` Pass 3 (Security Testing) ONLY for `PUT /api/admin/orders/:id/status` (FR-18) in Vietnamese. Map SEC-01 through SEC-07 using the applicability ledger, generate 10–12 cases (`FR-18-P3-01` to `FR-18-P3-12`) covering missing/malformed/expired Bearer token (SEC-02), horizontal/vertical privilege escalation where a `customer` token attempts to update order status (SEC-03 / FR-12), parameterization review (`N/A` for SEC-05), output escaping review (`N/A` for SEC-04), and error/data hygiene, then stop at the checkpoint.
```

- **AI Output:**

Generated the Pass 3 checkpoint in Vietnamese for `PUT /api/admin/orders/:id/status` (FR-18) including the `SEC-01`–`SEC-07` applicability ledger and **12 distinct test cases** (`FR-18-P3-01` to `FR-18-P3-12`), separated into **10 HTTP contract checks** (missing/empty/wrong-scheme/malformed/expired Bearer token, `customer` role vertical escalation including order owner, non-admin role claim, error hygiene, data minimization) and **2 review-only items** (`N/A` HTTP status for `SEC-05` parameterized queries and `SEC-04` output escaping), plus 2 `TBD — human review` points, and stopped at the checkpoint.

---

### Interaction #12 — API 3 (`PUT /api/admin/orders/:id/status`) Pass 4 — Schema Validation & Postman v2.1 Export

- **AI Tool:** Antigravity (Gemini)
- **Date & Time:** 2026-12-02 13:39:59
- **Prompt:**

```text
Complete `eshop-api-test-gen` Pass 4 (Schema Validation & Export) for `PUT /api/admin/orders/:id/status` (FR-18) in Vietnamese. Generate 5–6 schema cases (`FR-18-P4-01` to `FR-18-P4-06`) verifying the 200 response structure, updated `status` reflection, absence of sensitive fields, and 4xx error JSON schema; combine all 4 passes (>= 35 cases) into `test-cases/api3_order_status_ai_raw.md`; and export the initial runnable Postman v2.1 JSON collection to `postman/api3_order_status.postman_collection.json` with `studentId` = `"23120367"`.
```

- **AI Output:**

Generated 6 Pass 4 schema validation cases (`FR-18-P4-01` to `FR-18-P4-06`) in Vietnamese and delivered:
- `test-cases/api3_order_status_ai_raw.md`: Full Vietnamese specification of all **43 AI-generated cases** across Passes 1–4, `SEC-01`–`SEC-07` applicability ledger, `TBD — human review` summary (17 unresolved cases), and human review checklist.
- `postman/api3_order_status.postman_collection.json`: Initial runnable Postman v2.1 JSON collection (5 folders, 28 requests covering 2 setup auth requests and 24 resolved runnable cases) with `pm.test` assertions and collection-level `X-Student-Id: 23120367` pre-request script.

---


### Interaction #13 — Master Postman Collection Merge, Environment/CSV & Excel Summary Generation

- **AI Tool:** Antigravity (Gemini)
- **Date & Time:** 2026-12-02 15:15:00
- **Prompt:**

````text
Merge the three audited Postman v2.1 collections (`postman/api1_login.postman_collection.json`, `postman/api2_coupon.postman_collection.json`, and `postman/api3_order_status.postman_collection.json`) into a single master Postman v2.1 collection at `postman/eshop_hw06.postman_collection.json` (with `studentId` = `"23120367"` and `console.log("X-Student-Id:", ...)` at the collection level).

Apply these fixes during the merge:
1. Convert `FR-02-P1-14` from an async `pm.sendRequest` into a sequential 2-step folder (`[Setup] Register` -> `[Step 1] Login`).
2. Add admin setup requests (`POST /api/admin/coupons`, `DELETE /api/admin/coupons/:id`, `POST /api/coupon-usage`) in API 2's Setup folder to dynamically seed `VIP100`, `EXPIRED`, `FIXED_OVER`, `TEMP_DEL`, and prior usage fixtures so no test fails due to missing database fixtures.
3. Also generate:
   - `postman/eshop_local.postman_environment.json` (`baseUrl` = `http://localhost:3000`, `studentId` = `23120367`).
   - `postman/login_data.csv` (10 rows of valid/invalid/edge-case login inputs) for Postman Collection Runner data-driven testing.
   - `test-cases/HW06_Test_Cases_and_Summary.xlsx` containing 4 sheets (`Summary`, `API1_Login`, `API2_ApplyCoupon`, `API3_OrderStatus`) with all AI cases, audit labels (`VALID`/`INVALID`/`INCOMPLETE`), audit reasons, and student extensions.
````

- **AI Output:**

Merged the three audited Postman v2.1 collections and generated all requested HW06 artifacts:
- `postman/eshop_hw06.postman_collection.json`: Master Postman v2.1 collection combining API 1 (`POST /api/login`), API 2 (`POST /api/apply-coupon`), and API 3 (`PUT /api/admin/orders/:id/status`) with `studentId` = `"23120367"`, collection-level `X-Student-Id` pre-request script (`console.log("X-Student-Id:", ...)`), sequential 2-step `FR-02-P1-14` folder (`[Setup] Register` -> `[Step 1] Login`), and 17-step API 2 `Setup` folder dynamically seeding `VIP100`, `EXPIRED`, `FIXED_OVER`, `TEMP_DEL` (created & deleted), and prior `coupon_usage` fixtures for `FR-09-P2-03` and `FR-09-P2-04`.
- `postman/eshop_local.postman_environment.json`: Local Postman environment with `baseUrl` = `http://localhost:3000` and `studentId` = `23120367`.
- `postman/login_data.csv`: Header + 10 rows of valid, invalid, and edge-case login inputs for Postman Collection Runner data-driven testing.
- `test-cases/HW06_Test_Cases_and_Summary.xlsx`: 4-sheet workbook (`Summary`, `API1_Login`, `API2_ApplyCoupon`, `API3_OrderStatus`) containing all 127 AI-audited cases (`48 VALID`, `73 INCOMPLETE`, `6 INVALID`), audit reasoning, corrected expected results, and 18 student extensions (145 total cases).

---



### Interaction #13 — Master Postman Collection Merge, Environment/CSV & Excel Summary Generation

- **AI Tool:** Antigravity (Gemini)
- **Date & Time:** 2026-12-02 15:15:00
- **Prompt:**

````text
Merge the three audited Postman v2.1 collections (`postman/api1_login.postman_collection.json`, `postman/api2_coupon.postman_collection.json`, and `postman/api3_order_status.postman_collection.json`) into a single master Postman v2.1 collection at `postman/eshop_hw06.postman_collection.json` (with `studentId` = `"23120367"` and `console.log("X-Student-Id:", ...)` at the collection level).

Apply these fixes during the merge:
1. Convert `FR-02-P1-14` from an async `pm.sendRequest` into a sequential 2-step folder (`[Setup] Register` -> `[Step 1] Login`).
2. Add admin setup requests (`POST /api/admin/coupons`, `DELETE /api/admin/coupons/:id`, `POST /api/coupon-usage`) in API 2's Setup folder to dynamically seed `VIP100`, `EXPIRED`, `FIXED_OVER`, `TEMP_DEL`, and prior usage fixtures so no test fails due to missing database fixtures.
3. Also generate:
   - `postman/eshop_local.postman_environment.json` (`baseUrl` = `http://localhost:3000`, `studentId` = `23120367`).
   - `postman/login_data.csv` (10 rows of valid/invalid/edge-case login inputs) for Postman Collection Runner data-driven testing.
   - `test-cases/HW06_Test_Cases_and_Summary.xlsx` containing 4 sheets (`Summary`, `API1_Login`, `API2_ApplyCoupon`, `API3_OrderStatus`) with all AI cases, audit labels (`VALID`/`INVALID`/`INCOMPLETE`), audit reasons, and student extensions.
````

- **AI Output:**

Merged the three audited Postman v2.1 collections and generated all requested HW06 artifacts:
- `postman/eshop_hw06.postman_collection.json`: Master Postman v2.1 collection combining API 1 (`POST /api/login`), API 2 (`POST /api/apply-coupon`), and API 3 (`PUT /api/admin/orders/:id/status`) with `studentId` = `"23120367"`, collection-level `X-Student-Id` pre-request script (`console.log("X-Student-Id:", ...)`), sequential 2-step `FR-02-P1-14` folder (`[Setup] Register` -> `[Step 1] Login`), and 17-step API 2 `Setup` folder dynamically seeding `VIP100`, `EXPIRED`, `FIXED_OVER`, `TEMP_DEL` (created & deleted), and prior `coupon_usage` fixtures for `FR-09-P2-03` and `FR-09-P2-04`.
- `postman/eshop_local.postman_environment.json`: Local Postman environment with `baseUrl` = `http://localhost:3000` and `studentId` = `23120367`.
- `postman/login_data.csv`: Header + 10 rows of valid, invalid, and edge-case login inputs for Postman Collection Runner data-driven testing.
- `test-cases/HW06_Test_Cases_and_Summary.xlsx`: 4-sheet workbook (`Summary`, `API1_Login`, `API2_ApplyCoupon`, `API3_OrderStatus`) containing all 127 AI-audited cases (`48 VALID`, `73 INCOMPLETE`, `6 INVALID`), audit reasoning, corrected expected results, and 18 student extensions (145 total cases).

---


### Interaction #14 — Newman CLI Execution, Postman Workspace Sync, Mock Server & Screenshot Capture

- **AI Tool:** Antigravity (Gemini)
- **Date & Time:** 2026-12-02 20:09:55
- **Prompt:**

````text
Execute the full test run, Postman MCP sync, and evidence screenshot capture for HW06 (Student ID: `23120367`) using Newman CLI, Postman MCP, and `chrome-devtools-mcp`:

### 1. Reset SQLite DB & Start EShop Backend
- Remove/reset the existing SQLite database file in `backend/` so fixtures start clean, then start the EShop backend server in the background on `http://localhost:3000` and wait until `/api/products` is ready.

### 2. Run Newman CLI & Export HTML Reports
- Run the master suite:
  `npx newman run postman/eshop_hw06.postman_collection.json -e postman/eshop_local.postman_environment.json -r cli,htmlextra --reporter-htmlextra-export reports/newman-report.html`
- Save the CLI output to `reports/newman_cli_output.txt` and summarize all passed vs. failed test cases (listing every failed case exposing real SUT bugs).
- Run the data-driven login folder with `-d postman/login_data.csv` and export `reports/newman-datadriven-report.html`.

### 3. Sync Collection & Create Mock Server via Postman MCP
- Use Postman MCP tools to import/sync `postman/eshop_hw06.postman_collection.json` and `postman/eshop_local.postman_environment.json` into my Postman Workspace, and create a Mock Server for the collection.

### 4. Capture All Required Screenshots via `chrome-devtools-mcp` (`docs/screenshots/`)
Create `docs/screenshots/` and use `chrome-devtools-mcp` on my active Chrome session to navigate, interact, and capture clean screenshots:
1. `docs/screenshots/newman_report_summary.png`: Open `file://$(pwd)/reports/newman-report.html` in Chrome and capture the summary dashboard (showing total requests, assertions, pass/fail counts, and `localhost:3000`).
2. `docs/screenshots/newman_report_failures.png`: Navigate to the "Failed Tests" tab/section of `reports/newman-report.html` and capture the detailed failure assertions.
3. `docs/screenshots/postman_console_student_id.png`: Open Postman Web (`https://go.postman.co`), select the synced `EShop HW06 - Master API Test Collection` and environment `EShop Local (23120367)`, send a request (using localhost if Desktop Agent is active, or the Mock Server URL), open the bottom **Console** pane, expand the request headers, and capture a clear screenshot showing `X-Student-Id: 23120367`.
4. `docs/screenshots/postman_runner_csv.png`: Open **Collection Runner** in Postman Web for the `API 1 - POST /api/login (FR-02)` folder, select `postman/login_data.csv` as the data file, run it, and capture the execution summary.
5. `docs/screenshots/postman_mock_server.png`: Open the created **Mock Server** view in Postman Web showing its active mock URL and endpoints.
````

- **AI Output:**

Reset `backend/database.sqlite`, started the EShop backend on `http://localhost:3000`, executed both Newman CLI suites, synced the collection/environment to Postman Web, deployed `EShop HW06 Mock Server` (`https://5111d818-99df-4eb4-887a-53bf9c331898.mock.pstmn.io`), and captured all 5 evidence screenshots:
- `reports/newman-report.html` & `reports/newman_cli_output.txt`: Master suite run (220 requests, 361 assertions: 281 passed, 80 failed exposing real SUT defects).
- `reports/newman-datadriven-report.html` & `reports/newman_datadriven_cli_output.txt`: 10-iteration CSV data-driven run (670 requests, 1,320 assertions: 1,170 passed, 150 failed).
- `docs/screenshots/newman_report_summary.png`, `docs/screenshots/newman_report_failures.png`, `docs/screenshots/postman_console_student_id.png`, `docs/screenshots/postman_runner_csv.png`, and `docs/screenshots/postman_mock_server.png`.

---

### Interaction #15 — OpenAPI 3.0.3 Generation & Human-Style Spec/SUT Audit

- **AI Tool:** Antigravity (Gemini 4 Hydrogen)
- **Date & Time:** 2026-12-05 18:29:54
- **Prompt:**

```text
Convert the specification for our 3 tested EShop endpoints (`POST /api/login`, `POST /api/apply-coupon`, and `PUT /api/admin/orders/:id/status`) from `api_specification.md` and `README.md` into a valid OpenAPI 3.0.3 YAML file at `docs/eshop_openapi.yaml`.

Because this OpenAPI file is AI-generated, immediately perform a human-style audit against `api_specification.md`, `README.md`, and `backend/server.js`:
1. Create `docs/openapi_audit.md` in Vietnamese with an Audit Table classifying every path, request schema, security scheme, and response status (`200`, `400`, `401`, `403`, `404`) as `SPEC-BACKED`, `AI-INFERRED (Undocumented in spec)`, or `SUT-DISCREPANCY` (noting real backend bugs like plaintext password leak and missing `role === 'admin'` check).
2. Use the `hw06-ai-audit` skill to log this OpenAPI generation and audit turn into `docs/HW06_AI_Audit_Report.md`.
```

- **AI Output:**

Delivered the following artifacts:
1. `docs/eshop_openapi.yaml` — Valid OpenAPI 3.0.3 YAML specification for `POST /api/login`, `POST /api/apply-coupon`, and `PUT /api/admin/orders/{id}/status` (validated with Ruby Psych YAML parser).
2. `docs/openapi_audit.md` — Vietnamese human-style audit report with an Audit Table classifying every path, request schema, security scheme, and response status (`200`, `400`, `401`, `403`, `404`) as `SPEC-BACKED`, `AI-INFERRED (Undocumented in spec)`, or `SUT-DISCREPANCY`, documenting SUT bugs including plaintext password leak in `POST /api/login`, missing `role === 'admin'` check in `PUT /api/admin/orders/:id/status`, missing JWT authentication in `POST /api/apply-coupon`, invalid `canceled -> delivered` state transition, wrong percentage discount formula / `>` boundary check, and wrong login attempt increment (`+2`) / lockout duration (`180s`).
3. `docs/HW06_AI_Audit_Report.md` — Logged this interaction in HW06 compliance format.

---
