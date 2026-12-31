# Lab 09: Read the badge log

[Read the notes](../09-people-and-smart-device-vectors.md) | [Watch the video](https://youtu.be/VDavSERIpuE) | [All labs](README.md)

**What you'll do:** Read a door log and find the person who got in without a badge.

**Exam objective:** 2.3

**Time:** 10 minutes

**Before you start:** Do the [five minute setup](README.md#set-up-once) once, then open PowerShell and run `cd $HOME\secplus-labs`. Works without admin rights.

### 1. Read the morning

```powershell
$log = Import-Csv .\files\09-badge-log.csv
$log | Format-Table
```

You should see:

```text
time             person      badge_type door               result
----             ------      ---------- ----               ------
2027-01-11 07:58 Dana Reyes  employee   Front door         opened
2027-01-11 08:03 Lee Park    employee   Front door         opened
2027-01-11 08:15 Guest 14    visitor    Front door         opened
2027-01-11 08:41 Dana Reyes  employee   Server room        opened
2027-01-11 09:20 Guest 14    visitor    Server room        denied
2027-01-11 09:21 Guest 14    visitor    Server room        denied
2027-01-11 09:22 Lee Park    employee   Server room        opened
2027-01-11 10:05 Sam Ortiz   employee   Server room        opened
2027-01-11 12:30 Lee Park    employee   Warehouse gate     opened
2027-01-11 12:31 Lee Park    employee   Front door         opened
2027-01-11 23:47 Northvent 2 contractor Plant control room opened
```

### 2. Find who never badged in at the front

Everyone has to use the front door first. This lists people who opened an inside door and never opened that one.

```powershell
$front = ($log | Where-Object { $_.door -eq "Front door" -and $_.result -eq "opened" }).person
$log | Where-Object { $_.result -eq "opened" -and $_.person -notin $front } | Format-Table time, person, badge_type, door
```

You should see:

```text
time             person      badge_type door
----             ------      ---------- ----
2027-01-11 10:05 Sam Ortiz   employee   Server room
2027-01-11 23:47 Northvent 2 contractor Plant control room
```

Sam opened the server room at 10:05 with no front door record. They may have walked in behind someone.

### 3. Find the refused badge

```powershell
$log | Where-Object result -eq "denied" | Format-Table time, person, door
```

You should see:

```text
time             person   door
----             ------   ----
2027-01-11 09:20 Guest 14 Server room
2027-01-11 09:21 Guest 14 Server room
```

Now look at the full log again at 9:22. What happened right after the visitor was refused twice?

### 4. Find the badge in two places

Look at Lee at 12:30 and 12:31. The warehouse is a ten minute drive from the office.

<details><summary>Answers</summary>

- **Step 3:** Lee opened the same door one minute later. The visitor may have followed Lee in. Check the camera.
- **Step 4:** Lee's badge was used in two places at once. Someone may have copied it, which is easier with older radio badges.
- **One more:** the contractor was in the plant control room at 11:47 PM and never used the front door. That room runs physical machines, so call the site first.

</details>

## On the exam

**Tailgating** means following someone through a door. The fix in most questions is an **access vestibule**, two doors where the second opens only after the first one closes.

## Undo it

Nothing to undo.

---

Next: [Lab 10: See what your computer exposes](10-see-what-you-expose.md)
