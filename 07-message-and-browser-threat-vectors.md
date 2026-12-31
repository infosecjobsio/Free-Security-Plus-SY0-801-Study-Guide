# 2.3 Message and browser threat vectors

[Watch the video](https://youtu.be/pCEx9ps0v0Y) | [Do the lab](labs/07-take-a-message-apart.md) | [Back to the guide](README.md)

**The big idea:** How an attack arrives by chat, file or web page.

## The way in

Name the path and not the trick.

| Term | Meaning | Clue words |
|---|---|---|
| Threat vector | The path a threat takes to reach its target. | email, file, website |
| Source | Where the threat begins. | outside account |
| APT | Advanced persistent threat: a skilled group that gets in and stays hidden. | undetected for months |

## Message-based

The threat arrives as a message.

| Term | Meaning | Clue words |
|---|---|---|
| Email | Can carry a link, a file and a familiar name all at once. | attachment and a link |
| SMS | Plain text messaging over the mobile network. | text message |
| RCS | The newer texting standard with read receipts, typing indicators and big files. | read receipt, typing |
| Instant messaging | Real-time chat, mostly one to one. | chat app |
| Collaboration tools | Team workspaces with chat, channels, files and meetings. | channel, outside guest |

## Image-based

The threat hides in a picture.

| Term | Meaning | Clue words |
|---|---|---|
| QR code | A web address that people can't read. | poster, parking sign |
| Embedded content | A picture or object inside a message. One hidden pixel can report back. | all picture, tracking pixel |
| CAPTCHA | A human check that attackers misuse. | asks you to run a command |

## Attachment-based

No file type is safe because it looks plain.

| Term | Meaning | Clue words |
|---|---|---|
| Embedded macro | A small program inside an office file. | enable content |
| RTF | Can't hold macros but can carry embedded objects. | rich text file |
| PDF | Looks like a fixed page but holds links, forms and scripts. | button in a document |

## Browser-based

Most work happens here, so attackers aim here too.

| Term | Meaning | Clue words |
|---|---|---|
| Extension | An add-on the user installed. | broad permissions |
| JavaScript | Code that runs inside the page itself. | script added to a page |
| Password manager | One vault with every password in it. | master password |
| Cookie | Data a site stores in your browser. | the container |
| Session token | Proof that you already signed in. | no password, no prompt |

## Easy to mix up

| Which one? | How to tell |
|---|---|
| Vector or trick | Email is the vector. Phishing is the trick that travels along it. |
| SMS or RCS | SMS is plain text. Read receipts, typing indicators and large files mean RCS. |
| Extension or JavaScript | If the user installed it, it's an extension. If it runs inside the page, it's JavaScript. |
| Password or session token | A stolen password still has to pass the second factor. A stolen session token skips both. |

## Check yourself

**1.** Investigators find that a skilled group has been inside a shipbuilder's network since last spring, moving slowly and leaving several hidden ways back in. What is this called?

A. An embedded macro  B. A session token  C. An advanced persistent threat  D. An unskilled attacker

<details><summary>Answer</summary>

**C. An advanced persistent threat.** They're skilled, they stay hidden for months and they have a goal.

- A: That's a program inside an office file.
- B: That's proof of a sign-in.
- D: Staying unseen that long takes skill.

</details>

**2.** A web page says to prove you're human by copying a line of text and running it on your computer. What should the user do?

A. Run it because the page looks official  B. Run it in a different browser  C. Turn off the pop-up blocker  D. Close the page because a real check never asks that

<details><summary>Answer</summary>

**D. Close the page because a real check never asks that.** It's a fake CAPTCHA that tricks people into running harmful code.

- A: A fake check is made to look official.
- B: The command does the same harm from any browser.
- C: Pop-ups aren't the problem.

</details>

**3.** A company rolls out a password manager. Which step matters most for protecting the vault?

A. Turning off autofill  B. A short PIN that's easy to remember  C. Sharing one login across the team  D. A long master passphrase with a second factor

<details><summary>Answer</summary>

**D. A long master passphrase with a second factor.** Whoever opens the vault gets every password, so the master login needs the strongest protection.

- A: Autofill helps, since it won't fill in a look-alike site.
- B: A short PIN is easy to guess.
- C: Then one leak exposes everyone.

</details>

There are more in [the video](https://youtu.be/pCEx9ps0v0Y), and 30 in the [free practice test](https://infosecjobs.io/prep/security-plus/sample).
