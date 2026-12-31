# Lab 14: Read a sign-in log

[Read the notes](../14-phishing-and-signs-of-compromise.md) | [Watch the video](https://youtu.be/SwHlkhS5Uj4) | [All labs](README.md)

**What you'll do:** Tell brute force, password spraying and impossible travel apart in a sign-in log.

**Exam objective:** 2.5

**Time:** 15 minutes

**Before you start:** Do the [five minute setup](README.md#set-up-once) once, then open PowerShell and run `cd $HOME\secplus-labs`. Works without admin rights.

### 1. Count failed sign-ins by address

```powershell
$log = Import-Csv .\files\14-sign-ins.csv
$failed = $log | Where-Object result -eq "failed"
$failed | Group-Object ip | Sort-Object Name | Select-Object Name, Count
```

You should see:

```text
Name          Count
----          -----
198.51.100.61     8
203.0.113.9      14
```

### 2. Count how many people each address tried

```powershell
$failed | Group-Object ip | Sort-Object Name | ForEach-Object {
  $people = ($_.Group.user | Sort-Object -Unique).Count
  "$($_.Name)  failed: $($_.Count)  people tried: $people"
}
```

You should see:

```text
198.51.100.61  failed: 8  people tried: 8
203.0.113.9  failed: 14  people tried: 1
```

Which address is brute force and which one is spraying?

### 3. Check if the spraying worked

```powershell
$log | Where-Object { $_.ip -eq "198.51.100.61" -and $_.result -eq "success" }
```

You should see:

```text
time    : 2027-01-14 09:44:02
user    : ivy
ip      : 198.51.100.61
country : US
result  : success
```

It did. That account needs a new password and its open sessions closed right now.

### 4. Find the impossible trip

```powershell
$log | Where-Object { $_.user -eq "kim" -and $_.result -eq "success" } | Format-Table
```

You should see:

```text
time                user ip            country result
----                ---- --            ------- ------
2027-01-14 08:14:09 kim  192.0.2.23    US      success
2027-01-14 10:20:00 kim  192.0.2.23    US      success
2027-01-14 10:45:00 kim  203.0.113.200 AU      success
```

<details><summary>Answers</summary>

- **Step 2:** `203.0.113.9` tried one person 14 times, so it's brute force. `198.51.100.61` failed once on each of eight people and then got into Ivy's account, so it's spraying.
- **Step 4:** Kim was in the US at 10:20 and in Australia at 10:45. That's **impossible travel**. Ask about a VPN before you panic, and treat the account as stolen until you know.

</details>

## On the exam

Many guesses at **one** account is brute force. One guess at **many** accounts is spraying. Spraying is built to stay under the lockout limit, so lockouts won't warn you.

## Undo it

Nothing to undo.

---

Next: [Lab 15: Hidden prompts and a poisoned filter](15-hidden-prompts-and-poison.md)
