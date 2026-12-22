# phil-opp/blog_os

> **Tutorial series** on writing an operating system in Rust, aimed at those curious about low-level programming.

## The problem
Learning how a kernel works without a step-by-step guide is very hard.

## What it actually does
The repository holds the blog sources: articles on a minimal kernel, interrupts, paging, the heap and async/await.
The code for each article lives on its own `post-XX` branch.
A first edition, now abandoned, is still available.

## How it is wired
```mermaid
flowchart TD
  E2["blog/content/edition-2/posts"] --> TP["blog/templates"]
  E1["blog/content/edition-1/posts"] --> TP
  CF["blog/config.toml"] --> TP
  BB["blog/before_build.py"] --> CF
  DK["docker/Dockerfile"] --> EN["docker/entrypoint.sh"]
```

## Trying it
```bash
git worktree add code post-10
```

## Cost and gotchas
Free. Build instructions are in each branch's README. You need to know a bit of Rust.

## What it is not
Not a usable operating system.
The main branch does not contain the code from the articles.

## Alternatives
No alternative named in the README.

## For you
Skip it for data and AI, since this is systems training; read it out of curiosity if you want to learn Rust in depth.
