# Ebony-Vinyl/dsh-our-free-model

> Plugin and local gateway that groups free models or third-party account models behind an OpenAI-compatible API.

## The problem
Juggling free channels, subscription accounts and API keys, each with its own format.

## What it actually does
A local gateway (port 18899 by default) exposes Chat Completions, Responses and Anthropic Messages. It routes to third-party free gateways, eleven account-based channels and 76 key-based providers. It compresses tool outputs, chains models in a cascade and shows usage. Works as a DSH plugin, a desktop app or a standalone service.

## How it is wired
```mermaid
flowchart TD
  IDX["index.js"] --> AD["src/adapter.js"]
  AD --> AGG["src/aggregate.js"]
  AGG --> ACC["src/accounts"]
  AD --> TS["src/token-saver"]
  AD --> AN["src/anthropic.js"]
  STA["packages/standalone"] --> AD
```

## Trying it
```bash
dsh plugin --profile web add @ebony-vinyl/dsh-our-free-model
# ou, sans DSH, depuis la racine du dépôt :
npm run start:standalone
```

## Cost and gotchas
The free quotas are provided by third parties and may be limited, billed or cut off. The README warns that the Kilo free pool may log prompts: nothing sensitive. The EAC channel requires a GitHub login and a star on the repository. README in Chinese.

## What it is not
Neither a model provider nor a private service. A license is present but not identified by GitHub; the README claims MIT with embedded GPL and AGPL components.

## Alternatives
No alternative named in the README.

## For you
Ignore: depending on unguaranteed free gateways, with possible prompt leakage, is not suitable for serious data or MLOps use.
