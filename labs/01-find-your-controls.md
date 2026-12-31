# Lab 01: Find the controls on your own laptop

[Read the notes](../01-security-controls.md) | [Watch the video](https://youtu.be/LjrcBK42dM4) | [All labs](README.md)

**What you'll do:** Find the security controls already on your own laptop and sort controls by category and type.

**Exam objective:** 1.1

**Time:** 15 minutes

**Before you start:** Do the [five minute setup](README.md#set-up-once) once, then open PowerShell and run `cd $HOME\secplus-labs`. Works without admin rights. You only look at settings.

### 1. See if your firewall is on

```powershell
Get-NetFirewallProfile | Select-Object Name, Enabled
```

It looks something like this:

```text
Name    Enabled
----    -------
Domain     True
Private    True
Public     True
```

That's a **technical** and **preventive** control. It stops traffic before it gets in.

### 2. See if your antivirus is on

```powershell
Get-MpComputerStatus | Select-Object AntivirusEnabled, RealTimeProtectionEnabled
```

It looks something like this:

```text
AntivirusEnabled RealTimeProtectionEnabled
---------------- -------------------------
            True                      True
```

If you use another antivirus, you may see `False` or an error here. That's normal.

### 3. See who can sign in to this computer

```powershell
Get-LocalUser | Select-Object Name, Enabled
```

`Guest` and `Administrator` should say `False`. Turning off accounts nobody uses is another preventive control.

### 4. Quiz yourself on eight controls

```powershell
Import-Csv .\files\01-quiz.csv
```

You should see:

```text
control
-------
Camera over the loading dock
Sign that says the area is monitored
Firewall rule that blocks remote desktop
Policy that tells staff to lock their screens
Restoring a server from last night's backup
Guard who checks badges at the door
Alert when someone signs in at 3 AM
Separate network for an old machine that can't be patched
```

Write down a category (technical, managerial, operational or physical) and a type (directive, deterrent, preventive, detective, corrective or compensating) for each one.

### 5. Check your answers

```powershell
Import-Csv .\files\01-controls.csv | Format-Table -Wrap
```

<details><summary>Answers</summary>

You should see:

```text
control                                                   category    type
-------                                                   --------    ----
Camera over the loading dock                              Physical    Detective
Sign that says the area is monitored                      Physical    Deterrent
Firewall rule that blocks remote desktop                  Technical   Preventive
Policy that tells staff to lock their screens             Managerial  Directive
Restoring a server from last night's backup               Technical   Corrective
Guard who checks badges at the door                       Operational Preventive
Alert when someone signs in at 3 AM                       Technical   Detective
Separate network for an old machine that can't be patched Technical   Compensating
```

The guard is the tricky one. Work that people carry out is operational, even when it happens at a door.

</details>

## On the exam

The category is **what the control is** and the type is **what it does**. A camera is physical and detective. Read the question twice, because it usually asks for only one of the two.

## Undo it

Nothing to undo. You changed nothing.

---

Next: [Lab 02: Make a change and back it out](02-back-out-a-change.md)
