---
schema: 1
depot: timschneeb/awesome-shizuku
source_readme_sha: a53f0c107423ad37
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier]
verdict: ignorer
---

# timschneeb/awesome-shizuku

> **Liste d'applications Android** exploitant Shizuku pour des privilèges élevés sans root.

## Le problème
Les applications utilisant Shizuku sont dispersées, et plusieurs forks de Shizuku coexistent.

## Ce que ça fait vraiment
Classe les applications par catégorie : agents IA, audio, automatisation, personnalisation, développement.
Indique la licence de chacune, et sépare les applications fermées ou archivées.
Des scripts vérifient les liens et synchronisent les traductions.
Elle existe aussi comme magasin d'applications, ShizuStore.

## Comment c'est branché
```mermaid
flowchart TD
  readme["README.md"] --> closed["pages/CLOSED_SOURCE.md"]
  readme --> arch["pages/ARCHIVED.md"]
  lint["scripts/lint.py"] --> readme
  links["scripts/check_links.py"] --> readme
  sync["scripts/sync_translations.py"] --> cn["README_cn.md"]
```

## Essayer
Aucune commande documentée : la liste se lit en ligne.

## Coût et pièges
Consultation gratuite ; certaines applications sont payantes ou propriétaires.
Selon le README, l'application Shizuku officielle ne fonctionne plus sur Android 17 : désinstaller avant de poser un fork.

## Ce que ce n'est pas
Pas un audit de sécurité : les applications listées reçoivent des droits ADB, à vérifier une par une.

## Alternatives
Aucune citée dans la partie lue (README tronqué).

## Pour toi
À ignorer, sauf curiosité pour la rubrique d'agents IA qui pilotent un téléphone : c'est un annuaire Android, pas un outil data.

