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
| Doha | *SSRF* | routes/profileImageUrlUpload.ts | Completed |
| Nada |	IDOR (Broken Access Control) |	routes/basket.ts |	Completed |
| Mariam | BAC (Broken Access Control) | routes/memory.ts, server.ts | Fixed - WAF-only comparison remaining |

## Evidence & Fixes 

### 1. SSRF
* **Issue:** SSRF (Server-Side Request Forgery) is web security vulnerability that occurs when an attacker tricks a server into making requests to unintended destinations,which could expose internal services or sensitive information.
* **Fix:**  to fix this vulnerability, the source code was modified to validate URL protocols, destinations, extensions and block loopbacks to prevent SSRF.
* **Proof:**
| Before (Exploit) | After fixing | WAF only
  | :---: | :---: | :---: |
  | ![Before](<./EVIDENCE/SSRF/Screenshot 2026-11-26 185440.png>) | ![After](<./EVIDENCE/SSRF/Screenshot 2026-11-29 232803.png>) |  ![WAF only](<./EVIDENCE/SSRF/Screenshot 2026-12-10 184023.png>) |
- **Code Comparison:**
  | Vulnerable Code (Old) | fixed Code (New) |
  | :---: | :---: |
  | ![Old Code](<./EVIDENCE/SSRF/Screenshot 2026-11-30 153703.png>) | ![New Code](<./EVIDENCE/SSRF/Screenshot 2026-11-30 133308.png>) |

### 2. [IDOR – Broken Access Control]

- **Issue:** An authenticated user could access another user's shopping basket by changing the basket ID in the request.

- **Fix:** Added an authorization check in `routes/basket.ts` to compare the authenticated user's ID with the basket owner's ID.

- **Proof:**

| Before (Exploit) | After Fixing | WAF Only (No Code Fix) |
| :---: | :---: | :---: |
| ![Before](./EVIDENCE/IDOR_Broken_authentication/account-2-before-code-fix-(IDOR).png) | ![After](./EVIDENCE/IDOR_Broken_authentication/account-2-after-the-code-fix-(IDOR).png) | ![WAF Only](./EVIDENCE/IDOR_Broken_authentication/WAF-olny_protection-(IDOR).png) |

- **Code Comparison:**

| Vulnerable Code (Old) | Fixed Code (New) |
| :---: | :---: |
| ![Old Code](./EVIDENCE/IDOR_Broken_authentication/old-code-(IDOR).png) | ![New Code](./EVIDENCE/IDOR_Broken_authentication/fixed-code-(IDOR).png) |
### 3. [Broken Access Control – Unauthorized Data Access]

- **Issue:** The `/rest/memories` endpoint returned all users' private "memory" data to any authenticated user, with no check on who owned the data. Any logged-in user could retrieve other users' memory entries simply by calling the endpoint directly.

- **Fix:** Modified `routes/memory.ts` to retrieve the requester's identity from their authenticated session token (`security.authenticatedUsers.from(req)`) and filter the database query to return only that user's own records (`where: { UserId: user.data.id }`). Unauthenticated requests are now rejected with a 401 response.

- **Proof:**

| Before (Exploit) | After Fixing | WAF Only (No Code Fix) |
| :---: | :---: | :---: |
| ![Before](<./EVIDENCE/Broken_access_control/before-fix-test2-sees-test1-memory.jpeg>) | ![After](<./EVIDENCE/Broken_access_control/after-fix-test2-only-sees-own-memory.jpeg>) | Pending — shared WAF environment (port 8090) currently unresponsive; comparison to be completed once resolved |

- **Code Comparison:**

| Vulnerable Code (Old) | Fixed Code (New) |
| :---: | :---: |
| `const memories = await MemoryModel.findAll({ include: [UserModel] })` | `import * as security from '../lib/insecurity'` <br> `const user = security.authenticatedUsers.from(req)` <br> `if (!user) { res.status(401)... }` <br> `const memories = await MemoryModel.findAll({ where: { UserId: user.data.id }, include: [UserModel] })` |


## Rebuilding this project

**To run the baseline (unpatched) application:**
```bash
git clone https://github.com/dohaahmed2135-oss/juice-shop.git
cd juice-shop
git checkout security_project
docker build -t juice-shop-baseline .
docker run -d -p 3000:3000 juice-shop-baseline
docker compose up -d
```
Baseline: `localhost:3000` · Through the WAF: `localhost:8090`

**To run a specific member's patched fix** (each vulnerability's fix lives in its own branch):
```bash
git checkout member6-ssrf        # swap in the branch for the fix you want
docker build -t juice-shop-fixed-ssrf .
docker run -d -p 3001:3000 juice-shop-fixed-ssrf
```
Patched (per branch): `localhost:3001`

| Branch | Vulnerability |
| --- | --- |
| member1-sqli | SQL Injection |
| XSS | XSS |
| member3-bac | Broken Access Control |
| member4-idor | IDOR |
| SSRF | SSRF |
| member5-Insecure-deserialization | Insecure Deserialization |


  ## Acknowledgments

This project is a fork of [OWASP Juice Shop](https://github.com/juice-shop/juice-shop), licensed under the MIT License. All vulnerabilities, fixes, and evidence documented here are for educational purposes as part of a security coursework assignment.

