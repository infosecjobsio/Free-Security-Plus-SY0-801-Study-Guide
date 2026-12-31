# 4.1 Hardening and honeypots

[Watch the video](https://youtu.be/MnDwNrD-hhw) | [Do the lab](labs/22-tripwire-and-honeypot.md) | [Back to the guide](README.md)

**The big idea:** Give an attacker less to use and leave bait that gives them away.

## Lock the machine down

Remove what it doesn't need.

| Term | Meaning | Clue words |
|---|---|---|
| Sandboxing | Runs a file in an isolated space and watches it. | opened somewhere safe first |
| Hardening | Removes or switches off whatever isn't needed. | unused ports, default passwords |
| Secure baseline | The written setup every machine should match. | compare with |
| Configuration drift | Machines slowly move away from the baseline. | no two are the same |

## System tools

Know which one belongs to which system.

| Term | Meaning | Clue words |
|---|---|---|
| Group Policy | Pushes settings to many Windows computers. | hundreds of Windows PCs |
| SELinux | A central policy that even a file's owner can't override. | Linux, mandatory access control |
| MDM | Sets rules on phones and can erase them from a distance. | lost phone |

## What may run

Think about who has to write the list.

| Term | Meaning | Clue words |
|---|---|---|
| Allow list | Approved programs run and everything else is blocked. | only these programs |
| Block list | Forbidden programs are blocked and everything else runs. | known bad |

## How far they get

One limits the account and the other limits the machine.

| Term | Meaning | Clue words |
|---|---|---|
| Access control list | Names who may read, change or run something. | people and permissions |
| Segmentation | Rules between parts of a network. | can't reach the next computer |
| Lateral movement | Going from one machine to the next. | looks for other machines |

## Bait

Normal work never touches it, so its alarms are rarely false.

| Term | Meaning | Clue words |
|---|---|---|
| Honeyfile | One fake file. | opened |
| Honeypot | One fake system. | fake server |
| Honeynet | Several honeypots connected together. | fake network |
| Honeytoken | A fake key or record. | used somewhere |
| Canary account | A login that belongs to nobody. | sign-in attempt |

## Easy to mix up

| Which one? | How to tell |
|---|---|
| Allow list or block list | An allow list stops programs nobody has heard of yet. A block list only stops the ones on it. |
| Honeyfile or honeytoken | A honeyfile raises an alert when it's opened. A honeytoken raises one when it's used. |
| Access control or segmentation | Access control is about what an account may open. Segmentation is about which machines can reach each other. |
| Group Policy or SELinux | Group Policy is for Windows. SELinux is for Linux. |

## Check yourself

**1.** A mail system opens each attachment in an isolated space for a few minutes and watches what it does. What is this?

A. Segmentation  B. Hardening  C. Application control  D. Sandboxing

<details><summary>Answer</summary>

**D. Sandboxing.** The file runs where it can't touch anything real.

- A: That divides a network.
- B: That removes what a machine doesn't need.
- C: That decides which programs may start.

</details>

**2.** A museum's ticket machines should run one program and nothing else, even if something brand new turns up. What should it use?

A. A block list  B. An allow list  C. A honeyfile  D. Configuration drift

<details><summary>Answer</summary>

**B. An allow list.** Whatever isn't approved doesn't run, no matter how new it is.

- A: A new program wouldn't be on it.
- C: That raises an alert and stops nothing.
- D: That's a problem and not a control.

</details>

**3.** A team builds four fake servers that are connected and look like a small office network. What is this?

A. A honeynet  B. A honeytoken  C. A honeyfile  D. A canary account

<details><summary>Answer</summary>

**A. A honeynet.** Several honeypots connected together make a honeynet.

- B: That's a fake key or record.
- C: That's one fake file.
- D: That's a login nobody uses.

</details>

There are more in [the video](https://youtu.be/MnDwNrD-hhw), and 30 in the [free practice test](https://infosecjobs.io/prep/security-plus/sample).
