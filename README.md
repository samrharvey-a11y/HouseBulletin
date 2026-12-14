# House Points Bulletin

A single-file browser tool that turns the weekly house points spreadsheet into a full bulletin pack: house and form rankings, top students, a recognition board that rotates so more students get named, and a slide for every house, form, CC and the sixth form, exported as PowerPoint or PDF.

**Live demo:** https://samrharvey-a11y.github.io/HouseBulletin/

## How it works

1. **Refresh data** – bring in the week's spreadsheet. Each import is stored with its date, and weekly figures are the difference between one import and the one before it.
2. **Recognition board** – the top two in each form for the week, skipping anyone already recognised in the current rotation (resets each half term, each term or never). Staff can swap names before recording.
3. **Bulletins** – preview and export the full pack, a single house, or one slide. Each bulletin shows the house position, top 10, top e-postcards and learning stars, and "up and coming" students whose week beat their own usual rate.

The **Manager** area holds term dates, the rotation setting, preferred names, grouping rules, backup and restore, and the history: house and form positions each week, everyone recognised (with PP and SEND breakdowns), and students never named on a bulletin.

Everything is stored in the browser. Linking the House points folder (Chrome or Edge) also saves a shared history file there, so several staff can run it from different computers.

## Demo data

The first time the page opens it loads a fictional school of 1,551 students:

- Years 7–11 in 50 forms (two per house per year), two small combined (CC) forms, and a sixth form
- weekly imports for Autumn 1 and Autumn 2 2026, up to Friday 11 December
- each week's recognition board already recorded, so the rotation and history pages are populated

Points habits vary by student, year group and form tutor, house fortunes drift from week to week, and each student has the occasional brilliant week, so the rankings and the "up and coming" list change realistically.

**Try a weekly refresh:** download [`sample-data/House points 2026-12-18.xlsx`](sample-data/), set the data date to 18 December 2026 in step 1, and choose the file.

To clear the demo, use **Manager → Set up → Start a new year**. All names and figures are randomly generated.

## Spreadsheet format

The tool reads either the automatic feed (columns include AdmissionNumber, Year Group, Reg Group, PP, SEND, House, Learning Star, Participation Merit, E-Postcard, Full Name, House Points, Days Off, Sessions Possible) or a manual download from Synergy, where full names, house points and days off are worked out from the raw columns.

## Tech

Plain HTML, CSS and JavaScript in one file. SheetJS, PptxGenJS, jsPDF and JSZip are bundled inside the page, so it works offline.
