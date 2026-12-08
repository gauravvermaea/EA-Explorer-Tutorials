---
id: N-01
title: Strategy: capabilities, value streams and resources
summary: Start an empty ArchiMate 4 model and load Protea's strategy layer: what it can do, how it creates value, and with what.
---

## What you will do

Make an empty model from the ArchiMate 4 template and load Protea's strategy layer into it: its capabilities (what the business can do), value streams and their stages (how it creates value for a customer), resources and courses of action. The ArchiMate path builds this model one layer at a time, so you meet each part of the language on its own.

## Before you start

- EA Explorer running (F-01 or F-02), and Foundation done.
- To make a model you need the Model Creator role, and the Architect role on it to load; on Lite you have both.
- The starting file **protea-strategy.xlsx**, the questions **n-01-questions.xlsx** and the answers **n-01-answers.xlsx** (below).

## Steps

1. Open **Model Admin > Wizards**, choose **New model**, name it **Protea ArchiMate practice** and start it from **ArchiMate 4**. **Create the model**.
2. Open **protea-strategy.xlsx** in Excel and read the **Read me** sheet, then each sheet's name: these are the strategy element types of ArchiMate 4. Close it.
3. In the model, open **Import and export**, load a file and upload it. Read the preview: every row should be **new**. Relationships to elements of earlier layers name them by their name, and are found in the model.
4. Load the rows, then open **Content > Changes** and **Commit** with a message such as **N-01: strategy layer**.
5. Open **Content > Hierarchy**, choose **Capability** and open the levels: level 1 capabilities hold level 2 ones (their parent).
6. Open one value stream, for example **Acquire a Customer**. Its relationships show its stages (Composition) and the capabilities that serve each stage.
7. Open a resource, for example **Actuarial team**, and read what it is assigned to.
8. Read the difference: a capability is what the business can do, whoever does it and however; a value stream is the order in which value reaches the customer.
9. Open **n-01-questions.xlsx** and answer each question from the model.

## Check your work

Compare with **n-01-answers.xlsx**. The first answer is what the load added: if your counts differ, look in **Content > Changes** for anything not committed.

## If something goes wrong

- **Problem rows naming an end that is not found.** A layer before this one is missing: load the earlier files first, in order (N-01 onwards).
- **A value is refused.** The model was not made from **ArchiMate 4**: make the model again from it and load the layers in order.

## What next

N-02 adds the business layer, the people and processes that use these capabilities. To read more: [[see-the-hierarchy]].
