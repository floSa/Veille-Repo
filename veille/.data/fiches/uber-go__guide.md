---
schema: 1
depot: uber-go/guide
source_readme_sha: cccd7ce1e1f67a6f
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [matière insuffisante]
verdict: ignorer
---

# uber-go/guide

> **Guide de style Go** d'Uber, décrivant conventions et motifs pour développeurs Go.

## Le problème
Sans conventions communes, le code Go d'une équipe diverge et les revues tournent au débat de style.

## Ce que ça fait vraiment
Publie un document de conventions, `style.md`, construit à partir de fichiers du dossier `src`.
Le README liste des traductions communautaires, dont une en français.

## Comment c'est branché
```mermaid
flowchart TD
  CON["CONTRIBUTING.md"] --> SRC["src/"]
  MK["Makefile"] --> SRC
  CI[".github"] --> SRC
  SRC --> ST["style.md"]
  RM["README.md"] --> ST
```

## Essayer
Aucune commande documentée : le guide se lit dans le navigateur.

## Coût et pièges
Gratuit, Apache-2.0. Les traductions sont tierces et peuvent être en retard.

## Ce que ce n'est pas
Pas un linter : il ne vérifie rien par lui-même.
Il reflète les choix d'Uber, pas une norme officielle de Go.

## Alternatives
- rm3l/uber-go-style-guide-fr : la traduction française, pour une lecture en français.

## Pour toi
À ignorer si tu n'écris pas de Go, car le contenu ne se transpose pas à Python ; à adopter comme référence le jour où tu écris un service en Go.

