# 4.1 Email and endpoint security

[Watch the video](https://youtu.be/4Q0NAkaEK8I) | [Do the lab](labs/24-read-the-headers.md) | [Back to the guide](README.md)

**The big idea:** How to prove who sent a message, catch what slips through and keep files from leaving.

## Who sent it

Four records that a domain's owner publishes.

| Term | Meaning | Clue words |
|---|---|---|
| SPF | A list of the servers allowed to send. | permitted servers |
| DKIM | A digital signature on the message. | signed, unchanged |
| DMARC | The domain that passed has to match the From line. It also says what to do on a failure. | none, quarantine, reject |
| BIMI | Shows the company's logo. It blocks nothing. | logo in the inbox |

## On the computer

Each one sees more than the last.

| Term | Meaning | Clue words |
|---|---|---|
| Antivirus | Compares files with known bad ones. | known malware |
| EDR | Records behavior on a computer and can cut it off. | isolate one laptop |
| XDR | Connects email, computers, cloud and network. | joined into one case |

## What goes out

Filter the web and watch the files.

| Term | Meaning | Clue words |
|---|---|---|
| Centralized proxy | One server that all office traffic passes through. | one place for the rules |
| Agent-based filter | Software on each laptop. | hotels and trains |
| Reputation | A score for a site. | brand-new site |
| DLP | Data loss prevention. Stops sensitive files from leaving. | confidential file blocked |

## In the code

Stop the mistake before customers meet it.

| Term | Meaning | Clue words |
|---|---|---|
| Secrets scanning | Finds keys and passwords in a repository. | key in the code |
| Input validation | Checks what a user types before using it. | SQL injection |
| Secure cookies | Secure, HttpOnly and SameSite protect a signed-in session. | stolen session |
| Static analysis | Reads the code without running it. | never started |
| Dynamic analysis | Tests the program while it runs. | running |
| Code signing | Proves who published a program and that nobody changed it. | publisher |

## Easy to mix up

| Which one? | How to tell |
|---|---|
| SPF or DKIM | SPF is a list of servers. DKIM is a signature on the message. |
| EDR or XDR | EDR concentrates on the computer. XDR adds email, cloud and network. |
| Proxy or agent | An office proxy covers the office. An agent travels with the laptop. |
| Static or dynamic | Static reads the code. Dynamic runs the program. |

## Check yourself

**1.** A gym's newsletters come from an outside mailing service and keep landing in spam, because that service's servers aren't on the gym's list. Which record needs an update?

A. BIMI  B. DLP  C. SPF  D. EDR

<details><summary>Answer</summary>

**C. SPF.** It lists the servers allowed to send mail for the domain.

- A: That shows a logo.
- B: That watches files leaving.
- D: That watches behavior on computers.

</details>

**2.** A tool on a laptop notices that a spreadsheet started a command window and cuts the laptop off from the network. Which tool is it?

A. Antivirus  B. SPF  C. Code signing  D. EDR

<details><summary>Answer</summary>

**D. EDR.** It watches behavior on the computer and can respond.

- A: It mostly compares files with known bad ones.
- B: That's a list of mail servers.
- C: That proves who published a program.

</details>

**3.** A form asks for a number of tickets. Someone types a database command, and the server refuses it. What did the server do?

A. Input validation  B. Code signing  C. Dynamic analysis  D. Secrets scanning

<details><summary>Answer</summary>

**A. Input validation.** It checked that the entry was the expected kind before using it.

- B: That's a signature on finished software.
- C: That's a test of a running program.
- D: That looks for keys in code.

</details>

There are more in [the video](https://youtu.be/4Q0NAkaEK8I), and 30 in the [free practice test](https://infosecjobs.io/prep/security-plus/sample).
