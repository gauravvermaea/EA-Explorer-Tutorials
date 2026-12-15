---
id: S-01
title: Install the full EA Explorer
summary: Install the full, multi-user EA Explorer on a server from the deploy page, or from a release pack with no internet, check it, and sign in as the first Super Admin.
---

## What you will do

Install the full EA Explorer, for many people, on a server: from the deploy page's basic install, with its smoke test,
or from a release pack on a machine with no internet. Then check every part and sign in as the first Super Admin.

## Before you start

- A server (Linux or Windows) with Docker installed, 16 GB of memory or more, and the address people will use.
  Not your Lite computer.
- About an hour; most of it is the first download of the images (about 5 GB).
- No starting file.

## Steps

1. Open the deploy page, **gauravvermaea.github.io/EA-Explorer-Deploy**, and choose the full EA Explorer.
2. Answer its questions: the machine, the address people will use, the release. Nothing you type leaves the page.
3. Download the basic install it offers (Windows: **ea-explorer-basic.cmd**; Linux: **ea-explorer-basic.sh**) and run
   it on the server. Ask for the smoke test: on Windows `ea-explorer-basic.cmd /test`, on Linux
   `bash ea-explorer-basic.sh --test`. It shows each stage: the settings, the images, the start, then the smoke test.
4. Wait for **READY: the smoke test passed**. The install downloads the test runner too when you ask for the smoke
   test, so the test runs straight away.
5. In the EA Explorer folder, run `eax logins --admins` (Windows: `.\eax logins --admins`). It shows the first Super
   Admin's sign-in on screen; it is never written to a file. Note it somewhere safe.
6. Open the address, sign in, and finish the first-run setup.
7. Open **System Admin > Health and monitoring > Health**: every part is green. On the machine, `eax status` says the
   same.

### With no internet: a release pack

8. On a machine that has internet and EA Explorer, make the pack: `eax release-pack make latest --out D:\packs`. It
   holds the release's files, every image it runs and a checksum for every file (several GB).
9. Copy the whole folder to the server, then check it there: `eax release-pack check D:\packs\eax-release-<version>`.
10. With nothing of EA Explorer on the server yet, run the pack's own installer: on Windows
    `install.ps1 -To C:\EA-Explorer`, on Linux `bash install.sh --to /srv/ea-explorer server`. Nothing is downloaded.
11. Carry on from step 5.

## Check your work

- The installation opens at its address and you are signed in as the Super Admin.
- **Health** is green and `eax status` shows every container running.
- `eax test smoke` passes (about ten minutes).

## If something goes wrong

- **"READY, but the smoke test failed".** Run `eax test smoke` again and read its report in work/tests/; the parts
  it names are on **Health** too.
- **A part stays red.** Open it for why; **System Admin > Logs** has more.
- **The script stops.** Read its last lines; run it again once put right. It carries on from what is already there.
- **A release pack fails its check.** A file changed or was not copied whole: copy the folder again.

## What next

S-02 sizes it; S-04 backs it up. To read more: [[finish-the-first-run-setup]], [[see-the-health-of-every-part]],
[[make-a-release-pack]], [[install-from-a-release-pack]], [[run-the-self-test]].
