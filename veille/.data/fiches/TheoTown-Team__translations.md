---
schema: 1
depot: TheoTown-Team/translations
source_readme_sha: 8ba78c09fee61ddf
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: ignorer
---

# TheoTown-Team/translations

> **Fichiers de traduction** Android du jeu TheoTown, dont les contributions communautaires s'arrêtent.

## Le problème
Un jeu diffusé dans plusieurs langues doit centraliser ses chaînes traduites.

## Ce que ça fait vraiment
Range un `strings.xml` par langue dans des dossiers `values-xx`.
Récupère le fichier de référence par un script `grab.sh`.
Annonce le passage à une gestion interne des traductions.

## Comment c'est branché
```mermaid
flowchart TD
  GW["grab_wrapper.bat"] --> GS["grab.sh"]
  GS --> EN["values/strings.xml"]
  EN --> FR["values-fr/strings.xml"]
  EN --> DE["values-de/strings.xml"]
  EN --> JA["values-ja/strings.xml"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Aucune licence déclarée : réutiliser les chaînes n'est pas autorisé explicitement.
Les pull requests de traduction ne sont plus souhaitées ; les corrections passent par e-mail.

## Ce que ce n'est pas
Pas le code du jeu.
Les APK sont désormais dans un autre dépôt.

## Alternatives
Aucune citée dans le README.

## Pour toi
Ignorer : sans licence, ce n'est même pas un corpus parallèle exploitable proprement.

