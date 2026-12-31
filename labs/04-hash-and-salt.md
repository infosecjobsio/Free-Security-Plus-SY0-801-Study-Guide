# Lab 04: Hash and salt a password

[Read the notes](../04-encryption-and-hashing.md) | [Watch the video](https://youtu.be/1DDfBc_RgE8) | [All labs](README.md)

**What you'll do:** See a hash change completely from one letter, then see why passwords get a salt and slow hashing.

**Exam objective:** 1.3

**Time:** 15 minutes

**Before you start:** Do the [five minute setup](README.md#set-up-once) once, then open PowerShell and run `cd $HOME\secplus-labs`. Works without admin rights.

### 1. Hash two files that differ by one letter

```powershell
New-Item -ItemType Directory lab04 | Out-Null
cd lab04
Set-Content a.txt "Pay Dana 100 dollars" -NoNewline
Set-Content b.txt "Pay Dana 900 dollars" -NoNewline
Get-FileHash a.txt, b.txt | Format-List Hash
```

You should see:

```text
Hash : F4B5AD681ED90470FD11026CDC708A8EB09C6A13E5EF23803457A94EAE83E7BC

Hash : A0EEF3C2B8ADB52BE10A59775C4C4944758C8541328293F1C83D105176E3BECD
```

One character changed and nothing about the two codes looks alike. Your codes should be exactly the same as these.

### 2. Make a small hashing helper

Paste the whole block at once.

```powershell
function Get-TextHash($text) {
  $bytes = [Text.Encoding]::UTF8.GetBytes($text)
  $sha = [Security.Cryptography.SHA256]::Create()
  [BitConverter]::ToString($sha.ComputeHash($bytes)).Replace("-", "").Substring(0, 16)
}
```

It shows only the first 16 characters so they're easy to compare.

### 3. See the problem with plain password hashes

```powershell
"dana  " + (Get-TextHash "Sunshine1")
"lee   " + (Get-TextHash "Sunshine1")
```

You should see:

```text
dana  4FE3C8595D005427
lee   4FE3C8595D005427
```

Two people with the same password have the same hash. Crack one and you have both.

### 4. Add a salt

```powershell
"dana  " + (Get-TextHash "x7Kq-Sunshine1")
"lee   " + (Get-TextHash "p2Vd-Sunshine1")
```

You should see:

```text
dana  03245BF275583B41
lee   5C78F2BE9802A5B5
```

Each person got a few random characters of their own. The same password now looks different for each of them, and a list of hashes worked out ahead of time is useless.

### 5. Make guessing slow

```powershell
$salt = [Text.Encoding]::UTF8.GetBytes("x7Kq-lab-salt-01")
foreach ($rounds in 1000, 1000000) {
  $time = Measure-Command {
    $k = New-Object Security.Cryptography.Rfc2898DeriveBytes("Sunshine1", $salt, $rounds)
    $k.GetBytes(32) | Out-Null
  }
  "{0} rounds took {1:N0} milliseconds" -f $rounds, $time.TotalMilliseconds
}
```

The second line takes far longer. That's **key stretching**. You wait a moment once. An attacker waits on every guess.

## On the exam

A hash can't be turned back into the original, so it proves integrity and hides nothing you need to read again. If the scenario needs the data back, the answer is encryption.

## Undo it

Run `cd $HOME\secplus-labs` and then `Remove-Item lab04 -Recurse`.

---

Next: [Lab 05: Decide what to fix first](05-what-to-fix-first.md)
