---
id: A-06
title: Gap analysis to work packages
summary: Run a gap analysis between the as-is and target claims models and turn the gaps into work packages.
---

## What you will do

Run a gap analysis between the as-is and the target: every element that is kept, changed, new or eliminated becomes a gap with a resolution. Then group the gaps into work packages, the start of a migration plan.

## Before you start

- The models **Protea Claims (as-is)** and **Protea Claims (target)** (A-04, A-05).
- No starting file.

## Steps

1. Open **Architecture Work > Compare models > Gap analysis** (press **/** and type **gap analysis**).
2. Pick **Protea Claims (as-is)** as the baseline and **Protea Claims (target)** as the target.
3. Read the gaps. For each eliminated application, give the resolution (retire it); for each changed one, migrate.
4. **Save** the gap analysis.
5. Group the gaps into work packages: open **Model Admin > Wizards**, **Plan the migration from gaps**, pick your gap analysis, and put the retirements in one work package (**Claims retirements**) and the migrations in another (**Claims migrations**), in two waves.
6. Confirm. Do not make transition models this time.

## Check your work

Your gap analysis lists every difference with a resolution, and two work packages hold them. The eliminated applications are in **Claims retirements**.

## If something goes wrong

- **The gap analysis is empty.** The target's changes were not committed.
- **The wizard asks for a project.** Gap analyses also live in projects (P path); here you work between the two models.

## What next

A-07 traces requirements and principles. To read more: [[run-a-gap-analysis-between-models]], [[plan-a-migration-from-gaps]].
