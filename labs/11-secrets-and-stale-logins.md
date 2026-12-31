# Lab 11: Hunt for secrets and stale logins

[Read the notes](../11-credentials-and-misconfiguration.md) | [Watch the video](https://youtu.be/nuNyZliFViM) | [All labs](README.md)

**What you'll do:** Find passwords left in code and logins that should have been closed.

**Exam objective:** 2.4

**Time:** 10 minutes

**Before you start:** Do the [five minute setup](README.md#set-up-once) once, then open PowerShell and run `cd $HOME\secplus-labs`. Works without admin rights. The passwords in these files aren't real ones.

### 1. Search a code folder for secrets

```powershell
Get-ChildItem .\files\11-code -File | Select-String -Pattern "password|api_key|secret|token" | Select-Object Filename, LineNumber, Line | Format-Table -Wrap
```

You should see:

```text
Filename        LineNumber Line
--------        ---------- ----
send-report.ps1          3 $password = "not-a-real-password-1"
upload.py                4 api_key = "not-a-real-key-22"
```

Two files hold a secret. Real tools do this with hundreds of patterns every time someone saves code.

### 2. Find the setting that's wide open

```powershell
Get-ChildItem .\files\11-code -File | Select-String -Pattern "public" | Select-Object Filename, Line | Format-Table
```

You should see:

```text
Filename  Line
--------  ----
upload.py access = "public-read"
```

Anyone on the internet could read those labels. That's a **misconfiguration**. The software works the way it was told to.

### 3. Find stale logins

Say today is January 11, 2027. List accounts that still work and haven't been used in 90 days.

```powershell
$today = [datetime]"2027-01-11"
Import-Csv .\files\11-accounts.csv | Where-Object { $_.enabled -eq "yes" -and [datetime]$_.last_sign_in -lt $today.AddDays(-90) } | Format-Table
```

You should see:

```text
account     owner         enabled last_sign_in
-------     -----         ------- ------------
temp-summer Nobody listed yes     2026-08-14
old-admin   Left in 2025  yes     2025-10-02
```

### 4. Decide what to do

Kim left in 2026 too. Why isn't Kim on the list? And what do you do first about `old-admin`?

<details><summary>Answers</summary>

- Kim's account is already turned off, so it can't be used.
- Disable `old-admin` first and delete it later. If something was quietly depending on it, you can turn it back on.

</details>

## On the exam

A secret inside code is a **hardcoded secret**, even in a private project. Once it has been in a **public repository**, deleting it isn't enough, because copies and history remain. Change the secret.

## Undo it

Nothing to undo.

---

Next: [Lab 12: Name that malware](12-name-that-malware.md)
