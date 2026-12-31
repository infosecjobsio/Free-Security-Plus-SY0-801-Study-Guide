# 1.2 Change Management

[Watch the video](https://youtu.be/ak50iOtNFho) | [Do the lab](labs/02-back-out-a-change.md) | [Back to the guide](README.md)

**The big idea:** a rushed change can take a system down or quietly open a hole. Change management makes every change planned, visible and reversible.

## The process

Plan, test, review, approve, carry out, record.

## Who does what

| Term | Meaning | Clue words |
|---|---|---|
| Change advisory board | The group that reviews and approves changes | signs off, reviews |
| Approval process | How a request is approved, sent back or rejected | sign-off was missing |
| Owner | One named person or team, start to finish | accountable |
| Stakeholders | Everyone the change affects or who gets a say | needs to be told |

**Watch out:** an urgent fix still needs approval. It gets a faster emergency review, never no review.

## Before the change

| Term | Meaning | Clue words |
|---|---|---|
| Impact analysis | What it touches and what could go wrong | predicts effects on paper |
| Test results | Proof it worked in a test environment | tried on a copy first |
| Backout plan | Written steps to undo it | restore the snapshot |
| Fail forward | Fix it with another change instead of undoing | push a new fix |
| Maintenance window | The agreed time for changes | when |
| Standard operating procedure | The same written steps every time | how |

## What a change can break

| Term | Meaning | Clue words |
|---|---|---|
| Allow list | Only what's listed may run | installs fine, then gets blocked |
| Deny list | Everything runs except what's listed | blocks only named items |
| Restricted activities | Only what was approved, nothing extra | unapproved tweak |
| Downtime | Time when a system is unavailable | planned and announced |
| Service or application restart | Stop and start it so a change takes effect | short gap in monitoring |
| Legacy application | Old software that may have no vendor support | can't handle the change |
| Dependencies | One system needs another to work | a change here breaks something there |

## After the change

| Term | Meaning | Clue words |
|---|---|---|
| Updating diagrams | Redraw them to match the change | diagram doesn't match |
| Updating policies and procedures | Revise the rules it affected | out-of-date steps |
| Version control | Who changed each file, when and why | compare and roll back files |

**Watch out:** a backout plan undoes one whole change. Version control keeps the history of each file over time.

## Check yourself

**1.** A new version of an app installs without errors, but the security software won't let it run. What was most likely missed?

A. The maintenance window  B. The allow list update  C. The version history  D. The change owner

<details><summary>Answer</summary>

**B. The allow list update.** The new version wasn't on the list of approved apps, so the security software did its job and blocked it.

</details>

**2.** During an approved change, an admin spots an old firewall rule and deletes it. The rule wasn't part of the request. What did the admin break?

A. Restricted activities  B. Version control  C. Fail forward  D. Impact analysis

<details><summary>Answer</summary>

**A. Restricted activities.** Only the approved work is allowed during the change. The old rule needs its own request, even if removing it was a good idea.

</details>

**3.** Hours after an update, new orders are already saved in a new format. Going back would lose them, so the team ships a second fix. What is this called?

A. Backout plan  B. Emergency review  C. Fail forward  D. Rollback

<details><summary>Answer</summary>

**C. Fail forward.** The team fixes the problem with another change because undoing the first one would do more damage.

</details>

There are three more in [the video](https://youtu.be/ak50iOtNFho), and 30 in the [free practice test](https://infosecjobs.io/prep/security-plus/sample).
