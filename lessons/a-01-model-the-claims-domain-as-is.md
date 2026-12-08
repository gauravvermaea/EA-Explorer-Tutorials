---
id: A-01
title: Model the claims domain as-is
summary: Make a model of Protea's claims domain as it is today from Excel, then add what is missing by hand.
---

## What you will do

Make a model of just the claims domain, as it is today: the claims applications, processes, roles and data, loaded from one file. Then add one thing by hand, the way you will model most of the time, and commit it.

## Before you start

- EA Explorer running, Foundation done; the Architect role on the models you use (on Lite you have every role).
- The starting file **protea-claims-asis.xlsx**, the questions **a-01-questions.xlsx** and the answers **a-01-answers.xlsx** (below).

## Steps

1. Open **Model Admin > Wizards**, **New model**; name it **Protea Claims (as-is)**; start it from **ArchiMate 4**; **Create the model**.
2. Open the model, **Import and export**, and upload **protea-claims-asis.xlsx**. Read the preview: all new. Load it.
3. Open **Content > Changes** and **Commit**: **A-01: the claims domain as it is**.
4. Now add by hand what the file does not hold. Open **Content > Data entry**, choose **Process**, **+ New**, and name it **Reopen Claim**, with a description: "A closed claim is opened again when new information arrives." **Save**.
5. Open **Reopen Claim** and **Add a relationship**: the role **Claims Assessor** is assigned to it (only the relationship types the metamodel allows are offered). Add a second: it accesses the data object **Claim Record**.
6. Commit again: **A-01: Reopen Claim added**.
7. Answer the questions in **a-01-questions.xlsx**.

## Check your work

Compare with **a-01-answers.xlsx**. Then open **Reopen Claim** and check both relationships are there, and **Content > Changes** is empty.

## If something goes wrong

- **The relationship type you want is not offered.** The metamodel does not allow it between those two types: ArchiMate 4 decides which relationships make sense. Try the other direction, or another type.
- **You made something by mistake.** Before committing, discard it on **Content > Changes**.

## What next

A-02 shows what EA Explorer refuses, and why. To read more: [[add-an-entity]], [[add-a-relationship]], [[commit-your-changes]].
