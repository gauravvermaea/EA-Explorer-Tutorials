---
id: I-01
title: Find and read an industry pack
summary: Check for packs, install the HR starter pack from GitHub, and read what it holds: its read me, its book, the worked example's workbook and its reference model.
---

## What you will do

Find the industry packs EA Explorer can read from GitHub, install one, the **HR starter pack** (the people function of a South African company, cross-industry), and read what it gives you before you build on it.

## Before you start

- EA Explorer running and able to reach GitHub; the Library Admin or Super Admin role (on Lite you have both).
- No starting file: the pack comes from EA Explorer's own repository on GitHub.

## Steps

1. Open **Architecture Work > Model library**. On the left are the root metamodels and reference models; below them, **Industry packs from GitHub**.
2. Press **Check for packs**. EA Explorer reads every source switched on, starting with its own repository, and lists the packs: each with its version and its state, **New**, **Update** or **Installed**.
3. Find **HR starter pack** in the list. Its state is **New**. Hover over **Install**: it says how many files it brings and how large they are, and that it adds one reference model.
4. Press **Install**. When it is done, the state reads **Installed** and the library has a new reference model, **HR reference model (Soetdoring Group)**.
5. Click **HR reference model (Soetdoring Group)** in the library, then its **Pack** tab. The pack's files are tiles: **Read me first**, **The book**, **Metamodel Excel to study** and the reference model, each with a **Download** button.
6. On **Read me first**, press **Download** and open it. It says what is in the pack and where to start.
7. Download **Metamodel Excel to study** and open it in Excel. It is the worked example, Soetdoring Group (an invented company), as a populated content metamodel: a sheet for each kind of thing (drivers, capabilities, applications, data) and for each kind of relationship. Its defects are designed in: they are the teaching material, not mistakes to copy.
8. Back on the library page, read the model's facts: what it is built on, its entity types, and its **Entities** and **Relationships**: 228 and 168.

## Check your work

**HR starter pack** shows **Installed**, the library has **HR reference model (Soetdoring Group)** with 228 entities, and you have its read me and its workbook open.

## If something goes wrong

- **Check for packs is greyed out.** Only a Library Admin or Super Admin checks and installs packs. Ask one, or use Lite.
- **No pack is listed, or the source says it cannot be read.** The installation cannot reach GitHub. Ask your System Admin, or do I-03, which needs no GitHub.
- **The HR starter pack is not in the list.** The source is switched off, or the installation is older than the pack needs: the list says which.

## What next

I-02 opens the reference model and reads it. To read more: [[use-an-industry-pack]].
