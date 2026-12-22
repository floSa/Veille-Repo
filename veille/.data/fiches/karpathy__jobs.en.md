# karpathy/jobs

> **Visualiser** of US occupations, with LLM scoring of their exposure to AI.

## The problem
Bureau of Labor Statistics data is rich but hard to explore and cross with your own criteria.

## What it actually does
Retrieves the 342 occupation profiles and converts them to Markdown and CSV.
Has each occupation scored by an LLM according to an editable rubric.
Displays a treemap: area by employment, colour by pay, growth, degree or exposure.

## How it is wired
```mermaid
flowchart TD
  A["scrape.py"] --> E["process.py"]
  E --> G["make_csv.py"]
  E --> I["score.py"]
  I --> J["scores.json"]
  G --> M["build_site_data.py"]
  J --> M
  M --> O["site/index.html"]
```

## Trying it
```bash
uv sync
uv run playwright install chromium
uv run python score.py
uv run python build_site_data.py
cd site && python -m http.server 8000
```

## Cost and gotchas
OpenRouter key at your expense. Scraping requires a visible browser, as the BLS blocks bots.
No licence: do not reuse the code without permission.

## What it is not
Neither an economic study nor a forecast of jobs disappearing, says the author.
The scores are LLM estimates, without validation.

## Alternatives
None named in the README.

## For you
Watch it: a short, clear model of an LLM scoring pipeline, good to read for inspiration.
