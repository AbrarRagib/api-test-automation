# Bug Report Template

## Template

| Field | Value |
|---|---|
| **Bug ID** | DEF-XXX |
| **Title** | *(One line: what is wrong, where)* |
| **Environment** | QA — https://restful-booker.herokuapp.com |
| **Reported by / Date** | *(name / YYYY-MM-DD)* |
| **Severity** | Critical / High / Medium / Low |
| **Priority** | P1 / P2 / P3 |
| **Related Test Case** | TC-XXX |

**Preconditions:**

**Steps to Reproduce:**
1.
2.
3.

**Expected Result:**

**Actual Result:**

**Evidence:** *(request/response bodies, Newman report link, screenshots)*

**Notes / Impact:**

---

## Worked Example

| Field | Value |
|---|---|
| **Bug ID** | DEF-001 |
| **Title** | POST /auth returns HTTP 200 with "Bad credentials" body instead of 401 Unauthorized |
| **Environment** | QA — https://restful-booker.herokuapp.com |
| **Reported by / Date** | SQA Engineer / 2026-07-02 |
| **Severity** | Medium |
| **Priority** | P2 |
| **Related Test Case** | TC-003 |

**Preconditions:** None — endpoint is public.

**Steps to Reproduce:**
1. Send `POST /auth` with `Content-Type: application/json`.
2. Body: `{"username": "wrongUser", "password": "wrongPass"}`.
3. Observe the response status code and body.

**Expected Result:** HTTP `401 Unauthorized` (per RFC 9110 semantics for failed authentication), body may contain an error reason.

**Actual Result:** HTTP `200 OK` with body `{"reason": "Bad credentials"}`. No token issued.

**Evidence:** Newman run report `newman-reports/report.html`, request "Create Token - Invalid Credentials (Negative)".

**Notes / Impact:** Clients that branch on status codes (standard practice) will treat a failed login as success and then fail downstream with a missing token — harder to debug and a deviation from REST conventions. The automated suite asserts the *actual* behavior so regressions in either direction are caught, and the deviation is tracked here.
