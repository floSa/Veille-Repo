---
schema: 1
depot: yarnpkg/yarn
source_readme_sha: 16bdd1836eace251
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# yarnpkg/yarn

> **Gestionnaire de paquets JavaScript** dans sa version 1.x, conservé surtout pour mémoire.

## Le problème
Des installations de dépendances non reproductibles d'une machine à l'autre.

## Ce que ça fait vraiment
Fichier lock et algorithme déterministe, cache local et mode hors ligne.
Vérification par sommes de contrôle avant exécution, téléchargements parallèles avec reprise.
Aplatit l'arbre de dépendances dans `node_modules`.

## Comment c'est branché
```mermaid
flowchart TD
  B["bin/yarn.js"] --> C["src/cli/commands"]
  C --> R["package-resolver.js"]
  R --> LF["src/lockfile"]
  R --> F["src/fetchers"]
  F --> H["package-hoister.js"]
  H --> L["package-linker.js"]
```

## Essayer
Aucune commande documentée dans le README : guides d'installation et d'usage sur le site.

## Coût et pièges
Gratuit. La branche 1.x ne reçoit que des correctifs occasionnels ; le développement se fait dans yarnpkg/berry.

## Ce que ce n'est pas
Pas le Yarn actuel. Les auteurs recommandent de migrer plutôt que de rester sur 1.x.

## Alternatives
- yarnpkg/berry : la suite maintenue de Yarn.
- npm : cité comme inspiration et présent avec Node.
- pnpm : évoqué pour son mode à liens symboliques.

## Pour toi
Ignorer : dépôt historique, à éviter pour un nouveau projet au profit de la version maintenue.

