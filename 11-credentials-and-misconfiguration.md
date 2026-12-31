# 2.4 Credentials and misconfiguration

[Watch the video](https://youtu.be/nuNyZliFViM) | [Do the lab](labs/11-secrets-and-stale-logins.md) | [Back to the guide](README.md)

**The big idea:** How an old login or one wrong setting opens the door.

## Keys and logins

Protection that looks fine and isn't.

| Term | Meaning | Clue words |
|---|---|---|
| Cryptographic vulnerability | Old algorithms, short keys or badly handled keys. | weak cipher, deprecated protocol |
| Stale credentials | Logins and keys that nobody keeps track of. Also called unmanaged. | former employee still signs in |
| Identity provider | Signs you in once for many apps, so one takeover exposes them all. | single sign-on |

## Things IT didn't approve

Hardware or a service.

| Term | Meaning | Clue words |
|---|---|---|
| Rogue device | Hardware on the network without permission. | unknown access point |
| Shadow IT | An app or service a team started using without telling IT. | own cloud account |

## Devices and assistants

Newer places to attack.

| Term | Meaning | Clue words |
|---|---|---|
| Low-powered wireless | Small battery radios that often skip encryption. | shelf sensors, default code |
| Large language model | A chatbot or assistant connected to your data. | tells you too much |
| Mobile device | Phones and tablets that go everywhere. | lost phone, unofficial app |

## Settings and storage

Nothing is broken. It's just set up wrong.

| Term | Meaning | Clue words |
|---|---|---|
| Misconfiguration | A wrong or default setting. | factory account, logging off |
| Public repository | Code anyone can read. Deleted files stay in its history. | key in public code |
| Public object storage | A cloud bucket that opens with no sign-in. | anyone with the address |

## Easy to mix up

| Which one? | How to tell |
|---|---|
| Rogue device or shadow IT | Hardware plugged in without permission is a rogue device. An app or service nobody approved is shadow IT. |
| Stale credentials or unmanaged system | One is a forgotten login. The other is a forgotten device. |
| Misconfiguration or a closer match | Misconfiguration fits almost anything, so pick the more specific term when one is offered. |
| Public repository or hardcoded secret | If the question is about where the key leaked, it's the repository. If it's about a key written into code, it's a hardcoded secret. |

## Check yourself

**1.** A clinic encrypts its backups, but an auditor says the cipher was officially retired years ago. Which weakness is this?

A. Misconfiguration  B. Shadow IT  C. Cryptographic vulnerability  D. Public object storage

<details><summary>Answer</summary>

**C. Cryptographic vulnerability.** Encryption is only as strong as its method, and this one is outdated.

- A: A more specific term fits better here.
- B: Nobody adopted an unapproved tool.
- D: Nothing says the backups are open to the public.

</details>

**2.** A sales team pays for an online notes app with a company card and stores client details in it. IT learns about it from the card statement. Which term fits?

A. Rogue device  B. Stale credentials  C. Public repository  D. Shadow IT

<details><summary>Answer</summary>

**D. Shadow IT.** It's a service people adopted for work without telling IT.

- A: No hardware was plugged in.
- B: The logins are new and in use.
- C: That's a place where code is shared.

</details>

**3.** A developer deletes a file with a password from a public repository ten minutes after posting it. What still has to be done?

A. Nothing because the file is gone  B. Change the password  C. Rename the repository  D. Post the file again without the password

<details><summary>Answer</summary>

**B. Change the password.** Someone may already have copied it, and the history still shows it.

- A: The old version is still in the history.
- C: The history comes along with it.
- D: The first version would still be there.

</details>

There are more in [the video](https://youtu.be/nuNyZliFViM), and 30 in the [free practice test](https://infosecjobs.io/prep/security-plus/sample).
