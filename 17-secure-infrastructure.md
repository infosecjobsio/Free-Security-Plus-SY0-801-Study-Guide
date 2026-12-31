# 3.2 Secure infrastructure

[Watch the video](https://youtu.be/rWXJcwkSnnc) | [Do the lab](labs/17-draw-a-threat-model.md) | [Back to the guide](README.md)

**The big idea:** Where each device belongs, who gets in and what happens when a tool breaks.

## Where things sit

Put public machines in the middle and records behind them.

| Term | Meaning | Clue words |
|---|---|---|
| Security zone | A part of the network that needs one level of protection. | controlled crossing |
| Screened subnet | Holds what the public has to reach. Also called a DMZ. | public web server |
| Attack surface | Every place an attacker could try. | unused service, old test page |
| Diversity | Products from different makers. | two firewall vendors |

## Zero Trust

Being on the network proves nothing.

| Term | Meaning | Clue words |
|---|---|---|
| User authentication | Checks the person. | password and a code |
| Inventory | The list of devices the company knows. | unknown laptop |
| Device health | The condition a device is in right now. | missing updates |
| Application access | Opens one approved program at a time. | can't see the others |

## Getting in from outside

Protect the trip and limit the arrival.

| Term | Meaning | Clue words |
|---|---|---|
| VPN | An encrypted tunnel that ends at the company gateway. | remote access |
| SSE | Security checks from the cloud, one application at a time. | staff everywhere, cloud apps |
| SASE | The same checks plus the network that links offices. | adds networking |

## Special traffic

Each one needs its own protection.

| Term | Meaning | Clue words |
|---|---|---|
| End-to-end encryption | Only the people in the chat can read it. | provider can't read it |
| SFTP and FTPS | Secure file transfer. SFTP runs over SSH and FTPS adds TLS. | replaces plain FTP |
| Out-of-band management | A separate network for reaching your gear. | works during an outage |

## Accounts

Give enough to do the work and nothing extra.

| Term | Meaning | Clue words |
|---|---|---|
| Least privilege | Only the access a role needs. | only what's needed |
| Privilege creep | Old permissions that pile up. | changed roles |
| Group managed service account | Windows changes the password by itself. | gMSA, several servers |

## Easy to mix up

| Which one? | How to tell |
|---|---|
| Fail-open or fail-closed | Look at what's being protected. For secrets, lean toward closed. For people's safety, lean toward open. |
| VPN or SSE | A VPN brings you into the network. SSE connects you to one approved application. |
| SFTP or FTPS | SFTP runs over SSH. FTPS is the old protocol with TLS added. |
| Inventory or health | An unknown laptop fails the inventory check. A known laptop with missing updates fails the health check. |

## Check yourself

**1.** A theater sells tickets through its own web server, which reads from a seat database. Where should each one go?

A. Both in the screened subnet  B. The web server in the screened subnet and the database inside  C. Both on the inside  D. The database in the screened subnet and the web server inside

<details><summary>Answer</summary>

**B. The web server in the screened subnet and the database inside.** The public has to reach the web server, and a firewall still guards the database.

- A: Then nothing stands between a hacked web server and the database.
- C: Then the public would have to come all the way in.
- D: That puts the records where attackers can reach them.

</details>

**2.** A company has closed its offices. Its staff work from home and all of its apps are in the cloud. What usually fits best for protecting access?

A. A larger firewall at the old office  B. Plain FTP  C. Security Service Edge  D. A second VPN gateway

<details><summary>Answer</summary>

**C. Security Service Edge.** The checks run in the cloud and connect people to one approved app at a time.

- A: Traffic would have to detour through an empty building.
- B: That sends even the password in readable text.
- D: It would still send everyone through a box at one place.

</details>

**3.** A company wants to be sure that customer records stay protected even if the firewall in front of them crashes. Which setting should it choose?

A. Fail-closed  B. Fail-open  C. Split traffic  D. Factory default

<details><summary>Answer</summary>

**A. Fail-closed.** Everything is blocked, so nothing leaks while it's down.

- B: That lets everything through unchecked.
- C: That doesn't say what happens in a crash.
- D: Then nobody has made the choice.

</details>

There are more in [the video](https://youtu.be/rWXJcwkSnnc), and 30 in the [free practice test](https://infosecjobs.io/prep/security-plus/sample).
