---
id: A-02
title: Relationships and what the metamodel allows
summary: Load a file full of mistakes, read why each row is refused, and put each one right.
---

## What you will do

Load a file in which every row but one has a mistake, read why EA Explorer refuses each, and put them right. Knowing why a row is refused is most of the skill of loading data.

## Before you start

- The model **Protea Claims (as-is)** (A-01).
- The starting file **bad-rows.xlsx**, the questions **a-02-questions.xlsx** and the answers **a-02-answers.xlsx** (below).

## Steps

1. Open **Protea Claims (as-is)**, **Import and export**, and upload **bad-rows.xlsx**. Do not load it yet.
2. Read the preview. One row is new; the others are problems. Open each problem row and read the reason EA Explorer gives.
3. Write each reason in **a-02-questions.xlsx**, in your own words, with how you would put it right.
4. Put one right on screen: open the row **Retiring soon**, **Correct**, write its retirement date as a date (for example
   **2027-06-30**), and **Save and check again**.
5. Put the rest right the same way, or delete the row (the relationship to a target that does not exist, the row with no name).
6. When no problem is left, load the rows and commit: **A-02: the corrected rows**.

## Check your work

Compare your reasons with **a-02-answers.xlsx**. Every kind of refusal you met here is one you will meet in real files: a date that is not a date, text where a number belongs, a missing name, an end that does not exist, a relationship type that does not exist.

A value that is not in a pick list is different: it is a warning, not a problem. The row still loads, and the preview says which value to check.

## If something goes wrong

- **You loaded before correcting.** The problem rows were left out, and only the correct row was loaded. Open the load and **Undo**, then start again.
- **A row cannot be corrected on screen.** Correct it in Excel and upload the file again.

## What next

A-03 draws views of the domain. To read more: [[load-data-from-excel]], [[correct-a-row-that-failed-to-load]], [[undo-a-load]].
