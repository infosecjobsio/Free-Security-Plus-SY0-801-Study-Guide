# Lab 23: Fix the firewall rules

[Read the notes](../23-firewalls-and-intrusion-detection.md) | [Watch the video](https://youtu.be/dOsPO4jeTSc) | [All labs](README.md)

**What you'll do:** Read firewall rules from top to bottom and fix two that are in the wrong order.

**Exam objective:** 4.1

**Time:** 15 minutes

**Before you start:** Do the [five minute setup](README.md#set-up-once) once, then open PowerShell and run `cd $HOME\secplus-labs`. Works without admin rights. You test the rules in a small simulator and your real firewall stays as it is.

### 1. Read the rules

```powershell
$rules = Import-Csv .\files\23-firewall-rules.csv
$rules | Format-Table
```

You should see:

```text
order action source   port
----- ------ ------   ----
1     allow  any      443
2     allow  10.0.5.0 22
3     deny   any      22
4     deny   10.0.9.0 443
```

Port 443 is the website and port 22 is the admin login. `10.0.5.0` is the admin network. `10.0.9.0` is the guest Wi-Fi, which shouldn't reach this website.

### 2. Make a small simulator

Paste the whole block at once.

```powershell
function Test-Rule($source, $port, $rules) {
  foreach ($r in $rules) {
    if (($r.source -eq "any" -or $r.source -eq $source) -and $r.port -eq $port) {
      return "$source to port $port : $($r.action) (rule $($r.order))"
    }
  }
  "$source to port $port : deny (no rule matched)"
}
```

It only matches the exact address, so `10.0.5.0` stands for that whole network here.

### 3. Guess first and then test

Write down allow or deny for each of these four before you run them.

```powershell
Test-Rule "10.0.5.0" 22 $rules
Test-Rule "203.0.113.5" 22 $rules
Test-Rule "10.0.9.0" 443 $rules
Test-Rule "203.0.113.5" 3389 $rules
```

You should see:

```text
10.0.5.0 to port 22 : allow (rule 2)
203.0.113.5 to port 22 : deny (rule 3)
10.0.9.0 to port 443 : allow (rule 1)
203.0.113.5 to port 3389 : deny (no rule matched)
```

The third one is wrong. The guest Wi-Fi was meant to be blocked. Rule 1 let it in before rule 4 had a chance.

The fourth matched nothing, so it was denied. That's the implicit deny.

### 4. Fix the order

Put the narrow rule above the broad one.

```powershell
$fixed = $rules[3], $rules[0], $rules[1], $rules[2]
Test-Rule "10.0.9.0" 443 $fixed
Test-Rule "203.0.113.5" 443 $fixed
```

You should see:

```text
10.0.9.0 to port 443 : deny (rule 4)
203.0.113.5 to port 443 : allow (rule 1)
```

Guests are blocked and customers still get in.

### 5. Look at your real firewall

```powershell
Get-NetFirewallProfile | Select-Object Name, Enabled, DefaultInboundAction
```

`NotConfigured` means Windows uses its built-in default, which is to block traffic nobody asked for.

Windows Firewall doesn't go by list order. A block rule there normally beats an allow rule. Most network firewalls, and the exam, read from the top.

### 6. One more

Someone swaps rules 2 and 3 in the first list. What breaks?

<details><summary>Answer</summary>

The admins are locked out. "Deny any on port 22" would come first and match them too.

</details>

## On the exam

Rules are read **from the top** and the first match wins. Anything that matches no rule hits the **implicit deny**. If a rule seems to be ignored, look for a broader one above it.

## Undo it

Close the PowerShell window. Nothing was saved.

---

Next: [Lab 24: Read the headers](24-read-the-headers.md)
