# anushkasark08/The-Lighthouse

> **MERN restaurant application** with real-time menu and booking, a contributor learning project.

## The problem
A customer books without knowing which dishes are available that evening.
A static menu needs a developer to be changed.

## What it actually does
The administrator enables or disables each dish from a dashboard.
Saved dietary profiles, a four-step booking wizard with a menu preview.
JWT authentication with three roles and customer reviews.

## How it is wired
```mermaid
flowchart TD
  FSRC["frontend/src"] --> SRV["backend/server.js"]
  SRV --> BSRC["backend/src"]
  ENV["backend/.env.example"] --> SRV
  IDX["index.html statique"] --> JS["script.js"]
  FSRC --> LOC["locales en, hi, gu"]
```

## Trying it
```bash
cd backend
cp .env.example .env
npm install
npm run seed
npm run dev
cd ../frontend
npm install
npm run dev
```

## Cost and gotchas
Node 18 and MongoDB (local or Atlas). Demo accounts with a public password: remove them before putting anything online.

## What it is not
It is not a point-of-sale or payment system: payment is listed among future changes.
It is not a product in operation.

## Alternatives
No alternative named in the README.

## For you
Skip: a demonstration web project, with no data or AI component.
