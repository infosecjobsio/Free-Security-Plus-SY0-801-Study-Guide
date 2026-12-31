# 2.3 People and smart device vectors

[Watch the video](https://youtu.be/VDavSERIpuE) | [Do the lab](labs/09-read-the-badge-log.md) | [Back to the guide](README.md)

**The big idea:** How a visitor, a badge or a camera (IoT) can reach the machines that run a plant (OT).

## Human-based

People are the way in.

| Term | Meaning | Clue words |
|---|---|---|
| Impersonation | Pretending to be someone else to get access. | fake inspector, fake IT |
| Contractor | An outside worker whose access can outlive the work. | outside worker, project ended |
| Visitor | A guest who is only there for a short time. | no escort |
| Biometric | A body trait that can be copied and can't be changed. | photo fools a face reader |
| Watering hole | A trusted website that an attacker infected. | industry forum |

## Physical-based

Ways into the building itself.

| Term | Meaning | Clue words |
|---|---|---|
| Lock and key | Keys get copied, lost or never returned. | unreturned key |
| Access vestibule | A small room with two doors that lets in one person at a time. | stops tailgating |
| Access passes | Badges, cards and fobs that open doors. | badge still works after leaving |

## Signal-based

Tell them apart by distance.

| Term | Meaning | Clue words |
|---|---|---|
| Bluetooth | Reaches across a room. | discoverable headset |
| Radio frequency | The broad term for wireless signals. | gate remote, replayed code |
| NFC | Works over a few centimeters. | tap to pay |

## IoT-based

Everyday devices with a network connection.

| Term | Meaning | Clue words |
|---|---|---|
| Cameras | Often keep the factory password. | reachable from the internet |
| Sensors | Can be made to report false readings. | wrong temperature |
| Printers | Keep copies of what they printed. | stored scans |

## OT-based

Systems that run something physical.

| Term | Meaning | Clue words |
|---|---|---|
| Operational technology | Pumps, valves and factory lines. A failure can hurt people. | controller, turbine, valve |

## Easy to mix up

| Which one? | How to tell |
|---|---|
| IoT or OT | IoT is an everyday connected device. OT runs a physical process, even when it's on a network. |
| Watering hole or impersonation | In a watering hole the victims go to an infected site on their own. In impersonation someone comes to them. |
| Contractor or access pass | A contractor is an outside worker. A former employee's badge that still works is an access pass problem. |
| NFC or radio frequency | NFC is a kind of radio. Pick it when the devices touch or nearly touch, and save radio frequency for the rest. |

## Check yourself

**1.** A caller claims to be from the company's bank and needs the office manager's login to stop a payment. What should the office manager do first?

A. Give the login and then report it  B. Ask the caller for a phone number to call back  C. Call the bank on a number the office already has  D. Send the login by text instead

<details><summary>Answer</summary>

**C. Call the bank on a number the office already has.** Checking through a channel you already trust is the defense against impersonation.

- A: By then the login is already gone.
- B: The caller would give a number that isn't the bank's.
- D: The caller still gets the login.

</details>

**2.** A museum wants to be sure that nobody can slip in behind an employee at the vault door. What should it build?

A. A second camera  B. A master key system  C. A visitor log  D. An access vestibule

<details><summary>Answer</summary>

**D. An access vestibule.** The second door stays shut until the first one closes, so one person gets through at a time.

- A: A camera records what happened. It doesn't stop it.
- B: More people could end up with a key that opens everything.
- C: A log shows who signed in. It stops nobody at the door.

</details>

**3.** A city's traffic lights are run by controllers on a network. An attacker changes their timing. Which vector fits best?

A. IoT-based  B. Signal-based  C. Physical-based  D. OT-based

<details><summary>Answer</summary>

**D. OT-based.** The controllers run something physical, so they're operational technology.

- A: Being on a network doesn't make it IoT.
- B: No radio signal was used.
- C: Nobody had to enter a building.

</details>

There are more in [the video](https://youtu.be/VDavSERIpuE), and 30 in the [free practice test](https://infosecjobs.io/prep/security-plus/sample).
