# CaiJimmy/hugo-theme-stack

> **Card-style Hugo theme** for bloggers, with a starter template repository.

## The problem
Setting up a readable static blog requires building templates, sidebar, comments and translations. Hugo alone provides none of them.

## What it actually does
Provides templates for the home page and the article, a sidebar and a comments block. Settings go through `params.toml`, translated strings through `i18n`. A `demo` folder serves as sample content. Documentation in English and Chinese.

## How it is wired
```mermaid
flowchart TD
  PA["config/_default/params.toml"] --> BA["layouts/baseof.html"]
  I18["i18n/fr.toml"] --> BA
  BA --> HO["layouts/home.html"]
  BA --> SI["layouts/single.html"]
  BA --> SB["partials/sidebar/left.html"]
  SI --> AR["partials/article/article.html"]
  AR --> CM["partials/comments/include.html"]
```

## Trying it
No command documented in the README. It points to the `CaiJimmy/hugo-theme-stack-starter` template.

## Cost and gotchas
Free. Hugo must be installed (not detailed here). GPL-3.0 license, and the author asks you to keep the "Theme Stack designed by Jimmy" notice and the link.

## What it is not
It is not a site generator: Hugo does the rendering. The README documents almost nothing, everything is on the external site.

## Alternatives
None named in the README.

## For you
Useful only if you want a technical blog on Hugo; accept the GPL and the required notice first.
