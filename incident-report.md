# Incident Report: Brute-force attempt against a local account

**Environment:** isolated lab VM (Windows 10), test account `labuser`
**Type:** Simulated password-guessing (brute-force) attack, run by me for training
**Analyst:** Rafael
**Detected via:** Windows Security log (Event Viewer)

## Summary

Several failed logon attempts against the local account `labuser` were recorded in a short period, followed by an account lockout. The pattern matches a brute-force attempt. The account lockout policy stopped the guessing after three failures. The activity was generated deliberately in a lab, so there was no real compromise.

## Timeline

| Time | Event ID | What happened |
|---|---|---|
| **[FILL IN]** | 4720 | Account `labuser` created |
| **[FILL IN]** | 4625 | Failed logon for `labuser` (attempt 1) |
| **[FILL IN]** | 4625 | Failed logon for `labuser` (attempt 2) |
| **[FILL IN]** | 4625 | Failed logon for `labuser` (attempt 3) |
| **[FILL IN]** | 4740 | `labuser` locked out |
| **[FILL IN]** | 4625 | Fourth attempt rejected because the account was locked |

## Evidence

- Event 4625, Logon Type **[FILL IN]**, Status **[FILL IN]**, Source Network Address **[FILL IN]**
- Event 4740, Caller Computer Name **[FILL IN]**
- Screenshots: [filtered list](screenshots/09-event-viewer-filtered.png), [4625 detail](screenshots/10-event-4625-detail.png), [4740 detail](screenshots/11-event-4740-detail.png)

## Analysis

- **Pattern:** repeated failures for one account within seconds, then a lockout. Human mistakes are usually slower and fewer.
- **Logon type:** network logons, consistent with a remote or scripted guess rather than someone at the keyboard.
- **Source:** the attempts came from the machine itself, which fits the simulation. In a real case, an external source address would be the first thing to investigate (who owns it, is it seen elsewhere, should it be blocked).
- **Outcome:** no successful logon (no 4624) followed the failures, so the account was not compromised.

## Verdict

True positive for a brute-force pattern (simulated). Contained by the lockout policy.

## Recommendations

1. Keep the account lockout policy. It stopped the attack after three guesses.
2. Raise the **minimum password length** from the default of 0 and require strong passwords.
3. Use multi-factor authentication where possible.
4. Alert on bursts of 4625 events for one account (for example with a SIEM), so analysts see attacks in real time instead of finding them later.
5. Be aware that lockouts can be abused to lock real users out of their accounts. Look at who is causing the failures and from where.

## Lessons learned

- Auditing must be enabled before the event, because Windows cannot log what it was never told to record.
- Understanding the *meaning* of each event field (status code, logon type, source) is what turns a log line into an investigation.

## Next steps

Forward these logs to a SIEM (such as Wazuh) so detection and alerting are automatic.
