# Security Reports and Check-ups

Security check-ups and penetration test reports for [OWASP Juice Shop](https://github.com/juice-shop/juice-shop), a deliberately vulnerable web application. All tests were run against a local instance as part of the Juice Shop challenges.

## Reports

| Report | Area | OWASP Top 10 (2021) | Tool | File |
|--------|------|---------------------|------|------|
| Dependency Audit | Vulnerable packages (`jsonwebtoken`, `express-jwt`) and fixed versions | A06:2021 Vulnerable and Outdated Components | Dependency check | [Juice Shop - Dependency Audit Report.xlsx](Juice%20Shop%20-%20Dependency%20Audit%20Report.xlsx) |
| Race Condition: Coupon | Business logic bypass in coupon redemption | A04:2021 Insecure Design | OWASP ZAP | [Juice Shop - Race Condition Coupon Report.xlsx](Juice%20Shop%20-%20Race%20Condition%20Coupon%20Report.xlsx) |
| Race Condition: Broken Anti-Automation | Race condition in the feedback submission endpoint | A04:2021 Insecure Design | Burp Suite | [Juice Shop - Race Condition Broken Anti-Automation Report.xlsx](Juice%20Shop%20-%20Race%20Condition%20Broken%20Anti-Automation%20Report.xlsx) |
| SQL Injection (CWE-89 / CWE-754) | SQL injection and column enumeration | A03:2021 Injection | Manual testing | [Juice Shop - SQL Injection CWE-89 and CWE-754 Report.xlsx](Juice%20Shop%20-%20SQL%20Injection%20CWE-89%20and%20CWE-754%20Report.xlsx) |
| Stack Trace, Access Control and XSS | Excessive stack trace, access control on admin and user endpoints, DOM XSS in search | A03, A01, A05 | Browser, Postman | [Juice Shop - XSS and SQL Security Report.xlsx](Juice%20Shop%20-%20XSS%20and%20SQL%20Security%20Report.xlsx) |
| IDOR on Basket Endpoint | Basket data of another user returned via `/rest/basket/{id}` | A01:2021 Broken Access Control | Postman | [Juice Shop - IDOR Report.xlsx](Juice%20Shop%20-%20IDOR%20Report.xlsx) |
| SQL Injection in Login | Authentication bypass as administrator via the login form | A03:2021 Injection | Browser, Postman | [Juice Shop - SQL Injection Report.xlsx](Juice%20Shop%20-%20SQL%20Injection%20Report.xlsx) |
| XSS with Nuclei (CVE check) | Reflected XSS in the `q` parameter, missing security headers, technology disclosure | A03:2021 Injection, A05:2021 Security Misconfiguration | Nuclei, Katana | [Juice Shop - XSS with Nuclei CVE Check Report.xlsx](Juice%20Shop%20-%20XSS%20with%20Nuclei%20CVE%20Check%20Report.xlsx) |
| Business Logic (cart quantity) | Negative basket quantity reduces the order total | A04:2021 Insecure Design | OWASP ZAP | [Juice Shop - Business Logic Report.xlsx](Juice%20Shop%20-%20Business%20Logic%20Report.xlsx) |

## Structure

Each report is an Excel workbook. Most have a **Summary** sheet with the findings, severity and recommendations, and a **Test Steps** sheet with the actions performed and the observed results.

## Disclaimer

These tests were performed only on a local, deliberately vulnerable application. Do not run them against systems you are not authorised to test.
