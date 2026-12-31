# 4.1 Firewalls and intrusion detection

[Watch the video](https://youtu.be/dOsPO4jeTSc) | [Do the lab](labs/23-fix-the-firewall-rules.md) | [Back to the guide](README.md)

**The big idea:** What to look for with IDS, IPS and NAC and how firewall rules are read.

## Watch or stop

D means detection and P means prevention.

| Term | Meaning | Clue words |
|---|---|---|
| IDS | Intrusion detection system. Watches and raises an alert. | alert only |
| IPS | Intrusion prevention system. Sits in the path and can stop the attack. | inline, blocks |
| False positive | An alarm about something harmless. | real work blocked |
| False negative | A real attack that nobody was warned about. | missed |

## Where it watches

The first letter tells you that.

| Term | Meaning | Clue words |
|---|---|---|
| NIDS and NIPS | Watch a whole part of the network. | segment |
| HIDS and HIPS | Software on one computer. | changed system file |
| WIPS | Listens to the radio signals. | evil twin, rogue access point |

## How it knows

Known patterns or unusual behavior.

| Term | Meaning | Clue words |
|---|---|---|
| Signature-based | Compares with patterns from known attacks. | misses new ones |
| Anomaly-based | Learns what's normal and reports the rest. | more false alarms |

## Firewalls

Most read the list from the top, and the first match decides.

| Term | Meaning | Clue words |
|---|---|---|
| Implicit deny | Blocks whatever no rule matched. | last rule |
| Stateful | Remembers open connections and lets replies back in. | remembers |
| Layer 4 | Looks at addresses and ports. | fast, can't see inside |
| Layer 7 | Reads the content. | video call or file upload |
| WAF | Protects one website or web application. | SQL injection |
| UTM | Several tools in one device. | small office |

## Who gets on

NAC means network access control. It decides before the firewall does.

| Term | Meaning | Clue words |
|---|---|---|
| Captive portal | The page that opens on public Wi-Fi. | accept the terms |
| 802.1X | The port stays closed until you prove who you are. | supplicant, RADIUS |
| Posture check | Looks at the condition of a device. | missing updates |
| Quarantine network | Only lets a device get its updates. | not in compliance |

## Easy to mix up

| Which one? | How to tell |
|---|---|
| IDS or IPS | If the question says alert, pick detection. If it says block or stop, pick prevention. |
| Evil twin or rogue | An evil twin copies a trusted name. A rogue access point is connected to your network without permission. |
| Layer 4 or layer 7 | Layer 4 sees the port. Layer 7 sees what's inside. |
| NAC or firewall | NAC decides whether a device may connect. A firewall decides where its traffic may go. |

## Check yourself

**1.** A school wants to be told about attacks but doesn't want anything blocked by mistake. What should it choose?

A. An IPS  B. An IDS  C. A UTM set to block  D. A WAF

<details><summary>Answer</summary>

**B. An IDS.** It watches and raises an alert without stopping traffic.

- A: It sits in the path and can stop real work.
- C: It would block things too.
- D: That blocks requests to a website.

</details>

**2.** Rule 1 allows the office to go anywhere. Rule 2 blocks the office from a gambling site. An employee opens that site. What happens on most firewalls?

A. It's blocked by rule 2  B. It's blocked by the implicit deny  C. It opens because rule 1 matches first  D. The firewall asks an administrator

<details><summary>Answer</summary>

**C. It opens because rule 1 matches first.** The first match decides, so the specific rule has to come first.

- A: The firewall never gets that far.
- B: That's only for traffic no rule matched.
- D: It decides by itself.

</details>

**3.** Someone plugs a laptop into a jack in an empty office. The switch passes only the sign-in until a server approves it. What is this?

A. A WAF  B. Rate limiting  C. Anomaly-based detection  D. 802.1X

<details><summary>Answer</summary>

**D. 802.1X.** The port stays closed until the authentication server says yes.

- A: That protects a website.
- B: That limits the number of requests.
- C: That looks for unusual behavior.

</details>

There are more in [the video](https://youtu.be/dOsPO4jeTSc), and 30 in the [free practice test](https://infosecjobs.io/prep/security-plus/sample).
