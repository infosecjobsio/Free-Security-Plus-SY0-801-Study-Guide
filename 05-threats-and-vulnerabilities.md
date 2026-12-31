# 2.1 Threats and vulnerabilities

[Watch the video](https://youtu.be/cs4s7-WqoAA) | [Do the lab](labs/05-what-to-fix-first.md) | [Back to the guide](README.md)

**The big idea:** Why the highest score isn't always the first fix.

## Threat or vulnerability

One is the weakness. The other could use it.

| Term | Meaning | Clue words |
|---|---|---|
| Vulnerability | A weakness in software, settings, hardware or a process. | missing patch, no backup power |
| Threat | A person or an event that could act on that weakness and cause harm. | criminal group, storm |
| Risk | The chance of harm where the two meet. | how likely and how bad |

## Likelihood and impact

The two halves of a risk.

| Term | Meaning | Clue words |
|---|---|---|
| Likelihood | How probable it is that a threat acts on the weakness. | chance, probable |
| Impact | How much damage it would do if it did. | lost money, downtime, exposed records |

## Threat intelligence

What you know about attackers and where you learned it.

| Term | Meaning | Clue words |
|---|---|---|
| Open source | Public information like security news and vendor advisories. Also called OSINT. | public, anyone can read it |
| Commercial | Paid or private services. | proprietary, closed |
| Sharing groups | Companies in one industry warn each other. | same industry |
| Dark web | Hidden sites where stolen data is often traded. | needs special software |
| Internal | Your own logs and past incidents. | your own records |
| Threat feed | A steady stream of bad addresses, site names and file hashes. Feeds go stale, so check and tune them. | automatic, machine readable |

## Vulnerability types

The type tells you what kind of fix it needs.

| Term | Meaning | Clue words |
|---|---|---|
| Software flaw | A bug in the code. A patch repairs it. | bug, outdated add-on |
| Misconfiguration | A default or wrong setting. Someone has to go in and change it. | default password |
| Firmware | A weakness in the low-level code built into a device. | built into the device |
| Process weakness | A step nobody does, like checking who still has access. | no access review |

## CVE and CVSS

One names the flaw. The other rates it.

| Term | Meaning | Clue words |
|---|---|---|
| CVE | One public ID for one known flaw: the letters CVE, a year and a number. | standard identifier |
| CVSS | A severity score from 0 to 10. The base score rates the flaw itself and not your setup. | severity, base score |
| Score bands | Low is 0.1 to 3.9. Medium is 4.0 to 6.9. High is 7.0 to 8.9. Critical is 9.0 and up. | critical starts at 9.0 |

## What to fix first

No team can get to everything at once.

| Term | Meaning | Clue words |
|---|---|---|
| Prioritization | Start with the severity score. Then ask if the flaw is being attacked, if attackers can reach it and what it protects. | actively exploited, internet facing |

## Easy to mix up

| Which one? | How to tell |
|---|---|
| Threat or vulnerability | The attacker or the storm is the threat. The missing patch is the vulnerability. Wrong answers often swap the two. |
| CVE or CVSS | CVE names a flaw so every tool means the same one. CVSS rates how severe that flaw is. |
| Source or feed | A source is where intelligence comes from. A feed is how it reaches your tools. |
| Highest score or first fix | The base score is the same for everyone. A lower score goes first when attackers can reach that system and are already using the flaw. |

## Check yourself

**1.** A clinic keeps its records on a server in a basement that floods easily, and a hurricane is heading for the town. Which of these is the threat?

A. The basement server room  B. The hurricane  C. The lost records  D. The odds of a flood

<details><summary>Answer</summary>

**B. The hurricane.** A threat is a person or an event that could act on a weakness and cause harm. Here it's an event.

- A: A room that floods easily is the weakness, so it's the vulnerability.
- C: Losing the records is the damage. That's impact.
- D: The odds that it happens are the likelihood.

</details>

**2.** A hotel group wants its firewall to block newly reported bad addresses all day long with nobody typing them in. What should it connect to the firewall?

A. A CVE record  B. A vulnerability scanner  C. A monthly intelligence report  D. A threat feed

<details><summary>Answer</summary>

**D. A threat feed.** A feed is a steady stream of warning signs in a format that tools can act on.

- A: A CVE record names one flaw. It isn't a list of addresses to block.
- B: A scanner looks for weaknesses in your own systems.
- C: A report is written for people to read. The firewall can't act on it by itself.

</details>

**3.** A scanner, a vendor notice and a news story each describe a flaw in their own words. The team wants to know if all three mean the same one. What should it compare?

A. The CVSS scores  B. The dates they came out  C. The CVE IDs  D. The servers they mention

<details><summary>Answer</summary>

**C. The CVE IDs.** Each publicly known flaw gets one ID, so a match means it's the same flaw.

- A: Two different flaws can have the same score.
- B: Reports about one flaw can come out on different days.
- D: That shows where a flaw was found. It doesn't show which flaw it is.

</details>

There are more in [the video](https://youtu.be/cs4s7-WqoAA), and 30 in the [free practice test](https://infosecjobs.io/prep/security-plus/sample).
