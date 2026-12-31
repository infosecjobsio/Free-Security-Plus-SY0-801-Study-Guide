# 3.1 Architecture models

[Watch the video](https://youtu.be/cgAzz8YgDuo) | [Do the lab](labs/16-review-a-cloud-setup.md) | [Back to the guide](README.md)

**The big idea:** Where each system should run and who looks after it.

## Cloud models

The main difference is who shares the equipment with you.

| Term | Meaning | Clue words |
|---|---|---|
| Public | Open to anyone who signs up. | grows on demand |
| Private | Set aside for one organization. | one company only |
| Community | Shared by groups with the same needs. | same regulator |
| Hybrid | Two or more kinds of cloud linked together. | private plus public |
| Multicloud | Services from more than one provider. | two providers |

## Who does what

Your data, your accounts and who gets access are always yours.

| Term | Meaning | Clue words |
|---|---|---|
| Shared responsibility | The provider secures the buildings and the equipment. You secure what you put there. | open folder, weak password |
| Serverless | You hand over code and never manage a server. | no servers to manage |
| Infrastructure as Code | Files describe the setup so a tool builds it the same way every time. | identical environments |

## Your own building

Full control, and full responsibility.

| Term | Meaning | Clue words |
|---|---|---|
| On-premises | Equipment you run yourself. | your own power and updates |
| OT | Computers that move or watch real things. Safety comes first. | pumps, ramps, factory |
| Air-gapped | No connection to any other network. | carried in by hand |

## Dividing things up

So one break-in doesn't spread.

| Term | Meaning | Clue words |
|---|---|---|
| Physical segmentation | Separate switches and cables. | own equipment |
| Logical segmentation | Shared equipment divided by settings. | VLAN |
| Microservices | One big program split into small services. | APIs between services |

## What to weigh

A question is usually built around one of these.

| Term | Meaning | Clue words |
|---|---|---|
| Resilience | Keeps working when a part fails. | no interruption |
| Ease of recovery | How quickly you're back after a stop. | back in minutes |
| Scalability | Grows and shrinks with demand. | sudden rush |
| Data sovereignty | Data falls under the laws of the place it's stored in. | another country |

## Easy to mix up

| Which one? | How to tell |
|---|---|
| Hybrid or multicloud | Hybrid links different kinds of cloud, like private and public. Multicloud means more than one provider. |
| Physical or logical | If the two networks share a switch, it's logical. Separate switches and cables make it physical. |
| Segmented or air-gapped | A segmented network still has a controlled crossing. An air-gapped one has no connection. |
| Resilience or ease of recovery | Resilience means it never stopped. Ease of recovery means it came back fast. |

## Check yourself

**1.** Six county hospitals answer to the same health rules and want to split the cost of one cloud built around them. Which model fits?

A. Public cloud  B. Community cloud  C. Hybrid cloud  D. Multicloud

<details><summary>Answer</summary>

**B. Community cloud.** It's shared by a group of organizations with the same needs.

- A: Anyone can sign up for a public cloud.
- C: That links different kinds of cloud.
- D: That means more than one provider.

</details>

**2.** A bakery's oven controllers can't be updated while the ovens run. Which goal should come first when planning their security?

A. Hiding the recipes  B. Moving them to a public cloud  C. Changing the software every week  D. Keeping people safe and the ovens running

<details><summary>Answer</summary>

**D. Keeping people safe and the ovens running.** For systems that move real things, safety and staying available come first.

- A: Secrecy usually ranks lower with OT.
- B: A dropped connection could stop the ovens.
- C: Every change has to be tested, and the ovens have to stop first.

</details>

**3.** A news site loses one of its two servers during an election night, and readers never notice. Which quality does this show?

A. Ease of recovery  B. Data sovereignty  C. Usability  D. Resilience

<details><summary>Answer</summary>

**D. Resilience.** It kept working while a part had failed.

- A: It never stopped, so there was nothing to bring back.
- B: That's about the laws where data is stored.
- C: That's about how easy it is to use.

</details>

There are more in [the video](https://youtu.be/cgAzz8YgDuo), and 30 in the [free practice test](https://infosecjobs.io/prep/security-plus/sample).
