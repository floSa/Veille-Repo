---
schema: 1
depot: solana-foundation/pay
source_readme_sha: a44e825f477bedcd
ecrite_le: 2026-12-22
nature: outil
deploiement: npm
prerequis: [compte à créer]
cout: freemium
maturite: utilisable
gouvernance: fondation
alertes: []
verdict: surveiller
---

# solana-foundation/pay

> **Client en ligne de commande** qui règle en stablecoins les réponses HTTP 402, pour humains et agents IA.

## Le problème
Une API payante à la requête impose à un agent de gérer protocole de paiement, signature et nouvelle tentative.
Lui confier une clé privée ou un crédit global est risqué.

## Ce que ça fait vraiment
`pay` enveloppe `curl`, `claude` ou `codex` : sur un 402, il détecte MPP ou x402, prépare la transaction sur Solana, demande l'autorisation au portefeuille local (Touch ID, Windows Hello, GNOME Keyring) puis rejoue la requête.
Il embarque un serveur MCP avec plafonds et origines autorisées, une passerelle payante et un débogueur web local.

## Comment c'est branché
```mermaid
flowchart TD
  A2["skills pay SKILL.md"] --> A1["agent-plugins pay"]
  A1 --> R1["rust crates CLI et passerelle"]
  T1["typescript packages"] --> R1
  R1 --> W3["web-ui api"]
  W3 --> W1["web-ui App.tsx debugger"]
```

## Essayer
```bash
npm install -g @solana/pay
pay setup
pay --sandbox curl https://debugger.pay.sh/mpp/quote/AAPL
pay mcp --allow-origin https://api.example.com --allow-network mainnet --max-payment '$1.00'
```

## Coût et pièges
L'outil est libre, mais chaque appel payant débite des stablecoins réels sur le réseau principal ; il faut un portefeuille.
Pour un agent sans surveillance, les permissions doivent être configurées avant.

## Ce que ce n'est pas
Ce n'est pas un moyen de payer n'importe quelle API : le serveur doit répondre 402 en MPP ou x402.
Les sessions MPP avec état et les abonnements échouent quand une politique de permissions est active.

## Alternatives
Non documenté : le README ne nomme aucun concurrent.

## Pour toi
À surveiller pour des agents qui achètent des appels d'API : l'idée du plafond par politique est saine, mais le catalogue payant et l'usage des stablecoins restent à vérifier.

