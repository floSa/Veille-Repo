---
schema: 1
depot: stripe/link-cli
source_readme_sha: ab1b1d1643dec80b
ecrite_le: 2026-12-22
nature: outil
deploiement: npm
prerequis: [Node, compte à créer]
cout: freemium
maturite: utilisable
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: surveiller
---

# stripe/link-cli

> **Ligne de commande et serveur MCP** permettant à un agent de payer via un portefeuille Link.

## Le problème
Donner sa carte réelle à un agent qui achète en ligne est risqué.

## Ce que ça fait vraiment
L'agent crée une demande de dépense, l'utilisateur l'approuve dans Link, puis obtient une carte virtuelle ou un jeton de paiement. Il lit aussi transactions et soldes autorisés. Des SDK et un module d'identité complètent l'ensemble.

## Comment c'est branché
```mermaid
flowchart TD
  CL["src/cli.tsx"] --> SR["commands/spend-request"]
  CL --> AU["auth/session.ts"]
  CL --> SV["serve/index.ts"]
  SR --> SK["sdk/src/client.ts"]
  SK --> RS["resources/spend-request.ts"]
  EV["integrations/mastra"] --> SK
```

## Essayer
```bash
npm i -g @stripe/link-cli
npx skills add stripe/link-cli
link-cli auth login
link-cli spend-request create --schema
link-cli serve
```

## Coût et pièges
Comptes Link des États-Unis et du Canada seulement ; montant plafonné à l'équivalent de 500 USD par demande. Les tarifs ne sont pas documentés ici. Ne pas exposer `serve` hors de la machine.

## Ce que ce n'est pas
Pas une passerelle de paiement pour vos ventes. Les données de carte peuvent fuir dans les journaux d'agent sans `--output-file`.

## Alternatives
Aucune citée dans le README.

## Pour toi
À surveiller comme modèle d'agent avec approbation humaine et identifiants à usage limité, mais indisponible depuis la France.

