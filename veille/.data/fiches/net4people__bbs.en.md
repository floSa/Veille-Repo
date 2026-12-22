# net4people/bbs

> **Multilingual forum** on GitHub for researchers and developers studying Internet censorship.

## The problem
Technical information about blocking is scattered and siloed by language.

## What it actually does
Discussions are GitHub issues, written in the language of one's choice and translated.
The `backup.py` script archives them into a SQLite database.

## How it is wired
```mermaid
flowchart TD
  readme["README.md"] --> issues["Issues GitHub"]
  issues --> backup["backup.py"]
  req["requirements.txt"] --> backup
  backup --> db["base sqlite3"]
  db --> arch["archive.org"]
```

## Trying it
```bash
./backup.py -u username:token net4people/bbs net4people_bbs.sqlite3
```

## Cost and gotchas
Free; the backup requires a GitHub personal access token.

## What it is not
It is not circumvention software, but a place for discussion.
The posts are not peer-reviewed publications.

## Alternatives
None named in the README.

## For you
Skip it unless you study network censorship; the issue export could then serve as a corpus, subject to rights.
