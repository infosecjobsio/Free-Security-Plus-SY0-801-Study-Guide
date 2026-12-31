# Lab 03: Read a certificate and make your own

[Read the notes](../03-pki-and-certificates.md) | [Watch the video](https://youtu.be/LexqVCB2Lx4) | [All labs](README.md)

**What you'll do:** Read a real certificate, make one of your own and see why nobody trusts it.

**Exam objective:** 1.3

**Time:** 20 minutes

**Before you start:** Do the [five minute setup](README.md#set-up-once) once, then open PowerShell and run `cd $HOME\secplus-labs`. Works without admin rights. You make one test certificate and delete it at the end.

### 1. Read a real one

Open any site that starts with `https://` in your browser. Click the icon left of the address, then the line about the connection being secure, then the certificate. Find three things:

- **Issued to:** the site's name.
- **Issued by:** the certificate authority that vouched for it.
- **Expires on:** the last day it's good.

### 2. Make your own

```powershell
$cert = New-SelfSignedCertificate -DnsName "lab.example" -CertStoreLocation Cert:\CurrentUser\My
$cert | Format-List Subject, Issuer, NotAfter
```

It looks something like this:

```text
Subject  : CN=lab.example
Issuer   : CN=lab.example
NotAfter : (one year from today)
```

The subject and the issuer match. You vouched for yourself.

### 3. Ask Windows if it trusts you

```powershell
Test-Certificate -Cert $cert -Policy SSL
```

You should see a warning about a root that isn't trusted and then `False`.

### 4. Delete it

```powershell
Get-ChildItem Cert:\CurrentUser\My | Where-Object Subject -eq "CN=lab.example" | ForEach-Object { Remove-Item "Cert:\CurrentUser\My\$($_.Thumbprint)" -DeleteKey }
Get-ChildItem Cert:\CurrentUser\CA | Where-Object Subject -eq "CN=lab.example" | Remove-Item
```

The first line deletes the certificate and its private key. The second clears an extra copy if Windows kept one. Both touch only certificates named `lab.example`.

### 5. Judge six certificates

Say it's January 15, 2027. Six company sites have certificates. Four are broken, one works but carries a risk and one is fine.

```powershell
Import-Csv .\files\03-certificates.csv | Format-List
```

You should see:

```text
site                : shop.parcelpine.example
name_on_certificate : shop.parcelpine.example
issued_by           : Example Public CA
expires             : 2027-09-30
status              : good

site                : mail.parcelpine.example
name_on_certificate : *.parcelpine.example
issued_by           : Example Public CA
expires             : 2027-06-12
status              : good

site                : old.parcelpine.example
name_on_certificate : old.parcelpine.example
issued_by           : Example Public CA
expires             : 2026-11-02
status              : good

site                : printer.parcelpine.example
name_on_certificate : printer.parcelpine.example
issued_by           : printer.parcelpine.example
expires             : 2031-01-01
status              : good

site                : pay.parcelpine.example
name_on_certificate : shop.parcelpine.example
issued_by           : Example Public CA
expires             : 2027-09-30
status              : good

site                : vpn.parcelpine.example
name_on_certificate : vpn.parcelpine.example
issued_by           : Example Public CA
expires             : 2027-08-15
status              : revoked
```

Which site is fine? What would you tell the owner of each of the others?

<details><summary>Answers</summary>

- **shop:** fine.
- **mail:** works, but it's a wildcard. One stolen key would cover every name one level under `parcelpine.example`, so ask whether it needs to be.
- **old:** expired on November 2, 2026. Renew it or take the site down.
- **printer:** self-signed. Browsers will warn people.
- **pay:** the name on the certificate is for another site.
- **vpn:** revoked. The date is still good and the certificate isn't.

</details>

## On the exam

If the **subject** and the **issuer** are the same, it's self-signed. A root certificate is self-signed too, and it's trusted only because it's already in the device's trusted list.

## Undo it

Step 4 deletes the test certificate. Run it even if you stop early. It works in a new window too.

---

Next: [Lab 04: Hash and salt a password](04-hash-and-salt.md)
