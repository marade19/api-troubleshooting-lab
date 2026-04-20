# api-troubleshooting-lab

> A hands-on reference and practice lab for diagnosing REST API errors — built from the perspective of a Support Engineer handling real customer-reported API issues.

This repo covers HTTP status codes, log reading, error pattern recognition, and structured debugging workflows used in FinTech and SaaS support roles.

---

## 📂 File Structure

```
api-troubleshooting-lab/
├── http-status-codes/
│   └── reference.md           # Complete HTTP status code guide with support context
├── log-samples/
│   ├── sample_api_errors.log  # Realistic API error logs to practice reading
│   └── sample_nginx_access.log
├── debugging-workflows/
│   ├── 4xx_client_errors.md   # How to diagnose and resolve 4xx errors
│   ├── 5xx_server_errors.md   # How to escalate and document 5xx errors
│   └── escalation_template.md # Bug report template for engineering handoff
└── README.md
```

---

## 🔍 What's Covered

| Topic | File | Description |
|---|---|---|
| HTTP Status Codes | `http-status-codes/reference.md` | Every status code with support context |
| 4xx Debugging | `debugging-workflows/4xx_client_errors.md` | Step-by-step resolution guide |
| 5xx Debugging | `debugging-workflows/5xx_server_errors.md` | Escalation and postmortem guide |
| Log Reading | `log-samples/` | Real-format logs to practice parsing |
| Escalation | `debugging-workflows/escalation_template.md` | Engineering handoff template |

---

## 🎯 Skills Demonstrated

- REST API error classification and diagnosis
- HTTP log reading and pattern recognition
- Support escalation documentation
- 4xx vs 5xx error triage methodology
