# adobe/adobe.github.com

> Adobe's open source **home page**, for browsing and filtering its GitHub repositories.

## The problem
A large organisation's repositories are scattered. GitHub's raw list is hard to filter by language, popularity or activity.

## What it actually does
An AngularJS site displays Adobe repositories with search, sorting and charts (dc.js, D3).
The data comes from `data/*.json` files, aggregated by a Node server that queries the GitHub API.
Layout relies on Foundation and compiled Sass stylesheets. Hosting is GitHub Pages.

## How it is wired
```mermaid
flowchart TD
  S["data/server.json"] --> JS["js/script.js"]
  F["data/featured.json"] --> JS
  O["data/org.json"] --> JS
  JS --> I["index.html"]
  I --> P["views/project.html"]
  I --> ST["views/stats.html"]
  SC["stylesheets/sass/app.scss"] --> I
```

## Trying it
```bash
npm i -g local-web-server
ws
```
The site then responds on `http://localhost:8000/`.

## Cost and gotchas
Free, Node is enough. Last push in August 2024 and a dated AngularJS stack.

## What it is not
Neither a generic monitoring tool nor a turnkey reusable product: it is centred on Adobe's repositories. The MIT licence allows you to reuse it, but you will need to adapt the data.

## Alternatives
No alternative repository named in the README.

## For you
Skip for a data / AI profile: it is one organisation's showcase on an old stack, with nothing to add to your pipelines.
