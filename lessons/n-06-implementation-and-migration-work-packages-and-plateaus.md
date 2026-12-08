---
id: N-06
title: Implementation and migration: work packages and plateaus
summary: Load the implementation and migration layer: the programmes, what they deliver, and the plateaus the estate moves through.
---

## What you will do

Load the last layer: work packages (Protea's programmes and projects), the deliverables they realise, and the plateaus (Baseline 2026, Transition 2027, Target 2028) that group which applications and nodes exist at each stage. Your practice model now holds the whole estate, built one layer at a time.

## Before you start

- EA Explorer running (F-01 or F-02), and Foundation done.
- The model **Protea ArchiMate practice**, with the layers before this one loaded.
- The starting file **protea-workpackages.xlsx**, the questions **n-06-questions.xlsx** and the answers **n-06-answers.xlsx** (below).

## Steps

1. Open the model **Protea ArchiMate practice**.
2. Open **protea-workpackages.xlsx** in Excel and read the **Read me** sheet, then each sheet's name: these are the implementation and migration element types of ArchiMate 4. Close it.
3. In the model, open **Import and export**, load a file and upload it. Read the preview: every row should be **new**. Relationships to elements of earlier layers name them by their name, and are found in the model.
4. Load the rows, then open **Content > Changes** and **Commit** with a message such as **N-06: implementation and migration layer**.
5. Open the plateau **Target 2028** and read which applications it aggregates; then **Baseline 2026**. The differences are the change.
6. Open the work package **Claims Digitisation Programme**: its dates, the deliverable it realises and who it is assigned to.
7. Open **Views**, **Standard views**, and look for the implementation and migration views: the plateaus and work packages, drawn.
8. Read the difference: a plateau is a stable state; a work package is the effort to move between them; a deliverable is what it produces.
9. Open **n-06-questions.xlsx** and answer each question from the model.

## Check your work

Compare with **n-06-answers.xlsx**. The first answer is what the load added: if your counts differ, look in **Content > Changes** for anything not committed.

## If something goes wrong

- **Problem rows naming an end that is not found.** A layer before this one is missing: load the earlier files first, in order (N-01 onwards).
- **A value is refused.** The model was not made from **ArchiMate 4**: make the model again from it and load the layers in order.

## What next

You have finished the ArchiMate path. Choose the Architect path next. To read more: [[open-a-standard-view]].
