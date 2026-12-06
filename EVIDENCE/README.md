# Security Project — OWASP Juice Shop 

* **Branch:** `security_project` (original fork baseline kept intact on `master`)
* **Purpose:** Exploit each vulnerability and screenshot it, fix its source code then retest it, and test it with WAF only without the fixes 
## Fixed Vulnerabilities

| Member | Vulnerability | Modified File(s) | Status |
| :--- | :--- | :--- | :--- |
| Doha | *SSRF* | | inprogress |
| Nada |	IDOR (Broken Access Control) |	routes/basket.ts |	Completed

## Evidence & Fixes 

### 1. [SSRF] (FOR EXAMPLE)
* **Issue:** Briefly explain what was vulnerable and how it was exploited.
* **Fix:** Explain what was changed in the code to patch it.
* **Proof:**
| Before (Exploit) | After fixing | WAF Only (No Code Fix) |
  | :---: | :---: | :---: |
  | ![Before](./screenshots/vuln1-before.png) | ![After](./screenshots/vuln1-after.png) | ![WAF Only](./screenshots/vuln1-waf.png) |
- **Code Comparison:**
  | Vulnerable Code (Old) | fixed Code (New) |
  | :---: | :---: |
  | ![Old Code](./screenshots/vuln1-old-code.png) | ![New Code](./screenshots/vuln1-new-code.png) |

### 2. [IDOR – Broken Access Control]

- **Issue:** An authenticated user could access another user's shopping basket by changing the basket ID in the request.

- **Fix:** Added an authorization check in `routes/basket.ts` to compare the authenticated user's ID with the basket owner's ID.

- **Proof:**

| Before (Exploit) | After Fixing | WAF Only (No Code Fix) |
| :---: | :---: | :---: |
| ![Before](./screenshots/account-2-before-code-fix-(IDOR).png) | ![After](./screenshots/account-2-after-the-code-fix-(IDOR).png) | ![WAF Only](./screenshots/WAF-olny_protection-(IDOR).png) |

- **Code Comparison:**

| Vulnerable Code (Old) | Fixed Code (New) |
| :---: | :---: |
| ![Old Code](./screenshots/old-code-(IDOR).png) | ![New Code](./screenshots/fixed-code-(IDOR).png) |
