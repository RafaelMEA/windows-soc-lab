# 02: Logging, turning on audit policy

## Why this comes first

Almost everything a SOC analyst does starts with logs: detection, investigation, and evidence all depend on them. But Windows does not record every security event by default. If auditing is off, a failed login happens and leaves no trace.

`auditpol` (audit policy) is the Windows command-line tool that controls which security events get written to the Security log. It does not block or alert on anything. It only decides what gets recorded.

- **Prevention** stops an attack (lockout policy, strong passwords, firewall).
- **Detection** records what happened so it can be noticed and investigated (audit policy, logs, SIEM).

This step is detection.

## Run as administrator

Audit settings are system-wide, so Windows requires administrator rights to change them. In a normal Command Prompt, my first attempt failed:

```
C:\Users\socadmin> auditpol /set /subcategory:"Logon" /success:enable /failure:enable
Error 0x00000522 occurred:
A required privilege is not held by the client.
```

The fix was to open Command Prompt with **Run as administrator**. The prompt then starts in `C:\Windows\system32>`.

## Commands

```
auditpol /set /subcategory:"Logon" /success:enable /failure:enable
auditpol /set /subcategory:"Credential Validation" /success:enable /failure:enable
auditpol /set /subcategory:"User Account Management" /success:enable /failure:enable
auditpol /set /subcategory:"Account Lockout" /success:enable /failure:enable
```

| Part | Meaning |
|---|---|
| `/set` | Change a setting |
| `/subcategory:"..."` | Which kind of event to audit |
| `/success:enable` | Record when it succeeds (correct password) |
| `/failure:enable` | Record when it fails (wrong password) |

| Subcategory | What it records | Event IDs |
|---|---|---|
| Logon | Every logon attempt | 4624 success, 4625 failure |
| Credential Validation | The password check itself | 4776 |
| User Account Management | Accounts created, changed, or locked out | 4720 created, 4740 locked out |
| Account Lockout | Failed logons rejected because the account was already locked | 4625 with a locked-out reason |

Each command returned "The command was successfully executed."

![auditpol set commands](screenshots/04-auditpol-set.png)

## Verify

```
auditpol /get /category:"Logon/Logoff","Account Management"
```

`/get` shows the current settings. The relevant lines:

```
Logon/Logoff
  Logon                                   Success and Failure
  Account Lockout                         Success and Failure
Account Management
  User Account Management                 Success and Failure
```

"No Auditing" would mean that event type is not being recorded. Credential Validation belongs to a different category (Account Logon), so it does not appear in this output.

![auditpol get output](screenshots/05-auditpol-get.png)

## What I learned

- Audit policy is the switch that creates the evidence. Without it, there is nothing to investigate.
- Audit settings persist after a reboot, so the commands only need to be run once.
- Requiring administrator rights protects the logs: otherwise malware could simply turn logging off before attacking.

## Next

[Create a test account, set an account lockout policy, and generate failed logins.](README.md)
