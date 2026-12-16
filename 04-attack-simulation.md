# 04: Simulating a brute-force attack

I played the attacker against my own test account in my own isolated VM. The goal was to create the evidence an analyst would later investigate.

Start time: **[FILL IN: time shown on the VM taskbar before the attack]**

## The attack

`net use` connects to a network share, so Windows treats every guess as a network logon attempt, like a real brute-force attack over the network.

```
net use \\localhost\IPC$ /user:labuser wrong1
net use \\localhost\IPC$ /user:labuser wrong2
net use \\localhost\IPC$ /user:labuser wrong3
net use \\localhost\IPC$ /user:labuser wrong4
```

| Part | Meaning |
|---|---|
| `net use` | Connect to a shared resource, as if over the network |
| `\\localhost\IPC$` | A built-in share on the same computer, used for logon checks |
| `/user:labuser` | Try to log in as `labuser` |
| `wrong1`...`wrong4` | The wrong passwords I "guessed" |

## What happened

| Attempt | Result | Meaning |
|---|---|---|
| wrong1 | System error 1326 | User name or password is incorrect |
| wrong2 | System error 1326 | User name or password is incorrect |
| wrong3 | System error 1326 | User name or password is incorrect |
| wrong4 | System error 1909 | The account is locked out |

The account locked after the third failure, exactly as the policy says. The fourth attempt was rejected before the password was even checked.

![Failed logins](screenshots/08-failed-logins.png)

## Cleanup

```
net user labuser /active:yes
```

This unlocked the account again so the lab can be repeated.

## Next

[Finding the evidence in Event Viewer](05-detection.md)
