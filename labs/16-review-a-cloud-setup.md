# Lab 16: Review a cloud setup

[Read the notes](../16-architecture-models.md) | [Watch the video](https://youtu.be/cgAzz8YgDuo) | [All labs](README.md)

**What you'll do:** Review a cloud setup file and find four mistakes before they go live.

**Exam objective:** 3.1

**Time:** 10 minutes

**Before you start:** Do the [five minute setup](README.md#set-up-once) once, then open PowerShell and run `cd $HOME\secplus-labs`. Works without admin rights or a cloud account.

### 1. Read the setup

It's a simplified format, close to what real tools use.

```powershell
Get-Content .\files\16-cloud-setup.txt
```

You should see:

```text
# Cloud setup for the parcel tracking site
storage "customer-labels" {
  public_access = true
  encryption    = false
}
firewall "web" {
  allow_port    = 443
  allow_from    = "0.0.0.0/0"
}
firewall "admin" {
  allow_port    = 22
  allow_from    = "0.0.0.0/0"
}
database "orders" {
  public_access = false
  encryption    = true
  backups_days  = 0
}
```

`0.0.0.0/0` means anyone on the internet. Port 443 is the public website and port 22 is the admin login.

### 2. Find the lines worth a look

```powershell
Select-String -Path .\files\16-cloud-setup.txt -Pattern "public_access|encryption|allow_from|backups" | ForEach-Object { "line $($_.LineNumber): $($_.Line.Trim())" }
```

You should see:

```text
line 3: public_access = true
line 4: encryption    = false
line 8: allow_from    = "0.0.0.0/0"
line 12: allow_from    = "0.0.0.0/0"
line 15: public_access = false
line 16: encryption    = true
line 17: backups_days  = 0
```

Which four are mistakes? One of the `0.0.0.0/0` lines is fine.

<details><summary>Answers</summary>

- **Customer labels are public.** Names and addresses would be open to anyone.
- **Customer labels aren't encrypted.**
- **The admin login is open to the world.** Only the company's own addresses should reach it.
- **The orders database keeps no backups.**

The website on port 443 is meant to be open to everyone.

</details>

### 3. Fix one and prove it

```powershell
(Get-Content .\files\16-cloud-setup.txt) -replace "backups_days  = 0", "backups_days  = 7" | Set-Content 16-fixed.txt
Compare-Object (Get-Content .\files\16-cloud-setup.txt) (Get-Content 16-fixed.txt)
```

You should see:

```text
InputObject         SideIndicator
-----------         -------------
  backups_days  = 7 =>
  backups_days  = 0 <=
```

A teammate can review that one line before it goes live. Clicking around in a web console leaves nothing to review.

### 4. Who's responsible?

The provider runs the building, the hardware and the network. In this setup, who's responsible for the public storage?

<details><summary>Answer</summary>

You are. With **shared responsibility**, the provider secures the cloud and the customer secures what they put in it and how they set it up.

</details>

## On the exam

**Infrastructure as Code** means the setup is written in a file, so it can be reviewed, repeated and tracked. It also repeats a mistake everywhere the file is used.

## Undo it

Run `Remove-Item 16-fixed.txt`.

---

Next: [Lab 17: Draw a threat model](17-draw-a-threat-model.md)
