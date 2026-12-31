# 2.6 AI threats and vulnerabilities

[Watch the video](https://youtu.be/Q-qBM7lvNQQ) | [Do the lab](labs/15-hidden-prompts-and-poison.md) | [Back to the guide](README.md)

**The big idea:** How attackers trick AI tools and what can go wrong with no attacker at all.

## Attacks on the model

Ask when the tampering happened.

| Term | Meaning | Clue words |
|---|---|---|
| Poisoning | Bad examples go into the training data. | before or during training |
| Model manipulation | The trained model or its settings are changed. | swapped model file |
| Evasion | The input is shaped to fool a model that hasn't changed. | reworded, split up |

## Attacks through the prompt

The model can't always tell data from instructions.

| Term | Meaning | Clue words |
|---|---|---|
| Prompt injection | Instructions are slipped into what the model reads. | hidden text |
| Jailbreaking | Talks the model out of its own safety rules. | role-play, no rules |

## What the attacker ends up with

Pick the result when the question asks for it.

| Term | Meaning | Clue words |
|---|---|---|
| Session hijacking | Takes over someone's open session. | chat history, stolen token |
| Code execution | The model's output runs as code or commands. | runs on the server |

## Risks with data

No attacker needed.

| Term | Meaning | Clue words |
|---|---|---|
| Data loss | Company data leaves through an AI tool. | pasted into a public chatbot |
| Privacy | Personal details used or shown without consent. | saved chats, home address |

## Risks with answers

Can you trust it and explain it?

| Term | Meaning | Clue words |
|---|---|---|
| Bias | Unfair results for one group. | skewed pattern |
| Explainability | Being able to say why the model decided. Often nobody can. | no reason given |
| Hallucination | A confident answer that's false. | made-up package |
| Ethical considerations | Openness, consent and a person who is accountable. | tell people it's AI |

## Easy to mix up

| Which one? | How to tell |
|---|---|
| Poisoning or evasion | Poisoning touches the training data. Evasion only touches the input. |
| Prompt injection or jailbreaking | Hidden instructions in data mean injection. A user arguing with the model's rules means jailbreaking. |
| Data loss or privacy | Company data that gets out is data loss. Personal details used without consent are a privacy problem. |
| Bias or hallucination | Bias is a skewed pattern across many answers. A hallucination is one false answer. |

## Check yourself

**1.** A photo app learns from pictures that users label. A group mislabels thousands of them, and the app now calls stop signs billboards. Which threat is this?

A. Evasion  B. Poisoning  C. Jailbreaking  D. Session hijacking

<details><summary>Answer</summary>

**B. Poisoning.** The bad labels went into the data that the model learned from.

- A: Evasion changes the input after training is done.
- C: Nobody talked the model out of its rules.
- D: No session was stolen.

</details>

**2.** A user tells a chatbot to act as a character who has no rules, and it explains something it's built to refuse. Which threat is this?

A. Jailbreaking  B. Code execution  C. Poisoning  D. Privacy

<details><summary>Answer</summary>

**A. Jailbreaking.** Role-play was used to get around the model's own safety rules.

- B: No code was run on a system.
- C: The training data wasn't changed.
- D: No personal details were shown.

</details>

**3.** A loan tool turns down applicants from one part of town far more often, even with the same finances. Which concern is this?

A. Hallucination  B. Bias  C. Data loss  D. Prompt injection

<details><summary>Answer</summary>

**B. Bias.** The results are unfair to one group, and the training data is the usual cause.

- A: That's one false answer. This is a pattern.
- C: No data left the company.
- D: No hidden instruction is involved.

</details>

There are more in [the video](https://youtu.be/Q-qBM7lvNQQ), and 30 in the [free practice test](https://infosecjobs.io/prep/security-plus/sample).
