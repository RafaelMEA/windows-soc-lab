# 03: Test account and account lockout policy

## Why a separate test account

I was going to fail logins on purpose and trigger a lockout. An account lockout policy applies to every local account, so doing that on my admin account could lock me out of my own VM. (It happened to me once on an earlier VM.) A throwaway account takes the hit instead.

```
net user labuser <throwaway-password> /add
net user
```

`net user` lists the local accounts and confirmed `labuser` exists. Because auditing was already on, creating the account also wrote an **Event ID 4720** ("A user account was created") to the Security log.

![labuser created](screenshots/06-labuser-created.png)

## The lockout policy

An account lockout policy makes Windows disable an account after too many wrong passwords. It is **prevention**: it stops a brute-force attacker from guessing forever. It also produces the lockout event (4740) that analysts watch for.

```
net accounts /lockoutthreshold:3 /lockoutduration:5 /lockoutwindow:5
net accounts
```

| Part | Meaning |
|---|---|
| `/lockoutthreshold:3` | Lock the account after 3 wrong passwords |
| `/lockoutwindow:5` | Count wrong attempts within a 5-minute window |
| `/lockoutduration:5` | Stay locked for 5 minutes, then unlock automatically |

`net accounts` confirmed: lockout threshold 3, duration 5 minutes, observation window 5 minutes.

![Lockout policy](screenshots/07-lockout-policy.png)

## Observations

- `net accounts` also showed **Minimum password length: 0**, a weak default that I would flag in a real environment.
- A lockout policy is a trade-off. It blocks guessing, but an attacker who knows a username can deliberately fail logins to lock the real owner out (a small denial of service). Analysts have to tell that apart from a brute-force attempt.

## Snapshot

Before running the attack I took one VirtualBox snapshot (through VirtualBox only, never by touching the snapshot files in File Explorer) so I could roll back if something went wrong.

## Next

[Simulating the attack](04-attack-simulation.md)
