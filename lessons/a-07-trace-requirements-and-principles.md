---
id: A-07
title: Trace requirements and principles
summary: Follow the chain from goals and principles through requirements to the applications that meet them.
---

## What you will do

Trace Protea's motivation: from a goal, through the principles and requirements that serve it, to the applications that realise each requirement. Tracing is how an architect shows why something exists, and what breaks if it goes.

## Before you start

- The model **Protea Insurance (tutorials)** (F-03).
- The checklist **protea-requirements.xlsx**, the questions **a-07-questions.xlsx** and the answers **a-07-answers.xlsx** (below).

## Steps

1. Open **Protea Insurance (tutorials)**, **Content > Grid**, **Requirement**. Compare with **protea-requirements.xlsx**: every requirement is there.
2. Open **Claims Platform** and follow its Realization relationships to the requirements it meets.
3. From the requirement **Customers can lodge claims online**, follow on: what it realises, and so on up to a goal.
4. Open the model's **Graph** on **Claims Platform** and choose **impact**: what depends on it and what it leads to. The chain you followed is there in one picture.
5. Answer the questions in **a-07-questions.xlsx**.
6. Make it a view: **Views**, **New view**, name it **Why the claims platform exists**, with the types Application Component, Requirement, Principle, Outcome and Goal and the relationship Realization.

## Check your work

Compare with **a-07-answers.xlsx**. Your view shows each chain from application to goal.

## If something goes wrong

- **The graph is too big.** Reduce the number of steps, or start from the requirement instead.
- **A requirement realises nothing.** That is a finding: an orphan requirement nobody meets. Note it.

## What next

A-08 checks the quality of a model. To read more: [[see-the-impact-of-a-change]], [[see-an-entitys-network]].
