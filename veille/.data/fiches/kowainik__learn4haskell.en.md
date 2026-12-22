# kowainik/learn4haskell

> Haskell **course** in four chapters to do in your own editor, for beginners in functional programming.

## The problem
Haskell tutorials rarely mix theory and practice, and leave you alone with concepts such as monads.
Here the explanations and exercises are in the same files.

## What it actually does
Four `src/ChapterN.hs` files: basics, functional concepts, types, then Functor, Applicative and Monad.
Doctests and tests in `test/` validate the solutions, locally or through GitHub Actions.
You fork, solve, and open a PR on your fork to ask for a review.

## How it is wired
```mermaid
flowchart TD
  C1["src/Chapter1.hs"] --> C2["src/Chapter2.hs"]
  C2 --> C3["src/Chapter3.hs"]
  C3 --> C4["src/Chapter4.hs"]
  MK["Makefile"] --> CAB["learn4haskell.cabal"]
  CAB --> C1
  SPEC["test/Spec.hs"] --> T["test/Test/Chapter1.hs"]
  T --> C1
```

## Trying it
```shell
ghcup install ghc 9.12.2
ghcup set ghc 9.12.2
ghcup install cabal 3.14.0.0
make test-chapter1
```

## Cost and gotchas
Free, but you need to install GHC and Cabal (or use Gitpod, free up to 50 hours per month). Review by the authors is not guaranteed.

## What it is not
Not an advanced course, nor a library. The Hacktoberfest dressing dates from 2020.
Ecosystem and production topics are not covered.

## Alternatives
Not documented in the README.

## For you
Skip it for data or MLOps work, where Haskell is marginal; keep it only if you want to learn functional programming.
