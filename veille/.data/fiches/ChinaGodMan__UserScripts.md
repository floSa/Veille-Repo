---
schema: 1
depot: ChinaGodMan/UserScripts
source_readme_sha: 621e8ff8de0581cf
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# ChinaGodMan/UserScripts

> **Collection** de scripts utilisateur Tampermonkey, documentée en chinois, pour personnaliser des sites web.

## Le problème
Les petits irritants d'un site (publicité, mise en page, téléchargement absent) demandent chacun leur correctif.
Les écrire ou les chercher un par un prend du temps.

## Ce que ça fait vraiment
Le README annonce 85 scripts : GitHub, GreasyFork, Google, ChatGPT, YouTube, X, Bilibili, traduction, sites pour adultes.
Chaque script vit dans son dossier avec auteurs, journal des changements et README multilingues.
Des scripts Python dans `utils/` traduisent et génèrent la documentation.

## Comment c'est branché
```mermaid
flowchart TD
  S1["github-clone-button"] --> D2["docs/ScriptsPath.json"]
  S2["twitter-media-downloader"] --> D2
  S3["web-clipper"] --> D2
  D2 --> D1["docs/README.md"]
  U1["utils/google_translate.py"] --> D3["docs/fr et docs/de"]
  CF["eslint.config.mjs"] --> S1
```

## Essayer
Aucune commande documentée. Installer l'extension Tampermonkey, puis cliquer sur « Installer » en face du script voulu.

## Coût et pièges
Gratuit. Le README reconnaît que beaucoup de scripts viennent d'internet et ont été peu modifiés.
Chaque script s'exécute dans vos pages : lire son code avant installation.

## Ce que ce n'est pas
Pas un outil unique ni une bibliothèque.
Certains scripts contournent des restrictions de sites (copie, téléchargement), à vos risques vis-à-vis de leurs conditions d'usage.

## Alternatives
- XIU2/UserScript : collection dont le README reprend des passages.

## Pour toi
À ignorer : rien de lié à la donnée ou au ML, et l'origine disparate des scripts impose un audit au cas par cas.

