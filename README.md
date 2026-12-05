# Security Project — OWASP Juice Shop 

* **Branch:** `security_project` (original fork baseline kept intact on `master`)
* **Purpose:** Exploit each vulnerability and screenshot it, fix its source code then retest it, and test it with WAF only without the fixes 
## Fixed Vulnerabilities

| Member | Vulnerability | Modified File(s) | Status |
| :--- | :--- | :--- | :--- |
| Doha | *SSRF* | routes/profileprofileImageUrlUpload.ts | inprogress |


## Evidence & Fixes 

### 1. SSRF
* **Issue:** SSRF (Server-Side Request Forgery) is web security vulnerability that occurs when an attacker tricks a server into making requests to unintended destinations,which could expose internal services or sensitive information.
* **Fix:**  to fix this vulnerability, the source code was modified to validate URL protocols, destinations, extensions and block loopbacks to prevent SSRF.
* **Proof:**
| Before (Exploit) | After fixing | Challenge Completed
  | :---: | :---: | :---: |
  | ![Before](<./EVIDENCE/SSRF/Screenshot 2026-11-26 185440.png>) | ![After](<./EVIDENCE/SSRF/Screenshot 2026-11-29 232803.png>) | ![Challenge completed](<./EVIDENCE/SSRF/Screenshot 2026-11-26 185451.png>)
- **Code Comparison:**
  | Vulnerable Code (Old) | fixed Code (New) |
  | :---: | :---: |
  | ![Old Code](<./EVIDENCE/SSRF/Screenshot 2026-11-30 153703.png>) | ![New Code](<./EVIDENCE/SSRF/Screenshot 2026-11-30 133308.png>) |

