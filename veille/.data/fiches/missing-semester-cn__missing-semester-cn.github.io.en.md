# missing-semester-cn/missing-semester-cn.github.io

> **The Chinese translation of the course** The Missing Semester, on developer tools, for students.

## The problem
Computer science curricula teach little about the shell, Git, debugging or editors.
The English language barrier slows down Chinese-speaking readers.

## What it actually does
Publishes a static Jekyll site with the lessons of the 2019, 2020 and 2026 editions.
The Markdown content is separated from the presentation (`_layouts`, `_includes`).
The 2026 edition is in progress: `shipping-code.md` and `version-control.md` remain to be translated.
Demonstration videos and exercise files are in `static/`.

## How it is wired
```mermaid
flowchart TD
  gem["Gemfile"] --> conf["_config.yml"]
  conf --> y2026["_2026/index.md"]
  conf --> y2020["_2020/index.html"]
  y2026 --> lay["_layouts/default.html"]
  y2020 --> lay
  lay --> inc["_includes/head.html"]
  inc --> css["static/css/main.css"]
```

## Trying it
```bash
bundle install
bundle exec jekyll serve -w
```

## Cost and gotchas
Free to read on the site; building locally requires Ruby and Bundler.
Content under CC BY-NC-SA 4.0: no commercial use, share alike.

## What it is not
It is not the original course, which is in English on a separate site.
It is not an application: only static pages.

## Alternatives
No alternative repository named in the README.

## For you
Watch only if you train Chinese speakers; otherwise the English version of the course is preferable for brushing up on shell and Git.
