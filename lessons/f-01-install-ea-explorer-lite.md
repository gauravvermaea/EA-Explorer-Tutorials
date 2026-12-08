---
id: F-01
title: Install EA Explorer Lite
summary: Put EA Explorer Lite on your Windows computer from the deploy page, open it, and know how to start, stop and back it up.
---

## What you will do

Install EA Explorer Lite, the one-person edition, on your own Windows computer, and open it in your browser. Every
other tutorial runs on it. If your organisation already runs a full EA Explorer for you, do F-02 instead.

## Before you start

- A Windows computer with 8 GB of memory or more, and permission to install programs on it.
- About 30 minutes; most of it is waiting while EA Explorer is downloaded the first time.
- No starting files: this tutorial makes the installation the rest use.

## Steps

1. In your browser, open the deploy page: **gauravvermaea.github.io/EA-Explorer-Deploy**.
2. Find the **EA Explorer Lite** section. Under **Which release**, leave the newest release chosen (the one marked
   as the newest).
3. Press **Download for Windows**. Your browser saves a file called **ea-explorer-lite.cmd**.
4. Open your Downloads folder and double-click **ea-explorer-lite.cmd**.
5. If Windows says it protected your PC, choose **More info**, then **Run anyway**. The file is a plain text script:
   you can open it in Notepad first to read what it does.
6. A window opens and shows each step as it happens. It finds Docker Desktop, or installs it from Docker's own
   installer if it is missing, makes Lite's settings, downloads EA Explorer and starts it. Leave the window open until
   it says it has finished.
7. When it has finished, your browser opens **https://localhost/**. There is no sign-in: Lite is for you alone, on
   this computer.
8. Find the EA Explorer icon in the system tray, at the bottom right of the screen (open the small arrow if it is
   hidden). Right-click it and read the menu: open EA Explorer, start it, stop it, and back it up.
9. On the tray menu, choose **Backup folder...** and pick a folder. A OneDrive, Google Drive or Dropbox folder takes the
   backups off this computer. Then turn on **Daily backup**.

## Check your work

- **https://localhost/** opens EA Explorer's home screen, with no sign-in.
- The tray icon's menu shows your backup folder.
- **System Admin > Updates** shows the release you installed (press **/** and type **updates**). Note it: the
  tutorials' files on GitHub are kept for each release.

## If something goes wrong

- **The browser warns about the certificate.** Lite makes its own certificate. Continue to the page, or open
  PowerShell in Lite's folder and run `.\eax trust` so the browser stops warning.
- **Docker Desktop asks to restart Windows.** Restart, then double-click **ea-explorer-lite.cmd** again.
- **The window stops with a message.** Read the last lines: they say what to do. Run the file again once it is put
  right.

## What next

F-02 shows you around the screens. To read more: [EA Explorer Lite](../install/lite.html).
