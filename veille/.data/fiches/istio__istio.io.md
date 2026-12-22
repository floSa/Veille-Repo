---
schema: 1
depot: istio/istio.io
source_readme_sha: 32dc1661cf135579
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# istio/istio.io

> **Sources du site de documentation du service mesh Istio, pour contributeurs et exploitants.**

## Le problème
Une documentation de maillage de services dérive vite d'une version à l'autre si les commandes ne sont pas testées.

## Ce que ça fait vraiment
Contient les contenus multilingues assemblés par Hugo et publiés par Netlify.
Maintient le site courant, la version préliminaire et les archives des versions passées.
Teste automatiquement les commandes de certaines pages contre une version précise d'Istio.

## Comment c'est branché
```mermaid
flowchart TD
  CEN["content/en"] --> LAY["layouts"]
  DAT["data"] --> LAY
  CFG["hugo.toml"] --> LAY
  LAY --> SCR["scripts/build_site.sh"]
  SCR --> NET["netlify.toml"]
  PRW["prow"] --> TST["tests et pkg/test"]
```

## Essayer
```bash
make prepare-1.7.0
make update_ref_docs
```
Ces cibles servent à la préparation de versions ; pour lire la documentation, visiter istio.io.

## Coût et pièges
Gratuit. Les scripts de création de version exigent `gh` authentifié, les outils GNU et des droits sur le dépôt.

## Ce que ce n'est pas
Ce n'est pas le code d'Istio. Toutes les pages ne sont pas testées : une croix grise signale l'absence de test.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller seulement si tu sers des modèles sur Kubernetes avec Istio, le site publié suffit alors.

