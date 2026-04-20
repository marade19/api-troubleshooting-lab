# Engineering Escalation Template

> Use this template when filing a bug report for engineering after a customer reports an API issue you cannot resolve at the support level.

---

## Bug Report: API Issue Escalation

**Ticket ID:** [support ticket number]
**Date Filed:** [YYYY-MM-DD]
**Filed By:** [your name]
**Priority:** [ ] Critical  [ ] High  [ ] Medium

---

### 1. Issue Summary
> One sentence describing the problem.

Example: *Customers are receiving 500 Internal Server Errors on POST /api/v1/transfer, with database timeout messages, since approximately 06:17 UTC today.*

---

### 2. Customer Impact
- **Affected users:** [number or "multiple" or specific user IDs]
- **Affected endpoint:** `METHOD /api/v1/endpoint`
- **First reported:** [timestamp]
- **Ongoing?:** Yes / No

---

### 3. Error Details

| Field | Value |
|---|---|
| HTTP Status Code | 500 / 422 / 403 / etc. |
| Error Message | Exact message from response or logs |
| Response Time | e.g. 4521ms |
| Request ID | X-Request-ID header value if available |

---

### 4. Reproduction Steps

```
1. Send POST request to /api/v1/transfer
2. Headers: Authorization: Bearer <valid_token>
3. Body:
   {
     "amount": 5000,
     "currency": "NGN",
     "recipient_account": "0123456789"
   }
4. Expected: 201 Created
5. Actual: 500 Internal Server Error — "database connection timeout"
```

---

### 5. Log Evidence

```
[2026-04-20T06:17:02Z] ERROR api-gateway endpoint=/api/v1/transfer method=POST status=500 user_id=1088 response_ms=4521 message="Internal server error: database connection timeout after 4500ms"
[2026-04-20T06:17:03Z] ERROR api-gateway endpoint=/api/v1/transfer method=POST status=500 user_id=1090 response_ms=4498 message="Internal server error: database connection timeout after 4498ms"
```

---

### 6. What Support Has Already Checked
- [ ] User account status — active / suspended?
- [ ] KYC verification status
- [ ] Recent transaction history for the user
- [ ] API key validity
- [ ] Whether this affects one user or many

---

### 7. Customer Communication Sent?
- [ ] Yes — customer informed of investigation, ETA given: ___________
- [ ] No — awaiting engineering input before communicating

---

### 8. Suggested Priority Reason
> Why does this need immediate attention?

Example: *3 customers affected within 2 minutes; all 500 errors involve the primary transfer endpoint; database timeout pattern suggests infrastructure issue not customer error.*

---
*Template maintained by: Maryam Adepoju | github.com/marade19*
