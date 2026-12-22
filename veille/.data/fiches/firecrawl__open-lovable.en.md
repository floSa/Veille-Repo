# firecrawl/open-lovable

> **Example application** that generates React interfaces through conversation, for curious developers.

## The problem
Prototyping a page or recreating an existing site takes setup time.
Turnkey services lock you into their platform.

## What it actually does
You describe a site or clone one through Firecrawl.
The `app/api` routes scrape the page, call a model provider (Gemini, Anthropic, OpenAI, Groq).
The produced code is applied in a Vercel or E2B sandbox, shown as a preview.

## How it is wired
```mermaid
flowchart TD
  G["app/generation/page.tsx"] --> S["scrape-website/route.ts"]
  G --> A["generate-ai-code-stream/route.ts"]
  A --> P["provider-manager.ts"]
  G --> B["apply-ai-code-stream/route.ts"]
  B --> M["sandbox-manager.ts"]
  M --> V["SandboxPreview.tsx"]
```

## Trying it
```bash
git clone https://github.com/firecrawl/open-lovable.git
cd open-lovable
pnpm install
pnpm dev
```

## Cost and gotchas
A Firecrawl key is required, plus a model and a Vercel or E2B sandbox: several accounts and bills.

## What it is not
Not a product: the README presents it as an example application and points to Lovable.dev for a complete solution.
Nothing is local.

## Alternatives
- Lovable.dev: complete cloud service, cited by the README.

## For you
Watch it as a code reference for chaining scraping, generation and sandboxed execution, not as a work tool.
