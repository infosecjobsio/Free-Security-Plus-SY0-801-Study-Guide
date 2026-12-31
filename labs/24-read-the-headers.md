# Lab 24: Read the headers

[Read the notes](../24-email-and-endpoint-security.md) | [Watch the video](https://youtu.be/4Q0NAkaEK8I) | [All labs](README.md)

**What you'll do:** Read a message's hidden headers and prove that it didn't come from who it says.

**Exam objective:** 4.1

**Time:** 15 minutes

**Before you start:** Do the [five minute setup](README.md#set-up-once) once, then open PowerShell and run `cd $HOME\secplus-labs`. Works without admin rights. The message is one we wrote.

### 1. Read the headers

```powershell
Get-Content .\files\24-headers.txt
```

You should see:

```text
From: "Parcelpine Payroll" <payroll@parcelpine.example>
Reply-To: payroll.parcelpine@freemail.example
Return-Path: <bounce@bulk-sender.example>
To: dana@parcelpine.example
Subject: Confirm your bank details today
Received: from mail.bulk-sender.example (203.0.113.41) by mx.parcelpine.example; Fri, 15 Jan 2027 08:12:09 +0000
Authentication-Results: mx.parcelpine.example;
 spf=pass smtp.mailfrom=bulk-sender.example;
 dkim=pass header.d=bulk-sender.example;
 dmarc=fail (p=none) header.from=parcelpine.example
```

### 2. Pull out the three results

```powershell
Select-String -Path .\files\24-headers.txt -Pattern "spf=|dkim=|dmarc=" | ForEach-Object { $_.Line.Trim() }
```

You should see:

```text
spf=pass smtp.mailfrom=bulk-sender.example;
dkim=pass header.d=bulk-sender.example;
dmarc=fail (p=none) header.from=parcelpine.example
```

SPF and DKIM both passed. So why did DMARC fail?

<details><summary>Answer</summary>

They passed for `bulk-sender.example`, the attacker's own domain. The person reading sees `parcelpine.example`. DMARC compares the two, and they don't match.

</details>

### 3. Find where a reply would go

```powershell
Select-String -Path .\files\24-headers.txt -Pattern "^From|^Reply-To" | ForEach-Object { $_.Line }
```

You should see:

```text
From: "Parcelpine Payroll" <payroll@parcelpine.example>
Reply-To: payroll.parcelpine@freemail.example
```

Answer the message and your bank details go to a free mail account.

### 4. Look up a real policy

```powershell
Resolve-DnsName -Type TXT _dmarc.cisa.gov | Select-Object -ExpandProperty Strings
```

You should see a line that starts with `v=DMARC1`. Find the `p=` part:

- `p=none` only watches.
- `p=quarantine` sends failures to spam.
- `p=reject` refuses them.

Try it with a company you know. Our practice message said `p=none`, so it was delivered anyway.

### 5. Check your own mail

Open a message in your own mailbox. In Gmail, click the three dots and then **Show original**. In Outlook on the web, click the three dots, then **View** and then **View message source**. Find the same three results.

## On the exam

**SPF** checks if the server was allowed to send. **DKIM** checks a signature. **DMARC** checks that the domain people see matches one of those two and says what to do if it doesn't.

## Undo it

Nothing to undo.

---

That's the last lab so far. [Back to all labs](README.md)
