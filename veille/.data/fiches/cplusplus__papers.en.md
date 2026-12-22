# cplusplus/papers

> **Tracking of the C++ committee's (WG21) proposals via GitHub issues, for its members.**

## The problem
A standards committee handles many proposals in parallel. Without tracking, nobody knows where each one stands.

## What it actually does
Every proposal under review has an open issue, whose labels indicate its status. Perl and shell scripts parse the paper lists, create the issues and wiki pages through the GitHub API, and generate HTML pages. Substantive discussion does not happen here.

## How it is wired
```mermaid
flowchart TD
  NUM["scripts/get-paper-numbers.pl"] --> PP["scripts/parse-papers.pl"]
  GET["scripts/github-get.sh"] --> PP
  PP --> ISS["scripts/create-issues.pl"]
  ISS --> POST["scripts/github-post.sh"]
  WIKI["scripts/create-wiki-pages.pl"] --> POST
  NB["scripts/parse-nbcomments.pl"] --> HTML["scripts/create-ewg-html.pl"]
```

## Trying it
No command documented in the README. Just browse the issues.

## Cost and gotchas
Free to consult. The scripts write to GitHub and only serve committee management.

## What it is not
Neither a technical discussion forum, nor the C++ standard, nor a library. No license is declared.

## Alternatives
None named in the README.

## For you
Skip it unless you follow a specific C++ change, since it is a committee dashboard with no data or MLOps use.
