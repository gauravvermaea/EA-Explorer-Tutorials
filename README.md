# EA Explorer tutorials

Learn [EA Explorer](https://github.com/gauravvermaea/EA-Explorer), the free, open-source enterprise architecture
platform, by doing it. Each tutorial is a lesson to read and follow in EA Explorer on the **Protea Insurance** sample
data, with starting files to load from Excel and answers to check your work against. Each path has a printed workbook.

**Read the tutorials on the EA Explorer website:**
[gauravvermaea.github.io/EA-Explorer/tutorials](https://gauravvermaea.github.io/EA-Explorer/tutorials/index.html).
They are also inside EA Explorer, under Help > Documentation > Tutorials.

New to EA Explorer? Watch the 30-minute demo first: [youtu.be/N18JiQhTgUY](https://youtu.be/N18JiQhTgUY).

This repository holds the tutorials themselves, kept apart from the EA Explorer code so that cloning EA Explorer
does not bring them.

## The paths

| Path | For | Tutorials |
|---|---|---|
| F Foundation | Everyone new to EA Explorer | 7 |
| N ArchiMate in EA Explorer | Architects and analysts | 6 |
| A Architect | Practising architects | 8 |
| P Project lead and the TOGAF ADM | Architecture office and project leads | 13 |
| R Portfolio and rationalisation | Portfolio managers and architects | 7 |
| T Technology | Technology and infrastructure architects | 3 |
| B Business and strategy | Business and strategy architects | 6 |
| D Data | Data architects and data owners | 3 |
| K Risk and compliance | Risk, security and compliance architects | 3 |
| M Model administrator | Model administrators | 8 |
| I Industry packs | Architects and model administrators who start from an industry pack | 4 |
| S System administrator | System administrators | 10 |
| X Developer | Developers and platform developers | 6 |
| E Executive | Executives and sponsors | 2 |
| C Capstones | Anyone who has finished a path | 4 |

90 tutorials in all, written in phases: `catalogue.json` lists every one, and a tutorial is ready when its lesson is in
`lessons/`.

## What is here

| Folder | What it holds |
|---|---|
| `catalogue.json` | The paths and their tutorials, in order: each tutorial's id, title, starting files and what it produces |
| `lessons/` | One lesson per tutorial (Markdown); the EA Explorer website shows them |
| `files/<id>/` | A tutorial's starting files (to load from Excel) and its answers |
| `workbooks/` | Each path's printed workbook (PDF) |

## Which version

Each tag matches the EA Explorer release of the same number: the files at `v17.1.0` go with EA Explorer 17.1.0, and
the website's download links point at the tag for the release it describes. Use the tag that matches your
installation (System Admin > Updates shows it, and every website page's footer).

## The sample data

Protea Insurance and everything in these files are invented for teaching: any likeness to a real company or person is
by chance. No TOGAF template or text from The Open Group is copied here; the lessons link to EA Explorer's own pages.

## Licence

[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE): share and adapt the tutorials, for any purpose,
including commercially, as long as you credit "EA Explorer tutorials" with a link to this repository. EA Explorer's
code has its own licence (AGPL-3.0).

## Links

- EA Explorer's code: https://github.com/gauravvermaea/EA-Explorer
- The website: https://gauravvermaea.github.io/EA-Explorer/
- Install it, the deploy page: https://gauravvermaea.github.io/EA-Explorer-Deploy/
- Videos: https://www.youtube.com/@ea-explorer-os
