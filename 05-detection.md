# 05: Detection, finding the evidence in Event Viewer

Event Viewer is the built-in Windows tool for reading logs. The audit policy from [page 02](02-logging-and-audit.md) wrote the events to the **Security** log, so that is where I looked.

## Filtering the log

1. Open Event Viewer, then **Windows Logs > Security**.
2. **Filter Current Log...** and enter the event IDs `4625,4740,4720`.

| Event ID | Meaning |
|---|---|
| 4625 | An account failed to log on |
| 4740 | A user account was locked out |
| 4720 | A user account was created |

Without the filter the Security log is mostly normal noise. Filtering by event ID is the first thing an analyst does.

![Filtered Security log](screenshots/09-event-viewer-filtered.png)

## What I found

- **[FILL IN: number]** events with ID **4625** for `labuser`, matching my failed password attempts
- **1** event with ID **4740**: `labuser` locked out, at the time of the third failure
- **1** event with ID **4720**: the creation of `labuser`

## Reading a 4625 event

![4625 detail](screenshots/10-event-4625-detail.png)

| Field | Value I saw | What it tells an analyst |
|---|---|---|
| Account Name | **[FILL IN]** | Which account was targeted |
| Status / Sub Status | **[FILL IN]** | `0xC000006A` means a wrong password. `0xC0000234` means the account was already locked out |
| Logon Type | **[FILL IN]** | `3` means a network logon, `2` means someone typed it at the keyboard |
| Source Network Address | **[FILL IN]** | Where the attempt came from |

## Reading the 4740 event

![4740 detail](screenshots/11-event-4740-detail.png)

- **Account Name:** **[FILL IN]**, the account that got locked out
- **Caller Computer Name:** **[FILL IN]**, the machine the failed attempts came from

## The pattern

Several 4625 events for the same account within seconds, followed by a 4740 lockout, is the classic signature of a brute-force or password-guessing attempt. A person who simply forgot their password would produce a few attempts spread over minutes, not a burst.

## Next

[Incident report](incident-report.md)
