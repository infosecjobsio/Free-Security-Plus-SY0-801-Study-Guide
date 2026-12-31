# 3.3 Protecting data and data roles

[Watch the video](https://youtu.be/T_dCcNIM3RI) | [Do the lab](labs/19-hide-a-card-number.md) | [Back to the guide](README.md)

**The big idea:** Who decides, which method to use and how to get rid of data for good.

## Data roles

One person decides and others carry it out.

| Term | Meaning | Clue words |
|---|---|---|
| Owner | The senior person who sets the rules. | decides who may see it |
| Custodian | Stores, backs up and sets the permissions. | usually IT |
| Steward | Looks after quality and labels. | fixes a wrong birthday |
| Operator | Handles the data in the daily routine. | front desk clerk |

## Privacy law roles

These usually describe whole companies.

| Term | Meaning | Clue words |
|---|---|---|
| Controller | Decides why personal data is collected. | sets the purpose |
| Processor | Works with it for the controller. | billing company |
| Subprocessor | Hired by the processor. | printer hired by the billing company |

## Protecting a value

Ask what somebody needs to do with it.

| Term | Meaning | Clue words |
|---|---|---|
| Encryption | Scrambled until someone uses the key. | read it again later |
| Hashing | A fingerprint that can't be turned back. | only check it |
| Masking | Shows only a part. | last four digits |
| Tokenization | A stand-in replaces the real value. | charge it without storing it |

## Sharing safely

Send less and hide who it's about.

| Term | Meaning | Clue words |
|---|---|---|
| Filtering | Lets through only the fields that are needed. | extra columns left out |
| Deidentification | Removes what points to a person. | trends without names |
| Transposition | Same characters in a new order. | shuffled digits |
| Obfuscation | Hard to understand on purpose. | confusing code |

## Getting rid of it

Deleting a file isn't enough.

| Term | Meaning | Clue words |
|---|---|---|
| Clear | Overwrites it so ordinary tools find nothing. | ordinary tools |
| Purge | Beyond what a laboratory can recover. The drive may still work. | donate or sell |
| Destroy | The drive itself is ruined. | never used again |
| Cryptographic erase | Destroys every copy of the key. | solid-state drive |
| Degaussing | A strong magnet. It does nothing to a solid-state drive. | magnetic only |

## Easy to mix up

| Which one? | How to tell |
|---|---|
| Owner or custodian | The owner decides. The custodian has the data in hand and does what was decided. |
| Hashing or encryption | If somebody has to read it again, encrypt it. If they only have to check it, hash it. |
| Masking or tokenization | Masking hides part of a value on the screen. Tokenization swaps the whole value for a stand-in. |
| Purge or destroy | Purge when the drive will be used again. Destroy when it never will. |

## Check yourself

**1.** The head of a museum's archive says that donor letters are kept for thirty years and that only two people may read them. Which role is this?

A. Custodian  B. Steward  C. Owner  D. Operator

<details><summary>Answer</summary>

**C. Owner.** Setting the period and the access is a decision, so it's the owner.

- A: A custodian carries out rules that someone else made.
- B: A steward looks after quality and labels.
- D: An operator handles the data in daily work.

</details>

**2.** A call center agent sees only the last three digits of a customer's phone number. Which method is this?

A. Tokenization  B. Masking  C. Hashing  D. Transposition

<details><summary>Answer</summary>

**B. Masking.** Part of the value is covered and the rest is shown.

- A: That swaps the whole value for a stand-in.
- C: A fingerprint shows no digits of the original.
- D: That keeps every digit in a new order.

</details>

**3.** A company runs every retired drive past a strong magnet. Later a tester still reads files from a few of them. What kind of drives were they?

A. Old tapes  B. Large hard drives  C. Encrypted hard drives  D. Solid-state drives

<details><summary>Answer</summary>

**D. Solid-state drives.** They don't store data with magnetism, so degaussing does nothing to them.

- A: Tape is magnetic, so a strong magnet wipes it.
- B: Size doesn't matter. A hard drive is magnetic.
- C: A hard drive is still magnetic when it's encrypted.

</details>

There are more in [the video](https://youtu.be/T_dCcNIM3RI), and 30 in the [free practice test](https://infosecjobs.io/prep/security-plus/sample).
