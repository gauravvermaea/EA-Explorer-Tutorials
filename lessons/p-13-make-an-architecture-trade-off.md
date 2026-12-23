---
id: P-13
title: Make an architecture trade-off and sign it off
summary: Weigh the options for one architecture question against weighted criteria, choose, and send the decision for sign-off.
---

## What you will do

Decide one real question in the tutorial project the way the board will want to see it: what matters and how much, the options scored against it, the choice and why, signed off as an architecture decision record.

## Before you start

- The project **Protea Claims Transformation (tutorial)** (P-01), with its vision, principles and requirements from P-03 to P-10.
- Someone named under **People and sign-off** in the project, or you will record the decision instead.
- No starting file. To see a finished one first, open the sample project **Protea Claims Transformation 2028 (sample)**, its **Trade-offs** tab, TO-002.

## Steps

1. Open **Protea Claims Transformation (tutorial)**, then its **Trade-offs** tab, and **+ New trade-off**.
2. In **The question being decided**, write the question: "Where should claim documents live after the move?". In **What is being traded off**, say what pulls against what (speed for the assessor against the cost of keeping records).
3. Add four to six criteria and give each a weight from 1 to 5. **Suggest from vision, principles and requirements** offers one for each item no criterion comes from yet; **✎ Change** on a criterion links it to where it comes from.
4. **Next: the options ›**. **+ Add an option** three times: keep them in the old system, a cloud document store, the new claims platform. For each, write its pros and cons and score it from 1 to 5 against every criterion.
5. **Next: compare ›**. Read the weighted totals: the highest is marked. **⬇ Excel** downloads the sums, for anyone who wants to check them.
6. **Next: decide ›**. Select one option, or two, each taken for the criteria it serves best. Write **Why it was selected** and the **Consequences and risks**. Read what the selection meets, partly meets and does not meet, criterion by criterion.
7. **Save**, then **Send for sign-off…**: add a note for the sign-off people. If nobody signs off in this project, use **Record a decision taken outside…** instead: who decided, when and why.
8. Open the project's **Governance** tab: the trade-off is there as an architecture decision record, waiting for its signature.

## Check your work

The trade-off shows its criteria and weights, three scored options, your selection with its reasons, and its status (waiting for sign-off, or decided). The Governance log holds its decision record. Compare it with TO-002 in the sample project.

## If something goes wrong

- **Send for sign-off is greyed.** Save the decision first; the tip on the button says why.
- **A warning goes with it.** A criterion not met or a reason not written is listed before you send it. It does not stop you, but the sign-off people will read it.
- **The scores can no longer be changed.** A signed-off trade-off is locked: start another one.

## What next

You have finished the Project lead path. To read more: [[make-an-architecture-trade-off]], [[log-a-governance-record]], [[record-a-sign-off]].
