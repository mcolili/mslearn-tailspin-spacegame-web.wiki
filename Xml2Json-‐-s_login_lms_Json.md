## Overview
The `s_login_lms_Json` stored procedure is a user authentication handler for LMS (Learning Management System) platforms. It processes a JSON-formatted login request, validates credentials, manages concurrent logins, enforces account policies (e.g., lockouts, first-login, password expiry), and returns a structured JSON response describing the login outcome.

---

## 1. Input Format 

**Input is a single `NVARCHAR(MAX)` string in JSON format.**

### Example of Valid Input

```json
{
  "postdata": {
    "type": "user",
    "action": "login",
    "page": {
      "control": [
        { "name": "UID", "type": "hidden", "text": "lili" },
        { "name": "SCH", "type": "hidden", "text": "RESP" },
        { "name": "PWD", "type": "hidden", "text": "ver2_9sIgT47DOliPCgSFVspMhgBDA2tb/doRc77vRMG7AtY=" },
        { "name": "txtinputs", "type": "hidden", "text": "lili | RESP | " },
        { "name": "txtIsParent", "type": "hidden", "text": "false" },
        { "name": "txtIsSchool", "type": "hidden", "text": "False" },
        { "name": "router_ip", "type": "hidden", "text": "127.0.0.1" },
        { "name": "id", "type": "hidden", "text": "krblcgtpdu3xid5yossil2ox" },
        { "name": "server", "type": "hidden", "text": "WMCE2021N13" },
        { "name": "ClientID", "type": "hidden", "text": "213dad31-ef98-49c6-aebb-0d0007b4c7fe" },
        { "name": "NeedConfirmReplace", "type": "hidden", "text": "NeedConfirmReplaceTrue" }
      ]
    }
  }
}
```

### Input Field Descriptions

- **UID**: Username.
- **SCH**: School name or code.
- **PWD**: Encrypted user password.
- **txtinputs**: Concatenation of UID and SCH (for audit/log).
- **txtIsParent**: Indicates parent login (`"true"` or `"false"`).
- **txtIsSchool**: Indicates school-level login.
- **router_ip**: Client IP address.
- **id**: Session or login instance ID.
- **server**: Server name used for the session.
- **ClientID**: Client-side unique identifier for tracking.
- **NeedConfirmReplace**: If concurrent session replacement is to be confirmed.

---

## 2. Logic Steps

1. **Parse JSON Input:**  
   - Extracts all fields from `control` array into local variables for processing.

2. **Handle Compound Username (@):**  
   - If `SCH` (school code) is missing, parses `UID` to extract both username and school name.

3. **Login Context and User Profile Query:**  
   - Determines if login is from school or parent.
   - Loads user and school records, security level, expiry, state, etc.

4. **User Existence and Credential Validation:**  
   - Validates if the user exists and is active.
   - Checks password, account lock, suspension, soft-delete, expiry, and policy triggers (first login, password change required).

5. **Login Failure Handling:**  
   - On failure, increases retry count, may lock the account, and returns a JSON response indicating error code/status and other info.

6. **Successful Login Handling:**  
   - Resets retry counters.
   - Handles concurrent logins:
     - If another session exists, may prompt for confirmation or force logout old session.
   - Inserts new session entry.
   - Updates first-login timestamp if needed.
   - Triggers account status hooks (alerts, etc.).

7. **Response Formatting:**  
   - Returns structured JSON for both success and failure, with relevant session and user information.

**Highlights:**
- **Account Lock & Retry:** Lockout policy enforced after a maximum retry limit.
- **Session Replacement:** If a user is already logged in, requires confirmation or forces logout.
- **Policy Actions:** Handles password expiry, first login, and inactive/suspended states.

---

## 3. Output Format 

It returns a **single JSON object** (`login`) describing the result of the login attempt.

### Output Properties (on Failure)

- `status`: Integer error/status code.
- `failed_count`: Number of failed attempts (if applicable).
- `user_disable`: User disable flag (`f`=active, `s`=suspended, `r`=soft deleted).
- `sch_disable`: School disable flag.
- `account_expire`: `"1"` if account expired, else `"0"`.
- `school_expire`: `"1"` if school expired, else `"0"`.

### Output Properties (on Success)

- `status`: Success code (`0`).
- `user_id`: User unique identifier (GUID).
- `sch_id`: School unique identifier (GUID).
- `user_passwd`: User password (encrypted as stored, returned as-is).
- `login_id`: Session/login instance ID.
- `is_parent`: `"true"` if parent login, `"false"` otherwise.

### Example Output (Failure)

```json
{
  "login": {
    "status": 10,
    "failed_count": 3,
    "user_disable": "f",
    "sch_disable": "0",
    "account_expire": "0",
    "school_expire": "0"
  }
}
```

### Example Output (Success)

```json
{
  "login": {
    "status": 0,
    "user_id": "21C1FAB8-199F-4C11-9912-00F00D123456",
    "sch_id": "B271D311-1D64-4CDE-8EBC-123F20BCA5A1",
    "user_passwd": "ver2_9sIgT47DOliPCgSFVspMhgBDA2tb/doRc77vRMG7AtY=",
    "login_id": "krblcgtpdu3xid5yossil2ox",
    "is_parent": "false"
  }
}
```

---

## 4. Key Points

1. **Input must be valid JSON and contain all required `control` fields.**
2. **Password must be encrypted/formatted as expected by downstream validation.**
3. **Accounts may be locked after repeated failed attempts; error code 31 is "account locked".**
4. **A concurrent session prompts for confirmation if `NeedConfirmReplaceTrue` is set; otherwise previous session is terminated.**
5. **No direct textual errors—always check `status` codes for meaning.**
6. **Sensitive information (password, IDs) is returned; handle the result securely.**
7. **Session and account policies are enforced (lock, expiry, password change, etc.), which are reflected in the output codes.**

---

## 5. Technical Summary

- **Procedure:** `dbo.s_login_lms_Json`
- **Input:** JSON string, with login details in the `control` property array.
- **Output:** Single-layer JSON object summarizing login outcome, error or session metadata.
- **Dependencies:**  
  - Relies on tables: `mshare_user`, `mshare_school`, `dmr_user_role`, `dmr_role`, `t_sys_mfa_school_template`, `dna_sys_login`.
  - Calls sub-procedures: `s_logout_lms`, `s_profile_suspend_inactive_accounts_alert_set_list`.
- **Policies Supported:** Account lockout, password expiry, session concurrency, first-login/action requirements.
- **Error Handling:** Numeric codes (`status` field) only, see the code for mapping to specific failure reasons.
- **Extensibility:** Designed for integration with modern JSON-based client login forms across parent, school, and student users.
