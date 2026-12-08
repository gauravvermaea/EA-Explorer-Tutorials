---
id: S-01
title: Install the full EA Explorer
summary: Install the full, multi-user EA Explorer on a server from the deploy page's script.
---

## What you will do

Install the full EA Explorer, for many people, on a server: answer the deploy page's questions, run the script it writes, and sign in as the first Super Admin.

## Before you start

- A server (Linux or Windows) with Docker, and its address. Not your Lite computer.
- No starting file.

## Steps

1. Open the deploy page, **gauravvermaea.github.io/EA-Explorer-Deploy**, and choose the full EA Explorer.
2. Answer its questions: the machine, the address people will use, the release. Nothing you type leaves the page.
3. Download the script it writes, and run it on the server, as the page says. It shows each step.
4. Note the first Super Admin's sign-in it gives you: it is shown on screen once, never written to a file.
5. Open the address, sign in, and finish the first-run setup.
6. Open **System Admin > Running > Health**: every part is green.

## Check your work

The installation opens at its address, you are signed in as the Super Admin, and Health is green.

## If something goes wrong

- **A part stays red.** Open it for why; **System Admin > Logs** has more.
- **The script stops.** Read its last lines; run it again once put right.

## What next

S-02 sizes it. To read more: [[finish-the-first-run-setup]], [[see-the-health-of-every-part]].
