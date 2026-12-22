# openshift/openshift-docs

> **AsciiDoc sources of the OpenShift and OKD documentation**, maintained by Red Hat teams.

## The problem
Documenting several products and versions from the same content quickly becomes unmanageable by hand.

## What it actually does
AsciiDoc files and topic maps describe content by product, distribution and version.
Scripts assemble the books and convert them with Asciidoctor and a custom HTML converter.
The README announces migration to another platform: external contributions go through issues.

## How it is wired
```mermaid
flowchart TD
  TM["_topic_map.yml"] --> PA["build_for_portal.py"]
  TOP["sujets index.adoc"] --> PA
  PA --> AD["Asciidoctor"]
  BP["build.py"] --> AD
  CC["custom-html5-converter.rb"] --> AD
  CC --> PUB["portail de documentation"]
  PUB --> SR["hc-search.js"]
```

## Trying it
No command documented in the README. The documentation is read at docs.redhat.com.

## Cost and gotchas
Free, Apache-2.0. Internal authors now use Adobe Experience Manager.
This repository may therefore no longer be the source of truth.

## What it is not
It is not OpenShift's code.
It is not a documentation generator reusable as is.

## Alternatives
None named in the README.

## For you
Skip unless you run OpenShift, and in that case the published portal is more readable than the sources.
