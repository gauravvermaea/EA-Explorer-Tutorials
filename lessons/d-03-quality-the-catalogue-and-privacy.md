---
id: D-03
title: Quality, the catalogue and privacy
summary: Add a quality rule for data, run the data quality wizard, and check what personal data is classified.
---

## What you will do

Make the data catalogue trustworthy: a quality rule that every data object has an owner and a classification, the data quality wizard to fill the gaps, and a check of the personal data.

## Before you start

- The model **Protea Insurance (tutorials)** (F-03) and D-01 done.
- No starting file.

## Steps

1. Open **Protea Insurance (tutorials)**, **Quality**, **New quality rule**: kind required value, type **Data Object**, the attribute **Data Classification**; make it a warning. **Save**.
2. Open **Quality > Failing checks**: the data objects without a classification.
3. Run **Model Admin > Wizards**, **Improve data quality**: pick the findings and fill in the missing classifications. **Save**, then commit.
4. List the data objects classified as personal or confidential, and the applications that access them.

## Check your work

**Failing checks** no longer lists data objects without a classification.

## If something goes wrong

- **The rule fails everything.** Check you chose Data Object, not every type.

## What next

You have finished the Data path. To read more: [[add-a-quality-rule]], [[run-the-data-quality-wizard]], [[see-failing-checks]].
