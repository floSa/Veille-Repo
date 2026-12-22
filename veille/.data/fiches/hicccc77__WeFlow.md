---
schema: 1
depot: hicccc77/WeFlow
source_readme_sha: 26a2278f89c9ae6f
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier]
verdict: ignorer
---

# hicccc77/WeFlow

> **Visionneuse et export local** d'historiques de discussion, avec statistiques et rapports annuels.

## Le problème
Les historiques d'une messagerie restent enfermés et difficiles à analyser ou archiver.

## Ce que ça fait vraiment
Il lit les discussions, les exporte en JSON, HTML, CSV, Excel ou PostgreSQL.
Il produit des statistiques privées et de groupe et des rapports annuels.
Une API HTTP locale expose les messages sur le port 5031.

## Comment c'est branché
```mermaid
flowchart TD
  IX["main/index.ts"] --> EC["engine-client.ts"]
  IX --> IS["integration-service.ts"]
  IS --> IH["integration-http.ts"]
  PR["engine.proto"] --> EC
  IX --> PL["preload/index.ts"]
  PL --> APP["App.tsx"]
```

## Essayer
```bash
git clone https://github.com/hicccc77/WeFlow.git
cd WeFlow
npm install
npm run dev
```

## Coût et pièges
Un composant natif de déchiffrement est à concevoir soi-même.
Lecture de données de tiers, blocage du rappel de messages : risques juridiques et de conditions d'usage.

## Ce que ce n'est pas
Pas fonctionnel à lui seul.
Pas un outil pour les conversations d'autrui.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : données sensibles, composant manquant et licence à éclaircir rendent l'usage hasardeux.

