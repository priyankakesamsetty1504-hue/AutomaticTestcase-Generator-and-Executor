# VWO Manual Login - Execution Report
**Execution Date:** 2026-03-25
**Application URL:** `https://app.vwo.com/#/login`
**Tester:** Antigravity Browser Subagent

### Summary
The 5 manual test cases were executed on the VWO live login page. VWO employs a strict rate-limiting and reCAPTCHA security mechanism. After repeated failed login attempts, the site triggered a persistent "I'm not a robot" CAPTCHA. 

### Detailed Findings

| Test Case | Scenario | Input | Actual Result | Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC 01** | Successful login with valid credentials (Mock) | Email: `valid.email@example.com`<br>Password: `Password123!` | Error: "Your email, password, IP address or location did not match" | ⚠️ Blocked (No valid creds) |
| **TC 02** | Login failure with invalid password | Email: `test@gmail.com`<br>Password: `WrongPassword123!` | Error: "Your email, password, IP address or location did not match" | ✅ Pass |
| **TC 03** | Login failure with unregistered email | Email: `unregistered.email.abcd123@example.com`<br>Password: `somePassword!123` | Error: "Your email, password, IP address or location did not match" | ✅ Pass |
| **TC 04** | Validation error with invalid email format | Email: `random_string_no_at_symbol` | Error: "Your email, password, IP address or location did not match" (Form submission blocked by CAPTCHA) | ⚠️ Blocked by CAPTCHA |
| **TC 05** | Validation error for empty credentials | Expected Frontend Validation | Error: "Your email, password, IP address or location did not match" (System persisted previous state/CAPTCHA) | ⚠️ Blocked by CAPTCHA |

### Execution Recording
The full manual execution of these test cases by the browser subagent has been recorded and can be viewed below:
![Execution Video](C:/Users/Priyanka/.gemini/antigravity/brain/7a823248-6d8b-4e16-8c37-823f5b08c492/vwo_login_manual_tests_1774401778308.webp)
