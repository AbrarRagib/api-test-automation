# Test Plan — Restful-Booker API

| Field | Value |
|---|---|
| Document ID | TP-RB-001 |
| Version | 1.0 |
| Author | *Your Name*, SQA Engineer |
| Application Under Test | Restful-Booker REST API |
| Base URL | https://restful-booker.herokuapp.com |
| Tooling | Postman, Newman, GitHub Actions |
| Status | Approved |

---

## 1. Introduction & Objectives

This test plan defines the scope, approach, resources, and schedule for functional and non-functional API testing of the Restful-Booker hotel booking service. The objectives are to:

1. Verify every documented endpoint behaves according to its contract (correct status codes, headers, and response bodies).
2. Validate the full booking lifecycle (Create → Read → Update → Partial Update → Delete) including data integrity across operations.
3. Verify authentication and authorization controls on all mutating endpoints.
4. Exercise negative and boundary scenarios (invalid IDs, malformed payloads, missing tokens).
5. Enforce response-time SLAs and JSON schema contracts.
6. Provide a fully automated, CI-integrated regression suite runnable via Newman.

## 2. Scope

### 2.1 In Scope
- `GET /ping` — health check (smoke)
- `POST /auth` — token generation (positive + negative)
- `GET /booking` — list and query-parameter filtering
- `GET /booking/{id}` — retrieval and 404 handling
- `POST /booking` — creation with schema validation
- `PUT /booking/{id}` — full update (authorized + unauthorized)
- `PATCH /booking/{id}` — partial update semantics
- `DELETE /booking/{id}` — deletion + post-deletion verification
- Response time assertions (global SLA: < 5000 ms; smoke SLA: < 2000 ms)
- JSON schema (contract) validation on creation responses

### 2.2 Out of Scope
- Load / stress testing (would be covered by a separate JMeter/k6 plan)
- UI testing (API-only service)
- Penetration testing beyond basic broken-auth checks
- Infrastructure and database-level testing (no backend access)

## 3. Test Approach

| Layer | Technique | Where implemented |
|---|---|---|
| Smoke | Health-check gating before the suite | Folder `01 - Smoke` |
| Functional | CRUD lifecycle with request chaining (bookingId, token passed via collection variables) | Folder `03 - Bookings CRUD` |
| Contract | JSON Schema validation via `pm.response.to.have.jsonSchema()` | POST /booking tests |
| Negative | Invalid credentials, non-existent IDs, malformed JSON | Folders `02`, `04` |
| Security (basic) | Mutations without token must return 403 | Folder `04 - Negative & Security` |
| Data-driven | Randomized names/prices in pre-request scripts; CSV iteration via Newman (`data/booking-data.csv`) | Pre-request scripts + Newman `-d` flag |
| Non-functional | Response-time assertions at collection level (runs on every request) | Collection-level test script |
| Regression | Entire collection automated in CI on every push and nightly cron | `.github/workflows/api-tests.yml` |

**Test design techniques used:** equivalence partitioning (valid vs invalid credentials/IDs), boundary analysis (non-existent max-range ID), state-transition testing (booking lifecycle), and error guessing (malformed JSON).

## 4. Entry & Exit Criteria

**Entry criteria**
- API environment is reachable (`GET /ping` returns 201).
- Test credentials are provisioned in the environment file.
- Collection and environment files are version-controlled at the tested commit.

**Exit criteria**
- 100% of planned test cases executed.
- ≥ 95% pass rate; all failures triaged with bug reports filed.
- No open Critical/High severity defects on core CRUD flows.
- Newman HTML report generated and archived as a CI artifact.

## 5. Test Environment

| Item | Detail |
|---|---|
| Environment | QA (public demo instance) |
| Config file | `postman/environments/qa.postman_environment.json` |
| Auth | Cookie-based token from `POST /auth` (demo credentials `admin` / `password123`, published by the API vendor) |
| Data strategy | Each run generates its own test data (self-contained, order-independent within lifecycle) |

## 6. Test Execution

**Manual:** Import the collection + environment into Postman → run via Collection Runner (folders execute in numeric order; Auth must precede Bookings).

**Automated (local):**
```bash
newman run postman/Restful-Booker-API-Tests.postman_collection.json \
  -e postman/environments/qa.postman_environment.json \
  -r cli,htmlextra --reporter-htmlextra-export newman-reports/report.html
```

**Automated (CI):** GitHub Actions runs the suite on every push to `main`, on pull requests, and nightly at 02:00 UTC. HTML report uploaded as a build artifact.

## 7. Defect Management

Defects are logged using `docs/BUG-REPORT-TEMPLATE.md` with severity/priority classification:

| Severity | Definition | Example |
|---|---|---|
| Critical | Core flow broken, no workaround | POST /booking returns 500 for valid payload |
| High | Major function wrong | DELETE succeeds without a token |
| Medium | Contract deviation with workaround | DELETE returns 201 instead of 200/204 *(known issue, documented)* |
| Low | Cosmetic / documentation | Inconsistent error message casing |

**Known contract deviations documented by this suite:**
1. `POST /auth` with bad credentials returns **200 + "Bad credentials"** instead of **401 Unauthorized**.
2. `DELETE /booking/{id}` returns **201 Created** instead of **200/204**.
Both are asserted as-is (documenting actual behavior) and flagged as defects against REST conventions.

## 8. Risks & Mitigations

| Risk | Mitigation |
|---|---|
| Public demo API resets data periodically | Suite creates its own data every run; no reliance on pre-existing records |
| Shared environment → flaky response times | Generous global SLA (5 s); smoke SLA stricter (2 s) |
| Token expiry mid-run | Token generated at suite start; collection is short enough to complete within validity |
| Herokuapp cold starts | Smoke test warms the service before functional tests |

## 9. Deliverables

- Postman collection & environment (version-controlled)
- This test plan (`TEST-PLAN.md`)
- Test case catalog (`docs/TEST-CASES.md`)
- Bug report template + sample reports (`docs/`)
- Newman HTML execution reports (CI artifacts)
- CI pipeline definition (`.github/workflows/api-tests.yml`)

## 10. Schedule (sample sprint)

| Activity | Day |
|---|---|
| Test planning & case design | Day 1–2 |
| Collection development & scripting | Day 3–5 |
| Execution, defect logging, triage | Day 6–7 |
| CI integration & reporting | Day 8 |
| Regression sign-off | Day 9–10 |
