# 3.3 Data types and classifications

[Watch the video](https://youtu.be/vGqMnWejaIU) | [Do the lab](labs/18-label-the-data.md) | [Back to the guide](README.md)

**The big idea:** How to tell what a file is, how sensitive it is and which rules come with it.

## Data types

The word describes the layout and not the risk.

| Term | Meaning | Clue words |
|---|---|---|
| Structured | Every piece has its own labeled spot. | rows, fields, tables |
| Unstructured | No fixed layout. | photos, emails, recordings |

## Data states

Each one needs its own protection.

| Term | Meaning | Clue words |
|---|---|---|
| At rest | Stored somewhere. Encrypt the disk or the file. | drive, backup |
| In transit | Moving across a network. Use TLS. | being sent |
| In use | Open in memory. The hardest to protect. | being processed |

## Classification

How much harm would a leak do?

| Term | Meaning | Clue words |
|---|---|---|
| Public | Anyone may see it. | already on the website |
| Sensitive | Could hurt a person or the business. | general warning |
| Confidential | For the people who need it at work. It's the lowest US national security level. | need it for their work |
| Secret and top secret | Government levels for serious and exceptionally grave damage. | military |
| Restricted | A short list of named people. | tightest in a company |
| Critical | The business can't run without it. | losing it hurts most |

## Handling

Make the label visible and useful.

| Term | Meaning | Clue words |
|---|---|---|
| Marking | The part a person reads. | banner on the page |
| Labeling | A tag stored with the file for software. | DLP can stop it |
| Data location | The country the servers are in. | whose laws apply |
| Geofencing | Checks where the person is. | blocked outside a region |

## Rules that come with it

The kind of data decides.

| Term | Meaning | Clue words |
|---|---|---|
| Health data | HIPAA covers it at health plans and most providers in the US. | hospital patients |
| Child data | COPPA covers sites and apps aimed at children under 13. | parent's permission |
| Personal data | Privacy laws like Europe's GDPR cover it. | name plus address |
| Card data | PCI DSS is an industry standard and not a law. | card payments |
| Legal hold | Stops deletion because of a lawsuit. | don't delete |

## Easy to mix up

| Which one? | How to tell |
|---|---|
| Marking or labeling | People read a marking. Software reads a label. |
| Data location or geofencing | Location is where the servers are. Geofencing is where the person is. |
| Restricted or critical | Restricted is about who may see it. Critical is about what stops working without it. |
| Law or standard | HIPAA and COPPA are laws. PCI DSS is a standard that you usually take on by contract. |

## Check yourself

**1.** A tool finds every tax number in a customer table within seconds but misses the ones in scanned letters. Why?

A. The letters are encrypted  B. The letters are unstructured data  C. The table is less sensitive  D. The letters are in transit

<details><summary>Answer</summary>

**B. The letters are unstructured data.** A scan has no labeled spots, so a tool can't simply check one column.

- A: Nothing says they're encrypted.
- C: The layout says nothing about how sensitive it is.
- D: They're stored, so they're at rest.

</details>

**2.** A company's merger plan may be read by five named people only. Which label fits best?

A. Public  B. Critical  C. Restricted  D. Sensitive

<details><summary>Answer</summary>

**C. Restricted.** A short list of named people is what restricted usually means.

- A: Then anyone could read it.
- B: That's for things the business can't run without.
- D: That's a broad warning. A tighter label fits here.

</details>

**3.** A game for nine-year-olds asks for a full name and a school. Which US law should the makers check first?

A. HIPAA  B. PCI DSS  C. GDPR  D. COPPA

<details><summary>Answer</summary>

**D. COPPA.** It covers websites and apps aimed at children under 13 and generally asks for a parent's permission.

- A: That covers health data.
- B: That's a card payment standard.
- C: That's a European privacy law.

</details>

There are more in [the video](https://youtu.be/vGqMnWejaIU), and 30 in the [free practice test](https://infosecjobs.io/prep/security-plus/sample).
