---
id: F-04
title: Search and navigate a model
summary: Find entities by name, open them, read their values, follow their relationships and answer six questions about Protea.
---

## What you will do

Answer six questions about Protea Insurance by finding your way around the model: searching, opening entities, reading
their values and following their relationships. Write your answers in the questions file, then check them.

## Before you start

- The model **Protea Insurance (tutorials)**, loaded in F-03.
- The starting file **f-04-questions.xlsx**; its answers are in **f-04-answers.xlsx**. Do not open the answers yet.

## Steps

1. Open **f-04-questions.xlsx**. Each row is a question with a hint of where to look. Keep it open beside EA Explorer.
2. Open the model **Protea Insurance (tutorials)**.
3. Find one thing by name: press **/**, type **claims plat** and choose **Claims Platform**. Its page opens.
4. Read the page: its name, description and values (owner, lifecycle, vendor, cost). Write the owner in the questions
   file (question 1).
5. Find the next one the same way: the **Policy Administration System**, and its lifecycle (question 2).
6. Count things of one kind: open the model's **Content > Grid**, choose the type **Application Component** and read
   how many there are (question 3). Sort the list by **Vendor** by pressing the column's heading.
7. With the list sorted by vendor, see which vendors appear more than once (question 4). Leave out **In-house**: it is
   not a vendor.
8. Open the list of **Capability** entities and find **Customer Onboarding**. Open it and read what it is part of: its
   parent (question 5).
9. Go back to **Claims Platform**. Right-click it wherever you see it (in a list, or its name on a page) and open its
   relationships. Write down what it connects to and how (question 6). Try the graph too: right-click, **Graph**.
10. Try **Search everything**: press **/**, type **search everything**, open it, and search for **Aloe**. It finds every
    entity that mentions the word, in every model you can read.

## Check your work

Open **f-04-answers.xlsx** and compare. For question 6 your list may be in a different order: what matters is that
every relationship is there.

## If something goes wrong

- **The search finds the same name in two models.** The sample model **Protea Insurance (demo estate)** holds the same
  invented company. Each result says its model: choose the one in **Protea Insurance (tutorials)**.
- **A count is different.** Check the type chosen, and that no filter is left on the list.

## What next

F-05 reads the same model through its views. To read more: [[find-anything]], [[search-everything]],
[[see-an-entitys-network]], [[edit-entities-in-the-grid]].
