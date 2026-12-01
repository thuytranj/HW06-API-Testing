I use AI tools for the following tasks:

| Task | AI tool |
| --- | --- |
| API 1 (`POST /api/login`) Pass 1 — Domain Partitions test generation | Antigravity (Gemini) |
| API 1 (`POST /api/login`) Pass 2 — State Transitions test generation | Antigravity (Gemini) |
| API 1 (`POST /api/login`) Pass 3 — Security Testing & SEC-01–SEC-07 mapping | Antigravity (Gemini) |
| API 1 (`POST /api/login`) Pass 4 — Schema Validation & Postman v2.1 Export | Antigravity (Gemini) |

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