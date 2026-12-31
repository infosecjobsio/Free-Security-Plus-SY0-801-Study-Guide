# Easy to Mix Up

[Back to the guide](README.md)

Terms that are easy to confuse, from all 24 lessons. Cover the right column and explain the difference out loud. Good for the last few days before the exam.

## Domain 1

General Security Concepts

### [1.1 Security Controls](01-security-controls.md)

| Which one? | How to tell |
|---|---|
| Category or type | The category is what the control is, like physical. The type is what it does, like detective. |
| Deterrent or preventive | A deterrent makes someone think twice. A preventive control stops them even if they try. |
| Corrective or compensating | Corrective fixes things after something happened. Compensating stands in when the usual control isn't possible. |
| Authentication or authorization | Authentication proves who you are. Authorization decides what you may do. |

### [1.2 Change Management](02-change-management.md)

| Which one? | How to tell |
|---|---|
| Backout or fail forward | Backing out returns to the old version. Failing forward fixes the new one where it stands. |
| Owner or stakeholder | The owner answers for the change. A stakeholder is anyone it affects. |
| Maintenance window or downtime | The window is the time you planned for the work. Downtime is when people can't use the system. |
| Impact analysis or test results | Impact analysis is what could happen. Test results are what did happen when you tried it. |

### [1.3 PKI and certificates](03-pki-and-certificates.md)

| Which one? | How to tell |
|---|---|
| CRL or CSR | A CRL is a list of canceled certificates. A CSR is a request for a new one. |
| Revoked or expired | An expired certificate ran out on its date. A revoked one was canceled early on purpose. |
| Self-signed or not encrypted | A self-signed certificate still encrypts. The problem is that nobody outside vouches for it. |
| Root or self-signed site | Both sign themselves. The root is trusted because it was put in the trust store on purpose. |

### [1.3 Encryption and hashing](04-encryption-and-hashing.md)

| Which one? | How to tell |
|---|---|
| Hashing or encryption | Encryption has a key and is meant to be undone. A hash has no key and can't be turned back. |
| Sign or lock | Sign with your own private key. Lock a message with the recipient's public key. |
| TPM or HSM | A TPM is a chip in one computer. An HSM is a separate device that serves many. |
| Salt or key | A key has to stay secret. A salt only has to be different for every password. |

## Domain 2

Threats Vulnerabilities and Attacks

### [2.1 Threats and vulnerabilities](05-threats-and-vulnerabilities.md)

| Which one? | How to tell |
|---|---|
| Threat or vulnerability | The attacker or the storm is the threat. The missing patch is the vulnerability. Wrong answers often swap the two. |
| CVE or CVSS | CVE names a flaw so every tool means the same one. CVSS rates how severe that flaw is. |
| Source or feed | A source is where intelligence comes from. A feed is how it reaches your tools. |
| Highest score or first fix | The base score is the same for everyone. A lower score goes first when attackers can reach that system and are already using the flaw. |

### [2.2 Threat actors and motivations](06-threat-actors-and-motivations.md)

| Which one? | How to tell |
|---|---|
| Insider or competitor | The person who walks out with the files is the insider. The company that gains from them is the competitor. |
| Extortion or financial | If they threaten harm until they're paid, it's extortion. Selling what they stole is financial. |
| Hacktivist or terrorist | A hacktivist embarrasses a target to draw attention. A terrorist uses the fear of real harm to people. |
| Insider or accidental | Both are inside. If nobody meant any harm, the answer is accidental. |

### [2.3 Message and browser threat vectors](07-message-and-browser-threat-vectors.md)

| Which one? | How to tell |
|---|---|
| Vector or trick | Email is the vector. Phishing is the trick that travels along it. |
| SMS or RCS | SMS is plain text. Read receipts, typing indicators and large files mean RCS. |
| Extension or JavaScript | If the user installed it, it's an extension. If it runs inside the page, it's JavaScript. |
| Password or session token | A stolen password still has to pass the second factor. A stolen session token skips both. |

### [2.3 Network and supply chain vectors](08-network-and-supply-chain-vectors.md)

| Which one? | How to tell |
|---|---|
| Session key or session token | A session key encrypts traffic between two systems. A session token proves you're signed in to a website. |
| VPN or remote desktop | The VPN gets you into the network. Remote desktop controls one computer's screen. |
| Built-in tools or living off the land | The tools are just there. Living off the land means an attacker uses them to blend in. |
| Technical path or supplier | If the question asks where the attack came from and it came through a company you trust, the answer is supply chain. |

### [2.3 People and smart device vectors](09-people-and-smart-device-vectors.md)

| Which one? | How to tell |
|---|---|
| IoT or OT | IoT is an everyday connected device. OT runs a physical process, even when it's on a network. |
| Watering hole or impersonation | In a watering hole the victims go to an infected site on their own. In impersonation someone comes to them. |
| Contractor or access pass | A contractor is an outside worker. A former employee's badge that still works is an access pass problem. |
| NFC or radio frequency | NFC is a kind of radio. Pick it when the devices touch or nearly touch, and save radio frequency for the rest. |

### [2.4 Attack surfaces and zero-days](10-attack-surfaces-and-zero-days.md)

| Which one? | How to tell |
|---|---|
| Unsupported or unpatched | If a fix exists and nobody installed it, the system is unpatched. If no fix will ever come, it's unsupported. |
| Unpatched or zero-day | A zero-day has no fix yet. Unpatched means the fix is sitting there. |
| Unmanaged or rogue | An unmanaged device was approved and then forgotten. A rogue device was never approved. |
| Race condition or replay | A replay sends captured traffic again. In a race condition nothing was captured, and the second request simply arrived in the gap. |

### [2.4 Credentials and misconfiguration](11-credentials-and-misconfiguration.md)

| Which one? | How to tell |
|---|---|
| Rogue device or shadow IT | Hardware plugged in without permission is a rogue device. An app or service nobody approved is shadow IT. |
| Stale credentials or unmanaged system | One is a forgotten login. The other is a forgotten device. |
| Misconfiguration or a closer match | Misconfiguration fits almost anything, so pick the more specific term when one is offered. |
| Public repository or hardcoded secret | If the question is about where the key leaked, it's the repository. If it's about a key written into code, it's a hardcoded secret. |

### [2.5 Malware and physical attacks](12-malware-and-physical-attacks.md)

| Which one? | How to tell |
|---|---|
| Virus or worm | A virus needs someone to open a file. A worm spreads by itself. |
| Trojan or rootkit | A trojan's disguise gets it in. A rootkit is built to stay hidden once it's there. |
| Spyware or keylogger | A keylogger is one kind of spyware. If the question mentions keystrokes, pick keylogger. |
| Tailgating or forced entry | If nothing was damaged and someone walked in behind a badge holder, it's tailgating. |

### [2.5 Network and application attacks](13-network-and-application-attacks.md)

| Which one? | How to tell |
|---|---|
| DDoS or DoS | A flood from many sources is a DDoS. If it all comes from one machine, it's a plain denial of service and blocking that address helps. |
| Sniffing or on-path | Sniffing only listens. An on-path attacker can change what goes through. |
| Rogue or spoofing | Rogue is an unapproved device. Spoofing is a faked identity. |
| Replay or forgery | A replay sends a captured request again. Forgery makes someone's own browser or server send a new one. |

### [2.5 Phishing and signs of compromise](14-phishing-and-signs-of-compromise.md)

| Which one? | How to tell |
|---|---|
| Brute force or password spraying | Many guesses on one account is brute force. One guess on many accounts is spraying, and it rarely locks anyone out. |
| Vishing or deepfake | A phone call is vishing. If the question is about a voice that was generated, it's a deepfake. |
| Impossible travel or concurrent sessions | Concurrent sessions only need two at once. Impossible travel needs the distance. |
| Spear phishing or whaling | Both are aimed. It's whaling only when the target is a senior leader. |

### [2.6 AI threats and vulnerabilities](15-ai-threats-and-vulnerabilities.md)

| Which one? | How to tell |
|---|---|
| Poisoning or evasion | Poisoning touches the training data. Evasion only touches the input. |
| Prompt injection or jailbreaking | Hidden instructions in data mean injection. A user arguing with the model's rules means jailbreaking. |
| Data loss or privacy | Company data that gets out is data loss. Personal details used without consent are a privacy problem. |
| Bias or hallucination | Bias is a skewed pattern across many answers. A hallucination is one false answer. |

## Domain 3

Security Architecture

### [3.1 Architecture models](16-architecture-models.md)

| Which one? | How to tell |
|---|---|
| Hybrid or multicloud | Hybrid links different kinds of cloud, like private and public. Multicloud means more than one provider. |
| Physical or logical | If the two networks share a switch, it's logical. Separate switches and cables make it physical. |
| Segmented or air-gapped | A segmented network still has a controlled crossing. An air-gapped one has no connection. |
| Resilience or ease of recovery | Resilience means it never stopped. Ease of recovery means it came back fast. |

### [3.2 Secure infrastructure](17-secure-infrastructure.md)

| Which one? | How to tell |
|---|---|
| Fail-open or fail-closed | Look at what's being protected. For secrets, lean toward closed. For people's safety, lean toward open. |
| VPN or SSE | A VPN brings you into the network. SSE connects you to one approved application. |
| SFTP or FTPS | SFTP runs over SSH. FTPS is the old protocol with TLS added. |
| Inventory or health | An unknown laptop fails the inventory check. A known laptop with missing updates fails the health check. |

### [3.3 Data types and classifications](18-data-types-and-classifications.md)

| Which one? | How to tell |
|---|---|
| Marking or labeling | People read a marking. Software reads a label. |
| Data location or geofencing | Location is where the servers are. Geofencing is where the person is. |
| Restricted or critical | Restricted is about who may see it. Critical is about what stops working without it. |
| Law or standard | HIPAA and COPPA are laws. PCI DSS is a standard that you usually take on by contract. |

### [3.3 Protecting data and data roles](19-protecting-data-and-data-roles.md)

| Which one? | How to tell |
|---|---|
| Owner or custodian | The owner decides. The custodian has the data in hand and does what was decided. |
| Hashing or encryption | If somebody has to read it again, encrypt it. If they only have to check it, hash it. |
| Masking or tokenization | Masking hides part of a value on the screen. Tokenization swaps the whole value for a stand-in. |
| Purge or destroy | Purge when the drive will be used again. Destroy when it never will. |

### [3.4 Resilience and backups](20-resilience-and-backups.md)

| Which one? | How to tell |
|---|---|
| RAID or backup | RAID saves you from a broken drive. A backup saves you from a wrong command or ransomware. |
| Incremental or differential | A restore needs the full backup plus every incremental after it. With differentials it needs the full one and the latest one. |
| Load balancing or autoscaling | Load balancing shares the work. Autoscaling adds more servers. |
| Warm or cold site | A warm site has some equipment in place. A cold site is an empty room with power. |

### [3.4 Disaster recovery targets](21-disaster-recovery-targets.md)

| Which one? | How to tell |
|---|---|
| RTO or RPO | RTO is about downtime. RPO is about missing data. Both are given in minutes or hours. |
| MTTR or MTBF | MTTR divides the repair hours by the failures. MTBF divides the running hours by the failures. |
| Continuity or recovery | Continuity keeps people working. Recovery fixes the system. |
| Parallel or failover | In a parallel test the live system stays in charge. In a failover test the standby takes over. |

## Domain 4

Security Operations

### [4.1 Hardening and honeypots](22-hardening-and-honeypots.md)

| Which one? | How to tell |
|---|---|
| Allow list or block list | An allow list stops programs nobody has heard of yet. A block list only stops the ones on it. |
| Honeyfile or honeytoken | A honeyfile raises an alert when it's opened. A honeytoken raises one when it's used. |
| Access control or segmentation | Access control is about what an account may open. Segmentation is about which machines can reach each other. |
| Group Policy or SELinux | Group Policy is for Windows. SELinux is for Linux. |

### [4.1 Firewalls and intrusion detection](23-firewalls-and-intrusion-detection.md)

| Which one? | How to tell |
|---|---|
| IDS or IPS | If the question says alert, pick detection. If it says block or stop, pick prevention. |
| Evil twin or rogue | An evil twin copies a trusted name. A rogue access point is connected to your network without permission. |
| Layer 4 or layer 7 | Layer 4 sees the port. Layer 7 sees what's inside. |
| NAC or firewall | NAC decides whether a device may connect. A firewall decides where its traffic may go. |

### [4.1 Email and endpoint security](24-email-and-endpoint-security.md)

| Which one? | How to tell |
|---|---|
| SPF or DKIM | SPF is a list of servers. DKIM is a signature on the message. |
| EDR or XDR | EDR concentrates on the computer. XDR adds email, cloud and network. |
| Proxy or agent | An office proxy covers the office. An agent travels with the laptop. |
| Static or dynamic | Static reads the code. Dynamic runs the program. |
