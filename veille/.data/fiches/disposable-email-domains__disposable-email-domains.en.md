# disposable-email-domains/disposable-email-domains

> **List of disposable email address domains** to filter abusive sign-ups in any application.

## The problem
Temporary addresses are used to create fake accounts to spam or abuse a service.

## What it actually does
Provides a text file of domains, with verification examples in a dozen languages. `verify.py` normalises, sorts, deduplicates and validates against public suffixes. Each addition must be proven by a screenshot. PyPI uses it.

## How it is wired
```mermaid
flowchart TD
  disc["discover_new_domains.py"] --> list["disposable_email_blocklist.conf"]
  list --> verify["verify.py"]
  rules["domain_rules.py"] --> verify
  psl["suffixes publics"] --> verify
  list --> app["Ton application"]
```

## Trying it
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python verify.py --fix
```
The PyPI package is imported with `from disposable_email_domains import blocklist`.

## Cost and gotchas
Free. Also compare parent domains, not only the exact domain; some README examples (Swift, Java) are more naive.

## What it is not
Not exhaustive, nor always up to date: a listed domain may no longer be disposable. It is not address verification.

## Alternatives
- mziyut/disposable-email-domains-js: NPM package updated weekly.
- rocketlaunchr/anti-disposable-email: Go package.

## For you
Adopt it to clean user datasets or filter a sign-up: integration cost is close to zero.
