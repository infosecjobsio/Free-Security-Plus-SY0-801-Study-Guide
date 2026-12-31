# 1.3 PKI and certificates

[Watch the video](https://youtu.be/LexqVCB2Lx4) | [Do the lab](labs/03-read-a-certificate.md) | [Back to the guide](README.md)

**The big idea:** How a browser decides which sites to trust.

## PKI and its keys

The whole system that lets strangers trust each other's keys.

| Term | Meaning | Clue words |
|---|---|---|
| PKI | Public key infrastructure: the keys, the certificates, the authorities and the rules. | the overall framework |
| Public key | Share it freely. It locks data for you and checks your signature. | safe to publish |
| Private key | Only the owner may use it. If it leaks, make a new pair and revoke the certificate. | exposed, compromised |
| Key escrow | A trusted third party holds a copy of an encryption key and releases it only under agreed rules. | lost key, employee left |

## Certificates

An ID card for a public key.

| Term | Meaning | Clue words |
|---|---|---|
| Certificate | Ties a public key to a name, with dates and a signature. It never holds the private key. | binds a key to an identity |
| Third-party | Signed by an outside authority that browsers already trust. | public website |
| Self-signed | Signed with its own key. It still encrypts, but nobody else vouches for it. | browser warning, internal test |
| Wildcard | One certificate for every subdomain one level down, written with a star. | many subdomains, one certificate |

## Who signs it

Each signer is vouched for by the one above.

| Term | Meaning | Clue words |
|---|---|---|
| Certificate authority | Checks an identity then signs the certificate with its own private key. | issues and signs |
| Intermediate | Does the everyday signing so the root can stay offline. | middle of the chain |
| Root of trust | Where the chain stops. It's already in your browser's trust store. | trusted by default |

## Canceling one early

How a system finds out a certificate was revoked.

| Term | Meaning | Clue words |
|---|---|---|
| CRL | A list of revoked serial numbers that systems download. | published list |
| OCSP | Asks about one certificate and gets back good, revoked or unknown. | live check, real time |
| OCSP stapling | The website fetches that signed answer first and hands it over with its certificate. | the site brings the proof |

## Easy to mix up

| Which one? | How to tell |
|---|---|
| CRL or CSR | A CRL is a list of canceled certificates. A CSR is a request for a new one. |
| Revoked or expired | An expired certificate ran out on its date. A revoked one was canceled early on purpose. |
| Self-signed or not encrypted | A self-signed certificate still encrypts. The problem is that nobody outside vouches for it. |
| Root or self-signed site | Both sign themselves. The root is trusted because it was put in the trust store on purpose. |

## Check yourself

**1.** An engineer who encrypted ten years of design files leaves without notice, and nobody else has the key. What would have let the company open the files?

A. OCSP stapling  B. A wildcard certificate  C. Key escrow  D. A public certificate authority

<details><summary>Answer</summary>

**C. Key escrow.** A trusted third party would hold a copy of the key and release it under agreed rules.

- A: Stapling proves that a certificate hasn't been revoked.
- B: That covers many subdomains. It recovers nothing.
- D: An authority signs certificates. It doesn't keep a customer's private key.

</details>

**2.** A small team needs a certificate for a lab server that only its own three testers will ever open. Which choice is reasonable?

A. No certificate at all  B. A self-signed certificate  C. A certificate revocation list  D. A copy of the public website's private key

<details><summary>Answer</summary>

**B. A self-signed certificate.** Nobody outside needs to trust it, and it still encrypts the connection.

- A: Then the connection wouldn't be encrypted.
- C: That's a list of canceled certificates.
- D: Copying a private key around exposes it.

</details>

**3.** A partner's server downloads a list of canceled certificates each night. One certificate was revoked at noon, and the server accepted it at 3 PM. What does this show?

A. The certificate had expired  B. Self-signed certificates can't be revoked  C. OCSP was turned on  D. A CRL is only as fresh as the last download

<details><summary>Answer</summary>

**D. A CRL is only as fresh as the last download.** The server only knew what was on the list the night before.

- A: It was revoked early. Expiring is a different thing.
- B: Nothing says it was self-signed.
- C: A live check would have come back revoked.

</details>

There are more in [the video](https://youtu.be/LexqVCB2Lx4), and 30 in the [free practice test](https://infosecjobs.io/prep/security-plus/sample).
