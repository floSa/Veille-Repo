---
schema: 1
depot: vercel-labs/portless
source_readme_sha: 176c856c811d2ce9
ecrite_le: 2026-12-22
nature: outil
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# vercel-labs/portless

> **Proxy local** qui remplace les numéros de port par des URL `.localhost` stables.

## Le problème
En développement, les ports changent ou entrent en collision entre projets et worktrees.
Cookies, redirections OAuth et scripts d'agents visent alors la mauvaise application.

## Ce que ça fait vraiment
Chaque application reçoit un port entre 4000 et 4999 via `PORT` et enregistre une route nommée.
Le proxy sert `https://<nom>.localhost` en HTTP/2 avec une autorité de certification locale.
Les worktrees git obtiennent un sous-domaine ; un mode LAN et des tunnels permettent le partage.
Un serveur MCP liste les routes et URL pour les agents, sans lancer les serveurs.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["cli.ts"] --> CMD["commands.ts"]
  CMD --> PX["proxy.ts"]
  PX --> RT["routes.ts"]
  PX --> CERT["certs.ts"]
  CMD --> HOSTS["hosts.ts"]
  CMD --> MCP["mcp.ts"]
  CMD --> TUN["tunnel.ts"]
```

## Essayer
```bash
npm install -g portless
portless myapp next dev
portless doctor
```

## Coût et pièges
Node 24+. Le premier lancement installe une CA dans le magasin système et peut demander `sudo` (port 443).
Projet avant 1.0 : un changement de format d'état peut imposer de relancer `portless trust`.

## Ce que ce n'est pas
Pas un proxy de production : la vérification des certificats en amont est désactivée.
Certains frameworks ignorent `PORT` et dépendent des drapeaux ajoutés par l'outil.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : utile si tu fais tourner en parallèle plusieurs applis web et des agents, moins pour du pur notebook.

