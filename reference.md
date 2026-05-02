# HTTP Status Codes — Support Engineer Reference

> A practical guide to HTTP status codes from a **support perspective**: what each code means, what likely caused it, and what action to take.

---

## 2xx — Success

| Code | Name | What It Means | Support Action |
|---|---|---|---|
| 200 | OK | Request succeeded | No action needed |
| 201 | Created | Resource created successfully | Confirm to customer |
| 204 | No Content | Success but no body returned | Check if customer expected a response body |

---

## 3xx — Redirects

| Code | Name | What It Means | Support Action |
|---|---|---|---|
| 301 | Moved Permanently, resource has a new permanent url| Endpoint has changed | Advise customer to update their base URL |
| 302 | Found (Redirect) | Temporary redirect | Check if client follows redirects |
| 304 | Not Modified | Cached response still valid, use cached version | Clear cache if stale data suspected |

---

## 4xx — Client Errors (Customer/Developer Issue)

These errors mean **the request itself is wrong.** Start debugging on the customer's side.

| Code | Name | Common Cause | Support Steps |
|---|---|---|---|
| 400 | Bad Request, missing or incorrect data| Malformed JSON, missing required field | Ask customer to share exact request payload; validate against API docs |
| 401 | Unauthorized | Missing or expired API key / token | Ask customer to regenerate API key; check token expiry |
| 403 | Forbidden | Valid credentials but no permission, not allowed | Check if account has required role/plan; check if account is suspended |
| 404 | Not Found | Wrong endpoint URL or resource deleted | Confirm correct endpoint from API docs; check if resource ID exists |
| 405 | Method Not Allowed | Using GET instead of POST (or vice versa) | Check HTTP method in API docs |
| 409 | Conflict | Duplicate entry, resource already exists | Check if customer is retrying a successful request |
| 422 | Unprocessable Entity | Validation failed (e.g., amount too high, KYC missing) | Check specific `error_message` field; guide customer to fix payload |
| 429 | Too Many Requests | Rate limit exceeded | Advise customer to implement exponential backoff; check rate limit headers |

### 4xx Debugging Checklist
- [ ] Get the exact request: endpoint, method, headers, body
- [ ] Check the `error_message` field in the response
- [ ] Validate payload against API documentation
- [ ] Check account status, permissions, KYC status
- [ ] Look up recent errors for this user in the error logs

---

## 5xx — Server Errors (Our Side)

These errors mean **something failed on the server.** Escalate to engineering.

| Code | Name | Common Cause | Support Steps |
|---|---|---|---|
| 500 | Internal Server Error | Unhandled exception, DB timeout, null pointer | Log the time + request details; escalate to engineering with full context |
| 502 | Bad Gateway | Upstream service (gateway, DB) unavailable | Check service status page; likely transient — advise retry |
| 503 | Service Unavailable | Server overloaded or in maintenance | Check status page; communicate ETA to customer |
| 504 | Gateway Timeout | Upstream took too long to respond | Advise retry; log occurrence for engineering investigation |

### 5xx Escalation Checklist
- [ ] Record: timestamp, endpoint, user ID, request ID
- [ ] Note: is this affecting one user or many?
- [ ] Check: is this ongoing or a one-time occurrence?
- [ ] Check: internal status page / monitoring dashboard
- [ ] File: engineering ticket with full reproduction steps
- [ ] Communicate: update customer on status and ETA

---

## Response Time Benchmarks

| Response Time | Assessment | Action |
|---|---|---|
| < 200ms | Excellent | None |
| 200–500ms | Normal | Monitor |
| 500ms–2s | Slow | Investigate if consistent |
| 2s–5s | Very slow | Escalate if recurring |
| > 5s (or timeout) | Critical | Immediate engineering escalation |

---

## Key Headers to Check

```
# Authentication
Authorization: Bearer <token>
X-API-Key: <key>

# Rate limiting (check these on 429 errors)
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1714000000

# Request tracing (include in escalations!)
X-Request-ID: abc-123-xyz
X-Correlation-ID: req-456
```

---

## Quick Reference Card

```
2xx = ✅ Success
3xx = ↪️  Redirect
4xx = ❌ Client error  → fix the request
5xx = 🔥 Server error → escalate internally
```
