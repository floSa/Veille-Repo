# yakimka/python_interview_questions

> **Collection in Russian** of Python interview questions with answers, for candidates and recruiters.

## The problem
Lists of questions found online rarely have answers.
Preparing for an interview then means researching everything.

## What it actually does
`questions.md` covers Python, Django, web, HTTP, design patterns, algorithms, SQL, Git and system design.
`generate_toc.py`, run by the Makefile, rebuilds the README table of contents.
An e-book version is offered in the releases.

## How it is wired
```mermaid
flowchart TD
  Q["questions.md"] --> G["generate_toc.py"]
  M["Makefile"] --> G
  G --> R["README.md"]
  T["metadata.txt"] --> M
  S["book_res/style.css"] --> M
```

## Trying it
```bash
make toc
```

## Cost and gotchas
Free, but everything is in Russian.
The author warns that some answers may be inaccurate, especially on databases.

## What it is not
It is not a verified reference: the sources were not rigorously vetted.
No content specific to data science or machine learning appears in the table of contents.

## Alternatives
None named in the README.

## For you
Worth watching as a Python refresher before an interview, provided you read Russian and cross-check the answers.
