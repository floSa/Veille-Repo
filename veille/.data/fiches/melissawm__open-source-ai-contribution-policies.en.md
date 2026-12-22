# melissawm/open-source-ai-contribution-policies

> **Inventory of open source projects' rules on AI-generated contributions.**

## The problem
Before submitting code written with an AI, you have to find each project's rule. They are scattered across CONTRIBUTING files, wikis and announcements.

## What it actually does
A large table per project: link to the policy, whether AI is allowed, whether disclosure is required, copyright clause, human in the loop, remarks. Ongoing discussions and references are added. The `noss-2026` folder turns it into a presentation.

## How it is wired
The README holds the data; the slides reuse part of it.
```mermaid
flowchart TD
  CS[".codespellrc"] --> README["README.md tableau"]
  README --> BIG["noss-2026/pages/big_list.md"]
  BIG --> SLIDES["noss-2026/slides.md"]
  SLIDES --> PKG["noss-2026/package.json"]
  PKG --> NET["netlify.toml"]
  PKG --> VER["vercel.json"]
```

## Trying it
No documented command: the list is read in the README, additions go through pull requests.

## Cost and gotchas
Free, under CC0. The README warns that the column classification is often inadequate: check the linked policy.

## What it is not
It is not a source of truth or legal advice. Policies change quickly and a row may be out of date.

## Alternatives
- chaoss/wg-ai-alignment: list maintained by a CHAOSS working group.

## For you
Keep an eye on it, since it saves you from submitting an AI-assisted contribution to a project such as dlt or Kubernetes without knowing its conditions.
