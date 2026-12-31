# Lab 07: Take a fake message apart

[Read the notes](../07-message-and-browser-threat-vectors.md) | [Watch the video](https://youtu.be/pCEx9ps0v0Y) | [All labs](README.md)

**What you'll do:** Take a suspicious message apart without clicking anything in it.

**Exam objective:** 2.3

**Time:** 10 minutes

**Before you start:** Do the [five minute setup](README.md#set-up-once) once, then open PowerShell and run `cd $HOME\secplus-labs`. Works without admin rights. The message is one we wrote. Its addresses end in `.example`, which can never be a real site.

### 1. Read it as plain text

Don't double-click the file. Look at what's inside it.

```powershell
Get-Content .\files\07-message.html
```

You should see:

```text
<html>
<body>
<p>Hi,</p>
<p>Your mailbox is almost full. New messages will be held after 5 PM today.</p>
<p>Sign in to keep your mail: <a href="https://mail.parcelpine.example.account-check.example/login">https://mail.parcelpine.example</a></p>
<p>Questions? Visit the <a href="https://help.parcelpine.example/mail">help page</a>.</p>
<p>IT Support</p>
<img src="https://account-check.example/open.gif?user=dana" width="1" height="1">
</body>
</html>
```

### 2. Pull out every link

```powershell
$html = Get-Content .\files\07-message.html -Raw
[regex]::Matches($html, '<a href="([^"]+)">([^<]+)</a>') | ForEach-Object {
  "Shows: " + $_.Groups[2].Value
  "Goes:  " + $_.Groups[1].Value
  ""
}
```

You should see:

```text
Shows: https://mail.parcelpine.example
Goes:  https://mail.parcelpine.example.account-check.example/login

Shows: help page
Goes:  https://help.parcelpine.example/mail
```

The first link shows the company's mail address and goes to `account-check.example`. Everything to the left of that is just decoration.

### 3. Find what you can't see

```powershell
Select-String -Path .\files\07-message.html -Pattern "<img" | ForEach-Object { $_.Line }
```

You should see:

```text
<img src="https://account-check.example/open.gif?user=dana" width="1" height="1">
```

It's a picture one pixel wide. If your mail app loads it, the sender learns that `dana` opened the message.

### 4. Name the tricks

Find three reasons not to trust this message.

<details><summary>Answers</summary>

- **Rush:** mail stops after 5 PM today.
- **Fake link:** the text and the address don't match.
- **Hidden tracker:** the tiny picture reports back.

The second link does go to the company's own help page. Attackers mix in good links so the message feels normal.

</details>

## On the exam

What the link **says** and where it **goes** are two different things. Read a web address from the right side: the real owner is the part just before the last ending.

## Undo it

Nothing to undo.

---

Next: [Lab 08: Catch a tampered update](08-catch-a-tampered-update.md)
