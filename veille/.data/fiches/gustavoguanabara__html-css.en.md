# gustavoguanabara/html-css

> **HTML5 and CSS3 course** in Portuguese, with PDFs and exercises, for beginners.

## The problem
A Portuguese-speaking beginner lacks structured material with runnable examples.

## What it actually does
The repository gathers the lesson PDFs, the exercise code and challenges.
The exercises can be viewed live via GitHub Pages, built with Jekyll.
No server or database: only static files.

## How it is wired
```mermaid
flowchart TD
  Dev["Developer Local"] -->|push| Repo["GitHub Repo"]
  Config["_config.yml"] --> Jekyll["Jekyll SSG"]
  Repo --> Jekyll
  Jekyll --> Pages["GitHub Pages"]
  Ex["exercicios/index.html"] --> Repo
  Pages --> Browser["Learner Browser"]
```

## Trying it
No documented command: read the PDFs and open the exercises from the README links.

## Cost and gotchas
Free. The material is in Portuguese.
The README requires crediting the author and forbids reuse in a for-profit book or course handout, on top of the MIT license displayed.

## What it is not
Neither a library nor a software tool.
Not an up-to-date reference on the modern web.

## Alternatives
No alternative named in the README.

## For you
Skip: a beginner web course in Portuguese does not help data, AI or MLOps work.
