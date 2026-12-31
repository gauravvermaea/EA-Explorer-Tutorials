# EA Explorer Tutorials: for Claude

This repository holds the tutorials only (CC BY 4.0). Everything about how the work is done, and where it stands, is in
the code repository, cloned beside this one as `EA-Enterpise` (GitHub gauravvermaea/EA-Explorer): read its
`CLAUDE.md`, `claude/continuity.md` and `docs/handover.md` first.

## What is here

- `catalogue.json`: the 15 paths and their 90 tutorials, in order. A lesson is ready when `lessons/<slug>.md` exists.
- `lessons/<slug>.md`: one lesson each (front matter id, title, summary; then What you will do, Before you start, Steps,
  Check your work, If something goes wrong, What next). `lessons/README.md` says how a lesson is written;
  `lessons/_finding-your-way.md` starts every lesson.
- `files/<id>/`: the starting and answer files. They are made by `tools/tutorial_files.py` in the code repository from
  the sample estate, never by hand.
- `workbooks/`: each path's printed workbook (PDF), made by `eax site pdfs` (or `eax site pdfs --tutorials`) in the code
  repository.

## Rules

- Lessons are steps to read, not pictures. Every bold menu path (**System Admin > Tools > Updates**) must be named in
  the screens' own code: `tools/tutorials.py screen_problems` checks it (test_d1148).
- The website's Tutorials section is made from this repository by `tools/tutorials.py` and `eax site build`.
- Each release tags this repository `v<version>` before the website is built, so the downloads point at that release's
  files (the release script, `work/release-<version>.ps1` in the code repository).
- The owner (Gaurav Verma) runs git; Claude writes the files. Lessons use CRLF line ends.

## State (31 Dec 2026)

- 90 lessons: S-09 (day-to-day operations from the command line) and S-10 (day-to-day operations with Jenkins)
  added (D1377). Every `eax <command>` a lesson names, with its options, must be a real command, and every Jenkins
  pipeline and field S-10 names one Jenkins has: tests/test_d1377_tutorials_name_real_commands.py in the code
  repository checks it. Manual test area 20 does S-09 and S-10 by hand; areas 16 to 19 follow S-01, S-04 and S-05.

## State (27 Dec 2026)

- 84 lessons: M-07 (enter data in the grid: paste from Excel, a refused value put right, filter, undo, commit) and M-08
  (your own type on a drawing: a mapping, then the type's entities and lines in draw.io) added, with M-07's starting file;
  the self-test's tutorials suite does both (eax/testing/tutorials_lessons.py, D1303).

## State (23 Dec 2026)

- 82 lessons: P-13 (an architecture trade-off, D1263) and S-08 (the TOGAF and ArchiMate books and reference material in the
  Reference library, D1269) added; C-04 tells the EA capability project's twelve key questions (D1262, D1268) (D1270).

## State (15 Dec 2026)

- All 80 lessons written. S-01 (install), S-04 (backup, restore, DR pack and drill) and S-05 (upgrade, the DR pack as the
  way back) were written again for Release 19.5 (D1200).
- Next: Release 19.5.0 tags this repository v19.5.0 (work/release-19.5.0.ps1, step 2).
