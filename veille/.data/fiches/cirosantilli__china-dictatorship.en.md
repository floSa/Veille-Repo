# cirosantilli/china-dictatorship

> Activist repository of documents, images and mirrors criticizing the Chinese government, meant to get around censorship.

## The problem
According to the author, content critical of the Chinese authorities is censored and hard to relay durably.

## What it actually does
A long AsciiDoc document (images hosted in a separate repository) gathers political and cultural topics, acts as a "censorship bomb" and replicates itself across many mirrors: sites, npm and PyPI packages, CDNs. It also documents which mirrors have been blocked. No diagram is provided, and the code architecture is not described.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart TD
  A["README.adoc"] --> B["Rendu HTML cirosantilli.com"]
  A --> C["china-dictatorship-media images"]
  A --> D["Miroirs GitLab Netlify Render"]
  A --> E["Paquet npm"]
  A --> F["Script push-mirrors"]
```

## Trying it
```bash
git clone https://github.com/cirosantilli/china-dictatorship
cd china-dictatorship
git checkout gh-pages
xdg-open README.html
```

## Cost and gotchas
Free. The README warns that users in mainland China may get into trouble for starring the repository. The README provided is truncated; the rest was not read.

## What it is not
Not software nor a usable dataset: it is polemical, activist editorial content. The PyPI package was removed in 2023.

## Alternatives
No alternative named in the README.

## For you
Ignore: political content off-topic for a data / AI / MLOps watch, with no reusable tool.
