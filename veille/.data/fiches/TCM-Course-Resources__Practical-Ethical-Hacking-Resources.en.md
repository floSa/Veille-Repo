# TCM-Course-Resources/Practical-Ethical-Hacking-Resources

> **List of links** accompanying TCM's ethical hacking course, for its students.

## The problem
Students of a video course need to find the links mentioned.
Without a table of contents, they search for them chapter by chapter.

## What it actually does
The README sorts links by chapter: note-taking, networking, virtual lab, Active Directory, web vulnerabilities, report.
It points to third-party tools and a sample penetration test report.
The python and bash folders contain small exercise scripts.

## How it is wired
```mermaid
flowchart TD
  R["README.md"] --> P["python/102.py"]
  R --> B["bash/ipsweep.sh"]
  R --> BOF["python/bof.py"]
  P --> M["python/math.py"]
  M --> S["python/port_scanner.py"]
  B --> W["bash/webrecon.sh"]
```

## Trying it
No documented command.

## Cost and gotchas
Free links, but the course itself is hosted on TCM Academy and Udemy.
Last push in 2023: the links to Kali 2019 and the 2017 OWASP Top 10 are dated.

## What it is not
Not a standalone course: it is the appendix of a training program.
No declared license. The techniques cited are only to be used on authorized systems.

## Alternatives
No competing list named in the README.

## For you
Skip: a dated appendix to an offensive security course, outside the data and MLOps scope.
