# Faculty load dashboard

A month-calendar dashboard of planned teaching hours for the faculty listed in the
sheet's **Active Faculty** tab (columns *Faculty* and *Status*; rows marked Active, or
with no status, are included). Add or remove a name there and the dashboard follows.
If that tab is missing, every faculty in the sheet is shown.

It reads every visible batch planner tab of the **Civil - All (AE/JE)** Google Sheet
(hidden tabs are left out; it also skips Rough, Sheet21–66, Subject Distribution, Most Expected Questions and
Recorded Content Uploading), finds each Subject / Faculty Name / Start Date /
End Date table, and spreads each subject over its dates (Sundays excluded).

## What it shows

- **Calendar**: every working day lists the faculty teaching that day with their hours,
  colour-coded against the daily ideal (default 4 h):
  green = ideal, orange = overutilized, blue = underutilized, red = clash.
- **Load table**: hours per week, month total against the monthly ideal
  (default 80 h), status, over/ideal/under day counts and clashes.
- **Clashes**: one faculty booked in two classes at overlapping times.
- **Not on the calendar**: live subjects with no dates yet.

## Rules applied

- Recorded subjects ("Recorded" dates, or "(Rec)" in the name) are excluded.
- Subjects whose end date has passed are excluded.
- Batches sharing one class (same faculty, subject, start, end and time) count once.
- Time slot comes from the row's Time column or the slot written above the table;
  if none is found, 2 hours is assumed and marked with *.
- Name variants are merged (e.g. Simran Madam / Simran Ma'am → Simran Kapoor;
  Deependra Sir → Deependra Shukla). Other names are merged when one fits inside the other.

## Running it

`index.html` is one self-contained page that reads the sheet in one of two ways:

- **Inside Claude** (as a Claude artifact): through the viewer's Google Sheets connector.
- **Anywhere else** (GitHub Pages, a local file): through the Google Sheets API with an API key.
  The page asks for the key and keeps it in that browser only. You can instead put a key
  in the `API_KEY` constant near the top of the main script, but then it is public in this repo,
  so restrict it (see below).

The planner sheet must be shared as *Anyone with the link can view*.

### Getting an API key

1. Open https://console.cloud.google.com/, create or pick a project.
2. *APIs & Services → Library*: enable **Google Sheets API**.
3. *APIs & Services → Credentials → Create credentials → API key*.
4. Edit the key: under *API restrictions* allow only **Google Sheets API**; under
   *Application restrictions* choose *Websites* and add
   `https://abhaykumar1-collab.github.io/*`.

### Publishing on GitHub Pages

Repo *Settings → Pages*: Source **Deploy from a branch**, branch **main**, folder **/ (root)**.
The site appears at https://abhaykumar1-collab.github.io/faculty-load-dashboard/
(free Pages needs a public repo).
