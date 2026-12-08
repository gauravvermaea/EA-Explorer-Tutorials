---
id: F-03
title: Import your first model from Excel
summary: Make a model from the ArchiMate 4 template and load the whole Protea Insurance estate into it from one Excel file.
---

## What you will do

Make a new, empty model and load the Protea Insurance starter file into it: about 300 entities (capabilities,
processes, applications, data, technology, projects) and about 600 relationships between them. You will see the
preview EA Explorer shows before anything changes, load the rows, and commit them. The model you make here is the one
every later Foundation tutorial uses.

## Before you start

- EA Explorer running and open (F-01 or F-02).
- To make a model you need the Model Creator role; to load into it, the Architect role on it. On Lite you have both.
- The starting file: **protea-starter.xlsx** (below, under Files for this tutorial). Download it.

## Steps

1. Open **protea-starter.xlsx** in Excel and look before you load. The first sheet, **Read me**, says what is in it.
   Each other sheet is one kind of thing (Application Component, Capability, Process...). Row 1 names the columns;
   row 2 is hidden and holds the codes EA Explorer reads. The last sheet, **Relationships**, says which thing connects
   to which. Close the file without changing it.
2. In EA Explorer, open **Model Admin > Wizards** (press **/** and type **wizards** if you cannot see it) and choose
   **New model**.
3. Name the model **Protea Insurance (tutorials)**. For what it starts from, choose **ArchiMate 4**. Press **Create the
   model**.
4. Open the model: find it in the list of models, or press **/** and type its name.
5. Open the model's **Import and export** tab. Choose to load a file and upload **protea-starter.xlsx**.
6. Wait for the preview. It lists every sheet with how many rows are new, changed, unchanged or problems. Every row
   should be **new**: the model was empty.
7. Look through the preview. Open a sheet or two and read the rows. If there are problem rows, read why before you go
   on (see If something goes wrong).
8. Load the rows. They become your changes: in the model, but not yet committed.
9. Open the model's **Content > Changes**. Your changes are listed. Press **Commit** and write a message, for example
   **Loaded the Protea starter model (tutorial F-03)**.

## Check your work

- **Content > Changes** shows nothing waiting: everything is committed.
- Open the model's **Content > Grid** and choose the type **Application Component**: there are 28. Choose
  **Capability**: there are 37.
- Open **Claims Platform**: its owner is **Head of Claims IT** and its lifecycle **Production**.
- Open the model's **Import and export** tab again: the load is listed, with who loaded it and when.

## If something goes wrong

- **Problem rows in the preview.** Each problem row says why: a value not in a pick list, or a relationship the
  metamodel does not allow. These come from a model made from a template other than **ArchiMate 4**: make a new model
  from ArchiMate 4 and load again.
- **You loaded into the wrong model.** Open that model's **Import and export**, open the load and choose **Undo**: the
  whole load is taken back.
- **The upload is refused.** Upload the .xlsx file itself, as downloaded, not a copy saved in another format.

## What next

F-04 finds your way around the model you just made. To read more: [[load-data-from-excel]], [[make-a-blank-model]],
[[commit-your-changes]], [[undo-a-load]].
