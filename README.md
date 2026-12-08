# Polymath Value Capital — website

A Jekyll site, built and hosted for free by GitHub Pages.

## Publishing a research note

1. Copy `_templates/research-note.md` into `_research/`, renamed to the company, e.g. `_research/acme-corp.md`.
2. Fill in the front matter (title, company, ticker, status, date, summary) and write the note in Markdown.
3. Commit and push. The note appears on the homepage and at `/research/acme-corp/` within a minute or two, and the homepage counters update automatically.

`status` must be one of: `Researching`, `Watchlist`, `Owned`, `Passed`.

Keep the original `date` when you revise a note and add `updated:` instead, so the record stays honest.

## Editing other content

| What | File |
|---|---|
| Homepage (firm, founder, approach, principles, contact) | `index.html` |
| Research index page | `research/index.html` |
| Disclosures | `disclosures.md` |
| Site name, email, founding year | `_config.yml` |
| Colors and typography | `assets/css/style.css` (variables at the top) |
| Navigation and footer | `_includes/header.html`, `_includes/footer.html` |

## Previewing locally (optional)

Requires Ruby 3+ (`brew install ruby`), then:

```
bundle install
bundle exec jekyll serve
```

Open http://localhost:4000.
