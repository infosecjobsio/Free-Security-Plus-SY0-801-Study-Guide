# Lab 05: Decide what to fix first

[Read the notes](../05-threats-and-vulnerabilities.md) | [Watch the video](https://youtu.be/cs4s7-WqoAA) | [All labs](README.md)

**What you'll do:** Put six weaknesses in the order you'd fix them and see why the highest score isn't always first.

**Exam objective:** 2.1

**Time:** 10 minutes

**Before you start:** Do the [five minute setup](README.md#set-up-once) once, then open PowerShell and run `cd $HOME\secplus-labs`. Works without admin rights.

### 1. Sort by score alone

```powershell
$findings = Import-Csv .\files\05-findings.csv
$findings | Sort-Object { [double]$_.cvss } -Descending | Format-Table id, system, cvss, internet_facing, attacked_now, importance
```

You should see:

```text
id system           cvss internet_facing attacked_now importance
-- ------           ---- --------------- ------------ ----------
F1 Test server      9.8  no              no           low
F2 VPN gateway      8.6  yes             yes          high
F4 Lobby screen     8.1  no              no           low
F3 Payroll database 7.5  no              no           high
F5 Public website   7.2  yes             no           high
F6 Staff laptops    6.5  yes             yes          medium
```

A test server that nobody can reach is at the top.

### 2. Write your own order

Look at the last three columns. Write down the six ids in the order you'd fix them.

### 3. Sort by what matters first

This puts weaknesses under attack first, then the ones the internet can reach, then important systems, and uses the score only to break ties.

```powershell
$rank = @{ high = 3; medium = 2; low = 1 }
$findings | Sort-Object @{e={$_.attacked_now -eq "yes"}; Descending=$true}, @{e={$_.internet_facing -eq "yes"}; Descending=$true}, @{e={$rank[$_.importance]}; Descending=$true}, @{e={[double]$_.cvss}; Descending=$true} | Format-Table id, system, cvss, attacked_now, internet_facing, importance
```

You should see:

```text
id system           cvss attacked_now internet_facing importance
-- ------           ---- ------------ --------------- ----------
F2 VPN gateway      8.6  yes          yes             high
F6 Staff laptops    6.5  yes          yes             medium
F5 Public website   7.2  no           yes             high
F3 Payroll database 7.5  no           no              high
F1 Test server      9.8  no           no              low
F4 Lobby screen     8.1  no           no              low
```

The VPN gateway is now first. The 9.8 is last.

### 4. Look at the real list

The US government keeps a public list of flaws that attackers are using right now: the [Known Exploited Vulnerabilities catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog). Open it, pick any entry and find its due date.

<details><summary>Could your order be different and still right?</summary>

Yes. F6 and F5 are close. The laptops are under attack now, and the website is worth more. What counts is that you can say why.

</details>

## On the exam

CVSS tells you how bad a flaw could be. It doesn't know your network. Look for words like **being exploited now**, **internet-facing** and **critical system**, because those move a finding up.

## Undo it

Nothing to undo.

---

Next: [Lab 06: Who did it and why](06-who-did-it.md)
