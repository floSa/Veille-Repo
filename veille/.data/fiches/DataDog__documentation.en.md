# DataDog/documentation

> **Source of the Datadog** documentation site, for users of the platform and contributors.

## The problem
Fixing or following product documentation is hard without access to its sources.

## What it actually does
Holds the Markdown pages published with Hugo on docs.datadoghq.com.
Accepts fixes by pull request, reviewed by humans.
Merging into `master` triggers a deployment of about 35 minutes. An Astro part is more recent.

## How it is wired
```mermaid
flowchart TD
  C["hugo/content"] --> L["hugo/layouts"]
  D["hugo/data"] --> L
  S["shared/i18n"] --> L
  S --> A["astro/src"]
  H[".husky"] --> C
  CI[".gitlab-ci.yml"] --> E["hugo/e2e"]
```

## Trying it
No command in the README, which points to a separate build guide.

## Cost and gotchas
Reading is free, but Datadog is a paid service. Employees must name their branches with a `/`, otherwise CI fails.

## What it is not
Not the code of the Datadog agent or product. AI-generated PR descriptions are frowned upon.

## Alternatives
None named in the README.

## For you
Skip: you read the published site; only clone it if you use Datadog and want to fix a page.
