# Windows SOC Lab: Detecting Failed Logins and Account Lockouts

A small home SOC (Security Operations Center) lab built with free tools. I generate failed logins and an account lockout on a Windows virtual machine, then find the evidence in the Windows Security log, the same way a SOC analyst would.

**Status: core lab complete.** Setup, logging, attack simulation, detection, and an incident report are done. Next: forwarding logs to a free SIEM (Wazuh).

## Goal

Show the full pipeline, not just theory:

```
Activity  ->  Logs  ->  Collection  ->  Detection  ->  Investigation  ->  Report
(failed       (audit     (Event          (find 4625     (who, when,       (incident
 logins)       policy)    Viewer)         and 4740)      from where)       report)
```

## Environment

| Item | Detail |
|---|---|
| Host PC | Windows 11, Intel Core i5-7500, 8 GB RAM |
| Hypervisor | Oracle VirtualBox 7.2.22 (free) |
| Guest OS | Windows 10 [edition: fill in from your `systeminfo` screenshot], build 19045 |
| VM resources | 3 GB RAM, 2 CPU cores, 40 GB dynamically allocated disk on SSD |
| Network | NAT (isolated from my real network's devices) |
| Tools | Windows `auditpol`, `net` commands, Event Viewer |

## Progress

- [x] Enable CPU virtualization in BIOS
- [x] Install VirtualBox and create a Windows 10 VM
- [x] Turn on security auditing with `auditpol`
- [x] Create a test account and set an account lockout policy
- [x] Generate failed logins on purpose
- [x] Find events 4625 and 4740 in Event Viewer
- [x] Write an incident report
- [ ] Optional: forward logs to a free SIEM (Wazuh)

## Pages

1. [Setup: VirtualBox and the Windows VM](01-setup.md)
2. [Logging: turning on audit policy](02-logging-and-audit.md)
3. [Test account and account lockout policy](03-lockout-policy.md)
4. [Simulating a brute-force attack](04-attack-simulation.md)
5. [Detection: finding the evidence in Event Viewer](05-detection.md)
6. [Incident report](incident-report.md)

## Windows events used in this lab

| Event ID | Meaning |
|---|---|
| 4625 | An account failed to log on |
| 4624 | An account was successfully logged on |
| 4720 | A user account was created |
| 4740 | A user account was locked out |

## Lessons learned

- **Audit changes need administrator rights.** My first `auditpol` attempt failed with error `0x00000522` ("A required privilege is not held by the client") because the Command Prompt was not elevated. Letting any normal program change audit settings would let malware turn off logging, so this restriction makes sense.
- **A lockout policy applies to every local account.** After a few wrong passwords on my own admin account, I locked myself out of the VM. Now I test attacks only on a separate throwaway account.
- **Manage VM files through VirtualBox, not File Explorer.** Deleting a file from the VM folder by hand broke the VM. I removed it properly and rebuilt it.
- **VirtualBox protects its install folder.** It refused to install into a folder that normal users can write to, because privileged components could be swapped for malicious ones (privilege escalation).
- **The Home edition of Windows has no `secpol.msc`.** I used the command-line tools instead (`auditpol`, `net accounts`).
- **Default Windows settings are weak.** `net accounts` showed a minimum password length of 0. In a real environment I would flag that.

## Safety note

Everything here runs in an isolated VM on my own machine, against an account I created for this purpose. The passwords used are throwaway lab credentials and are not used anywhere else. Do not run attacks like these against systems you do not own or have permission to test.
