---
id: C-01
title: Acquisition due diligence: two estates, one target
summary: Load an acquired insurer's estate, compare it with Protea's, find the overlaps, and make the combined target.
---

## What you will do

Protea is buying Karoo Mutual, a smaller insurer. Load Karoo's estate, compare it with Protea's, find what overlaps, and design the combined target. This brings together loading, comparing, gaps and a project.

## Before you start

- The model **Protea Insurance (tutorials)** (F-03) and the Architect and Project lead paths done.
- The starting file **acquired-insurer.xlsx**, The questions **c-01-questions.xlsx** and the answers **c-01-answers.xlsx** (below).

## Steps

1. Make a model **Karoo Mutual** from **ArchiMate 4**, load **acquired-insurer.xlsx** into it, and commit.
2. Start a project from the **Due diligence, merger or acquisition** template: two current states, Protea and Karoo.
3. Compare the two models; then **Architecture Work > Compare models > Common analysis**: pick both, and make a model of the common elements.
4. Answer the questions in **c-01-questions.xlsx**.
5. Design the combined target as a child of Protea's model: which of Karoo's applications are kept, which retire into Protea's.
6. Run the gap analysis to the target, plan the waves, and print the project report.

## Check your work

Compare with **c-01-answers.xlsx**. Your target keeps one Claims Platform and one General Ledger, and plans what happens to Karoo's own.

## If something goes wrong

- **The common analysis finds nothing.** Lower the threshold, or check the names match.

## What next

Choose another capstone. To read more: [[make-a-model-of-common-elements]], [[compare-two-models]].
