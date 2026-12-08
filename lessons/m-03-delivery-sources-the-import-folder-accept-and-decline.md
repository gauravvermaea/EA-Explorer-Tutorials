---
id: M-03
title: Delivery sources, the import folder, accept and decline
summary: Set up a delivery source, drop two files in its folder, then accept one delivery and decline the other.
---

## What you will do

Set up a delivery source, the way another system sends data in, and handle what arrives: accept one delivery after checking it, decline the other with a reason.

## Before you start

- The model **Protea Insurance (tutorials)** (F-03); the Model Admin role on it.
- The starting files **delivery-applications.xlsx** and **delivery-capabilities.xlsx** (below).

## Steps

1. Open **Protea Insurance (tutorials)**, **Import and export > Deliveries**. Add a **source**: name **CMDB**, its folder, whether its values win (leave it off), who is told.
2. Find the source's folder on its panel. Copy **delivery-applications.xlsx** into it. It is picked up and waits.
3. Open the delivery: read the new, changed, kept and problem rows. Two applications are matched by name and changed (their version); **Claims Chatbot** is new.
4. **Accept** it.
5. Add a second source, **Strategy office**, and copy **delivery-capabilities.xlsx** into its folder.
6. Open that delivery and **Decline** it, with the reason **Capabilities are agreed by the architecture board first**.

## Check your work

The first delivery is accepted (it is a load you can undo); the second is declined with its reason. **Claims Chatbot** is in the model.

## If something goes wrong

- **The file is not picked up.** Check it is in the source's own folder, and is an .xlsx.
- **A delivered value did not change the model.** The model's value wins unless the source's values win: that is on purpose.

## What next

M-04 fixes and undoes loads. To read more: [[set-up-a-delivery-source]], [[drop-a-file-in-the-import-folder]], [[accept-a-delivery]], [[decline-a-delivery]].
