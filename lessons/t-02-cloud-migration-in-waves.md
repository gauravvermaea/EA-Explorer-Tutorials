---
id: T-02
title: Cloud migration in waves
summary: Plan the move off the data centre in waves, as transition states, from today's technology to the cloud.
---

## What you will do

Plan a cloud migration: which technology moves in which wave, as transition states between today and the target.

## Before you start

- The model **Protea Insurance (tutorials)** (F-03) and T-01 done.
- No starting file.

## Steps

1. Open **Protea Insurance (tutorials)**, the plateaus **Baseline 2026**, **Transition 2027** and **Target 2028**: read which nodes each holds.
2. Make a child of **Protea Insurance (tutorials)** named **Protea technology (target)**: **Model Admin > Wizards**, **Copy with the parent-child link**.
3. In the target, set the retiring nodes and system software to **Phase Out**; delete the **Mainframe Partition**. Commit.
4. Run a gap analysis between the two and plan the migration from the gaps: wave 1 the database and the application server, wave 2 the data centre clusters. Choose to make transition models.
5. Open the transition model the wizard made: it is the estate between the waves.

## Check your work

You have a target model, a gap analysis, two waves and a transition model.

## If something goes wrong

- **The transition model is not made.** You did not choose it in the wizard: run it again and choose it.

## What next

T-03 sets the standards. To read more: [[plan-a-migration-from-gaps]], [[make-a-child-model]].
