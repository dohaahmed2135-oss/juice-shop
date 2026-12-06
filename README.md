# Security Project — OWASP Juice Shop
A hands-on web application security assessment built on top of [OWASP Juice Shop](https://github.com/juice-shop/juice-shop), a deliberately vulnerable e-commerce application used for security training.

## Repository structure
- **`master`** — the clean, untouched fork of Juice Shop. Nobody edits this directly; it's our permanent baseline for comparison.
- **`security_project`** — the shared integration branch. Contains this README, evidence, and documentation. All finished fixes are merged here once all are completed.
- **Individual member branches** — each team member's exploit/fix work, branched off `security_project`, merged back via Pull Request once all are completed.

## Purpose
Exploit each vulnerability and screenshot it, fix its source code then retest it, and test it with WAF only without the fixes 

## Fixed Vulnerabilities

| Member | Vulnerability | Modified File(s) | Status |
| :--- | :--- | :--- | :--- |
| Doha | *SSRF* | routes/profileImageUrlUpload.ts | Fixed - WAF-only comparison remaining |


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


  ## Acknowledgments

This project is a fork of [OWASP Juice Shop](https://github.com/juice-shop/juice-shop), licensed under the MIT License. All vulnerabilities, fixes, and evidence documented here are for educational purposes as part of a security coursework assignment.

