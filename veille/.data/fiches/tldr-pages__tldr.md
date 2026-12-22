---
schema: 1
depot: tldr-pages/tldr
source_readme_sha: 7f9afc38219a12eb
ecrite_le: 2026-12-22
nature: doc
deploiement: pip
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: adopter
---

# tldr-pages/tldr

> **Des pages d'aide communautaires, centrées sur les exemples, pour les commandes usuelles.**

## Le problème
Les pages `man` sont longues et commencent souvent par des options rares.
Retrouver la bonne syntaxe de `tar` ou `lsof` fait perdre du temps.

## Ce que ça fait vraiment
Le dépôt rassemble des pages Markdown par système et par langue, avec des exemples concrets.
Des clients les consultent depuis le terminal, ou un client web le fait hors ligne.
Des scripts aident les contributeurs à éditer les pages, et un rendu PDF existe.

## Comment c'est branché
```mermaid
flowchart TD
  CONTRIB["Contributeurs"] --> PAGES["pages/"]
  CONTRIB --> TR["pages.fr"]
  TOOLS["scripts/_common.py"] --> PAGES
  CLIENT["clients tldr"] --> PAGES
  PDF["scripts/pdf/render.py"] --> PAGES
```

## Essayer
```bash
pipx install tldr
brew install tlrc
tldr tar
```

## Coût et pièges
Gratuit. Le client Node.js officiel a pris du retard sur les mises à jour.
Le badge du README annonce CC BY 4.0, à confirmer dans le fichier de licence.

## Ce que ce n'est pas
Ne remplace pas la documentation complète : seuls les cas courants sont couverts.
Une commande peut manquer ou une traduction être en retard.

## Alternatives
- cheat.sh : agrège plusieurs sources, dont tldr-pages, dans une seule interface.
- navi : antisèches interactives pour parcourir et lancer des commandes.
- eg : exemples détaillés et personnalisables.

## Pour toi
À adopter : coût nul et gain immédiat sur les commandes Docker, git ou Linux qu'on utilise trop rarement pour les retenir.

