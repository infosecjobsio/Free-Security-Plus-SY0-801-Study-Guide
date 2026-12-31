# 2.5 Phishing and signs of compromise

[Watch the video](https://youtu.be/SwHlkhS5Uj4) | [Do the lab](labs/14-read-a-sign-in-log.md) | [Back to the guide](README.md)

**The big idea:** The clues that say someone is already inside.

## Phishing by target

The closer the aim, the more exact the name.

| Term | Meaning | Clue words |
|---|---|---|
| Phishing | One fake message sent to many people. | everyone got it |
| Spear phishing | Written for one person or team with real details. | names, projects |
| Whaling | Aimed at a senior executive. | chief, board |

## Phishing by channel

How it arrives decides the name.

| Term | Meaning | Clue words |
|---|---|---|
| Smishing | By text message. | SMS |
| Quishing | By QR code. | scan this code |
| Vishing | By phone call or voicemail. | caller |
| Impersonation | Pretends to be a known person or role. | boss, help desk |
| Deepfake | AI makes the voice, video or image itself. | cloned voice |

## Clues in files and logs

Evidence that something happened.

| Term | Meaning | Clue words |
|---|---|---|
| Hash | A fingerprint of a file. A match means it's the same file. | known-bad file |
| IP address and domain | Where the system connected. | on a threat feed |
| Malicious process | A program with an odd name or an odd parent. | spreadsheet opens a command window |
| File system artifact | A trace left on the disk. | big zip in a temp folder |
| Plaintext string | Readable text inside a suspicious file. | web address in the code |
| Log manipulation | Someone deleted or edited the record. | gap in the log |
| Resource consumption | Far more use than normal. | maxed out all night |

## Clues in sign-ins

Who signed in, where and when.

| Term | Meaning | Clue words |
|---|---|---|
| Account lockout | Too many wrong passwords. | a wave of locked accounts |
| Impossible travel | Two places too far apart for the time between them. | another continent |
| Concurrent sessions | One account signed in twice at once. | two active sessions |

## Credential attacks

Going after the login itself.

| Term | Meaning | Clue words |
|---|---|---|
| User enumeration | Finds out which accounts are real. | different error messages |
| Brute force | Many passwords on one account. | one account, lockout |
| Password spraying | One common password on many accounts. | one failure each |
| MFA bypass | Gets past the second factor without passing it. | dozens of prompts |

## Easy to mix up

| Which one? | How to tell |
|---|---|
| Brute force or password spraying | Many guesses on one account is brute force. One guess on many accounts is spraying, and it rarely locks anyone out. |
| Vishing or deepfake | A phone call is vishing. If the question is about a voice that was generated, it's a deepfake. |
| Impossible travel or concurrent sessions | Concurrent sessions only need two at once. Impossible travel needs the distance. |
| Spear phishing or whaling | Both are aimed. It's whaling only when the target is a senior leader. |

## Check yourself

**1.** Forty thousand people get the same email about a locked streaming account. Which attack is this?

A. Whaling  B. Vishing  C. Spear phishing  D. Phishing

<details><summary>Answer</summary>

**D. Phishing.** The same message went to everyone.

- A: No executive was singled out.
- B: It didn't come by phone.
- C: Nothing in it was written for one person.

</details>

**2.** A file on a laptop has the same fingerprint as a known piece of malware. Which indicator is this?

A. Hash  B. Timestamp  C. Domain  D. Account lockout

<details><summary>Answer</summary>

**A. Hash.** The same hash means the same contents, so it's the same malware.

- B: That's a date and time.
- C: That's a name such as a web address.
- D: That comes from wrong passwords.

</details>

**3.** A sign-in page says "unknown email" for one address and "wrong password" for another. What does this help an attacker do?

A. Find out which accounts exist  B. Change the log  C. Skip the second factor  D. Clone a voice

<details><summary>Answer</summary>

**A. Find out which accounts exist.** The two messages tell real accounts apart from made-up ones.

- B: The page doesn't touch the log.
- C: The second factor still stands.
- D: That takes a recording.

</details>

There are more in [the video](https://youtu.be/SwHlkhS5Uj4), and 30 in the [free practice test](https://infosecjobs.io/prep/security-plus/sample).
