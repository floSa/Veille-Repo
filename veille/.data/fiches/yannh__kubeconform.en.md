# yannh/kubeconform

> Fast Kubernetes manifest validator against JSON schemas, for CI and local use.

## The problem
An invalid Kubernetes manifest is only caught at deployment, which breaks delivery.

## What it actually does
Reads files, folders or stdin, identifies each resource and validates it in parallel against JSON schemas (remote, local or converted CRDs), cached. Options: `-strict`, `-skip`, `-reject`, `-ignore-missing-schemas`. Output as text, json, junit, pretty or tap. The README claims 6.7 s versus 35 s for kubeval on a large set of files.

## How it is wired
```mermaid
flowchart TD
  U["CLI user"] --> CLI["main.go"]
  CLI --> CFG["config.go"]
  CLI --> DISC["Resource discovery"]
  CLI --> VAL["validator.go"]
  VAL --> REG["registry.go"]
  REG --> CACHE["Schema cache"]
  CLI --> OUT["output.go"]
```

## Trying it
```bash
brew install kubeconform
kubeconform fixtures/valid.yaml
kubeconform -summary -output json fixtures/invalid.yaml
kubeconform -summary -n 16 fixtures
```

## Cost and gotchas
Free. Downloads schemas from a GitHub repository by default: plan for a cache or local schemas when offline. CRDs missing from the catalog must be converted by hand.

## What it is not
Does not replace Kubernetes server-side validation; for that, use `kubectl --dry-run=server`. The interface as a Go module is not considered stable.

## Alternatives
Kubeval: the tool it draws inspiration from, much slower according to the README.

## For you
Adopt: one line in your CI catches broken manifests before you deploy your model services.
