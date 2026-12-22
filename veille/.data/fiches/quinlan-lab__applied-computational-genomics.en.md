# quinlan-lab/applied-computational-genomics

> **Computational genomics course** from the University of Utah, for students and beginner analysts.

## The problem
Analyzing sequencing data requires basics in Unix, formats, statistics and biology.
This knowledge is rarely gathered in one place.

## What it actually does
The README serves as a syllabus with slides, videos and assignments.
It covers Unix, FASTQ, alignment, SAM/BAM, VCF variants, bedtools, RNA-seq and statistics, including generalized linear models.
The 2020 and 2022 editions remain as references.

## How it is wired
```mermaid
flowchart TD
  RD["README.md"] --> SL["slides/applied_comp_gen.html"]
  RD --> TD["Todo.md"]
  LIC["LICENSE"] --> RD
  RD --> VID["Vidéos YouTube"]
  RD --> HW["Devoirs"]
```

## Trying it
No install command: follow the syllabus links. The HTML version of the slides can be downloaded from GitHub.

## Cost and gotchas
Free, under CC BY-SA 4.0. Some resources are meant for enrolled students (server, Slack, assignment repo), and part of the content is flagged as outdated.

## What it is not
Not software and not an up-to-date course: last edition in spring 2024.

## Alternatives
None cited in the README.

## For you
Keep an eye on it if you touch bioinformatics, as a structured entry point to genomics formats and tools.
