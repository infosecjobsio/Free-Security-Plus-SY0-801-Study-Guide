# 3.4 Resilience and backups

[Watch the video](https://youtu.be/WBNczhl-qss) | [Do the lab](labs/20-backup-and-restore.md) | [Back to the guide](README.md)

**The big idea:** What takes over when something breaks and how you get lost files back.

## Power

Match the tool to how long it has to last.

| Term | Meaning | Clue words |
|---|---|---|
| Surge protector | Diverts a sudden jump in voltage. | spike |
| UPS | A battery that switches on right away. | minutes |
| Generator | Runs as long as there's fuel. It needs a moment to start. | days |
| Redundant power supply | A second one inside the same server. | one part burned out |

## Staying up

Find the one part that could stop everything and add another.

| Term | Meaning | Clue words |
|---|---|---|
| Load balancing | Spreads the work across servers. | shares out visitors |
| Autoscaling | Adds servers when it's busy and removes them later. | all servers are full |
| Clustering | Machines that work as one. A partner takes over after a crash. | failover |
| High availability | A system designed for very little downtime. | 99.99 percent |
| Platform diversity | Different products, so one bad update can't stop them all. | another vendor |

## Drives

These keep drives matching. They aren't backups.

| Term | Meaning | Clue words |
|---|---|---|
| RAID 1 | A complete second copy. | mirroring |
| RAID 5 and 6 | RAID 5 survives one dead drive and RAID 6 survives two. | parity |
| RAID 0 | Fast and protects nothing. | no redundancy |
| Replication | Copies each change to another building. | longer distance |

## Backups

A separate copy from an earlier moment.

| Term | Meaning | Clue words |
|---|---|---|
| Full | Copies everything. | slow to make |
| Incremental | Changes since the last backup of any kind. | quick to make, more pieces to restore |
| Differential | Changes since the last full backup. | two pieces to restore |
| Immutable | Can't be changed or deleted before a set date. | ransomware couldn't touch it |

## Recovery sites

Speed costs money.

| Term | Meaning | Clue words |
|---|---|---|
| Hot | Running with current data. | almost at once |
| Warm | Some equipment. The latest data still has to be loaded. | in between |
| Cold | Space and power. | cheapest and slowest |

## Easy to mix up

| Which one? | How to tell |
|---|---|
| RAID or backup | RAID saves you from a broken drive. A backup saves you from a wrong command or ransomware. |
| Incremental or differential | A restore needs the full backup plus every incremental after it. With differentials it needs the full one and the latest one. |
| Load balancing or autoscaling | Load balancing shares the work. Autoscaling adds more servers. |
| Warm or cold site | A warm site has some equipment in place. A cold site is an empty room with power. |

## Check yourself

**1.** The lights in a small server room flicker off for four seconds while the generator starts. What keeps the servers on during those seconds?

A. A surge protector  B. A cold site  C. A UPS  D. A load balancer

<details><summary>Answer</summary>

**C. A UPS.** Its battery switches on right away and covers the gap.

- A: It stops a voltage spike and has no power of its own.
- B: That's a spare building.
- D: That spreads work across servers.

</details>

**2.** A faulty update freezes every computer at an airport because they all run the same product. What would have limited the damage?

A. More computers of the same kind  B. A larger UPS  C. RAID 6  D. Platform diversity

<details><summary>Answer</summary>

**D. Platform diversity.** With different products, one fault can't reach everything.

- A: The same update would freeze those too.
- B: The power never failed.
- C: No drives were lost.

</details>

**3.** Ransomware gets administrator rights and tries to delete the backups. It fails, because nothing can remove them before next month. What are these backups?

A. Incremental  B. Immutable  C. Replicated  D. Mirrored

<details><summary>Answer</summary>

**B. Immutable.** They're locked until a set date, so nobody can change or delete them.

- A: That says what gets copied. It could still be deleted.
- C: Replication would copy the damage.
- D: A mirror repeats every change at once.

</details>

There are more in [the video](https://youtu.be/WBNczhl-qss), and 30 in the [free practice test](https://infosecjobs.io/prep/security-plus/sample).
