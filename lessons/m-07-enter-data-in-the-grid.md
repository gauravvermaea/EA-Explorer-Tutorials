---
id: M-07
title: Enter data in the grid
summary: Paste six claims channels from Excel into the grid, edit in place, put a refused value right, filter, undo and commit.
---

## What you will do

Add and change many entities at once in the grid, the way you work in a spreadsheet: paste six claims channels from Excel, change a value in place, put right the one row the pick list refuses, find rows with the filter, undo a slip, and commit.

## Before you start

- The model **Protea ArchiMate practice**, with M-01 and M-02 done: the type **Claims Channel** with its attributes **Owner**, **Opened** and **Channel Kind** (a pick list: Digital, Phone, Broker, In person), and its two entities **WhatsApp** and **Mobile App**.
- The starting file **m-07-claims-channels.xlsx** (below).

## Steps

1. Open **Protea ArchiMate practice**, then **Content > Grid**, and choose **Claims Channel**. Two rows show: **WhatsApp** and **Mobile App**.
2. Open **Columns** above the grid and leave ticked only **Name**, **Description**, **Owner** and **Channel Kind**. The grid now shows those four columns, in that order: the same order as the file.
3. Open **m-07-claims-channels.xlsx** in Excel. Select the six rows under the headings, from **Call Centre** down to **Fax Line**, all four columns, and copy them (Ctrl+C). Do not copy the headings.
4. Back in the grid, press **+ Row**. A new row is added and the cursor is in its **Name** cell. Paste (Ctrl+V). The grid says **Pasted 6 rows × 4 columns** and the new rows are marked as not saved.
5. Change a value in place: click the **Owner** cell of **WhatsApp**, type **Digital Channels**, and press Enter. The cell is marked as changed.
6. Press **Save**. Six rows are saved: the five new channels and **WhatsApp**. **Fax Line** is not: its row is marked, and its note says **Fax** is not in the pick list of **Channel Kind**.
7. Put it right: double-click the **Channel Kind** cell of **Fax Line**, choose **Phone** from the drop-down, and press **Save** again. Now every row is saved.
8. Find rows with the filter: type **Digital** in the **Filter** box. Only the digital channels show: **WhatsApp**, **Mobile App**, **Email** and **USSD**. Clear the box.
9. Undo a slip: click the **Description** cell of **Email**, press Delete, then Ctrl+Z. The description comes back. Nothing needs saving.
10. Open **Content > Changes** and **Commit** with the message **M-07: claims channels from the grid**.

## Check your work

**Claims Channel** has eight entities: the two from M-01 and the six you pasted. **Fax Line** has the channel kind **Phone**, and **WhatsApp** has the owner **Digital Channels**. **Content > Changes** shows nothing left to commit.

## If something goes wrong

- **The values land in the wrong columns.** The grid pastes into the columns it shows, from the cell you are in. Press **Discard**, set the columns as in step 2, and paste again from the **Name** cell of a new row.
- **The headings became a row.** You copied the heading row too. Delete that row (right-click it) before you save, or **Discard** and paste again.
- **Save is greyed out.** You do not have the Architect role on the model, or nothing has changed yet.
- **Channel Kind offers no drop-down.** M-02 is not done: the attribute is not a pick list yet.

## What next

M-08 puts your own type on a drawing. To read more: [[edit-entities-in-the-grid]], [[commit-your-changes]].
