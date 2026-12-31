# 1.3 Encryption and hashing

[Watch the video](https://youtu.be/1DDfBc_RgE8) | [Do the lab](labs/04-hash-and-salt.md) | [Back to the guide](README.md)

**The big idea:** What hides data and what proves it wasn't changed.

## Encryption

It hides data from anyone without the key.

| Term | Meaning | Clue words |
|---|---|---|
| Algorithm | The published recipe, like AES or RSA. The recipe isn't the secret. The key is. | outdated algorithm |
| Key length | Each extra bit doubles the keys an attacker has to try. | short key |
| Symmetric | One shared key locks and unlocks. It's fast. | bulk data, one key |
| Asymmetric | A public key locks and only the matching private key unlocks. It's slow. | key pair |
| Key exchange | Two sides agree on a session key that never crosses the wire. | Diffie-Hellman |

## Data at rest

Pick the level that stops the threat.

| Term | Meaning | Clue words |
|---|---|---|
| Full disk | Locks the whole drive, operating system included. | lost or stolen laptop |
| Partition or volume | Locks one section or whatever shows as a single drive. | part of a disk |
| File | Stays locked wherever the file is copied. | shared folder |
| Database or record | Locks a whole database or a single entry in it. | hide one record from the admin |

## Data in transit

A protocol is the full rulebook for a protected conversation.

| Term | Meaning | Clue words |
|---|---|---|
| TLS | Protects websites. It replaced SSL, which is retired. | HTTPS |
| IPsec | Builds encrypted tunnels between networks. | VPN between sites |
| SSH | Protects remote command line sessions. | remote admin |

## Hashing

A fingerprint that shows if anything changed.

| Term | Meaning | Clue words |
|---|---|---|
| Hash | Any input becomes a fixed-length string. There's no key and no way back. | integrity, file unchanged |
| Collision | Two inputs with the same hash. It's why MD5 and SHA-1 are out. | broken hash |
| Salt | A random value added to each password before hashing. It isn't a secret. | rainbow table, same hash |
| Key stretching | Slows down every guess on purpose. | slow password hashing |

## Tools and hiding

Where keys live and what only looks like protection.

| Term | Meaning | Clue words |
|---|---|---|
| TPM | A chip inside one computer that guards its keys. | one laptop, startup check |
| HSM | A hardened device that does key work for many servers. | certificate authority keys |
| Obfuscation | Makes code or data hard to read without locking it. Steganography hides it in a picture. | hidden in plain sight |

## Easy to mix up

| Which one? | How to tell |
|---|---|
| Hashing or encryption | Encryption has a key and is meant to be undone. A hash has no key and can't be turned back. |
| Sign or lock | Sign with your own private key. Lock a message with the recipient's public key. |
| TPM or HSM | A TPM is a chip in one computer. An HSM is a separate device that serves many. |
| Salt or key | A key has to stay secret. A salt only has to be different for every password. |

## Check yourself

**1.** A media company needs to encrypt 40 terabytes of raw video overnight. Which kind of encryption fits best?

A. Symmetric  B. Asymmetric  C. Steganography  D. Hashing

<details><summary>Answer</summary>

**A. Symmetric.** One shared key is fast, so it handles bulk data.

- B: A key pair is much slower. It's kept for small tasks like setting up keys.
- C: This hides data inside something ordinary. It isn't bulk encryption.
- D: A hash can't be turned back into the video.

</details>

**2.** A company links its warehouse network to its head office over the internet. Which protocol builds an encrypted tunnel between the two?

A. SSL  B. IPsec  C. SHA-256  D. FTP

<details><summary>Answer</summary>

**B. IPsec.** IPsec is the usual choice for tunnels between networks.

- A: SSL is retired.
- C: That's a hashing algorithm.
- D: Plain FTP sends everything as readable text.

</details>

**3.** A supplier wants a buyer to be able to check that a price list came from the supplier and wasn't edited. Which key signs the list?

A. The buyer's public key  B. The buyer's private key  C. The supplier's public key  D. The supplier's private key

<details><summary>Answer</summary>

**D. The supplier's private key.** Only the supplier has it, so the signature proves where the list came from.

- A: That key would lock a message for the buyer.
- B: Only the buyer has that key.
- C: Everyone has this one. It's used to check the signature.

</details>

There are more in [the video](https://youtu.be/1DDfBc_RgE8), and 30 in the [free practice test](https://infosecjobs.io/prep/security-plus/sample).
