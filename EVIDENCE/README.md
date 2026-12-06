# Security Project — OWASP Juice Shop 

* **Branch:** `security_project` (original fork baseline kept intact on `master`)
* **Purpose:** Exploit each vulnerability and screenshot it, fix its source code then retest it, and test it with WAF only without the fixes 
## Fixed Vulnerabilities

| Member | Vulnerability | Modified File(s) | Status |
| :--- | :--- | :--- | :--- |
| Doha | *SSRF* | routes/profileprofileImageUrlUpload.ts | inprogress |
| Nada |	IDOR (Broken Access Control) |	routes/basket.ts |	Completed |


## Evidence & Fixes 

### 1. SSRF
* **Issue:** SSRF (Server-Side Request Forgery) is web security vulnerability that occurs when an attacker tricks a server into making requests to unintended destinations,which could expose internal services or sensitive information.
* **Fix:**  to fix this vulnerability, the source code was modified to validate URL protocols, destinations, extensions and block loopbacks to prevent SSRF.
* **Proof:**
| Before (Exploit) | After fixing | Challenge Completed
  | :---: | :---: | :---: |
  | ![Before](<./SSRF/Screenshot 2026-11-26 185440.png>) | ![After](<./SSRF/Screenshot 2026-11-29 232803.png>) | ![Challenge completed](<./SSRF/Screenshot 2026-11-26 185451.png>)
- **Code Comparison:**
  | Vulnerable Code (Old) | fixed Code (New) |
  | :---: | :---: |
  | ![Old Code](<./SSRF/Screenshot 2026-11-30 153703.png>) | ![New Code](<./SSRF/Screenshot 2026-11-30 133308.png>) |

### 2. [IDOR – Broken Access Control]

- **Issue:** An authenticated user could access another user's shopping basket by changing the basket ID in the request.

- **Fix:** Added an authorization check in `routes/basket.ts` to compare the authenticated user's ID with the basket owner's ID.

- **Proof:**

| Before (Exploit) | After Fixing | WAF Only (No Code Fix) |
| :---: | :---: | :---: |
| ![Before](./EVIDENCE/IDOR_Broken_authentication/account-2-before-code-fix-(IDOR).png) | ![After](./EVIDENCE/IDOR_Broken_authentication/account-2-after-the-code-fix-(IDOR).png) | ![WAF Only](./IDOR_Broken_authentication/WAF-olny_protection-(IDOR).png) |

- **Code Comparison:**

| Vulnerable Code (Old) | Fixed Code (New) |
| :---: | :---: |
| ![Old Code](./EVIDENCE/IDOR_Broken_authentication/old-code-(IDOR).png) | ![New Code](./EVIDENCE/IDOR_Broken_authentication/fixed-code-(IDOR).png) |


