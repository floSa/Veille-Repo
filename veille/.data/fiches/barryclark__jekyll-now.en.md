# barryclark/jekyll-now

> **Jekyll blog template to fork, hosted on GitHub Pages without installing anything.**

## The problem
Setting up a Jekyll blog requires installing Ruby and gems and configuring everything before writing a first post.

## What it actually does
You fork, rename to `utilisateur.github.io`, edit `_config.yml` and write in Markdown. GitHub Pages rebuilds the site. Responsive theme, Disqus comments, Google Analytics and social icons included.

## How it is wired
```mermaid
flowchart TD
  cfg["_config.yml"] --> def["_layouts/default.html"]
  post["_posts/*.md"] --> pl["_layouts/post.html"]
  pl --> def
  about["about.md"] --> page["_layouts/page.html"]
  page --> def
  def --> style["style.scss"]
```

## Trying it
```bash
gem install github-pages
git clone https://github.com/yourusername/yourusername.github.io.git
jekyll serve
```

## Cost and gotchas
GitHub account required, free hosting. Ruby needed only for local work. The README cites Jekyll 2.0 and testimonials from 2016; last push in August 2024.

## What it is not
Not a site generator: it is a template. Not designed for structured technical documentation.

## Alternatives
- Hyde: another forkable theme cited.
- Lanyon: another forkable theme cited.
- Minimal Mistakes: richer theme cited.

## For you
Skip: the template is ageing, only take it for a disposable blog with no tooling.
