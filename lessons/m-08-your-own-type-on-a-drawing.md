---
id: M-08
title: Your own type on a drawing
summary: Allow your own type to relate to a built-in one, then draw its entities in draw.io with the lines between them, and commit.
---

## What you will do

Use a type you made yourself in a drawn view, the same as any ArchiMate type: allow **Claims Channel** to serve a business process, place the channels and the process **Lodge Claim** on a drawing in draw.io, draw the lines between them, and commit them to the model.

## Before you start

- The model **Protea ArchiMate practice**, with M-01, M-02 and M-07 done (the type **Claims Channel** and its eight entities) and N-02 loaded (the process **Lodge Claim**).
- The Model Admin role on the model, to change its metamodel.
- No starting file.

## Steps

1. Open **Model Admin > Metamodel drafts**, **New metamodel draft**. Name it **Claims channels on drawings** and pick the model **Protea ArchiMate practice**.
2. Open its **Metamodel > Types** and the type **Claims Channel**. Under the type's allowed relationships, press **+ Mapping**: the relationship type **Serving**, from **Claims Channel** to **Business Process**. **Save**. The page now lists **serves Business Process** under **From Claims Channel to other types**.
3. Back in the draft, **Send for review**. Then review it yourself (on a shared installation, another Model Admin would): **Model Admin > Metamodel drafts**, open it, read the summary, **Accept the metamodel changes**.
4. Open the model's **Views** and, under **Drawn views**, press **+ New drawn view**. Name it **How claims come in** and press **Create and open**. The drawing opens in a tab of its own, with draw.io inside it.
5. Look at the shapes on the left: the types are grouped by domain, and **Claims Channel** is under **Business**, with your own types after the ArchiMate ones.
6. In the panel at the bottom, open **Find in the model**, type **WhatsApp** and press **Place**. Do the same for **Mobile App**, **Call Centre** and **Lodge Claim**. Each channel shows **«Claims Channel»** above its name: that is how a drawing marks a type of your own.
7. Draw a line from **WhatsApp** to **Lodge Claim**: point at **WhatsApp**, drag from the arrow that appears and drop it on **Lodge Claim**. If you are asked which relationship, choose **Serving**: only what the metamodel allows is offered. A message says the **Serving** relationship is in the model now.
8. Draw the same line from **Mobile App** and from **Call Centre** to **Lodge Claim**.
9. Press **Save**. Then open **Uncommitted changes** in the bottom panel; if it lists anything, commit it with the message **M-08: claims channels serve Lodge Claim**.
10. Back in the model, open **WhatsApp** and read its relationships: it serves **Lodge Claim**.

## Check your work

The drawn view **How claims come in** shows three channels, each with a **Serving** line to **Lodge Claim**. Each channel's page lists the relationship, and **Content > Changes** shows nothing left to commit.

## If something goes wrong

- **No line can be drawn, or Serving is not offered.** The draft is not accepted, or the mapping goes the other way. Open **Metamodel > Types**, **Claims Channel**, and check that it lists **serves Business Process**; then close the drawing and open it again.
- **Claims Channel is not among the shapes.** The drawing was open before the draft was accepted. Close its tab and open the view again.
- **Lodge Claim is not found.** N-02 is not loaded in this model. Load **protea-business.xlsx** (N-02) first.
- **A message says only the model's committers make entities on a drawing.** You dropped a type from the shapes on the left, which makes a new entity. Place the entities that exist from **Find in the model** instead.

## What next

Back to the Model administrator path for publishing and locking a model (M-05). To read more: [[draw-a-view]], [[start-a-metamodel-draft]].
