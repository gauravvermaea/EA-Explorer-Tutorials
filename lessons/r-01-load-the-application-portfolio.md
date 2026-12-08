---
id: R-01
title: Load the application portfolio
summary: Make a portfolio model and load Protea's applications, capabilities and plateaus into it from Excel.
---

## What you will do

Make a model for portfolio work and load Protea's application portfolio into it: 28 applications with their lifecycle, hosting, cost, fit and TIME classification, the capabilities they serve and the plateaus they belong to.

## Before you start

- EA Explorer running and Foundation done; the Model Creator role (on Lite you have it).
- The starting file **protea-portfolio.xlsx** (below).

## Steps

1. Open **Model Admin > Wizards**, **New model**; name it **Protea portfolio**; start from **ArchiMate 4**; **Create the model**.
2. Open **protea-portfolio.xlsx** in Excel: the **Application Component** sheet holds the portfolio's columns (owner, lifecycle, criticality, vendor, hosting, annual cost, functional and technical fit, TIME classification).
3. Open **Protea portfolio**, **Import and export**, upload it, read the preview (all new) and load it.
4. Commit: **R-01: the application portfolio**.
5. Open **Content > Grid**, **Application Component**, and read the portfolio as a table: sort by **Annual Cost**, then by **Lifecycle**.

## Check your work

The grid holds 28 applications, each with its values; the model also holds Protea's capabilities and three plateaus.

## If something goes wrong

- **Problem rows.** The model was made from another template: make it again from ArchiMate 4.

## What next

R-02 reads the portfolio inventory. To read more: [[load-data-from-excel]], [[edit-entities-in-the-grid]].
