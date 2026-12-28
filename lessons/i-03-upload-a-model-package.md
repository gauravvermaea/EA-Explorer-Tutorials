---
id: I-03
title: Upload a model package
summary: Upload the HR reference model as a package of your own, from the starting file, with its 228 entities and 168 relationships.
---

## What you will do

Bring a model in from a file: a model package (.zip) of the HR starter pack's reference model. This is how a pack's model travels without GitHub, and how a model moves between installations.

## Before you start

- The Model Creator or Library Admin role (on Lite you have both).
- The starting file **i-03-soetdoring-hr.zip** (below): the HR starter pack's reference model as a package, the same file **⬇ Download...** makes on the library page.

## Steps

1. Open **Architecture Work > Model library** and press **⬆ Upload a model package**.
2. Under **1. The package**, choose **i-03-soetdoring-hr.zip**. EA Explorer reads it first and says what it holds: what it is built on, its ten entity types, its entities and relationships, and any problems (there are none).
3. Under **2. Where it goes**, leave what it offers first. The package is built on its own metamodel, so it goes under Root, as a root of its own, unless a root metamodel here matches it completely.
4. Under **3. Name**, type **Soetdoring HR (uploaded)**: a name of your own keeps it apart from the library's reference model. Under **Load**, choose **With the data (228 entities, 168 relationships)**. Under **Upload it as**, choose **A project model (you become its Model Admin)**. Press **Upload**.
5. Open the new model, then **Edit in the grid** and choose **Capability**: the same 84 capabilities. This time **+ Row** can be pressed: the model is yours.

## Check your work

**Soetdoring HR (uploaded)** is one of your models, with 228 entities and 168 relationships, and you can edit it.

## If something goes wrong

- **The package has errors.** The file is not the one below, or it was changed: download it again.
- **You uploaded it twice.** Each upload is a separate model: change the name to tell them apart, or delete the one you do not want.
- **The library model is greyed out under Upload it as.** Uploading into the library needs the Library Admin role; a project model of your own needs only Model Creator.

## What next

I-04 makes the reference model yours: a copy with your own capabilities, compared with where it came from. To read more: [[upload-a-model-package]].
