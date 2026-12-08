---
id: M-01
title: Extend the metamodel safely
summary: Add a new entity type to a model's metamodel through a draft that is reviewed before it changes anything.
---

## What you will do

Add a new kind of thing to a metamodel, a **Claims Channel**, the safe way: as a draft, reviewed and accepted, so nobody's model changes under them by surprise.

## Before you start

- A model you are Model Admin of: **Protea ArchiMate practice** (N path) is a good one, not the tutorials model.
- No starting file.

## Steps

1. Open **Model Admin > Metamodel drafts**, **New metamodel draft**. Name it **Claims channels**.
2. Pick the model **Protea ArchiMate practice**. Open its **Metamodel > Types** and **New**: name **Claims Channel**, description **A way a customer lodges a claim**, domain Business, an icon.
3. Add its attributes: **Owner** (text) and **Opened** (a date). **Save**. It is a draft until accepted.
4. Back in the draft, **Send for review**.
5. Review it yourself (on a shared installation, another Model Admin would): **Model Admin > Metamodel drafts**, open it, read the summary, **Accept the metamodel changes**.
6. Open **Content > Data entry**: **Claims Channel** is now offered. Add **WhatsApp** and **Mobile App**; commit.

## Check your work

The new type is in the metamodel, with two entities of it in the model.

## If something goes wrong

- **The type appears straight away without a draft.** You changed the metamodel directly: allowed for a Model Admin, but the draft is the safe way for shared models.
- **Accept is not offered.** A draft is accepted by someone with the right role on the model.

## What next

M-02 adds attributes and pick lists. To read more: [[start-a-metamodel-draft]], [[add-an-entity-type]], [[review-a-metamodel-draft]].
