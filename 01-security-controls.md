# 1.1 Security Controls

[Watch the video](https://youtu.be/LjrcBK42dM4) | [Do the lab](labs/01-find-your-controls.md) | [Back to the guide](README.md)

**The big idea:** no single control is perfect, so you stack several. Every control gets two labels: what it is (category) and what it does (type).

## Defense in depth

Several layers of security, so one failure isn't the end. Think building, network, device, application and data.

**On the exam:** a company adds several different controls in different places. The answer is defense in depth, not the name of one of the controls.

## The CIA triad

| Goal | What it means | Classic tools | Clue words |
|---|---|---|---|
| Confidentiality | Only authorized people can see it | Encryption | leaked, seen, stolen |
| Integrity | It hasn't been changed when it shouldn't be | Hashing | changed, altered |
| Availability | It's there when people need it | Backups, failover, redundant servers | down, locked, can't be reached |

**Watch out:** ransomware hits availability first, because nobody can open the files. If the files were copied too, confidentiality is hit as well.

## AAA and non-repudiation

| Term | The question it answers | Example |
|---|---|---|
| Authentication | Who are you? | Password, phone code, fingerprint |
| Authorization | What can you do? | Which folders you can open |
| Accounting | What did you do? | Logs |
| Non-repudiation | Can you deny it? | A digital signature |

**Watch out:** a hash shows that something didn't change. It can't prove who sent it. A digital signature does both.

## Zero Trust and least privilege

| Term | Meaning | Clue words |
|---|---|---|
| Zero Trust | Check every request, wherever it comes from | never trust, always verify |
| Least privilege | Only the access the role needs | only what the job requires |

**Watch out:** if the question is about how much access one account has, it's least privilege and not Zero Trust.

## The four control categories

| Category | Ask yourself | Examples |
|---|---|---|
| Technical (logical) | Is a machine enforcing it? | Firewall, encryption, MFA |
| Managerial (administrative) | Is a document deciding it? | Policy, risk assessment |
| Operational | Is a person carrying it out? | Guard patrol, backups, training |
| Physical (environmental) | Does it guard a physical space? | Fence, lock, badge reader, fire suppression |

## The six control types

| Type | What it does | Example |
|---|---|---|
| Directive | Tells people what to do | "Authorized staff only" |
| Deterrent | Discourages the attempt | "Violators will be prosecuted" |
| Preventive | Stops it as it happens | Badge lock |
| Detective | Notices it but doesn't stop it | Alarm, logs |
| Corrective | Fixes things afterward | Restoring from backup |
| Compensating | Stands in when the normal control can't be used | Isolating an old machine that can't do MFA |

**Watch out:** some controls fit two types. A visible camera discourages and records. The purpose given in the question decides.

## Check yourself

**1.** An accounting firm finds that someone edited the amounts on several paid invoices. No data left the company and every system stayed online. Which goal was hit?

A. Confidentiality  B. Integrity  C. Availability  D. Accounting

<details><summary>Answer</summary>

**B. Integrity.** The data was changed when it shouldn't have been. Nothing leaked and nothing went down.

</details>

**2.** A factory machine can't run antivirus, so the company moves it to its own network and watches the traffic. Which control type is this?

A. Preventive  B. Directive  C. Corrective  D. Compensating

<details><summary>Answer</summary>

**D. Compensating.** The normal control can't be used, so something else stands in for it. Isolation does help prevent attacks, but the reason given in the question is that the usual control won't work.

</details>

**3.** What are the category and type of a written policy that says staff must lock their screens?

A. Technical and preventive  B. Managerial and directive  C. Operational and detective  D. Physical and deterrent

<details><summary>Answer</summary>

**B. Managerial and directive.** It's a document, so it's managerial. It tells people what to do, so it's directive. If the computer locked itself, that would be technical and preventive.

</details>

There are three more in [the video](https://youtu.be/LjrcBK42dM4), and 30 in the [free practice test](https://infosecjobs.io/prep/security-plus/sample).
