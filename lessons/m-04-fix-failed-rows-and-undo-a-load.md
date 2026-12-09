---
id: M-04
title: Fix failed rows and undo a load
summary: Load a file with broken rows, correct one on screen, load, then undo the whole load.
---

## What you will do

Load a file with broken rows, correct one on screen, load, and then take the whole load back: the two things a Model Admin does most with loads.

## Before you start

- The model **Protea Insurance (tutorials)** (F-03).
- The starting file **broken-load.xlsx** (below).

## Steps

1. Open **Protea Insurance (tutorials)**, **Import and export**, and upload **broken-load.xlsx**.
2. Read the preview: **Claims Archive** has a go-live date that is not a date (31/12/2019), **Claims Dashboard** a
   criticality that is not a number; **Claims Reports** is correct.
3. Open **Claims Archive**'s row, **Correct**, write its go-live date as **2019-12-31**, **Save and check again**. Do the same
   for **Claims Dashboard**: criticality **3**.
4. Load and commit.
5. Now take it back: open **Import and export**, its loads, the load, **Undo**.
6. Check the three applications are gone.

## Check your work

The load is listed as undone, and the three applications are no longer in the model.

## If something goes wrong

- **Undo is refused.** Something loaded has been changed since by someone else: undo those changes first.

## What next

M-05 publishes and versions models. To read more: [[correct-a-row-that-failed-to-load]], [[undo-a-load]].
