# 2.4 Attack surfaces and zero-days

[Watch the video](https://youtu.be/WrFF4Q5JDes) | [Do the lab](labs/10-see-what-you-expose.md) | [Back to the guide](README.md)

**The big idea:** Why old machines, extra services and brand-new flaws are the easy way in.

## Old and forgotten

Ask what is missing: the fix, the update or the owner.

| Term | Meaning | Clue words |
|---|---|---|
| Unsupported product | The maker stopped releasing fixes. | end of life, end of support |
| Unpatched system | A fix exists but nobody installed it. | patch released last spring |
| Obsolete system | The technology itself is too old to protect. | can't run encryption |
| Unmanaged system | Approved and yours, but nobody tracks it. | missing from the inventory |

## Attack surface

Every place an attacker could try, added together.

| Term | Meaning | Clue words |
|---|---|---|
| Ports and services | Programs that wait for connections. Switch off what you don't need. | unneeded service, open port |

## Flaws in programs

Weaknesses in code that you run.

| Term | Meaning | Clue words |
|---|---|---|
| Race condition | Two things happen at once and the check can't be trusted. | same instant |
| Time-of-check and time-of-use | The value changes between the check and the action. Known as TOC and TOU. | changed after it was checked |
| Malicious update | Harmful code arrives through the normal update channel. | trouble right after an update |
| Hardcoded secret | A password or key written into the code. | password in source code |
| Unsafe exception handling | Errors that show too much or let people through. | detailed error page, fails open |

## Below the apps

One flaw here touches everything on top.

| Term | Meaning | Clue words |
|---|---|---|
| OS-based | A flaw in the operating system itself. | every PC on one version |
| Virtualization | A flaw that lets an attacker leave one virtual machine and reach others. | breaks out, hypervisor |

## Too new to fix

Nobody has had a day to patch it.

| Term | Meaning | Clue words |
|---|---|---|
| Zero-day | Unknown to the maker, or so new that no fix exists. | no patch available yet |

## Easy to mix up

| Which one? | How to tell |
|---|---|
| Unsupported or unpatched | If a fix exists and nobody installed it, the system is unpatched. If no fix will ever come, it's unsupported. |
| Unpatched or zero-day | A zero-day has no fix yet. Unpatched means the fix is sitting there. |
| Unmanaged or rogue | An unmanaged device was approved and then forgotten. A rogue device was never approved. |
| Race condition or replay | A replay sends captured traffic again. In a race condition nothing was captured, and the second request simply arrived in the gap. |

## Check yourself

**1.** A hospital's scanner runs on an operating system whose maker ended support three years ago. The scanner's software won't run on anything newer. What should the hospital do for now?

A. Keep checking for a patch  B. Put it on its own separate network  C. Give it a longer password and move on  D. Connect it to email for alerts

<details><summary>Answer</summary>

**B. Put it on its own separate network.** If it can't be replaced yet, limit what can reach it.

- A: No patch is coming. That's what unsupported means.
- C: A password doesn't fix flaws in the system.
- D: That gives attackers another way to reach it.

</details>

**2.** A web server also has a file sharing service and a print service running. Nobody uses either one. What is the best fix?

A. Rename the two services  B. Block the web server  C. Turn both services off  D. Add more memory

<details><summary>Answer</summary>

**C. Turn both services off.** A service that isn't running can't be attacked, and its port closes too.

- A: They would still be listening under a new name.
- B: People need the web server.
- D: Memory has nothing to do with it.

</details>

**3.** When an online form breaks, visitors see the database name and a folder path. Which weakness is this?

A. Unsafe exception handling  B. Race condition  C. Virtualization  D. Unmanaged system

<details><summary>Answer</summary>

**A. Unsafe exception handling.** The error page tells attackers how the system is built.

- B: Nothing depended on timing.
- C: No virtual machine was escaped.
- D: The site isn't forgotten. It's handling errors badly.

</details>

There are more in [the video](https://youtu.be/WrFF4Q5JDes), and 30 in the [free practice test](https://infosecjobs.io/prep/security-plus/sample).
