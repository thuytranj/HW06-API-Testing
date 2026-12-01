---
name: eshop-api-test-gen
description: "Generate structured API test suites (>= 35 cases per endpoint) for the EShop SUT from api_specification.md across Domain Partitions, State Transitions, Security (SEC-01 to SEC-07), and Schema Validation, plus Postman v2.1 assertions."
---

# EShop API Test Generator

Use for one EShop HW06 endpoint at a time. Resolve the method, route, and FR from repository-root `api_specification.md`. Read the relevant business rules and SEC-01 through SEC-07 in `README.md` when the API spec omits them. Use the contract for expected behavior. Treat observations from the SUT as actual results and record discrepancies separately. Mark a missing or conflicting requirement `TBD — human review` and cite the source or gap. Keep cases with unresolved assertions out of the runnable collection.

## Four sequential generation turns

**Never generate all test cases with a single prompt or in a single assistant turn.** Start with Pass 1 even if the initial request names all four passes. In each turn, generate the current pass only. At the end of Passes 1–3, show that pass's table, the endpoint, the pass number, the count, and unresolved contract points. End the turn and wait for a separate user message to continue. Resume the next unfinished pass using the same endpoint and checkpoint. Complete Pass 4 before combining the outputs. A heading or tool call inside the same turn does not count as a separate pass.

### Pass 1 · Domain Partitions (12–15 cases)

Inventory every path, query, header, and JSON body field. Apply Equivalence Partitioning and Boundary Value Analysis to each applicable constraint. Cover representative valid inputs and, where meaningful, values below, at, and above documented min/max boundaries, missing required fields, null, empty, wrong types, and negative or zero values. Keep other fields valid in single-field cases. Record any gap rather than inventing a limit.

### Pass 2 · State Transitions (8–10 cases)

Record the initial state, action sequence, and expected response and final state. For FR-02, cover the three-failure lockout threshold, the 30-second window, and success resetting the counter. For FR-09, use known usage fixtures below and at the coupon limit. For FR-18, cover `pending → confirmed → shipping → delivered`, permitted cancellations, invalid jumps, and terminal-state immutability. Include failed preconditions and verify that rejected operations leave state unchanged. Use independent fixtures where one case would otherwise change another case's starting state.

### Pass 3 · Security Testing (10–12 cases)

Map SEC-01 through SEC-07 to the endpoint using an applicability ledger. Record each rule's source and verification method, or explain why it belongs to another endpoint or layer. Count distinct applicable cases only. Use ordinary defensive contract checks for missing, expired, or malformed bearer credentials where applicable, admin/customer role policy with authorized test fixtures, account lockout, and response data minimization.

Use source or policy review for password storage (SEC-01), ownership checks related to `user_id` or `order_id`, parameterization and typed query construction for SQL/NoSQL injection prevention (SEC-05), and output escaping for XSS prevention (SEC-04). Mark those rows as review-only, with `N/A` for HTTP status. SEC-06 concerns profile role updates and SEC-07 concerns password-reset OTPs. Record their applicability from the spec before proposing cases. Keep security outputs defensive and exclude exploit payloads, vulnerability reproduction steps, and automated attack sequences.

### Pass 4 · Schema Validation & Postman Scripts (5–6 cases)

Check the documented JSON shape for success and error responses, required fields, types, nullability, allowed values, and additional fields where the contract specifies them. Check that `password` and `password_hash` are absent from relevant responses. Label undocumented schema details for human review.

Export the four pass tables as Markdown and generate one Postman Collection **v2.1 JSON** for the endpoint. Set `info.schema` to `https://schema.getpostman.com/json/collection/v2.1.0/collection.json`. For each runnable case, use `pm.test` assertions for the expected status and documented response requirements. Include the case ID in request and assertion names. Use environment variables for test data, credentials, and `baseUrl`. Add a collection-level pre-request script that sets `X-Student-Id` from `studentId`, including for setup requests. Require a real student ID at runtime and keep the console evidence for the actual run.

## Test case and audit contract

Use this column order in every test case table.

| TC_ID | Technique | Target_Field_or_Rule | Test_Scenario | Request_Details | Expected_HTTP_Status | Expected_Response_Assertion |
| --- | --- | --- | --- | --- | --- | --- |

Use stable IDs such as `FR-09-P1-01` and avoid duplicate scenarios across passes. Put fixture prerequisites, ordered requests, and review-only methods in `Request_Details`. Verify the per-pass counts and at least 35 distinct cases before export. If a documented gap prevents meeting a count, report the shortfall and the missing information. Keep review-only and unresolved cases visible in Markdown and report their totals separately from runnable requests.

### Human review before execution

- [ ] Label each AI-generated case `VALID`, `INVALID`, or `INCOMPLETE`. Record the decision and reason in a separate audit log keyed by `TC_ID`.
- [ ] Cite `api_specification.md` and the relevant business rule. Compare with known SUT behavior or inspect the implementation to refine preconditions and identify discrepancies. Preserve the documented expected outcome when the implementation differs.
- [ ] Correct invalid or incomplete cases, resolve uncertainties before making those assertions executable, and keep the original AI output for the audit.
- [ ] Add at least five student-authored cases the AI missed and explain why it missed them. Keep these separate from the generated-case counts.
- [ ] Verify the collection against the audited cases and student-authored additions before running it. Log the tool, date and time, prompt, and output for each generation turn. Record actual results only after a real run.

## G9.5 pseudocode

The same block is available in [the standalone design document](../../../docs/test_generator_pseudocode.md).

```text
EShopAPITestGenerator(endpoint):
    spec = ParseSpec(api_specification.md)
    params, states, sec_rules = ResolveEndpointRules(spec, endpoint, README.md)
    partitions, states, security, schema = ExtractConstraints(params, states, sec_rules)

    suite = Generate4Quadrants(partitions, states, security, schema)
        turn 1: generate Domain Partitions (12–15), publish checkpoint, await next prompt
        turn 2: generate State Transitions (8–10), publish checkpoint, await next prompt
        turn 3: generate Security Testing (10–12), publish checkpoint, await next prompt
        turn 4: generate Schema Validation (5–6) and prepare Postman assertions

    CheckDistinctCasesAndCoverage(suite, minimum=35)
    return ExportMarkdownAndPostmanV21()
        use the current endpoint and suite
        export every design row to Markdown
        include only resolved, runnable requests in the Postman v2.1 JSON
        include the human audit checklist before execution
```
