---
schema: 1
depot: cloudflare/computer
source_readme_sha: 6ad22e5dc7058596
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [compte à créer, Node]
cout: freemium
maturite: expérimental
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: surveiller
---

# cloudflare/computer

> **Système de fichiers virtuel en Durable Object avec exécution**, pour construire des agents sur Cloudflare.

## Le problème
Un agent a besoin de fichiers persistants et d'un endroit où exécuter du code sans gérer de serveurs.

## Ce que ça fait vraiment
L'état fait foi dans SQLite au sein du Durable Object.
Trois backends : conteneur avec montage FUSE, shell just-bash dans un Worker, ou module JavaScript en Codemode.
`workspace.runtime.exec` est le point d'entrée unique.

## Comment c'est branché
```mermaid
flowchart TD
  EX["examples/"] --> C["packages/computer"]
  C --> DO["packages/dofs"]
  C --> RPC["packages/rpc"]
  RPC --> CD["packages/computerd"]
  CD --> DO
```

## Essayer
```bash
npm install
npm run build:types
```

## Coût et pièges
Compte Cloudflare et facturation des ressources Workers et conteneurs à ta charge.
Le backend conteneur est déclaré impropre à la production ; `docs/` décrit l'intention, pas le code.

## Ce que ce n'est pas
Ce n'est pas portable hors Cloudflare.
Les lectures séquentielles volumineuses sont plus lentes que sur disque réel.

## Alternatives
Le README compare à cloudflare/sandbox-sdk pour les performances.

## Pour toi
À surveiller : modèle intéressant de bac à sable pour agents, à tester si tu déploies déjà chez Cloudflare.

