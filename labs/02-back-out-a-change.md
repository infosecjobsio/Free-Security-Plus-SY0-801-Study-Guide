# Lab 02: Make a change and back it out

[Read the notes](../02-change-management.md) | [Watch the video](https://youtu.be/ak50iOtNFho) | [All labs](README.md)

**What you'll do:** Make a small change, watch it go wrong and put everything back.

**Exam objective:** 1.2

**Time:** 15 minutes

**Before you start:** Do the [five minute setup](README.md#set-up-once) once, then open PowerShell and run `cd $HOME\secplus-labs`. Works without admin rights.

You run the web shop's server. The change board approved **one** thing: raise the session timeout from 15 minutes to 20.

### 1. Make the settings file

```powershell
New-Item -ItemType Directory lab02 | Out-Null
cd lab02
"server = shop-web-01", "port = 443", "timeout_minutes = 15", "debug = off" | Set-Content app.conf
Get-Content app.conf
```

You should see:

```text
server = shop-web-01
port = 443
timeout_minutes = 15
debug = off
```

### 2. Save a way back

```powershell
Copy-Item app.conf app.conf.backup
Get-FileHash app.conf, app.conf.backup | Select-Object Hash
```

The two long codes match, so the backup is an exact copy. That file and the command in step 5 are your backout plan.

### 3. Make the change

Somebody was in a hurry here. Run it as it is.

```powershell
(Get-Content app.conf) -replace "= 15", "= 20" -replace "debug = off", "debug = on" | Set-Content app.conf
```

### 4. Test it before you call it done

```powershell
Compare-Object (Get-Content app.conf.backup) (Get-Content app.conf)
```

You should see:

```text
InputObject          SideIndicator
-----------          -------------
timeout_minutes = 20 =>
debug = on           =>
timeout_minutes = 15 <=
debug = off          <=
```

`<=` is the old file and `=>` is the new one. **Two** lines changed and the board approved one. Debug mode can show visitors private error details.

### 5. Back out

```powershell
Copy-Item app.conf.backup app.conf
Get-FileHash app.conf, app.conf.backup | Select-Object Hash
```

The codes match again. You're back where you started.

### 6. Do it right

Write one line that makes only the approved change, then run step 4 again.

<details><summary>Answer</summary>

```powershell
(Get-Content app.conf) -replace "= 15", "= 20" | Set-Content app.conf
Compare-Object (Get-Content app.conf.backup) (Get-Content app.conf)
```

You should see:

```text
InputObject          SideIndicator
-----------          -------------
timeout_minutes = 20 =>
timeout_minutes = 15 <=
```

Only the approved line changed.

</details>

## On the exam

A **backout plan** returns the system to how it was. **Failing forward** means fixing the problem in place because going back isn't possible or would hurt more. If the question says the team restored the old version, they backed out.

## Undo it

Run `cd $HOME\secplus-labs` and then `Remove-Item lab02 -Recurse`.

---

Next: [Lab 03: Read a certificate and make your own](03-read-a-certificate.md)
