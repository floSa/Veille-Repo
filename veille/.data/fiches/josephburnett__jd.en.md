# josephburnett/jd

> CLI tool and Go library comparing and patching JSON and YAML documents.

## The problem
A text diff of JSON drowns the real changes in ordering and formatting.

## What it actually does
Structural diff with LCS on lists, and per-path options (set, precision, ignored fields).
Applies and converts the jd, JSON Patch (RFC 6902) and Merge Patch (RFC 7386) formats.
Integrates with git, GitHub Actions, and offers a web interface.

## How it is wired
```mermaid
flowchart TD
  M["v2/jd/main.go"] --> N["node.go"]
  M --> O["options.go"]
  N --> D["diff.go"]
  D --> L["lcs.go"]
  M --> S["web/serve"]
  SP["spec/"] -.-> D
```

## Trying it
```bash
go install github.com/josephburnett/jd/v2/jd@latest
jd a.json b.json
jd -set a.json b.json
jd -yaml a.yaml b.yaml
```

## Cost and gotchas
Free. JSON Patch is only partly supported. Use v2 for the library.

## What it is not
`setkeys` identifies objects, it does not ignore the other fields.

## Alternatives
None named in the README.

## For you
Adopt for comparing configurations, Kubernetes manifests or model outputs in JSON.
