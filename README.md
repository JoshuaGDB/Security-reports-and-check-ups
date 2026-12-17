# Security Reports and Check-ups

Security check-ups and penetration test reports for [OWASP Juice Shop](https://github.com/juice-shop/juice-shop), a deliberately vulnerable web application. All tests were run against a local instance as part of the Juice Shop challenges.

## Reports

| Report | Area | OWASP Top 10 (2025) | Tool | File |
| --- | --- | --- | --- | --- |
| Dependency Audit | Vulnerable packages (`jsonwebtoken`, `express-jwt`) and fixed versions | A03:2025 Software Supply Chain Failures | Dependency check | [Juice Shop - Dependency Audit Report.xlsx](Juice%20Shop%20-%20Dependency%20Audit%20Report.xlsx) |
| Race Condition: Coupon | Business logic bypass in coupon redemption | A06:2025 Insecure Design | OWASP ZAP | [Juice Shop - Race Condition Coupon Report.xlsx](Juice%20Shop%20-%20Race%20Condition%20Coupon%20Report.xlsx) |
| Race Condition: Broken Anti-Automation | Race condition in the feedback submission endpoint | A06:2025 Insecure Design | Burp Suite | [Juice Shop - Race Condition Broken Anti-Automation Report.xlsx](Juice%20Shop%20-%20Race%20Condition%20Broken%20Anti-Automation%20Report.xlsx) |
| SQL Injection (CWE-89 / CWE-754) | SQL injection and column enumeration | A05:2025 Injection | Manual testing | [Juice Shop - SQL Injection CWE-89 and CWE-754 Report.xlsx](Juice%20Shop%20-%20SQL%20Injection%20CWE-89%20and%20CWE-754%20Report.xlsx) |
| Stack Trace, Access Control and XSS | Excessive stack trace, access control on admin and user endpoints, DOM XSS in search | A05, A01, A02 | Browser, Postman | [Juice Shop - XSS and SQL Security Report.xlsx](Juice%20Shop%20-%20XSS%20and%20SQL%20Security%20Report.xlsx) |
| IDOR on Basket Endpoint | Basket data of another user returned via `/rest/basket/{id}` | A01:2025 Broken Access Control | Postman | [Juice Shop - IDOR Report.xlsx](Juice%20Shop%20-%20IDOR%20Report.xlsx) |
| SQL Injection in Login | Authentication bypass as administrator via the login form | A05:2025 Injection | Browser, Postman | [Juice Shop - SQL Injection Report.xlsx](Juice%20Shop%20-%20SQL%20Injection%20Report.xlsx) |
| XSS with Nuclei (CVE check) | Reflected XSS in the `q` parameter, missing security headers, technology disclosure | A05:2025 Injection, A02:2025 Security Misconfiguration | Nuclei, Katana | [Juice Shop - XSS with Nuclei CVE Check Report.xlsx](Juice%20Shop%20-%20XSS%20with%20Nuclei%20CVE%20Check%20Report.xlsx) |
| Business Logic (cart quantity) | Negative basket quantity reduces the order total | A06:2025 Insecure Design | OWASP ZAP | [Juice Shop - Business Logic Report.xlsx](Juice%20Shop%20-%20Business%20Logic%20Report.xlsx) |
| JWT Signature Bypass (`alg: none`) | Unsigned JWT with `role: admin` accepted, full user list returned from `/api/Users` | A07:2025 Authentication Failures | curl, Python 3, browser DevTools | [Juice Shop - JWT alg none Report.xlsx](Juice%20Shop%20-%20JWT%20alg%20none%20Report.xlsx) |
| XXE Testing (file upload and B2B orders) | XXE with file read not confirmed. Stack trace and version disclosure in the deprecated upload error page | A02:2025 Security Misconfiguration | curl | [Juice Shop - XXE Report.xlsx](Juice%20Shop%20-%20XXE%20Report.xlsx) |
| API Documentation Exposure (Swagger UI / OpenAPI) | Unauthenticated Swagger UI, undocumented B2B API disclosed, Broken Function Level Authorization and missing input validation on `/b2b/v2/orders` | A02:2025 Security Misconfiguration, A01:2025 Broken Access Control, A06:2025 Insecure Design | curl, jq, Python 3, browser DevTools | [Juice Shop - API Documentation Exposure Report.xlsx](Juice%20Shop%20-%20API%20Documentation%20Exposure%20Report.xlsx) |
| Mass Assignment on User Registration | `role: admin` accepted on `POST /api/Users`, forged admin JWT confirmed and used to dump the full user table via `GET /api/Users` | A08:2025 Data Integrity Failures, A01:2025 Broken Access Control | curl, jq | [Juice Shop - Mass Assignment Report.xlsx](Juice%20Shop%20-%20Mass%20Assignment%20Report.xlsx) |
| Complaint Message Length Validation Bypass | Client-side 160-character limit on `POST /api/Complaints/` not enforced server-side; messages up to 102,000 characters accepted, only the generic Express 100 KB body limit ever triggers | A06:2025 Insecure Design, A02:2025 Security Misconfiguration | curl, jq, Python 3 | [Juice Shop - Complaint Message Length Validation Report.xlsx](Juice%20Shop%20-%20Complaint%20Message%20Length%20Validation%20Report.xlsx) |
| BOLA / IDOR on Product Review Editing | `PATCH /rest/products/reviews` edits any review by `_id` with no ownership check; one customer account successfully overwrote another customer's review | A01:2025 Broken Access Control | curl, jq | [Juice Shop - BOLA IDOR Review Editing Report.xlsx](Juice%20Shop%20-%20BOLA%20IDOR%20Review%20Editing%20Report.xlsx) |
| Complaints Access Control | Any authenticated customer reads the full list from `GET /api/Complaints/` (no role check, no ownership check); owner (`UserId`) is not stored on `POST /api/Complaints/` | A01:2025 Broken Access Control | curl, jq, python3 | [Juice Shop - Complaints Access Control Report.xlsx](Juice%20Shop%20-%20Complaints%20Access%20Control%20Report.xlsx) |
| Profile Avatar Upload Validation | Upload checks only the file signature: a PNG-prefixed SVG with an `onload` handler is accepted; SVG, HTML, text and PHP disguised as images are refused. Stored file is served as `image/png` with `nosniff` | A06:2025 Insecure Design | curl, xxd | [Juice Shop - Profile Avatar Upload Validation Report.xlsx](Juice%20Shop%20-%20Profile%20Avatar%20Upload%20Validation%20Report.xlsx) |

## Structure

Each report is an Excel workbook. Most have a **Summary** sheet with the findings, severity and recommendations, and a **Test Steps** sheet with the actions performed and the observed results.

## Disclaimer

These tests were performed only on a local, deliberately vulnerable application. Do not run them against systems you are not authorised to test.
