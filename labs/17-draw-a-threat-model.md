# Lab 17: Draw a threat model

[Read the notes](../17-secure-infrastructure.md) | [Watch the video](https://youtu.be/rWXJcwkSnnc) | [All labs](README.md)

**What you'll do:** Draw a small company's network, put each device in the right zone and find where an attacker would push.

**Exam objective:** 3.2

**Time:** 20 minutes

**Before you start:** Pen and paper is all you need.

A parcel company has these seven things:

- a public tracking website
- a customer database
- staff laptops
- a payroll server
- a warehouse conveyor controller
- guest Wi-Fi
- a jump server the admins use

### 1. Draw five boxes

Label them **Internet**, **Screened subnet**, **Staff**, **Servers** and **Warehouse machines**. Then write each of the seven things in a box. Add a box if you need one.

### 2. Draw the traffic

Add an arrow for each of these:

- customers open the tracking website
- the website looks up parcels in the database
- staff open payroll
- admins manage the conveyor through the jump server

### 3. Mark the borders

Draw a dotted line wherever an arrow crosses from one box to another. Each crossing is a **trust boundary** and needs a rule.

### 4. Ask four questions at each crossing

- Who's allowed across and how do they prove it?
- Could someone read or change what's moving?
- What happens if the thing on this side is taken over?
- How would we find out?

### 5. Compare your drawing

<details><summary>One good answer</summary>

```mermaid
flowchart LR
  net[Internet] -->|443 only| web[Tracking website]
  subgraph Screened subnet
    web
  end
  subgraph Servers
    db[(Customer database)]
    pay[Payroll server]
    jump[Jump server]
  end
  subgraph Staff
    lap[Staff laptops]
  end
  subgraph Warehouse machines
    conv[Conveyor controller]
  end
  subgraph Guest
    wifi[Guest Wi-Fi]
  end
  web -->|one database port| db
  lap --> pay
  lap -->|admins with MFA| jump
  jump --> conv
  wifi -->|internet only| net
```

- **Guest Wi-Fi gets its own box.** It reaches the internet and nothing else.
- **The website can't reach payroll.** If it's taken over, the attacker still has a wall to get through.
- **Nothing on the internet reaches the conveyor.** The jump server is the only way in.

</details>

### 6. Break something

The firewall in front of the warehouse machines fails. Should it fail open or closed?

<details><summary>Answer</summary>

It depends on what hurts more. If a stopped conveyor could injure someone, safety comes first and it may need to fail open. For the customer database, fail closed. On the exam, look for the words **safety** and **availability**.

</details>

## On the exam

The **screened subnet** holds what the public must reach, like a web server. Databases never go there. If a tool that blocks traffic breaks, **fail-closed** stops everything and **fail-open** lets everything through.

## Undo it

Nothing to undo. Keep the drawing. It makes a good first page for a portfolio.

## Credit

Drawing a threat model as practice was inspired by the [threat model exercise](https://github.com/ChiefGyk3D/Clouds-Against-Humanity/wiki/Threat-Model-Exercise) in Clouds Against Humanity (Apache-2.0). The company, the network and the questions here are ours.

---

Next: [Lab 18: Find and label personal data](18-label-the-data.md)
