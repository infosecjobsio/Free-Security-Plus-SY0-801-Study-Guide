# 2.5 Network and application attacks

[Watch the video](https://youtu.be/OwPjV5kUMvs) | [Do the lab](labs/13-attacks-in-a-web-log.md) | [Back to the guide](README.md)

**The big idea:** How to spot an attack from what the logs and users report.

## Flooding and listening

Attacks on the connection between systems.

| Term | Meaning | Clue words |
|---|---|---|
| DDoS | Floods a service from many places at once. | traffic from thousands of addresses |
| Sniffing | Captures traffic and reads it. It changes nothing. | open Wi-Fi, no encryption |
| On-path | Sits between two parties and can change what passes. Once called man in the middle. | altered on the way |
| Protocol downgrade | Forces an older and weaker version. | missing lock icon |

## Faking it

Something isn't what it says it is.

| Term | Meaning | Clue words |
|---|---|---|
| Rogue | A device on the network that nobody approved. | copied network name |
| Spoofing | Faking an address, a sender or a caller ID. | two devices with one address |
| DNS cache poisoning | A false answer stored in a DNS server. | right name, wrong site |

## Bad input

Look at where the input ends up.

| Term | Meaning | Clue words |
|---|---|---|
| Injection | Input runs as part of a command. | database words in a search box |
| Buffer overflow | More data than the memory set aside for it can hold. | very long input, crash |
| Directory traversal | Reads files outside the app's own folder. | ../ in the request |

## Abusing a valid request

The system thinks it's real.

| Term | Meaning | Clue words |
|---|---|---|
| Replay | Captures a request and sends it again. | same payment twice |
| Cross-site request forgery | Your signed-in browser sends a request you never meant. | harmful page, still signed in |
| Server-side request forgery | The server is tricked into fetching an internal address. | link preview shows an internal page |

## Gaining more access

The step after getting in.

| Term | Meaning | Clue words |
|---|---|---|
| Privilege escalation | A normal account ends up with administrator rights. | new admin account |

## Easy to mix up

| Which one? | How to tell |
|---|---|
| DDoS or DoS | A flood from many sources is a DDoS. If it all comes from one machine, it's a plain denial of service and blocking that address helps. |
| Sniffing or on-path | Sniffing only listens. An on-path attacker can change what goes through. |
| Rogue or spoofing | Rogue is an unapproved device. Spoofing is a faked identity. |
| Replay or forgery | A replay sends a captured request again. Forgery makes someone's own browser or server send a new one. |

## Check yourself

**1.** A tax office's website times out on filing day. The firewall shows requests from forty countries, and blocking addresses one by one changes nothing. Which attack is this?

A. DDoS  B. Replay  C. Injection  D. Sniffing

<details><summary>Answer</summary>

**A. DDoS.** The flood comes from many sources at once, so one block does almost nothing.

- B: No captured request was sent again.
- C: No commands were typed into a form.
- D: Sniffing listens. It doesn't slow a site down.

</details>

**2.** A library's search page returns a database error after someone enters a line of symbols and database commands. What is the best fix in the code?

A. A longer timeout  B. Parameterized queries  C. A bigger server  D. A new page color

<details><summary>Answer</summary>

**B. Parameterized queries.** Input can then only be treated as data and never as a command.

- A: The query would still run.
- C: The flaw would still be there on faster hardware.
- D: That changes nothing behind the page.

</details>

**3.** A user is signed in to a web store and opens a funny page in another tab. Minutes later, the store shows a new delivery address that the user never entered. Which attack is this?

A. Sniffing  B. Cross-site request forgery  C. Buffer overflow  D. Protocol downgrade

<details><summary>Answer</summary>

**B. Cross-site request forgery.** The harmful page made the signed-in browser send the request.

- A: Something was changed. Sniffing only listens.
- C: No program was flooded with long input.
- D: No older protocol was forced.

</details>

There are more in [the video](https://youtu.be/OwPjV5kUMvs), and 30 in the [free practice test](https://infosecjobs.io/prep/security-plus/sample).
