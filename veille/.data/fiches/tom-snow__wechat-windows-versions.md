---
schema: 1
depot: tom-snow/wechat-windows-versions
source_readme_sha: dc3fe4fbb2b63c84
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, dernier commit ancien, mainteneur unique]
verdict: ignorer
---

# tom-snow/wechat-windows-versions

> **Archive des anciens installateurs Windows de WeChat 3.x, avec leurs empreintes.**

## Le problème
Les anciennes versions d'un installateur disparaissent et leur intégrité est difficile à vérifier.

## Ce que ça fait vraiment
Une action GitHub télécharge la dernière version, calcule son hash et publie une release.
Un script notifie les nouvelles publications.
Une partie des versions antérieures à 3.5.0.46 vient de web.archive.org.

## Comment c'est branché
```mermaid
flowchart TD
  GA["GitHub Action"] --> DV["scripts/destversion.sh"]
  DV --> REL["scripts/destVersionRelease.sh"]
  ARCH["web.archive.org"] --> REL
  REL --> NOT["scripts/notify.sh"]
  REL --> RM["README.md"]
```

## Essayer
Aucune commande documentée : on télécharge depuis les releases.

## Coût et pièges
Gratuit ; binaires propriétaires redistribués sans licence déclarée.
Dernier push de plus d'un an.

## Ce que ce n'est pas
Pas un dépôt officiel de Tencent et ne couvre pas WeChat 4.x.

## Alternatives
Le README renvoie à des collections sœurs (Mac, x86, 4.x) sans nom de dépôt.

## Pour toi
À ignorer : archive d'installateurs propriétaires sans utilité pour la data ou l'IA.

