---
id: N-04
title: Technology layer: nodes, platforms and networks
summary: Load the technology layer: the nodes, system software, devices and networks the applications run on, and what is retiring.
---

## What you will do

Load Protea's technology layer: nodes (data centre clusters, the cloud landing zone), the system software on them, devices, networks and artifacts. Then see which technology serves which application, and what is due to retire.

## Before you start

- EA Explorer running (F-01 or F-02), and Foundation done.
- The model **Protea ArchiMate practice**, with the layers before this one loaded.
- The starting file **protea-technology.xlsx**, the questions **n-04-questions.xlsx** and the answers **n-04-answers.xlsx** (below).

## Steps

1. Open the model **Protea ArchiMate practice**.
2. Open **protea-technology.xlsx** in Excel and read the **Read me** sheet, then each sheet's name: these are the technology element types of ArchiMate 4. Close it.
3. In the model, open **Import and export**, load a file and upload it. Read the preview: every row should be **new**. Relationships to elements of earlier layers name them by their name, and are found in the model.
4. Load the rows, then open **Content > Changes** and **Commit** with a message such as **N-04: technology layer**.
5. Open the node **Cloud Landing Zone** and read what it is composed of: the system software it hosts.
6. Open **Content > Grid**, choose **System Software**, and sort by **Lifecycle**, then read the **Retirement Date** of those retiring.
7. Open **Customer Portal** (an application) and read the technology that serves it.
8. Read the difference: a node runs things; system software is the platform on it (a database, a server); an artifact is a deployed file.
9. Open **n-04-questions.xlsx** and answer each question from the model.

## Check your work

Compare with **n-04-answers.xlsx**. The first answer is what the load added: if your counts differ, look in **Content > Changes** for anything not committed.

## If something goes wrong

- **Problem rows naming an end that is not found.** A layer before this one is missing: load the earlier files first, in order (N-01 onwards).
- **A value is refused.** The model was not made from **ArchiMate 4**: make the model again from it and load the layers in order.

## What next

N-05 adds why all this exists: the motivation layer. To read more: [[see-the-impact-of-a-change]].
