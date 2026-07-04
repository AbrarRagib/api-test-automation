# Test Case Catalog — Restful-Booker API

Traceability: every test case below maps 1:1 to a Postman request + assertion set in the collection.

| TC ID | Title | Endpoint | Method | Preconditions | Steps (summary) | Expected Result | Type | Priority |
|---|---|---|---|---|---|---|---|---|
| TC-001 | Health check | /ping | GET | API deployed | Send GET /ping | 201; response time < 2000 ms | Smoke | P1 |
| TC-002 | Generate token with valid credentials | /auth | POST | Valid creds in env | POST username+password | 200; body contains non-empty `token` | Functional | P1 |
| TC-003 | Reject invalid credentials | /auth | POST | — | POST wrong username/password | No token; `reason: Bad credentials` (note: API returns 200 — logged as defect DEF-001, expected 401) | Negative | P1 |
| TC-004 | Create booking with valid payload | /booking | POST | — | POST complete booking JSON (randomized data) | 200; response matches JSON schema; echoed fields equal request | Functional / Contract | P1 |
| TC-005 | Retrieve created booking | /booking/{id} | GET | TC-004 passed | GET using stored bookingId | 200; JSON content-type; fields match created data | Functional | P1 |
| TC-006 | Full update with valid token | /booking/{id} | PUT | TC-002, TC-004 passed | PUT full payload with token cookie | 200; all fields reflect new values | Functional | P1 |
| TC-007 | Partial update semantics | /booking/{id} | PATCH | TC-006 passed | PATCH only `firstname` | 200; firstname changed, all other fields unchanged | Functional | P2 |
| TC-008 | Delete booking | /booking/{id} | DELETE | TC-004 passed, token present | DELETE with token cookie | 2xx (API returns 201 — logged as defect DEF-002, expected 200/204) | Functional | P1 |
| TC-009 | Verify deletion | /booking/{id} | GET | TC-008 passed | GET deleted bookingId | 404 Not Found | Functional | P1 |
| TC-010 | Get non-existent booking | /booking/999999999 | GET | — | GET with out-of-range ID | 404 Not Found | Negative / Boundary | P2 |
| TC-011 | Update without token | /booking/1 | PUT | No auth cookie | PUT valid payload, no token | 403 Forbidden | Security | P1 |
| TC-012 | Delete without token | /booking/1 | DELETE | No auth cookie | DELETE, no token | 403 Forbidden | Security | P1 |
| TC-013 | Reject malformed JSON | /booking | POST | — | POST syntactically broken JSON | 4xx/5xx, never 2xx; no resource created | Negative / Robustness | P2 |
| TC-014 | List all booking IDs | /booking | GET | At least one booking exists | GET /booking | 200; non-empty array of `{bookingid}` | Functional | P2 |
| TC-015 | Filter bookings by name | /booking?firstname=&lastname= | GET | — | GET with query params | 200; well-formed array (possibly empty) | Functional | P3 |
| TC-016 | Global response-time SLA | all | all | — | Runs after every request | Response time < 5000 ms | Non-functional | P2 |

## Defect Log (found by this suite)

| ID | Title | Severity | Status |
|---|---|---|---|
| DEF-001 | POST /auth returns 200 with "Bad credentials" body instead of 401 Unauthorized | Medium | Open (vendor design) |
| DEF-002 | DELETE /booking/{id} returns 201 Created instead of 200 OK / 204 No Content | Medium | Open (vendor design) |
