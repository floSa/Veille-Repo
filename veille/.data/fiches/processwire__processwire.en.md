# processwire/processwire

> PHP **CMS and framework** with custom fields, for website developers and designers.

## The problem
Many CMSs impose their content structure and markup.
Their upgrades are sometimes risky.

## What it actually does
You define fields and templates, then manipulate content through a PHP API.
An admin interface is there for clients.
Upgrading mainly consists of replacing the `wire/` folder.

## How it is wired
```mermaid
flowchart TD
  I["index.php"] --> C["wire/core"]
  C --> M["wire/modules"]
  M --> A["wire/templates-admin"]
  I --> S["site-blank/config.php"]
  S --> T["site-blank/templates"]
  INS["install.php"] --> SI["site-blank/install"]
```

## Trying it
No command: extract the files into a folder served over HTTP then open the URL to launch the installer.

## Cost and gotchas
Free core, some Pro modules are paid. You need PHP, a database and a web server. Do not leave debug mode on in production.

## What it is not
Not a no-code site builder. It is not a Python tool.

## Alternatives
None cited in the README.

## For you
Skip it for a data or AI profile, unless you have to maintain a PHP site.
