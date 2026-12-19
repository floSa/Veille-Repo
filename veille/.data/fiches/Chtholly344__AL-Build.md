---
schema: 1
depot: Chtholly344/AL-Build
source_readme_sha: ead63ab9ad7d58e8
ecrite_le: 2026-12-19
nature: outil
deploiement: autre
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# Chtholly344/AL-Build

> Workflows GitHub qui reconstruisent un APK ou XAPK modifié d'un jeu mobile, par région de serveur.

## Le problème
Obtenir à la main un paquet de jeu mobile repacké pour chaque région est long et répétitif.

## Ce que ça fait vraiment
Des workflows GitHub Actions (APK, XAPK, publication de release) appellent un script `assets/merge_build.sh`. Ils signent le paquet avec une clé de test fournie dans le dépôt. Une matrice par région est pilotée par `config.json.example`. Le README est en chinois, avec un avertissement : supprimer le résultat sous 24 h, risque de bannissement du compte.

## Comment c'est branché
Schéma simplifié d'après le diagramme du code.

```mermaid
flowchart TD
  A["config.json.example"] --> B["generate-release.yml"]
  B --> C["main.yml APK"]
  B --> D["xapk.yml XAPK"]
  C --> E["assets/merge_build.sh"]
  D --> E
  F["assets/key testkey"] --> E
  E --> G["GitHub Release"]
```

## Essayer
Aucune commande documentée : le README décrit seulement l'arborescence des workflows et leur déclenchement par tag.

## Coût et pièges
Gratuit, mais il faut un compte GitHub pour lancer les workflows. Risque de bannissement du compte de jeu, signature différente de l'original (connexion tierce cassée), serveurs KR et HW connus pour ne pas fonctionner.

## Ce que ce n'est pas
Ce n'est pas un outil de data ou d'IA. Ce n'est pas un projet supporté : les problèmes KR et HW sont « connus et jamais corrigés ». Aucune licence n'est déclarée.

## Alternatives
- n0k0m3/PerseusCI : dépôt cité dans la section « dépôts liés » du README.
- JMBQ01/azurlan : autre dépôt lié cité.

## Pour toi
Ignorer : mod de jeu mobile sans licence et hors de ton périmètre data/IA/MLOps, avec un risque de compte.

