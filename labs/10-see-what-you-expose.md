# Lab 10: See what your computer exposes

[Read the notes](../10-attack-surfaces-and-zero-days.md) | [Watch the video](https://youtu.be/WrFF4Q5JDes) | [All labs](README.md)

**What you'll do:** List what your own computer is offering to the network and check that it's still supported and patched.

**Exam objective:** 2.4

**Time:** 15 minutes

**Before you start:** Do the [five minute setup](README.md#set-up-once) once, then open PowerShell and run `cd $HOME\secplus-labs`. Works without admin rights. You only look. Don't switch anything off because of this list.

### 1. See which ports are listening

```powershell
Get-NetTCPConnection -State Listen | Sort-Object LocalPort, LocalAddress -Unique | Select-Object LocalAddress, LocalPort, @{n="Program";e={(Get-Process -Id $_.OwningProcess).Name}}
```

It looks something like this:

```text
LocalAddress LocalPort Program
------------ --------- -------
::                 135 svchost
::                 445 System
127.0.0.1         5354 (a program you installed)
```

Your list will be longer and different. Ports 135 and 445 are normal on Windows.

- `127.0.0.1` or `::1` means only your own computer can reach it.
- An address like `192.168.1.20` is your computer on your own network, so other devices there may reach it.
- `0.0.0.0` or `::` means it's open to the network unless the firewall blocks it.

### 2. Look up one you don't know

Pick a program name you don't recognize and find out what it belongs to. Every one you can remove is one less way in. That's what **reducing the attack surface** means.

### 3. Check your version of Windows

```powershell
winver
```

A small window shows your version. Look it up on Microsoft's [Windows lifecycle page](https://learn.microsoft.com/en-us/lifecycle/products/) and find the day support ends.

### 4. Check your last updates

```powershell
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 3 HotFixID, InstalledOn
```

If the newest date is more than two months old, open **Settings** and then **Windows Update**.

### 5. Name four computers

| Computer | What's wrong with it |
|---|---|
| A | Runs a system whose maker stopped making fixes in 2023 |
| B | A fix came out in October and it isn't installed |
| C | Up to date, but the flaw was found this morning and no fix exists |
| D | Works fine, but IT didn't know it was there |

<details><summary>Answers</summary>

A is unsupported, B is unpatched, C has a zero-day and D is unmanaged.

</details>

## On the exam

**Unpatched** means a fix exists and nobody installed it. **Unsupported** means there won't be one. **Zero-day** means there isn't one yet.

## Undo it

Nothing to undo.

---

Next: [Lab 11: Hunt for secrets and stale logins](11-secrets-and-stale-logins.md)
