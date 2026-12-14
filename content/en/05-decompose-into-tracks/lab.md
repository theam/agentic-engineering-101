---
title: "Lab 5 — From a backlog to parallel tracks"
module: 5
kind: lab
minutes: 40
level: intermediate
last_reviewed: 2026-12-13
---

# Lab 5 — From a backlog to parallel tracks

## Goal

Two changes to Shelf look safe on their own. One adds tags to books. The other versions the file that stores them. Can you let both teams start now without losing anyone’s books when the changes meet? Trace one book through your plan and leave three sessions ready for [Lab 6](../06-run-sessions-in-parallel/lab.md).

## Before you start

Use your public [Shelf practice copy](../../../practice/shelf/README.md) from Lab 0. Lab 4 used a separate meeting repository. Leave that one alone. You can work solo with one coding agent, Git and the GitHub CLI. Check `gh repo view`, `gh auth status` and `git status`. Start on a clean, current main. Run `git switch -c lab-5-plan`. This is a planning PR. Leave feature code for Lab 6.

## Steps

### 1. Find the collision (10 minutes)

Open your agent in your Shelf folder. In Academy, choose **Copy task for my agent** and paste it into the session. It includes the nine issue descriptions. If you are reading on GitHub, paste the prompt and then the linked catalog into the same message.

```text
Use the nine Shelf issues below. Run gh repo view and show me the owner and repository. Wait for my confirmation before creating or changing any issues.

After I confirm, list the open and closed issues. Match each catalog ID to its existing issue, including closed ones. Create only the missing issues with gh issue create. Use the exact title and the Problem, Acceptance criteria, Likely touches and Out of scope sections. Write each body to a temporary file and use --body-file to preserve its Markdown. Leave labels, assignees and milestones empty.

If I completed Lab 3, ask me for the S6 pull request URL. Once I provide it, link the PR in a comment and close S6 if it is still open. If I skipped Lab 3, leave S6 as it is.

Show me a table of the nine IDs, issue numbers, titles and states. Stop there so I can check the result.
```

[Nine Shelf issue descriptions](../../../practice/issues/en.md "copy-task")

In the same session, ask:

```text
Read the open issues, shelf/ and the tests. Which changes might break
one another even if Git merges them cleanly? Show one file and symbol
for each side. Which work needs a question answered first?
Stop before choosing an order or writing a plan.
```

**Checkpoint:** Open the code yourself. Find where a book becomes stored data and where it is read back. In `kb/tracks.md`, name a file and symbol, the assumption both changes depend on and a failure Git might miss. A shared file alone does not explain the risk.

### 2. Follow one book through the change (10 minutes)

You decide which change merges first. Reuse an existing decision in this repository if it still applies. Before asking the agent to write instructions, choose a book and imagine a user saving it **between the two merges**.

Add three short lines to the plan in your own words.

- **Between merges.** What does this book look like on disk after the first change? Include the format and the fields that matter.
- **After both.** What must the next version read and what should it write on the next save? State a specific value you could check.
- **Failure.** What would you see if the second session simply kept its original assumption?

Ask your agent to challenge your example. Correct the plan if needed. No implementation or test run is required.

**Checkpoint:** Someone reading your example can tell whether a book survived the transition, even if both changes pass their own tests.

### 3. Decide what can start together (10 minutes)

Record your order, date, reason and the second track’s obligation in `kb/decisions/D-0001-storage-change-order.md`. Reuse an existing record when appropriate. Restate the order and reason in `kb/tracks.md`. With your approval, have the agent link the decision and add coordination to C1 and C2. Read both issues back with `gh issue view`.

In the plan, map each track to its affected files. Distinguish shared files from a shared data format. List what can start now, what must merge first and why. Leave S7 out of implementation and write the question you need the book club to answer.

- **A** handles S4 and S5 in sequence, plus any open S1, S2, S3 or S6. One PR per issue. Reuse pending PRs and leave closed work closed. A merges first.
- **B** takes C1, tags.
- **C** takes C2, file versions.

**Checkpoint:** All three can start in separate worktrees. Two people reading the plan should agree on which track integrates last and what it must check.

### 4. Prepare the three starts (10 minutes)

Ask your agent to draft `kb/kickoffs/a.md`, `kb/kickoffs/c1.md` and `kb/kickoffs/c2.md`. Each needs a goal, a first check, limits, a separate worktree and `SHELF_PATH`, and an observable finish. Both storage prompts must agree on your order. Give the second one the concrete check from step 2.

Read that second prompt on its own. Would it keep your book intact? Fix anything still open to interpretation. If it already works, keep it.

**Checkpoint:** Stage only your planning files. Run `git diff --cached` and check the plan and all three prompts. Commit, push and open a public pull request against your own Shelf main. Submit the PR URL in Academy. Keep it available for review and merge the plan before starting Lab 6.

## Done when

- [ ] The nine issues exist once each and C1 and C2 point to the same decision.
- [ ] My plan names a shared contract, a code location and a concrete book before and after the second merge.
- [ ] The plan separates start and merge order, maps files to tracks and has a question for S7.
- [ ] My public planning PR includes three kickoff files. The last track can check compatibility from its instructions.

## Reflect

In Academy, name the order you chose, one consequence of reversing it and why you accept that trade-off. Keep it under 600 characters.

## Stretch

- **Take S7 one step further.** In your PR, compare two possible first slices, their commands and storage impact. Explain which answer from the club would change your choice. Leave implementation on hold.
- **Test a handoff pack.** Separate verified facts, beliefs and open questions. Give a fresh session only your bootstrap prompt. Include the pack and a brief note about what the session recovered or missed and how you checked it.
