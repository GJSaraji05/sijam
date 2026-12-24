# Sijam CBAHI Checklists

Bilingual (EN/AR) compliance checklists and logs: 27 forms, monthly sheets, open issues and completion reports. v1.2.0 (UAT).

Live version: https://claude.ai/artifact/Mad4pj8Mr755cVeaVA6ZQ4

Source: `index.html` (single-file app). Forms, limits and sources are in the `FORMS` array near the top of the script. Never rename a form or item id, because saved records use them. `STD` holds the closest CBAHI ambulatory manual (2019) and MOH audit guideline (2024) numbers for each form; the matching is an interpretation, not a CBAHI ruling.

Room readiness, humidity and temperature, and water line sheets print in the layout of the Sijam paper forms (`paper()` in the script). Claude blocks printing from a page, so there the button saves a PDF; opened as a file, it prints.

Records, open issues and Setup (staff, places, limits) are stored in the artifact's database, not in this file. A republish keeps them. The artifact declares `db` (settings writable by editors only), `user`, `downloads` and `ui`. Opened as a plain file, the app saves on that device only.

## Changes

- v1.2.0 (24 Dec 2026): emergency cart checked every shift; limits for each sterilization area; medical waste room temperature log; instrument receiving and dispatch log; weekly dental laboratory safety check; handpieces removed before the morning flush; weekly fridge backup power check; standard numbers on each form.
- v1.1.0 (21 Dec 2026): print and save in the paper form layout.
