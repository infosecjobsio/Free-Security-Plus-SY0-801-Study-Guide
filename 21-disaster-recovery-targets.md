# 3.4 Disaster recovery targets

[Watch the video](https://youtu.be/98jwTRk9Tvc) | [Do the lab](labs/21-work-out-rto-and-rpo.md) | [Back to the guide](README.md)

**The big idea:** RTO is how long you can be down. RPO is how much data you can lose.

## Targets you choose

RTO and RPO both come from a business impact analysis.

| Term | Meaning | Clue words |
|---|---|---|
| Business impact analysis | Studies which work matters most and what happens the longer it stops. | what matters most |
| Maximum tolerable downtime | The point where the harm is unacceptable. | upper limit |
| RTO | Recovery time objective. The time you allow for getting it working again. | back within two hours |
| RPO | Recovery point objective. The most data you can lose, measured in time. | lose at most 15 minutes |

## Averages you measure

Look back at what really happened.

| Term | Meaning | Clue words |
|---|---|---|
| MTTR | Mean time to repair. Lower is better. | how fast it's fixed |
| MTBF | Mean time between failures. Higher is better. | how reliable it is |

## Two plans

They start at the same moment.

| Term | Meaning | Clue words |
|---|---|---|
| Business continuity | Keeps the important work going. | phones and paper forms |
| Disaster recovery | Brings the technology back. | restoring a server |
| Capacity planning | Enough people, technology and buildings for the busiest hour. | site can't carry the load |

## Ways to test

Look at what the standby system does.

| Term | Meaning | Clue words |
|---|---|---|
| Tabletop | Everyone talks through the plan. | sits in a room |
| Simulation | People act it out. Nothing live is touched. | acted out |
| Parallel processing | The standby does the same work beside the live one. | compare results |
| Failover | The standby takes over the real work. | most risk, most proof |

## Easy to mix up

| Which one? | How to tell |
|---|---|
| RTO or RPO | RTO is about downtime. RPO is about missing data. Both are given in minutes or hours. |
| MTTR or MTBF | MTTR divides the repair hours by the failures. MTBF divides the running hours by the failures. |
| Continuity or recovery | Continuity keeps people working. Recovery fixes the system. |
| Parallel or failover | In a parallel test the live system stays in charge. In a failover test the standby takes over. |

## Check yourself

**1.** An online pharmacy decides that its order page can be down for 90 minutes at most after any crash. What has it set?

A. A recovery point objective  B. A recovery time objective  C. A mean time to repair  D. A mean time between failures

<details><summary>Answer</summary>

**B. A recovery time objective.** It's a target for how long the system may be down.

- A: That's about how much data can be missing.
- C: That's an average of past repairs.
- D: That's an average of how long it runs.

</details>

**2.** An elevator controller ran 8,000 hours and failed four times. The repairs took 12 hours in total. What is its mean time between failures?

A. 3 hours  B. 12 hours  C. 4 hours  D. 2,000 hours

<details><summary>Answer</summary>

**D. 2,000 hours.** Divide the running time by the failures: 8,000 by 4.

- A: That's the mean time to repair, 12 divided by 4.
- B: That's all the repairs added together.
- C: That's the number of failures.

</details>

**3.** For one week, a bank feeds every transaction to both its live system and its standby and then compares the two. Which test is this?

A. Tabletop  B. Parallel processing  C. Failover  D. Simulation

<details><summary>Answer</summary>

**B. Parallel processing.** Both do the same work while the live one stays in charge.

- A: That's only a conversation.
- C: Then the standby would take over.
- D: That's acted out by people.

</details>

There are more in [the video](https://youtu.be/98jwTRk9Tvc), and 30 in the [free practice test](https://infosecjobs.io/prep/security-plus/sample).
