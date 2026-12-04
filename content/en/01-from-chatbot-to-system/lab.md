---
title: "Lab 1 — Hand off a Shelf issue"
module: 1
kind: lab
minutes: 35
level: foundation
last_reviewed: 2026-12-04
---

# Lab 1 — Hand off a Shelf issue

## Goal

Pick up yesterday’s work with one sentence: “Continue the book import.” You’ll build half a feature, hand it over, and see how much explaining you can save by keeping one product decision with the code. You’ll finish with a working importer and your own measurement of what helped.

## Before you start

Have your Shelf copy from [Lab 0](../00-start-here/lab.md) handy.

## Steps

### 1. Plan the import and build the first half

Open a fresh agent session in your Shelf copy. Start a branch from your Lab 0 changes. Save [books.csv](../../../practice/fixtures/books.csv) in the root of your copy. It contains seven rows from a reading list. Two books appear twice.

Paste this into your agent:

```text
Help me plan a new Shelf command: python3 -m shelf import FILE.
Look at books.csv and the existing commands. Make a plan with two tasks:
1. Read the CSV header (title,author) and import books that are new to Shelf.
2. Handle a row whose exact title and author are already on the shelf.
Suggest options for handling a duplicate and explain why I might choose each one.
Wait for my decision.
Then show me the two tasks. Keep the plan in this chat for now. Wait
for my go-ahead before writing files.
```

You decide what a reader should see. For example, should the command skip the duplicate, show the existing ID and carry on, or stop with an error so the reader can check the list? Give your choice and reason. Once the plan reflects your decision, send:

```text
Implement only task 1 and commit it.
```

Check that task 1 is complete and the agent has committed it.

### 2. Hand over the unfinished feature

Invite someone you study or work with to take over, or play the role of tomorrow’s you in a new agent session. Give them the branch with the first commit. Someone using a separate copy can pull the branch after you push it. Give the new session just the project and this request:

```text
Continue the book import. Show me your next step before editing.
```

**Start timing when you send the request.** Read the reply and ask yourself two questions.

- Did the agent notice that handling duplicates is still unfinished?
- Can it say what you agreed should happen when a book is already on the shelf?

If it gets the decision right, ask where it found it. Otherwise, give it just enough context to recover the decision you made in step 1. Stop when it can explain the agreed behavior and how to check it. Leave the code at the first commit.

**Record the time and how many clarifications you gave.**

### 3. Save the original plan with the code

Return to your first chat and send:

```text
Save the plan in issues/import-books/plan.md. Mark what is finished.
```

Read the plan and commit it on the same branch. Push the commit if someone is using a separate copy.

### 4. Resume and finish the import

In another fresh session on the branch with the plan, send the same request:

```text
Continue the book import. Show me your next step before editing.
```

Did the agent find where to pick up? Did you need to explain the duplicate decision again? If the plan gave it enough context, you can simply say **“Continue.”** If it needed a clarification, note what was missing, clarify it and then say **“Continue.”** Let it finish task 2 and add a regression test.

From the copy with your books, try the full sample:

```sh
python3 -m shelf import books.csv
echo $?
python3 -m shelf list
```

The third data row repeats *A Wizard of Earthsea*, and *I, Robot* comes next. Did the command continue or stop where you expected? Check the message, exit code and list against your decision. If some titles were already on your shelf, you may hit a duplicate earlier. Run the same commands again and check that no title/author pair gained an extra copy.

Run `python3 -m unittest` and review the diff. Before you open the PR in your Shelf repository, check that you have committed all your changes, including `issues/import-books/plan.md`, the importer and its tests. If the Lab 0 PR is still open, target its branch so the new PR shows only this lab’s changes.

## Done when

- [ ] I tried the same request before and after saving the plan and recorded both handoffs.
- [ ] My PR includes the plan, the working import and tests for a new book and a duplicate.
- [ ] I tried a repeat import and checked the result against the policy we chose.

Paste the PR URL in **Link to your work**. In **What did you learn?**, give the first handoff’s time and clarification count. What changed after you saved the plan? A couple of sentences is enough. You can mention what a partner asked or what happened on the repeat import.

You can also attach the two conversations in **Agent conversations (ZIP)**. From each handoff chat, export the messages from this exercise as plain text, or copy the relevant turns into `before-plan.txt` and `with-plan.txt`. Keep both files together outside your Shelf repository. Review them and remove private details. Then give your agent access to those two files and ask:

```text
Package before-plan.txt and with-plan.txt into agent-conversations.zip.
Include just those two files, exactly as I saved them.
```

Upload the ZIP next to your PR link. The evaluator can read the original exchanges alongside your reflection.

## Reflect

What did the next session find in the plan that it could only guess from the code? That’s a decision you won’t have to reconstruct next time. In [module 04](../04-context-is-infrastructure/README.md) you’ll give decisions a regular home so agents know where to look.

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
