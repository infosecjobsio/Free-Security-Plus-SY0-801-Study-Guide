# Lab 06: Who did it and why

[Read the notes](../06-threat-actors-and-motivations.md) | [Watch the video](https://youtu.be/6f0Nypr_yzY) | [All labs](README.md)

**What you'll do:** Work out who was behind six incidents and what they wanted.

**Exam objective:** 2.2

**Time:** 10 minutes

**Before you start:** Do the [five minute setup](README.md#set-up-once) once, then open PowerShell and run `cd $HOME\secplus-labs`. Works without admin rights.

### 1. Read the cases

```powershell
$cases = Import-Csv .\files\06-incidents.csv
$cases | Format-List case, who_had_access, resources, what_happened
```

You should see:

```text
case           : A
who_had_access : employee
resources      : low
what_happened  : A sales manager copied the customer list the night before joining another firm.

case           : B
who_had_access : none
resources      : high
what_happened  : Someone quietly read a ministry's email for eleven months. No damage and no demand for money.

case           : C
who_had_access : none
resources      : medium
what_happened  : Every file was locked and a note asked for payment within 72 hours.

case           : D
who_had_access : none
resources      : low
what_happened  : The website was swapped for a message about a new pipeline. No data was taken.

case           : E
who_had_access : employee
resources      : low
what_happened  : A nurse emailed a patient list to the wrong clinic and reported it herself.

case           : F
who_had_access : none
resources      : low
what_happened  : A teenager ran a downloaded tool against a school site to show friends.
```

### 2. Pull out the insiders

```powershell
$cases | Where-Object who_had_access -eq "employee" | Format-Table case, what_happened -Wrap
```

You should see:

```text
case what_happened
---- -------------
A    A sales manager copied the customer list the night before joining another firm.
E    A nurse emailed a patient list to the wrong clinic and reported it herself.
```

Both people had real access. Only one of them meant harm.

### 3. Name each one

For each case, write an actor (insider, accidental, state-sponsored, organized crime, hacktivist or unskilled attacker) and a motivation.

<details><summary>Answers</summary>

| Case | Actor | What they wanted | What gives it away |
|---|---|---|---|
| A | Insider | Money | Took customer data on the way to a new job |
| B | State-sponsored | Espionage | Eleven quiet months and no demand |
| C | Organized crime | Extortion | Locked files and a deadline to pay |
| D | Hacktivist | A cause | A message and nothing stolen |
| E | Accidental | Nothing | Made a mistake and reported it |
| F | Unskilled attacker | Notoriety | Used someone else's tool to show off |

</details>

### 4. Change one fact

Case C had no note asking for payment and the files could never be unlocked. Who would you suspect now?

<details><summary>Answer</summary>

Someone who wanted damage and not money. That points away from organized crime and toward a state-sponsored attacker or a person with a grudge.

</details>

## On the exam

Decide three things in order: were they inside or outside, how much money and skill did they have, and what did they get out of it. The motive usually settles the last two choices.

## Undo it

Nothing to undo.

---

Next: [Lab 07: Take a fake message apart](07-take-a-message-apart.md)
