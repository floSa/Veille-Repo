# wso2/docs-apim

> **Documentation sources** for WSO2 API Manager, for API administrators and developers.

## The problem
An API management platform has a wide surface to document.
Contributors need to see the rendering before proposing a change.

## What it actually does
The Markdown under `en/docs` is rendered by MkDocs, with hooks in `en/hooks.py`.
Areas covered: API design, developer portal, gateway, AI gateway, security, administration.
A local server serves the site on port 8000, with partial reload using `--dirtyreload`.

## How it is wired
```mermaid
flowchart TD
C["Contributeur"] --> D["en/docs"]
M["MkDocs"] --> D
M --> H["en/hooks.py"]
H --> CF["configuration du site"]
M --> S["Site publié"]
U["Utilisateur API Manager"] --> S
```

## Trying it
```bash
git clone https://github.com/[git-username]/docs-apim.git
cd docs-apim/en/
pip3 install -r requirements.txt
python3 -m mkdocs serve
```

## Cost and gotchas
Python 3 needed for the PDF plugin.
Restore `strict: true` in `mkdocs.yml` before any pull request.

## What it is not
Not the API Manager product.
The instructions mentioning Python 2 are dated.

## Alternatives
None named in the README.

## For you
Skip unless your company runs WSO2, the only reason to read the AI gateway section.
