---
schema: 1
depot: bitcoinops/bitcoinops.github.io
source_readme_sha: 7c6d58fd38fbd542
ecrite_le: 2026-12-22
nature: doc
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# bitcoinops/bitcoinops.github.io

> **Source du site Bitcoin Optech, lettres et fiches techniques, pour ingénieurs du secteur.**

## Le problème
Les entreprises Bitcoin doivent suivre des évolutions techniques dispersées pour réduire leurs frais et mettre à jour leurs systèmes.

## Ce que ça fait vraiment
Site Jekyll avec newsletters et articles en plusieurs langues et une fiche par sujet technique. Les contenus passent par des gabarits, puis Make ou Docker génère le site statique et lance des tests. Les contenus sont placés dans le domaine public.

## Comment c'est branché
```mermaid
flowchart TD
  POSTS["_posts/"] --> LAY["_layouts/"]
  TOPICS["_topics/en/"] --> LAY
  DATA["_data/"] --> INC["_includes/"]
  INC --> LAY
  LAY --> MK["Makefile"]
  MK --> OUT["_site"]
```

## Essayer
```bash
docker compose up
make preview
make
```

## Coût et pièges
Docker, ou une installation Ruby de 15 à 30 minutes. L'aperçu écoute sur le port 4000.

## Ce que ce n'est pas
Ce n'est pas un logiciel Bitcoin ni une bibliothèque. Ce n'est pas un conseil financier.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, sauf intérêt pour Bitcoin, car c'est du contenu éditorial sans rapport avec la data ou l'IA.

