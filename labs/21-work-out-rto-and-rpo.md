# Lab 21: Work out RTO and RPO

[Read the notes](../21-disaster-recovery-targets.md) | [Watch the video](https://youtu.be/98jwTRk9Tvc) | [All labs](README.md)

**What you'll do:** Work out RTO, RPO, MTTR and MTBF from three real-looking outages.

**Exam objective:** 3.4

**Time:** 15 minutes

**Before you start:** Do the [five minute setup](README.md#set-up-once) once, then open PowerShell and run `cd $HOME\secplus-labs`. Works without admin rights. You can do the math on paper and use PowerShell to check it.

The business set two targets: be back within **4 hours** (RTO) and lose no more than **12 hours** of data (RPO).

### 1. See the outages

```powershell
$outages = Import-Csv .\files\21-outages.csv
$outages | Format-Table
```

You should see:

```text
outage failed_at        back_at          last_good_backup
------ ---------        -------          ----------------
1      2027-01-04 08:00 2027-01-04 10:00 2027-01-04 02:00
2      2027-01-14 14:00 2027-01-14 15:00 2027-01-14 02:00
3      2027-01-29 22:00 2027-01-30 04:00 2027-01-29 02:00
```

### 2. Check each one against both targets

First do outage 1 by hand. How long was it down? How old was the last good backup when it failed?

```powershell
$outages | ForEach-Object {
  $down = ([datetime]$_.back_at - [datetime]$_.failed_at).TotalHours
  $lost = ([datetime]$_.failed_at - [datetime]$_.last_good_backup).TotalHours
  [pscustomobject]@{ outage = $_.outage; hours_down = $down; met_RTO = $down -le 4; hours_of_data_lost = $lost; met_RPO = $lost -le 12 }
} | Format-Table
```

You should see:

```text
outage hours_down met_RTO hours_of_data_lost met_RPO
------ ---------- ------- ------------------ -------
1            2.00    True               6.00    True
2            1.00    True              12.00    True
3            6.00   False              20.00   False
```

### 3. Work out the MTTR

That's the average time to repair. Add the hours down and divide by the number of outages.

```powershell
($outages | ForEach-Object { ([datetime]$_.back_at - [datetime]$_.failed_at).TotalHours } | Measure-Object -Average).Average
```

You should see:

```text
3
```

### 4. Work out the MTBF

January 2027 has 744 hours. The system was down for 9 of them and failed 3 times.

```powershell
(744 - 9) / 3
```

You should see:

```text
245
```

On average it ran 245 hours, about ten days, between failures.

### 5. Fix the plan

Backups run once a day at 2 AM. The company broke its RPO on outage 3. What's the cheapest change that fixes it?

<details><summary>Answer</summary>

Back up twice a day, 12 hours apart. The most you could lose is then 12 hours. A faster server would help the RTO and do nothing for the RPO.

</details>

## On the exam

**RTO** looks forward from the failure: how long until we're back. **RPO** looks backward: how much data is gone. A question about how often to take backups is about RPO.

## Undo it

Nothing to undo.

---

Next: [Lab 22: Set a tripwire and read a honeypot](22-tripwire-and-honeypot.md)
