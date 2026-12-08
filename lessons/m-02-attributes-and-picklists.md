---
id: M-02
title: Attributes and picklists
summary: Add an attribute with a fixed list of values to a type, and see how it changes forms, loads and reports.
---

## What you will do

Add an attribute whose values come from a fixed list, a pick list, and see what it changes: the form, the grid's drop-down, and what a load accepts.

## Before you start

- The model **Protea ArchiMate practice** and M-01 done.
- No starting file.

## Steps

1. Open **Protea ArchiMate practice**, **Metamodel > Types**, and **Claims Channel**.
2. **New attribute**: name **Channel Kind**, kind a list, required, with the values **Digital**, **Phone**, **Broker**, **In person**. **Save**.
3. Open **Content > Grid**, **Claims Channel**: the new column has a drop-down. Set **WhatsApp** and **Mobile App** to **Digital**. Commit.
4. Download the sheet for **Claims Channel** (**Import and export**), add a row with **Channel Kind** = **Fax**, and upload it: the preview refuses the value, as the list does not hold it.
5. Undo: do not load it.

## Check your work

The attribute is on the type, the grid offers its values, and a load refuses a value outside the list.

## If something goes wrong

- **Required makes old entities fail.** Entities made before have no value: fill it in, or make it not required.

## What next

M-03 brings data in through deliveries. To read more: [[add-an-attribute]], [[download-an-empty-template]].
