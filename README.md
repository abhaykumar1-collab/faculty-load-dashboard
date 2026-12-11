# Faculty load dashboard

A month-calendar dashboard of planned teaching hours for five faculty:
Yashwant Sir, Simran Kapoor, Tanuja Singh, Rajat Singh and Deependra Shukla.

It reads every batch planner tab of the **Civil - All (AE/JE)** Google Sheet
(skipping Rough, Sheet21–66, Subject Distribution, Most Expected Questions and
Recorded Content Uploading), finds each Subject / Faculty Name / Start Date /
End Date table, and spreads each subject over its dates (Sundays excluded).

## What it shows

- **Calendar**: every working day lists the five faculty with their hours,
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
- Name variants are merged (e.g. Simran Madam / Simran Ma'am → Simran Kapoor).

## Running it

`index.html` is a single self-contained page. It currently reads the sheet
through Claude's Google Sheets connector (`claude.use("mcp")`), so it loads
data only when opened as a Claude artifact. Opened directly from GitHub or
GitHub Pages it shows the layout with no data. To run it standalone, the
`sync()` function needs another data source, such as the Google Sheets API
with an API key.
