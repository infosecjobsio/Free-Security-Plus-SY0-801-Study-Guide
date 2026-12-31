# Lab 18: Find and label personal data

[Read the notes](../18-data-types-and-classifications.md) | [Watch the video](https://youtu.be/vGqMnWejaIU) | [All labs](README.md)

**What you'll do:** Search a folder for personal data and label every file.

**Exam objective:** 3.3

**Time:** 10 minutes

**Before you start:** Do the [five minute setup](README.md#set-up-once) once, then open PowerShell and run `cd $HOME\secplus-labs`. Works without admin rights. The card number is a public test number and the Social Security number can't belong to anyone.

### 1. See the files

```powershell
Get-ChildItem .\files\18-files | Select-Object Name
```

You should see:

```text
Name
----
clinic-note.txt
menu.txt
merger-plan.txt
new-hire.txt
price-list.txt
refund-request.txt
```

### 2. Search for card numbers

This pattern means four groups of four digits.

```powershell
Get-ChildItem .\files\18-files | Select-String -Pattern "\b\d{4} \d{4} \d{4} \d{4}\b" | Select-Object Filename, Line
```

You should see:

```text
Filename           Line
--------           ----
refund-request.txt Card: 4111 1111 1111 1111
```

### 3. Search for Social Security numbers

```powershell
Get-ChildItem .\files\18-files | Select-String -Pattern "\b\d{3}-\d{2}-\d{4}\b" | Select-Object Filename, Line
```

You should see:

```text
Filename     Line
--------     ----
new-hire.txt SSN: 000-12-3456
```

The clinic note has a date of birth in it. Why didn't it show up?

### 4. Read what the search missed

```powershell
Get-Content .\files\18-files\clinic-note.txt, .\files\18-files\merger-plan.txt
```

You should see:

```text
Patient: Lee Park
Date of birth: 1990-04-02
Visit: knee pain
Not announced. Leadership only.
We plan to buy OldHost Web in March.
```

A pattern finds numbers. It can't tell that a merger plan is a secret. That's why **people** label files too.

### 5. Label all six

Use public, internal, confidential or restricted, and name the rule if there is one.

<details><summary>Answers</summary>

| File | Label | Rule |
|---|---|---|
| menu.txt | Public | None |
| price-list.txt | Public | None |
| refund-request.txt | Restricted | PCI DSS |
| new-hire.txt | Restricted | State privacy laws |
| clinic-note.txt | Restricted | HIPAA |
| merger-plan.txt | Confidential | None, but leaking it could break trading laws |

Label names differ from company to company. The date of birth was missed because it's written year first, and the pattern looks for three digits, then two, then four.

</details>

## On the exam

Match the data to the rule. Card data means PCI DSS, which is an industry **standard** and not a law. Patient data in the US means HIPAA. Personal data of people in the EU means GDPR.

## Undo it

Nothing to undo.

---

Next: [Lab 19: Hide a card number three ways](19-hide-a-card-number.md)
