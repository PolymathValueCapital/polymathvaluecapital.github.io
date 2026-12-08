# Polymath Value Capital — website

A Jekyll site, built and hosted free by GitHub Pages.

## Publishing a research note

1. Copy `_templates/research-note.md` into `_research/`, renamed for the company, e.g. `_research/acme-corp.md`.
2. Fill in the front matter (title, company, ticker, status, date, summary) and write the note in Markdown.
3. Optional: put a valuation spreadsheet in `assets/models/` and set `model:` in the front matter to offer it as a download.
4. Commit and push. The note appears on the homepage and at `/research/acme-corp/` within a minute or two.

`status` must be one of `Researching`, `Watchlist`, `Owned` or `Passed`.

When revising a note, keep the original `date` and add `updated:`. Add a dated **Post-mortem** section at the end rather than editing earlier conclusions.

## Updating the model portfolio

Everything lives in `_data/portfolio.yml`. Instructions and an example are at the top of that file.

- **Add a position** on the day its note is published, using that day's closing price and the S&P 500 (SPY) closing level.
- **Refresh prices** by updating `current_price` for each position, `benchmark.current`, and `as_of`.
- **Close a position** by adding `exit_date`, `exit_price` and `benchmark_exit`. Closed positions stay on the page permanently.

Returns and relative performance are calculated automatically.

## Publishing a letter

Copy `_templates/letter.md` into `_letters/`, e.g. `_letters/2027-annual-letter.md`, then fill it in and push.

A letter dated in the future does not appear until that date has passed and the site is rebuilt (by any push).

## Editing other content

| What | File |
|---|---|
| Homepage (firm, principal, approach, principles, record, contact) | `index.html` |
| Research, Portfolio and Letters index pages | `research/`, `portfolio/`, `letters/` |
| Disclosures | `disclosures.md` |
| Site name, email, founding year, analytics code | `_config.yml` |
| Colors and typography | `assets/css/style.css` (variables at the top) |
| Navigation and footer | `_includes/header.html`, `_includes/footer.html` |

## Anonymity

This repository commits as "Polymath Value Capital". Do not add names, photos or personal details anywhere in the site or its commit messages.

## Visitor statistics

GoatCounter, dashboard at https://pmvc.goatcounter.com (code set in `_config.yml`).
