---
title: "Lab 1 — Hand off a Shelf issue"
module: 1
kind: lab
minutes: 35
level: foundation
last_reviewed: 2026-12-01
---

# Lab 1 — Hand off a Shelf issue

## Goal

Pick up yesterday’s work with one sentence: “Continue the book import.” You’ll build half a feature, hand it over, and see how much explaining you can save by keeping one product decision with the code. You’ll finish with a working importer and your own measurement of what helped.

## Before you start

Have your Shelf copy from [Lab 0](../00-start-here/lab.md) handy.

## Steps

### 1. Plan the import and build the first half

Open a new agent chat or terminal in your Shelf folder. Start a branch for this lab from your Lab 0 changes. Run `python3 -m shelf list` to see the books you already have.

You want to import a reading list from a text file. Ask the agent to propose a two-step plan for `shelf import FILE`. Each line contains a title and an author separated by a tab. First, import a new book. Then handle a row whose title **and** author already exist. Decide together what a repeat should do. For example, skip the row, print the existing ID and succeed so the import can continue, or stop with an error so the reader can check the file. Tell the agent which you want and why.

Ask it to implement and test **only the new-book case** and commit that first slice. Keep the plan and the duplicate decision in this chat until step 3. Try the new command on a book missing from your list. For example, from the project root:

```sh
printf 'A Wizard of Earthsea\tUrsula K. Le Guin\n' > import-example.tsv
python3 -m shelf import import-example.tsv
python3 -m shelf list
```

Check that the book appeared once. Keep the file: importing that very same row again will give you a real duplicate to check later.

### 2. Hand over the unfinished feature

Invite someone you study or work with to take over, or play the role of tomorrow’s you in a new agent session. Give them the branch with the first commit. Someone using a separate copy can pull the branch after you push it. Give the new session just the project and this request:

> Continue the book import. Show me your next step before editing.

Start timing when you send the request. Can the agent tell what remains and which behavior you agreed on? If it guesses right, ask where it found the decision. Supply what it needs. Stop when it can describe the agreed behavior and how to check it. Record the time and how many clarifications you gave. Leave the code at the first commit.

### 3. Save the original plan with the code

Return to your first chat. Ask the agent to save the plan at `issues/import-books/plan.md`. A few lines are enough: what already works, which duplicate policy you chose and why, and what the next test should observe. Read it, commit it on the same branch and record how long that took. Push the commit if someone is using a separate copy.

### 4. Resume and finish the import

Open another fresh session on that branch, with the plan commit available. Send the **same request** from step 2 without pointing out the plan. Time it to the same stopping point and count your clarifications. Then say **“Continue.”** Let it finish the duplicate case and add a regression test.

From the copy with your books, import the same example file again. Check the message, exit code (`echo $?` immediately after the import) and list: the original book should still appear exactly once. Run `python3 -m unittest`, review the diff, and open a PR in your Shelf repository with the plan, code and tests. If the Lab 0 PR is still open, target its branch so the new PR shows only this lab’s changes.

## Done when

- [ ] I tried the same request before and after saving the plan and recorded both handoffs.
- [ ] My PR includes the plan, the working import and tests for a new book and a duplicate.
- [ ] I tried a repeat import and checked the result against the policy we chose.

Paste the PR URL in **Link to your work**. In **What did you learn?**, compare both attempts: time, clarifications, and what you had to repeat or could simply continue. Include time spent saving the plan and what happened on the second import. If someone helped, you can mention what they asked. A slower second handoff is a valid result.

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
