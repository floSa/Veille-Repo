# google/copybara

> Tool that transforms and moves code between repositories, notably between private and public.

## The problem
Maintaining an internal repository and its public mirror by hand causes omissions and leaks. External contributions are hard to bring back in.

## What it actually does
A `copy.bara.sky` file describes origin, destination and transformations (replacements, file moves). One repository is authoritative, but contributions can come from anyone. The state is stored in the destination's commit messages. Only Git is supported; reading Mercurial is experimental.

## How it is wired
```mermaid
flowchart TD
  M["MODULE.bazel"] --> J["java/com"]
  R["repositories.bzl"] --> J
  T["javatests/com"] --> J
  CB["cloudbuild.yaml"] --> CI["ci/ubuntu"]
  CI --> IT["copybara/integration"]
  IT --> J
```

## Trying it
```bash
git clone https://github.com/google/copybara.git
bazel build //java/com/google/copybara
docker build --rm -t copybara .
docker run -it -v "$(pwd)":/usr/src/app copybara help
```

## Cost and gotchas
Java required, and Bazel to build. Weekly releases ship with no manual testing and no compatibility guarantee.

## What it is not
It is not a simple Git mirror. The documentation is still in progress and Docker use is experimental.

## Alternatives
None named in the README.

## For you
Keep an eye on it: useful the day you publish part of a monorepo of models or pipelines, at the cost of Java tooling.
