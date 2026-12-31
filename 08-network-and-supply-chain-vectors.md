# 2.3 Network and supply chain vectors

[Watch the video](https://youtu.be/GHjXpaHPVAI) | [Do the lab](labs/08-catch-a-tampered-update.md) | [Back to the guide](README.md)

**The big idea:** How attackers get in through your gear, your remote access and your vendors.

## Network-based

The gear and connections that carry everyone's traffic.

| Term | Meaning | Clue words |
|---|---|---|
| Infrastructure devices | Routers, switches, firewalls and access points. | admin page open to the internet |
| Virtualized devices | Many servers on one host, all run from one console. | hijacked management console |
| Session key | A temporary key that scrambles one connection. | recorded traffic unlocked |

## Remote access

Built to let people in, so a stolen login works too.

| Term | Meaning | Clue words |
|---|---|---|
| Remote desktop | See and control a whole computer from somewhere else. | full desktop from home |
| VNC | Screen sharing that's often set up with a weak password or none. | no password |
| VPN | An encrypted tunnel into the network. It trusts the login, so a stolen login gets in too. | stolen tunnel login |

## Endpoint-based

Any device where people work or data is stored.

| Term | Meaning | Clue words |
|---|---|---|
| Mobile devices and tablets | They travel, get lost and stay signed in. | left in a taxi |
| Workstation | The desktop or laptop people use all day. | email and browsing |
| Server | Hands out files and apps to everyone else. | file server |
| Trusted device | Already approved, so it skips checks. | skips the extra sign-in |
| Living off the land | The system's own admin tools in an attacker's hands. | no malware found |

## Supply chain-based

A business you rely on becomes the way in.

| Term | Meaning | Clue words |
|---|---|---|
| Managed service provider | Runs IT for many customers at once. | outside IT company |
| Logistic provider | Moves and stores goods on the way to you. | tampered in transit |
| SaaS provider | Runs an app you use over the internet. | cloud app breach |
| Third-party provider | Any other outside company with access. | payroll firm |

## External media

The threat arrives on something you plug in.

| Term | Meaning | Clue words |
|---|---|---|
| Malicious USB | A drive with harmful files, or a gadget that acts like a keyboard. | found in the parking lot |

## Easy to mix up

| Which one? | How to tell |
|---|---|
| Session key or session token | A session key encrypts traffic between two systems. A session token proves you're signed in to a website. |
| VPN or remote desktop | The VPN gets you into the network. Remote desktop controls one computer's screen. |
| Built-in tools or living off the land | The tools are just there. Living off the land means an attacker uses them to blend in. |
| Technical path or supplier | If the question asks where the attack came from and it came through a company you trust, the answer is supply chain. |

## Check yourself

**1.** A scan shows that a branch office router still has its setup password and that its settings page opens from anywhere. Which vector is this?

A. Session keys  B. Infrastructure devices  C. Trusted devices  D. Workstations

<details><summary>Answer</summary>

**B. Infrastructure devices.** Routers, switches, firewalls and access points are infrastructure devices.

- A: No traffic was captured or unlocked.
- C: Nothing was skipped because a device was approved.
- D: That's a desktop or laptop people work on.

</details>

**2.** A laptop was approved for the internal network two years ago and has skipped every check since. An attacker takes it over and reaches the payroll system. Which vector is this?

A. Infrastructure devices  B. Logistic provider  C. Malicious USB  D. Trusted devices

<details><summary>Answer</summary>

**D. Trusted devices.** The attacker inherited the trust that the laptop already had.

- A: A laptop doesn't carry other people's traffic.
- B: No delivery company was involved.
- C: Nothing was plugged in.

</details>

**3.** One break-in at a small IT support company lets attackers into forty of its customers. Why is this kind of company such a good target?

A. It builds the routers they all use  B. It has admin rights at many clients  C. It never needs a password  D. It ships hardware to all of them

<details><summary>Answer</summary>

**B. It has admin rights at many clients.** A managed service provider often has administrator access in dozens of places at once.

- A: It looks after equipment. It doesn't build it.
- C: It does use passwords, and a stolen one is often the way in.
- D: That would be a logistic provider.

</details>

There are more in [the video](https://youtu.be/GHjXpaHPVAI), and 30 in the [free practice test](https://infosecjobs.io/prep/security-plus/sample).
