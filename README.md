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
| Rawan | SQL Injection (SQLi) | `routes/login.ts`, `routes/search.ts` | Completed |
| Fatma | Cross-Site Scripting (XSS) | `search-result.component.ts` | Completed |
| Reem | Insecure Deserialization | routes/b2bOrder.ts, routes/fileUpload.ts | Completed |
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

### 4. SQL Injection (SQLi)

#### Phase 1 — Login Authentication Bypass

- **Issue:** User input was directly incorporated into the login SQL query, allowing authentication bypass.
- **Fix:** Modified `routes/login.ts` using parameterized queries and bound parameters.

**Proof:**

| Before Fix | After Fix | WAF Only |
| :---: | :---: | :---: |
| ![Before Fix](<./EVIDENCE/SQL_injection/4-sqli-baseline-attack.png>) | ![After Fix](<./EVIDENCE/SQL_injection/7-sqli-patched-attack-failed.png>) | ![WAF Only](<./EVIDENCE/SQL_injection/9-sqli-waf-blocked.png>) |
| Authentication bypass succeeded | Authentication bypass prevented | Request blocked (403) |

**Code Comparison:**

| Vulnerable Code | Fixed Code |
| :---: | :---: |
| ![Vulnerable Code](<./EVIDENCE/SQL_injection/01-sqli-original-code.png>) | ![Fixed Code](<./EVIDENCE/SQL_injection/02-sqli-fixed-code.png>) |
| Direct string interpolation | Parameterized query with bound parameters |


#### Phase 2 — Product Search SQL Injection

- **Issue:** Search input was directly incorporated into the SQL query, allowing unauthorized database information disclosure.
- **Fix:** Modified `routes/search.ts` using a parameterized query with a bound search parameter.

**Proof:**

| Before Fix | After Fix | WAF Only |
| :---: | :---: | :---: |
| ![Before Fix](<./EVIDENCE/SQL_injection/14-sqli-search-baseline attack.png>) | ![After Fix](<./EVIDENCE/SQL_injection/15-sqli-search-attack failed.png>) | ![WAF Only](<./EVIDENCE/SQL_injection/18-sqli-search-waf-blocked.png>) |
| Unauthorized data disclosed | Empty data array returned | Request blocked (403) |

**Code Comparison:**

| Vulnerable Code | Fixed Code |
| :---: | :---: |
| ![Vulnerable Code](<./EVIDENCE/SQL_injection/12-sqli-search-original-code.png>) | ![Fixed Code](<./EVIDENCE/SQL_injection/13-sqli-search-fixed-code.png>) |
| Direct string interpolation | Parameterized search query |

## 5. Cross-Site Scripting (XSS)

**Issue:** A Cross-Site Scripting (XSS) vulnerability was identified in the search function. User input was explicitly treated as trusted HTML using `bypassSecurityTrustHtml()`, allowing injected JavaScript to execute in the browser.

**Fix:** Modified `search-result.component.ts` to remove the unsafe trust bypass for the search query and treat user input as a normal string. The same code modification fixes both XSS challenges.

### 5.1 DOM-Based XSS

**Attack:** Malicious JavaScript was injected through the search input, causing it to execute in the browser.

**Proof:**

| **Before Fix (Port 3000)** | **After Fix (Port 3001)** | **WAF Only (Port 8090)** |
|---|---|---|
| ![DOM XSS Before Fix](EVIDENCE/XSS/DOM%20XSS%20-%20Before%20Fix%20%28Port%203000%29.png) | ![DOM XSS After Fix](EVIDENCE/XSS/DOM%20XSS%20-%20After%20Fix%20%28Port%203001%29.png) | ![DOM XSS WAF](EVIDENCE/XSS/DOM%20XSS%20-%20WAF%20%28Port%208090%29.png) |

**Results:**

- Baseline (Port 3000): Attack succeeded.
- Patched (Port 3001): Attack failed.
- WAF (Port 8090): Attack succeeded. The WAF did not block the payload.

### 5.2 Bonus Payload

**Attack:** The Bonus Payload was used to test whether the vulnerable search function allowed injected JavaScript to execute.

**Proof:**

| **Before Fix (Port 3000)** | **After Fix (Port 3001)** | **WAF Only (Port 8090)** |
|---|---|---|
| ![Bonus Payload Before Fix](EVIDENCE/XSS/Bonus%20Payload%20-%20Before%20Fix%20%28Port%203000%29.png) | ![Bonus Payload After Fix](EVIDENCE/XSS/Bonus%20Payload%20-%20After%20Fix%20%28Port%203001%29.png) | ![Bonus Payload WAF](EVIDENCE/XSS/Bonus%20Payload%20-%20WAF%20%28Port%208090%29.png) |

**Results:**

- Baseline (Port 3000): Attack succeeded.
- Patched (Port 3001): Attack failed.
- WAF (Port 8090): Attack succeeded. The WAF did not block the payload.

### Code Comparison

The same code modification addresses both XSS challenges.

| **Vulnerable Code (Old)** | **Fixed Code (New)** | **GitHub Code Changes (Before Push)** |
|---|---|---|
| ![Vulnerable Code](EVIDENCE/XSS/Vulnerable%20code.png) | ![Fixed Code](EVIDENCE/XSS/Fixed%20code.png) | ![GitHub Diff](EVIDENCE/XSS/GitHub%20Diff%20Before%20and%20After%20Fix.png) |
## 6. Insecure Deserialization

### 6.1 B2B Order Processing

**Issue:**

The B2B order endpoint (`routes/b2bOrder.ts`) used Node.js `vm.runInContext` and `safeEval` to evaluate user-controlled `orderLinesData` as JavaScript. Instead of treating the submitted order information as data, the application executed it as code. This unsafe handling could potentially lead to unintended code execution or resource exhaustion.

**Attack Investigation:**

We investigated the B2B order endpoint and explored the possibility of exploiting the unsafe evaluation of user input. An infinite-loop input was considered to investigate potential Denial of Service (DoS).

However, the live attack was attempted after modifying the vulnerable implementation. Therefore, we could not confirm successful exploitation against the original version.

**Fix:**

The B2B order handler was modified to:
- Remove `vm.runInContext` and `safeEval`.
- Replace dynamic JavaScript evaluation with `JSON.parse()`.
- Validate that `orderLinesData` is a string.
- Enforce a maximum input size of 10,000 characters.
- Reject malformed JSON and invalid input with HTTP 400 responses.

The related unit test was also updated to submit valid JSON instead of a JavaScript expression.

### 6.2 YAML Complaint Upload — Memory Bomb Investigation

**Issue:**

The original YAML complaint upload handler (`routes/fileUpload.ts`) processed uploaded YAML files using `js-yaml` through `yaml.load()`. The parsed data was then processed using Node.js VM functionality with a two-second timeout.

The handler also contained logic related to the Juice Shop Memory Bomb challenge (`yamlBombChallenge`). Certain processing failures, such as an invalid string length or script execution timeout, could trigger the challenge.

Processing untrusted YAML in this way can expose the application to resource-exhaustion risks.

**Investigation and Fix:**

We examined the YAML processing implementation and removed the previous processing path, including:
- The `js-yaml` and `vm` imports.
- YAML parsing and VM execution.
- The associated Memory Bomb challenge-handling logic.

The YAML complaint upload endpoint was changed to return HTTP 410, indicating that YAML complaint uploads are deprecated and are no longer processed.

**Testing Results:**

The updated B2B order unit tests were executed:

| Test Result | Number |
| :--- | :---: |
| Passed | 5 |
| Failed | 0 |
| Skipped | 2 |

The two skipped tests were related to infinite-loop and timeout attack scenarios. A successful live exploitation of the B2B endpoint or Memory Bomb challenge was not demonstrated.

### 6.3 Modified Files

| File | Changes |
| :--- | :--- |
| `routes/b2bOrder.ts` | Removed dynamic code execution and introduced JSON parsing and input validation. |
| `routes/fileUpload.ts` | Removed YAML processing and Memory Bomb challenge-handling logic; deprecated YAML uploads with HTTP 410. |
| `test/server/b2bOrder.unit.test.ts` | Updated test input to use valid JSON and checked the modified B2B order processing. |

### 6.4 Evidence

**B2B Order Processing **

| Modified Code |
| :---: |
 ![Modified B2B Code](EVIDENCE/Insecure_deserialization/Screenshot 2026-12-28 191048.png) |

**YAML Complaint Upload **

 Modified Upload Handler |
 :---: |
 ![Modified YAML Code](EVIDENCE/Insecure_deserialization/Screenshot 2026-12-28 191716.png) |

**Unit Testing**

![B2B Unit Test Results](EVIDENCE/Insecure_deserialization/Screenshot 2026-12-28 192116.png)


## Rebuilding this project

**To run the baseline (unpatched) application:**
```bash
git clone https://github.com/dohaahmed2135-oss/juice-shop.git
cd juice-shop
git checkout master
docker build -t juice-shop-baseline .
docker run -d -p 3000:3000 juice-shop-baseline
docker compose up -d
```
Baseline: `localhost:3000` · Through the WAF: `localhost:8090`

**To run a specific member's patched fix** (each vulnerability's fix lives in its own branch):
```bash
git checkout SSRF       # swap in the branch for the fix you want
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

