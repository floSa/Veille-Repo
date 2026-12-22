---
schema: 1
depot: humanwhocodes/crosspost
source_readme_sha: c28a2845e8d95e51
ecrite_le: 2026-12-22
nature: outil
deploiement: npm
prerequis: [Node, clé d'API, compte à créer]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# humanwhocodes/crosspost

> Utilitaire JavaScript publiant un message sur plusieurs réseaux sociaux, via API, CLI ou MCP.

## Le problème
Publier la même annonce sur chaque réseau est répétitif, et chacun a sa propre API et son authentification.

## Ce que ça fait vraiment
Une classe `Client` envoie aux stratégies Bluesky, Mastodon, Twitter, LinkedIn, Discord, Telegram, Dev.to, Slack et Nostr.
Accepte jusqu'à quatre images et un signal d'annulation.
La CLI s'intègre en CI ; le mode `--mcp` expose les services choisis à un agent.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["bin.js"] --> CL["client.js"]
  MCP["mcp-server.js"] --> CL
  CL --> BS["bluesky.js"]
  CL --> MA["mastodon.js"]
  CL --> TW["twitter.js"]
  BS --> FA["bluesky-facets.js"]
  BS --> OPT["options.js"]
```

## Essayer
```bash
npm install @humanwhocodes/crosspost
npx @humanwhocodes/crosspost -t -m -b "Check out this beach!"
npx @humanwhocodes/crosspost --mcp -t -m -b
```

## Coût et pièges
Identifiants à créer pour chaque réseau ; le jeton LinkedIn expire après deux mois. Nostr exige Node.js 22 ou plus, avec une limite de 280 caractères et sans images.

## Ce que ce n'est pas
Ni un planificateur ni un outil d'analyse d'audience. Un agent connecté publie réellement : à encadrer.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : pratique pour annoncer des versions depuis une CI, ou comme exemple compact de serveur MCP à effets réels.

