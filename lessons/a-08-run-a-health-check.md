---
id: A-08
title: Run a health check
summary: Load a file with planted problems, then find them with EA Explorer's quality tools and fix them.
---

## What you will do

Load a few deliberately bad entities into the claims model, then find them as a reviewer would: the model's quality score, its failing checks and its duplicate finder. Then merge the duplicate and fix the rest.

## Before you start

- The model **Protea Claims (as-is)** (A-01 to A-03).
- The starting file **protea-messy.xlsx**, the questions **a-08-questions.xlsx** and the answers **a-08-answers.xlsx** (below).

## Steps

1. Open **Protea Claims (as-is)**, **Import and export**, upload **protea-messy.xlsx**, load it and commit: **A-08: messy rows**.
2. Open **Quality**. Read the score and its tiles; open a tile to see the entities behind it.
3. Open **Quality > Failing checks** and read what fails, and whether each is an error (blocks commits) or a warning.
4. Open **Quality > Duplicates**, choose **Application Component**, and **Find duplicates**. Then the same for **Data Object**.
5. Open the group with **Claims Platfrom** in it, **Compare and merge**: keep **Claims Platform**, merge the other into it, and commit.
6. Give the entities without a description one, and decide what to do with the orphans (relate them, or delete them). Commit.
7. Answer the questions in **a-08-questions.xlsx**, then open **Quality** again: the score has improved.

## Check your work

Compare with **a-08-answers.xlsx**. The duplicate is merged (its relationships moved to the one you kept), and the quality score is higher than after the load.

## If something goes wrong

- **The duplicate finder finds nothing.** Lower how close the names must be.
- **You merged the wrong way round.** Roll the commit back, or merge again choosing the other one to keep.

## What next

You have finished the Architect path. Choose Project lead and the TOGAF ADM next. To read more: [[see-a-models-quality-score]], [[see-failing-checks]], [[find-and-merge-duplicates]].
