---
id: F-05
title: Read a view
summary: Open three standard views of the Protea model and read who exchanges information, what data an application uses and what it serves.
---

## What you will do

Open EA Explorer's standard views of your Protea model and read them: which applications exchange information, what
data an application uses and what it serves. A standard view is drawn from the model each time you open it, so it is
always up to date.

## Before you start

- The model **Protea Insurance (tutorials)** (F-03), and F-04 done.
- The starting file **f-05-questions.xlsx**; the answers are in **f-05-answers.xlsx**.

## Steps

1. Open the model **Protea Insurance (tutorials)**.
2. Open **Views**, then **Standard views**. Read the list: each view has a code (VP-02, VP-11...) and a name, and
   shows the model from one angle.
3. Open **VP-11 Application Cooperation view**. It shows how applications work together: the information that flows
   between them, and their interfaces.
4. Find **Claims Platform** in the view. Follow the arrows into it: those applications send it information. Write them
   in the questions file (question 1). Then follow the arrows out of it (question 2).
5. Switch the view between its ways of showing the same content: the diagram, the catalogue (a list), the matrix and
   the relationships. The catalogue and the matrix are often easier to read than a busy diagram: use whichever answers
   your question fastest.
6. Go back to the list of standard views and open **VP-02 Application Structure view**. Find **Claims Platform** and
   the data objects it uses (question 3).
7. Open **VP-08 Application Usage view**. Find what **Claims Platform** serves (question 4).
8. Open **Claims Platform** itself (right-click it in the view and open it). Its relationships list the same
   connections as the views: a view is the model drawn, not a separate picture.

## Check your work

Compare your answers with **f-05-answers.xlsx**. If an answer is missing a name, open the view's catalogue or matrix:
nothing there is hidden behind another box.

## If something goes wrong

- **The view is empty.** Check you opened it on **Protea Insurance (tutorials)**, and that the load in F-03 was
  committed (the model's **Content > Changes** is empty).
- **The diagram is too busy to read.** Use the catalogue or the matrix, or filter the view to one application.

## What next

F-06 reads the same model through its reports. To read more: [[open-a-standard-view]].
