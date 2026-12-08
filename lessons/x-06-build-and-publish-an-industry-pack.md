---
id: X-06
title: Build and publish an industry pack
summary: Build an industry pack from the template, publish it in a GitHub repository, and install it in EA Explorer.
---

## What you will do

Build your own industry pack: its pack.json and files, the index that lists it, a GitHub repository to publish it from, and EA Explorer installing it from there.

## Before you start

- A GitHub account; EA Explorer running, as a Library or Model Admin.
- The starting file **pack-template.zip** (below).

## Steps

1. Unzip **pack-template.zip**: a folder **my-industry-pack** with **pack.json** and **files/**.
2. Edit **pack.json**: its id, name, industry, version (three numbers), about, publisher, and the files (each with its path, kind and title). Edit the files.
3. Make a GitHub repository with a folder **industry-packs/** and put your pack's folder in it.
4. Write its index: with EA Explorer's code cloned, `python tools/industry_packs_index.py` (it writes each file's size and SHA-256); or copy the shape of EA Explorer's own `industry-packs/index.json`.
5. Push it. In EA Explorer, add your repository as a source of industry packs, and install your pack.
6. Change the pack, raise its version, push, and install the new version: the old one stays beside it.

## Check your work

Your pack is installed from your repository, and a second version installs beside the first.

## If something goes wrong

- **The pack is refused.** Its message says why: a file missing, a size or SHA-256 that does not match, an EA Explorer too old.

## What next

You have finished the Developer path. To read more: [[use-an-industry-pack]].
