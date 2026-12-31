# Lab 13: Spot three attacks in a web log

[Read the notes](../13-network-and-application-attacks.md) | [Watch the video](https://youtu.be/OwPjV5kUMvs) | [All labs](README.md)

**What you'll do:** Find three different attacks in a web server's log.

**Exam objective:** 2.5

**Time:** 15 minutes

**Before you start:** Do the [five minute setup](README.md#set-up-once) once, then open PowerShell and run `cd $HOME\secplus-labs`. Works without admin rights. The log is one we wrote and the addresses belong to nobody.

### 1. See what normal looks like

```powershell
Get-Content .\files\13-web-log.txt -TotalCount 5
```

You should see:

```text
2027-01-13 09:00:25 192.0.2.18 GET /track?id=2044 200 1295
2027-01-13 09:00:34 192.0.2.47 GET /track 200 3895
2027-01-13 09:01:16 192.0.2.11 GET /contact 200 1207
2027-01-13 09:01:26 192.0.2.33 GET /track?id=2044 200 1472
2027-01-13 09:01:46 192.0.2.11 GET /track?id=2044 200 1384
```

Each line has the time, the visitor's address, the page, the result code and the size.

### 2. Look for injection

A tracking number should be a number. A quote mark in it is a bad sign.

```powershell
Select-String -Path .\files\13-web-log.txt -Pattern "'" | ForEach-Object { $_.Line }
```

You should see:

```text
2027-01-13 09:06:15 198.51.100.23 GET /track?id=1881'%20OR%20'1'='1 200 48210
2027-01-13 09:06:49 198.51.100.23 GET /track?id=1881'%20UNION%20SELECT%20name,password%20FROM%20users-- 500 312
```

`%20` is a space. The first request asks for a parcel where the number matches **or** where 1 equals 1, and that's always true. Look at its size, 48210. Normal pages are under 5300, so it probably gave back far more than one parcel.

### 3. Look for someone climbing folders

```powershell
Select-String -Path .\files\13-web-log.txt -Pattern "../" -SimpleMatch | ForEach-Object { $_.Line }
```

You should see:

```text
2027-01-13 09:15:16 203.0.113.77 GET /download?file=../../../../etc/passwd 200 1874
2027-01-13 09:15:24 203.0.113.77 GET /download?file=../../../../windows/win.ini 404 162
```

Code 200 means the server sent something back, so treat the first one as if it **worked**. Code 404 means the second file wasn't found.

### 4. Look for the server being used as a messenger

```powershell
Select-String -Path .\files\13-web-log.txt -Pattern "url=http" | ForEach-Object { $_.Line }
```

You should see:

```text
2027-01-13 09:21:42 192.0.2.140 GET /fetch?url=http://169.254.169.254/latest/meta-data/ 200 622
```

`169.254.169.254` is an address that only a cloud server can reach. It can hand out that server's own passwords.

### 5. Decide which one to handle first

<details><summary>Answer</summary>

All three got a 200, so all three may have worked. Start with the last one. If it gave out the server's cloud login, the attacker may already be past the website. Then handle the injection, because customer data may be gone.

</details>

## On the exam

**Injection** puts commands in a box meant for data. **Directory traversal** uses `../` to climb out of the web folder. **Server-side request forgery** makes the server fetch something for the attacker, often from an inside address.

## Undo it

Nothing to undo.

---

Next: [Lab 14: Read a sign-in log](14-read-a-sign-in-log.md)
