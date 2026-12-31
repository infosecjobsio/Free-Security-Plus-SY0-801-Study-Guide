# Hands-on Labs

[Back to the guide](../README.md)

One short lab for each lesson. Each takes 10 to 20 minutes, costs nothing and runs on a normal laptop. You look at your own computer or at practice files we wrote. Nothing here scans anyone else, runs real malware or switches off your protection.

## Set up once

You need a Windows 10 or 11 computer. Nothing to install and no admin rights.

1. Click **Start**, type `powershell` and open **Windows PowerShell**.
2. Copy these lines, paste them in and press **Enter**. To paste, right-click inside the window.

```powershell
New-Item -ItemType Directory $HOME\secplus-labs -Force | Out-Null
cd $HOME\secplus-labs
Invoke-WebRequest -UseBasicParsing https://github.com/infosecjobsio/Free-Security-Plus-SY0-801-Study-Guide/archive/refs/heads/main.zip -OutFile guide.zip
tar -xf guide.zip
Copy-Item .\Free-*\labs\files . -Recurse -Force
Test-Path .\files\01-controls.csv
```

3. If Windows warns about pasting several lines, choose **Paste anyway**. The last line should say `True`. That's it.

Next time, open PowerShell and run `cd $HOME\secplus-labs`.

**When you're finished with all the labs,** delete everything with `cd $HOME` and then `Remove-Item secplus-labs -Recurse`.

**On a Mac or Linux?** Install PowerShell 7 and use the same commands, with `unzip guide.zip` in place of the `tar` line. The steps that look at Windows itself won't work, and those are marked in the table.

## The labs

| Lab | Objective | Time | Where it runs |
|---|---|---|---|
| [Lab 01: Find the controls on your own laptop](01-find-your-controls.md) | 1.1 | 15 min | Windows for part of it |
| [Lab 02: Make a change and back it out](02-back-out-a-change.md) | 1.2 | 15 min | Any computer |
| [Lab 03: Read a certificate and make your own](03-read-a-certificate.md) | 1.3 | 20 min | Windows for part of it |
| [Lab 04: Hash and salt a password](04-hash-and-salt.md) | 1.3 | 15 min | Any computer |
| [Lab 05: Decide what to fix first](05-what-to-fix-first.md) | 2.1 | 10 min | Any computer |
| [Lab 06: Who did it and why](06-who-did-it.md) | 2.2 | 10 min | Any computer |
| [Lab 07: Take a fake message apart](07-take-a-message-apart.md) | 2.3 | 10 min | Any computer |
| [Lab 08: Catch a tampered update](08-catch-a-tampered-update.md) | 2.3 | 10 min | Any computer |
| [Lab 09: Read the badge log](09-read-the-badge-log.md) | 2.3 | 10 min | Any computer |
| [Lab 10: See what your computer exposes](10-see-what-you-expose.md) | 2.4 | 15 min | Windows only |
| [Lab 11: Hunt for secrets and stale logins](11-secrets-and-stale-logins.md) | 2.4 | 10 min | Any computer |
| [Lab 12: Name that malware](12-name-that-malware.md) | 2.5 | 15 min | Windows for part of it |
| [Lab 13: Spot three attacks in a web log](13-attacks-in-a-web-log.md) | 2.5 | 15 min | Any computer |
| [Lab 14: Read a sign-in log](14-read-a-sign-in-log.md) | 2.5 | 15 min | Any computer |
| [Lab 15: Hidden prompts and a poisoned filter](15-hidden-prompts-and-poison.md) | 2.6 | 15 min | Windows for part of it |
| [Lab 16: Review a cloud setup](16-review-a-cloud-setup.md) | 3.1 | 10 min | Any computer |
| [Lab 17: Draw a threat model](17-draw-a-threat-model.md) | 3.2 | 20 min | Paper |
| [Lab 18: Find and label personal data](18-label-the-data.md) | 3.3 | 10 min | Any computer |
| [Lab 19: Hide a card number three ways](19-hide-a-card-number.md) | 3.3 | 15 min | Any computer |
| [Lab 20: Back up your files and get them back](20-backup-and-restore.md) | 3.4 | 20 min | Any computer |
| [Lab 21: Work out RTO and RPO](21-work-out-rto-and-rpo.md) | 3.4 | 15 min | Any computer |
| [Lab 22: Set a tripwire and read a honeypot](22-tripwire-and-honeypot.md) | 4.1 | 20 min | Any computer |
| [Lab 23: Fix the firewall rules](23-fix-the-firewall-rules.md) | 4.1 | 15 min | Windows for part of it |
| [Lab 24: Read the headers](24-read-the-headers.md) | 4.1 | 15 min | Windows for part of it |

## If something goes wrong

- **"Cannot find path":** you're in another folder. Run `cd $HOME\secplus-labs`.
- **You see `>>` and nothing happens:** PowerShell is waiting for the rest of a block. Press **Ctrl + C** and paste the whole block again.
- **A folder already exists:** you ran the lab before. Do the "Undo it" step at the bottom and start over.
- **It still doesn't work:** [open an issue](../../../issues) with the lab number and the red text.

## How these were tested

Every step that isn't about Windows itself was run in PowerShell 7.4 on Linux, and the output you see is what it printed. The steps that look at Windows settings were checked against Microsoft's documentation and haven't been run by us on a Windows computer yet. If yours looks different, tell us and we'll fix the page.

Only use what you learn here on computers you own or have permission to test.
