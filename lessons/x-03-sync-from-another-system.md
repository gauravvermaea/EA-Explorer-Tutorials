---
id: X-03
title: Sync from another system
summary: Load a CMDB export with its own column names, map them to the model's fields, and save the mapping for next time.
---

## What you will do

Bring in a file from another system, with its own column names: map each column to a field of the model once, save the mapping, and the next file from that system loads without asking.

## Before you start

- The model **Protea Insurance (tutorials)**.
- The starting file **cmdb-export.xlsx** (below).

## Steps

1. Open **cmdb-export.xlsx**: its columns are the CMDB's own (CMDB id, Application, State, Platform, Support team).
2. Open the model, **Import and export**, upload it. EA Explorer asks to map it: the sheet to **Application Component**, **Application** to **Name**, **Platform** to **Hosting**.
3. Leave the columns that have no field unmapped. Save the mapping as **CMDB export**.
4. Read the preview: three applications matched by name, one new. **State** values such as **Live** are not in the lifecycle list: that is why they are left unmapped.
5. Load and commit. Next time, apply the saved mapping.

## Check your work

Three applications matched, one new, and a saved mapping.

## If something goes wrong

- **Everything is new.** The names do not match: check the Application column was mapped to Name.

## What next

X-04 connects an AI assistant. To read more: [[bring-data-in-with-the-guide]], [[load-data-from-excel]].
