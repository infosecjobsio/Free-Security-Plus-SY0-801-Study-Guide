# Lab 20: Back up your files and get them back

[Read the notes](../20-resilience-and-backups.md) | [Watch the video](https://youtu.be/WBNczhl-qss) | [All labs](README.md)

**What you'll do:** Make full and incremental backups, lose your files and get them back.

**Exam objective:** 3.4

**Time:** 20 minutes

**Before you start:** Do the [five minute setup](README.md#set-up-once) once, then open PowerShell and run `cd $HOME\secplus-labs`. Works without admin rights.

### 1. Sunday: make some files and back them all up

```powershell
New-Item -ItemType Directory lab20 | Out-Null
cd lab20
New-Item -ItemType Directory work, full, inc-mon, inc-tue | Out-Null
"orders for Sunday" | Set-Content work\orders.txt
"price list" | Set-Content work\prices.txt
Copy-Item work\* full
$lastBackup = Get-Date
Start-Sleep 2
Get-ChildItem full | Select-Object Name
```

You should see:

```text
Name
----
orders.txt
prices.txt
```

### 2. Monday: change one file and copy only what changed

```powershell
"orders for Monday" | Add-Content work\orders.txt
Get-ChildItem work | Where-Object LastWriteTime -gt $lastBackup | Copy-Item -Destination inc-mon
$lastBackup = Get-Date
Start-Sleep 2
Get-ChildItem inc-mon | Select-Object Name
```

You should see:

```text
Name
----
orders.txt
```

One file and not two. That's why incremental backups are quick.

### 3. Tuesday: add a file and do it again

```powershell
"new customer: Ana" | Set-Content work\customers.txt
Get-ChildItem work | Where-Object LastWriteTime -gt $lastBackup | Copy-Item -Destination inc-tue
Get-ChildItem inc-tue | Select-Object Name
```

You should see:

```text
Name
----
customers.txt
```

### 4. Wednesday: lose everything

```powershell
Remove-Item work\*
(Get-ChildItem work).Count
```

You should see:

```text
0
```

### 5. Restore the wrong way

Use the full backup and only the newest incremental.

```powershell
Copy-Item full\* work
Copy-Item inc-tue\* work
Get-Content work\orders.txt
```

You should see:

```text
orders for Sunday
```

Monday's orders are missing, because you skipped a link in the chain.

### 6. Restore the right way

```powershell
Copy-Item full\* work -Force
Copy-Item inc-mon\* work -Force
Copy-Item inc-tue\* work -Force
Get-Content work\orders.txt
Get-ChildItem work | Select-Object Name
```

You should see:

```text
orders for Sunday
orders for Monday

Name
----
customers.txt
orders.txt
prices.txt
```

Everything's back.

### 7. Think it over

If Tuesday's backup had been a **differential**, which files would have been in it?

<details><summary>Answer</summary>

`orders.txt` and `customers.txt`, because a differential copies everything changed since the last **full** backup. Then the restore in step 5 would have worked.

</details>

## On the exam

To restore from **incremental** backups you need the full one and **every** incremental after it, in order. With **differential** you need the full one and only the **latest** differential.

## Undo it

Run `cd $HOME\secplus-labs` and then `Remove-Item lab20 -Recurse`.

---

Next: [Lab 21: Work out RTO and RPO](21-work-out-rto-and-rpo.md)
