---
schema: 1
depot: Jman-Github/Universal-ReVanced-Manager
source_readme_sha: 2b76177c2fd65228
ecrite_le: 2026-12-23
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# Jman-Github/Universal-ReVanced-Manager

> **Gestionnaire Android** pour appliquer des lots de correctifs ReVanced, Morphe et Reseam aux applications.

## Le problème
Chaque écosystème de correctifs a ses formats et son moteur d'exécution.
Repatcher plusieurs applications après chaque mise à jour se fait à la main.

## Ce que ça fait vraiment
Charge des lots `.rvp`, `.mpp` et `.reseam`, locaux ou distants, et les applique à des APK ou archives fractionnées.
Gère profils de correctifs, patch par lot, repatch automatique, signature et plusieurs méthodes d'installation, avec ou sans root.
Inclut des outils autonomes : fusion d'APK fractionnés, signature, création et conversion de keystores.
Aucun lot de correctifs n'est installé au départ.

## Comment c'est branché
```mermaid
flowchart TD
  APP["app/src"] --> API["api/src"]
  APP --> DB["app/schemas"]
  API --> MRG["shared/merger"]
  MRG --> APE["libs/APKEditor-1.4.7.jar"]
  BS["buildSrc/"] --> APP
  VER["gradle/libs.versions.toml"] --> APP
```

## Essayer
Aucune commande documentée. Le README renvoie au téléchargement de l'APK depuis les Releases GitHub.

## Coût et pièges
Gratuit. Patcher consomme de la mémoire ; les lots ReVanced v21 et v22 exigent des plugins d'exécution séparés.
La clé de signature n'est pas incluse dans la sauvegarde JSON : l'exporter à part.

## Ce que ce n'est pas
Pas un fournisseur de correctifs : il les charge depuis des sources tierces, dont la fiabilité reste à vérifier.
Modifier des applications tierces peut enfreindre leurs conditions d'utilisation.
Une application resignée peut perdre des services liés à sa signature d'origine.

## Alternatives
Aucune présentée comme alternative dans le README ; le projet dérive de ReVanced Manager.

## Pour toi
À ignorer : outil de modification d'applications Android, sans usage dans un flux data, IA ou MLOps.

