# Northline Software Ltd – FY2025 report

An interactive version of the FY2025 reporting pack, prepared by Inspired Financials. Every tab of the workbook is here as a live grid: click any figure to see its formula, what feeds it, where it is used, and the ledger lines behind it.
It holds the client's FY2025 figures, and anyone with the link can see it.

## What's here

- `index.html` – the whole report and app. HTML, CSS, JavaScript and the figures are all inline: no build step and no outside libraries. Only the logo loads from inspiredfinancials.com.
- `.nojekyll` – tells GitHub Pages to serve the files as they are.

## View it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then go to http://localhost:8000.

## Publish on GitHub Pages

Settings → Pages → Deploy from a branch → `main`, folder `/ (root)`.

## Where the numbers come from

Every figure is read from the reporting pack (`Northline_Software_Reporting_pack_FY2025.xlsx`), not typed in. The extract step checks each cell it reads against Excel's own calculation. It also asserts the ties before writing the data:

- net profit equals the movement in retained earnings;
- the profit bridge sums from the 2024 profit to the 2025 profit;
- monthly cash and debtors match the balance sheet;
- ARR and customer counts match the dashboard.

The page re-runs every ledger filter (1,965 of them) in the browser when it opens and shows how many tie on the overview page.

Every bar and point in a chart opens the cell it comes from.
