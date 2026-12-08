---
id: A-04
title: Design the target as a child model
summary: Copy the claims domain into a child model and change it into the target: what goes, what moves.
---

## What you will do

Make the target state as a child of the as-is model: a copy that stays linked to it, so the two can be compared and the target merged back once it is real. Then change the child into the target, using the applications' TIME classification.

## Before you start

- The model **Protea Claims (as-is)** (A-01 to A-03).
- The questions **a-04-questions.xlsx** and the answers **a-04-answers.xlsx** (below).

## Steps

1. Open **Model Admin > Wizards** on **Protea Claims (as-is)** and choose **Copy with the parent-child link**.
2. Name the child **Protea Claims (target)**; take everything; **Make a copy now**.
3. Open **Protea Claims (target)**, **Content > Grid**, **Application Component**, and sort by **TIME Classification**.
4. Answer the questions in **a-04-questions.xlsx**: which applications are marked Eliminate, and which Migrate.
5. In the target, delete each application marked **Eliminate** (right-click, delete). For each marked **Migrate**, change its **Lifecycle** to **Phase Out** in the grid.
6. Commit in the target: **A-04: the target state**.

## Check your work

Compare with **a-04-answers.xlsx**. **Protea Claims (target)** no longer holds the eliminated applications, and the migrating ones are phasing out. **Protea Claims (as-is)** is unchanged: check it.

## If something goes wrong

- **You changed the as-is model instead.** Discard on its **Content > Changes** before committing, or roll the commit back.
- **The wizard is not offered.** It needs the Model Admin role on the model, or Model Creator.

## What next

A-05 compares the two states. To read more: [[make-a-child-model]], [[edit-entities-in-the-grid]].
