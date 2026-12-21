# Sijam CBAHI Checklists

Bilingual (EN/AR) compliance checklists and logs: 25 forms, monthly sheets, open issues and completion reports. v1.1.0 (UAT).

Live version: https://claude.ai/artifact/Mad4pj8Mr755cVeaVA6ZQ4

Source: `index.html` (single-file app). Forms, limits and sources are in the `FORMS` array near the top of the script. Never rename a form or item id, because saved records use them.

Room readiness, humidity and temperature, and water line sheets print in the layout of the Sijam paper forms (`paper()` in the script). Claude blocks printing from a page, so there the button saves a PDF; opened as a file, it prints.

Records, open issues and Setup (staff, places, limits) are stored in the artifact's database, not in this file. A republish keeps them. The artifact declares `db` (settings writable by editors only), `user`, `downloads` and `ui`. Opened as a plain file, the app saves on that device only.
