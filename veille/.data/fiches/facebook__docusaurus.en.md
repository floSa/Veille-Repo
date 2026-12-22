# facebook/docusaurus

> **Documentation and blog site generator** for projects, from Markdown.

## The problem
Publishing and maintaining versioned, translated documentation requires a site you don't want to code.

## What it actually does
It turns Markdown and MDX into static React pages, with documentation, blog and home pages.
Plugins and themes extend the site; translation goes through Crowdin.

## How it is wired
```mermaid
flowchart TD
  cli["cli.ts"] --> config["config.ts"]
  config --> plugins["plugins/init.ts"]
  plugins --> mdx["mdx-loader"]
  mdx --> bundler["docusaurus-bundler"]
  bundler --> ssg["ssgRenderer.ts"]
  theme["theme-classic"] --> bundler
  ssg --> out["HTML statique"]
```

## Trying it
```bash
npm init docusaurus@latest
```

## Cost and gotchas
Free under MIT. Requires Node and a minimum of React to customise.

## What it is not
Not a CMS with online editing, nor a Python API reference generator from code.

## Alternatives
No alternative repository named in the README.

## For you
A good option for documenting an ML platform meant for several teams, if the Node chain does not bother you.
