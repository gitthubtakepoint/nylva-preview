# Availability file (for the sales team)

`availability.json` drives every price and status on the website: the 3D picker,
the home cards, the calculators and the brochure PDFs.

For each home:

- `status`: `available`, `reserved` or `sold`
- `price`: list price in euros, VAT excluded (whole number, no dots or symbols)

Also update `updated` (YYYY-MM-DD). Do not change `home` numbers.
If the file is missing or broken, the site falls back to the price list of 4 Nov 2026.
