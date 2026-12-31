# Lab 19: Hide a card number three ways

[Read the notes](../19-protecting-data-and-data-roles.md) | [Watch the video](https://youtu.be/T_dCcNIM3RI) | [All labs](README.md)

**What you'll do:** Hide the same card number three ways and see which ones can be undone.

**Exam objective:** 3.3

**Time:** 15 minutes

**Before you start:** Do the [five minute setup](README.md#set-up-once) once, then open PowerShell and run `cd $HOME\secplus-labs`. Works without admin rights. The card numbers are public test numbers.

### 1. Load three orders

```powershell
$orders = Import-Csv .\files\19-customers.csv
$orders | Format-Table
```

You should see:

```text
name      email                card
----      -----                ----
Ana Lopez ana@customer.example 4111111111111111
Lee Park  lee@customer.example 5555555555554444
Ana Lopez ana@customer.example 4111111111111111
```

Ana ordered twice.

### 2. Mask it

```powershell
$orders | Select-Object name, @{n="card";e={"**** **** **** " + $_.card.Substring(12)}}
```

You should see:

```text
name      card
----      ----
Ana Lopez **** **** **** 1111
Lee Park  **** **** **** 4444
Ana Lopez **** **** **** 1111
```

Good for a receipt. The help desk can check the last four digits and never sees the rest.

### 3. Tokenize it

Paste the whole block at once.

```powershell
$vault = @{}
$n = 1000
$safe = foreach ($o in $orders) {
  if (-not $vault.ContainsKey($o.card)) { $n++; $vault[$o.card] = "TOK-$n" }
  [pscustomobject]@{ name = $o.name; card = $vault[$o.card] }
}
$safe | Format-Table
```

You should see:

```text
name      card
----      ----
Ana Lopez TOK-1001
Lee Park  TOK-1002
Ana Lopez TOK-1001
```

Ana has the same token both times, so the shop can still see that she's a repeat customer. A thief who steals this table gets no card numbers.

### 4. Get the real number back

```powershell
$vault.GetEnumerator() | Where-Object Value -eq "TOK-1001" | Select-Object Value, Key
```

You should see:

```text
Value    Key
-----    ---
TOK-1001 4111111111111111
```

Only the vault can do that. So the vault is what you guard.

### 5. Hash it and see the catch

```powershell
$sha = [Security.Cryptography.SHA256]::Create()
foreach ($o in $orders) {
  $hash = [BitConverter]::ToString($sha.ComputeHash([Text.Encoding]::UTF8.GetBytes($o.card))).Replace("-", "")
  "$($o.name)  $($hash.Substring(0, 16))"
}
```

You should see:

```text
Ana Lopez  9BBEF19476623CA5
Lee Park  2F725BBD1F405A1E
Ana Lopez  9BBEF19476623CA5
```

Nobody can turn it back. But a card has only so many possible numbers, so a thief could hash them all and compare. That's why plain hashing is a poor way to protect card numbers.

## On the exam

**Masking** hides part of it on the screen. **Tokenization** swaps it for a stand-in, and the real value sits in a separate vault. **Hashing** can't be undone. If the business must charge the card again, it needs a token.

## Undo it

Close the PowerShell window. Nothing was saved.

---

Next: [Lab 20: Back up your files and get them back](20-backup-and-restore.md)
