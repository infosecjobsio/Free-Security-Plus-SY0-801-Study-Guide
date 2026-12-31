# Lab 08: Catch a tampered update

[Read the notes](../08-network-and-supply-chain-vectors.md) | [Watch the video](https://youtu.be/GHjXpaHPVAI) | [All labs](README.md)

**What you'll do:** Catch a tampered vendor update with one command and spot the vendor account that should be gone.

**Exam objective:** 2.3

**Time:** 10 minutes

**Before you start:** Do the [five minute setup](README.md#set-up-once) once, then open PowerShell and run `cd $HOME\secplus-labs`. Works without admin rights.

The label printer's maker released an update. You have two copies: one from their website and one that came by email.

### 1. Hash both copies

```powershell
Get-ChildItem .\files\08-vendor\update-*.txt | Get-FileHash | Select-Object @{n="File";e={Split-Path $_.Path -Leaf}}, Hash | Format-List
```

You should see:

```text
File : update-from-email.txt
Hash : 3EC41F1238E668B57E4DF6638970F5DFA7B920937337E93B99D4839A79D0E11E

File : update-from-website.txt
Hash : 85EC0E5D79EFFF91D8AC32278D2E5477CA4C33241004F3751FA14A491F08CFB5
```

### 2. Compare them with the hash the vendor published

```powershell
$published = (Get-Content .\files\08-vendor\published-hash.txt).Trim()
Get-ChildItem .\files\08-vendor\update-*.txt | ForEach-Object {
  $match = (Get-FileHash $_.FullName).Hash -eq $published
  "$($_.Name)  matches: $match"
}
```

You should see:

```text
update-from-email.txt  matches: False
update-from-website.txt  matches: True
```

Don't install the emailed one. Open both and find the extra line.

```powershell
Compare-Object (Get-Content .\files\08-vendor\update-from-website.txt) (Get-Content .\files\08-vendor\update-from-email.txt)
```

You should see:

```text
InputObject                SideIndicator
-----------                -------------
Also adds a remote helper. =>
```

### 3. Check which vendors still have a login

Say today is January 11, 2027.

```powershell
$today = [datetime]"2027-01-11"
Import-Csv .\files\08-vendor\vendor-accounts.csv | Where-Object { [datetime]$_.contract_ends -lt $today } | Format-Table
```

You should see:

```text
account   vendor      access     contract_ends last_sign_in
-------   ------      ------     ------------- ------------
v-oldhost OldHost Web Web server 2026-06-30    2026-12-19
```

The contract ended in June and somebody still signed in on December 19.

### 4. Find the one with too much access

Look at the whole list. Which vendor can reach far more than its job needs?

<details><summary>Answer</summary>

Labelcrew fixes printers and can reach **all servers**. If Labelcrew gets broken into, so do you. Cut its access down to the printers.

</details>

## On the exam

Checking a hash proves the file is the one the vendor published. It doesn't prove the vendor is safe. If the vendor itself was broken into, the bad update has a perfect hash, and that's a supply chain attack.

## Undo it

Nothing to undo.

---

Next: [Lab 09: Read the badge log](09-read-the-badge-log.md)
