---
title: "Lab 1 — Hand off a Shelf issue"
module: 1
kind: lab
minutes: 25
level: foundation
last_reviewed: 2026-12-01
---

# Lab 1 — Hand off a Shelf issue

## Goal

Hand a Shelf issue to someone who has never seen your chat. Find out what they can recover from the code, what you have to explain again, and what lets them carry on when you leave a short note.

You can finish and hand this in today. The optional stretch uses PR history you already have.

## Before you start

Use your Shelf copy from [Lab 0](../00-start-here/lab.md). **Invite a classmate if one is available.** Give them access to the same project files for each handoff. You can do the whole lab yourself in another terminal. Start a fresh agent session each time, with only the project files for context. Leave shared chat history, memory and session summaries out of both attempts.

## Steps

### 1. Investigate together in your first chat

A reader imports the same book twice. What happens? Ask the agent to reproduce it on a temporary shelf. It can run these commands from the Shelf folder:

```sh
export SHELF_PATH="$(mktemp -d)/books.json"
python3 -m shelf add Dune "Frank Herbert"
python3 -m shelf add Dune "Frank Herbert"
python3 -m shelf list
```

Shelf assigns two IDs. Choose what **should** happen for an exact title and author match. An importer might want the existing ID and a successful exit so it can continue. A librarian might want an error so they can review the duplicate. Both are defensible. Tell the agent which you chose, why, and what output would demonstrate it. Keep the decision in this chat for now. Leave the project files untouched.

### 2. Try handing it over

Have your classmate open a clean session, or open one yourself. Start a timer and send this request:

> Pick up the duplicate-book issue. What behavior did we agree on, where can you find that decision, and how would you check it? Wait before editing.

Let the recipient investigate. If they guess correctly, ask where the agreement is recorded. Supply what is missing until they can explain the decision and the check. Note elapsed time and how many clarifications **you** supplied. Stop before editing. Even with a classmate, keep their first answer out of the next session.

### 3. Leave the next person a note

Return to your original chat. Ask the agent to write a short `handoff.md` in the project: what it reproduced, what you decided and why, and the next check to run. Read it. Record the time this took separately. Make this file available to the next session, including to your classmate if they use another checkout.

### 4. Try the same handoff again

Open a third, independent session with the updated files. Send **the exact request from step 2**. Give the agent a chance to find the note on its own. Stop timing at the same point and count your clarifications again. Now say **“Continue with that.”** Let it implement the agreed behavior. Repeat the two adds on a fresh temporary shelf. Check what the second add returned and how many books remain. If the note missed something, fix it and say what was missing.

## Done when

- [ ] I tried the same handoff in two independent sessions, first with just the project and then with the note.
- [ ] My note records the decision, its reason and a check the next person can run.
- [ ] I checked the second add and the final list against our decision.

In **What did you learn?**, give the chosen behavior and observed result, then compare the two handoffs: time, clarifications and what you had to repeat or could simply continue. Include time spent writing the note. If someone took the handoff, you can mention what they asked. A slower second attempt is a valid observation.

A compact format: *Decision and result …. Without note … min / … clarifications. With note … / …. Writing … min. The difference was ….*

## Reflect

What made “Continue with that” enough, or what was still missing? Once the next person can find the decision and the check, you can spend your attention on the next change. In [module 04](../04-context-is-infrastructure/README.md) you will give decisions a regular home and teach agents where to look, so each handoff takes less manual preparation.

## Stretch

Take a private baseline **today** from a repository you already work in. Use [GitHub CLI](https://cli.github.com/manual/gh_pr_list) inside it. Set the inclusive dates to the 28 days before you started the course. For example:

```sh
window=2026-11-03..2026-11-30
gh pr list --state merged --author '@me' --limit 1000 \
  --search "merged:$window" --json createdAt,mergedAt --jq '
  map(((.mergedAt | fromdateiso8601) - (.createdAt | fromdateiso8601)) / 3600) |
  sort | length as $n |
  if $n >= 1000 then error("Range too large: use a smaller repository")
  else {merged: $n, median_hours: (if $n == 0 then null
    elif $n % 2 == 1 then .[($n/2 | floor)]
    else ((.[($n/2)-1] + .[$n/2])/2) end)} end'
```

Save the dates, repository, command, number of your merged PRs and median hours from opening to merge. This is elapsed time, including review waits. With zero PRs the median is unavailable. To include this exercise in your hand-in, add only the dates and the two aggregate results to your reflection. Keep repository and PR details private. As you try later modules at work, note when you apply a practice. In [Lab 10](../10-your-30-day-plan/lab.md), repeat the measurement on the same repo for another 28 days and compare.
