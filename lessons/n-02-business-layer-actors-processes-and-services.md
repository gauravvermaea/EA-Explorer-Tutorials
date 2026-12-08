---
id: N-02
title: Business layer: actors, processes and services
summary: Load the business layer: who acts, in which roles, through which processes, offering which services.
---

## What you will do

Load Protea's business layer into your practice model: business actors and the roles they play, processes and functions, events, business services, products and business objects. Then follow who does what.

## Before you start

- EA Explorer running (F-01 or F-02), and Foundation done.
- The model **Protea ArchiMate practice**, with the layers before this one loaded.
- The starting file **protea-business.xlsx**, the questions **n-02-questions.xlsx** and the answers **n-02-answers.xlsx** (below).

## Steps

1. Open the model **Protea ArchiMate practice**.
2. Open **protea-business.xlsx** in Excel and read the **Read me** sheet, then each sheet's name: these are the business element types of ArchiMate 4. Close it.
3. In the model, open **Import and export**, load a file and upload it. Read the preview: every row should be **new**. Relationships to elements of earlier layers name them by their name, and are found in the model.
4. Load the rows, then open **Content > Changes** and **Commit** with a message such as **N-02: business layer**.
5. Open the process **Lodge Claim** and read its relationships: the roles assigned to it, the event that triggers it, the business object it accesses.
6. Open **Content > Grid**, choose **Business Actor**, and open each actor's Assignment relationships to see the roles it plays.
7. Open a product and read what it aggregates: services and business objects.
8. Read the difference: an actor is who (a department, a person); a role is the part they play; a process is the work, in order; a service is what the outside sees.
9. Open **n-02-questions.xlsx** and answer each question from the model.

## Check your work

Compare with **n-02-answers.xlsx**. The first answer is what the load added: if your counts differ, look in **Content > Changes** for anything not committed.

## If something goes wrong

- **Problem rows naming an end that is not found.** A layer before this one is missing: load the earlier files first, in order (N-01 onwards).
- **A value is refused.** The model was not made from **ArchiMate 4**: make the model again from it and load the layers in order.

## What next

N-03 adds the applications that support this work. To read more: [[add-a-relationship]].
