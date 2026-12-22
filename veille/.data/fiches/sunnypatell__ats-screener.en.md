# sunnypatell/ats-screener

> **Web application that simulates the scoring of a resume by six recruitment software systems.**

## The problem
Resume checkers give a single made-up score, often behind a paywall.
Yet ATSs do not all evaluate the same way.

## What it actually does
The PDF or DOCX is read in the browser; only the text, pseudonymized server-side, goes to an LLM.
Six profiles (Workday, Taleo, iCIMS, Greenhouse, Lever, SuccessFactors) score formatting, keywords, sections, experience and education.
A job posting can target the analysis.

## How it is wired
```mermaid
flowchart TD
  hooks["src/hooks.server.ts"] --> routes["src/routes"]
  routes --> lib["src/lib - logique métier"]
  lib --> fb["firebase.json"]
  fb --> rules["firestore.rules"]
  tests["tests/unit"] --> lib
```

## Trying it
```bash
git clone https://github.com/sunnypatell/ats-screener.git
cd ats-screener
pnpm install
cp .env.example .env
pnpm dev
```

## Cost and gotchas
Free tiers of Gemini, Groq, Firebase and Vercel, with quotas; a `GEMINI_API_KEY` key must be supplied.
Self-hosting is possible with Ollama (`OLLAMA_BASE_URL`) or Active Directory.

## What it is not
These are not the vendors' real algorithms: the scores are approximations drawn from public sources.
No affiliation with them.

## Alternatives
None named in the README.

## For you
Skip for your job, but the fallback between LLM providers and the replacement of personal data before sending are worth a look.
