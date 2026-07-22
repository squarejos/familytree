# Family tree

**Draw a family tree from a spreadsheet. Free, open source, and it never sends your data anywhere.**

You fill in an `.xlsx` file. The page reads it *inside your browser* and draws the tree.
Save it as PDF when you like what you see.

**Live:** https://squarejos.github.io/familytree/

The interface is in **English**. (The viewer still recognises Slovenian column
headers, roles and sheet names, so a Slovenian-structured workbook is drawn correctly
too — see *How it works*.)

---

## Your data never leaves your computer

This is not a marketing line. It is how the thing is built:

- **No upload.** The `.xlsx` is parsed in the browser. There is no server to send it to —
  the site is a single static HTML file.
- **No account.** Nothing to sign up for.
- **No cookies.** Not one.
- **No tracking, no analytics, no third-party requests.** No fonts, no CDNs, no scripts
  from anywhere else. The page loads exactly two things: itself, and the file you pick.
- **No database.** Nothing is stored, because there is nowhere to store it.

The only thing kept between visits is your **print preferences** (name size, sheet
layout), in `localStorage` under a single key (`drevo-print`). Clear your browser data
and it is gone. Nothing about your family is ever written anywhere.

**Prefer to be certain?** Click *This page (.html)* at the bottom, and run it offline.
It is one self-contained file with no external libraries — it reads `.xlsx` (a ZIP archive)
using nothing but the browser's built-in `DecompressionStream`. You can read the whole
source in one sitting.

---

## Getting started

1. On the landing page, click **Open the sample file** to see a real tree at once
   (54 people, 6 generations), or **Download** to keep a copy of that spreadsheet.
2. For your own tree, grab the **blank template** at the bottom of the page.
   You can also drag your `.xlsx` straight onto the drop area in the middle of the page.
3. Fill in the **Data** sheet (the workbook has an *Instructions* sheet too):

   | Column | What goes in it |
   |---|---|
   | `Name`, `Surname` | Every combination must be unique |
   | `Role` | `child of` or `partner of` — leave empty for the oldest ancestor (the root) |
   | `Related to` | Pick from the drop-down list |
   | `Birth date`, `Death date` | Any of `1950`, `3.1950`, `1.1.1950`. Leave empty if unknown |
   | `Place`, `Notes` | Notes show up when you hover over a person |
   | `Generation (auto generated)` | Computed for you — **do not type in it** |

4. Click **Open Excel file** and pick your file.
5. **Print / PDF** saves the tree. The PDF is named after your spreadsheet.

Children are laid out **by age**, oldest on the left. People without a birth date go last.
In Chrome and Edge the drawing refreshes by itself when you save the file in Excel.

---

## Themes — help wanted

Right now there is **one** way the tree gets drawn: coloured generation bands, partners
in a row under the person, each partner's children hanging from them. It is fine. It is
not the only way a family tree could look.

The project is deliberately split down the middle: **the data model and the drawing are
separate.** The spreadsheet is the single source of truth, and drawing is just a function
of it. That means a new visual style does not need a new file format, a new parser, or a
new anything — only a new renderer over the same model.

**What I would love to see:** many themes, so that whoever uses this can pick the tree that
looks right to them — the way you would pick a template for a website. Radial trees.
Timeline layouts. Something print-first. Something minimal. Something beautiful.

If you have an idea, open an issue. If you have built one, open a pull request.
Ideas, bug reports, corrections — all welcome.

---

## How it works

| Path | What it is |
|---|---|
| `docs/index.html` | the whole thing: viewer, `.xlsx` reader, no dependencies |
| `docs/Family-tree_Data.xlsx` | blank template, English structure |
| `docs/Family-tree_Example-data.xlsx` | filled-in example, English (54 people, 6 generations) |

The shipped workbooks are English. The viewer still recognises a **Slovenian-structured**
workbook, though: sheet names (`Data`/`Names`/`Instructions` **or**
`Podatki`/`Imena`/`Navodila`), English **or** Slovenian column headers, and the roles
`child of`/`partner of` **or** `otrok od`/`partner od`. The file name becomes the tree
title and the PDF name.

The site is served by GitHub Pages from `docs/`. Anything outside `docs/` is in the
repository but returns 404 on the site.

### Notes for contributors

- **Generations are recomputed by the viewer** from `Role` and `Related to`.
  The `Generation` column in the spreadsheet is ignored when drawing — it exists so the
  spreadsheet can colour its own rows.
- **Columns are found by header name**, not by position, so the `Generation` column can
  sit anywhere. English and Slovenian headers are both recognised, as are the roles
  `child of` / `partner of`.
- A child entered under a *partner* (say, under their mother, who is a `partner of` row)
  **hangs from that partner** — its line comes from them, not from the bloodline person.
  With several partners this makes it clear whose children are whose. `Vid Novak` in the
  sample is entered under his mother and hangs from her.
- One person can have **several partners**; they are drawn side by side in a row under
  the person, and each partner's children hang from that partner.
- The data sheet is found by the name `Data` **or** `Podatki`.
- The workbooks are built by **editing the XML directly**, not with openpyxl. Opening and
  saving one in LibreOffice Calc can rewrite it (conditional formatting, the text format on
  the date columns, the drop-down list). Use MS Excel to edit.
- The `Generation (auto)` formula locates its own row with `INDEX(...,ROW())` so that
  sorting and filtering cannot scramble it. Verified in MS Excel on Windows.

## Licence

Not chosen yet — see issue tracker. Until then: free to use, and please ask before
redistributing modified copies.
