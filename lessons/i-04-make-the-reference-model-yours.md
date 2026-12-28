---
id: I-04
title: Make the reference model yours
summary: Create a model from HR reference model (Soetdoring Group), paste Protea Insurance's own five capabilities into it, commit, and compare it with the reference model.
---

## What you will do

Start your organisation's model from the pack's reference model instead of from nothing: copy it with its data, add what is particular to Protea Insurance, and see exactly where you differ from the reference.

## Before you start

- I-01 done: **HR reference model (Soetdoring Group)** is in the library.
- The Model Creator role (on Lite you have it).
- The starting file **i-04-protea-people-capabilities.xlsx** (below): five capabilities an insurer's people function has that the cross-industry reference does not.

## Steps

1. Open **Architecture Work > Model library**, click **HR reference model (Soetdoring Group)** and press **Create a model from this**.
2. Under **What to create**, choose **Project model**. Under **Name**, type **Protea People**. **Start from** already shows the reference model. Under **Copy**, choose **With the data**: every entity, value and relationship as they are now. Press **Create**. A large model is copied in the background: the new model opens at once and shows its content when the copy is done.
3. In **Protea People**, open **Edit in the grid** and choose **Capability**. The 84 capabilities from the reference are there.
4. Open **Columns** above the grid and leave ticked only **Name** and **Description**, in that order: the same order as the file.
5. Open **i-04-protea-people-capabilities.xlsx** in Excel and copy the five rows under the headings, from **Broker Accreditation Tracking** to **Learnership Programme Administration**. Do not copy the headings.
6. Back in the grid, press **+ Row** and paste (Ctrl+V). Five new rows are added, marked as not saved. Press **Save**.
7. Open **Uncommitted changes** and **Commit** with the message **I-04: Protea's own people capabilities**.
8. Open **Architecture Work > Compare and analyse > Compare models**. Under **Baseline (left)** choose **HR reference model (Soetdoring Group)**; under **Target (right)**, **Protea People**. Press **Compare with the defaults**.
9. Read the result: five capabilities **New**, none **Changed** or **Eliminated**. That is your organisation's difference from the reference, and it stays visible as the model grows.

## Check your work

**Protea People** has 89 capabilities: the reference model's 84 and your five. The comparison shows exactly those five as **New**.

## If something goes wrong

- **Create a model from this is greyed out.** You need the Model Creator role.
- **The model opens empty.** **With the data** was not chosen, so only the metamodel was copied: delete the model and create it again.
- **The values land in the wrong columns.** The grid pastes into the columns it shows: set the columns as in step 4 and paste again from the **Name** cell of a new row.

## What next

You have finished the Industry packs path. Build on **Protea People** in the Architect path, or merge what you learn back into your own reference. To read more: [[copy-a-model-from-the-library]], [[compare-two-models]].
