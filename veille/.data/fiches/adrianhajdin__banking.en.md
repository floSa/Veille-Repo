# adrianhajdin/banking

> **Demo Next.js banking application, material for a video tutorial.**

## The problem
Learning to integrate bank accounts and transfers without a complete example is hard.

## What it actually does
Appwrite authentication, account linking via Plaid, transfers via Dwolla in sandbox mode.
Dashboard, paginated and filterable history.
Some of the functions shown contain hard-coded sandbox identifiers.

## How it is wired
```mermaid
flowchart TD
  SIGN["sign-in/page.tsx"] --> AF["AuthForm.tsx"]
  AF --> UA["user.actions.ts"]
  PL["PlaidLink.tsx"] --> BA["bank.actions.ts"]
  PTF["PaymentTransferForm.tsx"] --> DW["dwolla.actions.ts"]
  UA --> APPW["appwrite.ts"]
  BA --> PLAID["plaid.ts"]
```

## Trying it
```bash
git clone https://github.com/adrianhajdin/banking.git
cd banking
npm install
npm run dev
```

## Cost and gotchas
Three accounts to create (Appwrite, Plaid, Dwolla) and a .env file to fill in.

## What it is not
Not a bank or a product ready for real funds: it is a teaching project.

## Alternatives
No alternative named in the README.

## For you
Skip: a fintech web exercise with no data or AI dimension.
