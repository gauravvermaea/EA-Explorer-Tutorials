---
id: N-03
title: Application layer: components, interfaces and data
summary: Load the application layer: the applications, their interfaces, the data they hold, and how they connect to the business.
---

## What you will do

Load Protea's application layer: 28 application components with their owners, costs and lifecycles, their interfaces and the data objects they use. Many of its relationships reach back into the business layer: the processes and roles they serve.

## Before you start

- EA Explorer running (F-01 or F-02), and Foundation done.
- The model **Protea ArchiMate practice**, with the layers before this one loaded.
- The starting file **protea-applications.xlsx**, the questions **n-03-questions.xlsx** and the answers **n-03-answers.xlsx** (below).

## Steps

1. Open the model **Protea ArchiMate practice**.
2. Open **protea-applications.xlsx** in Excel and read the **Read me** sheet, then each sheet's name: these are the application element types of ArchiMate 4. Close it.
3. In the model, open **Import and export**, load a file and upload it. Read the preview: every row should be **new**. Relationships to elements of earlier layers name them by their name, and are found in the model.
4. Load the rows, then open **Content > Changes** and **Commit** with a message such as **N-03: application layer**.
5. Open **Claims Platform**. Read its values, then its relationships: the data objects it accesses, the interface it is composed of, the applications it exchanges information with (Flow).
6. Open the data object **Claim Record** and read which business object it realises: the same thing, seen by the business and by IT.
7. Open **Views**, **Standard views**, **VP-11 Application Cooperation view**: the flows you just loaded, drawn.
8. Read the difference: a component is a piece of software; an interface is how others reach it; a data object is what it holds.
9. Open **n-03-questions.xlsx** and answer each question from the model.

## Check your work

Compare with **n-03-answers.xlsx**. The first answer is what the load added: if your counts differ, look in **Content > Changes** for anything not committed.

## If something goes wrong

- **Problem rows naming an end that is not found.** A layer before this one is missing: load the earlier files first, in order (N-01 onwards).
- **A value is refused.** The model was not made from **ArchiMate 4**: make the model again from it and load the layers in order.

## What next

N-04 adds the technology it runs on. To read more: [[open-a-standard-view]].
