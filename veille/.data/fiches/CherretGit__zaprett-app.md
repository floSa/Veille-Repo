---
schema: 1
depot: CherretGit/zaprett-app
source_readme_sha: 061bb68971df1736
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# CherretGit/zaprett-app

> **Application Android** qui pilote le module zaprett pour contourner le blocage réseau, en russe.

## Le problème
Des sites et services sont filtrés par le réseau, et configurer le module à la main est fastidieux.

## Ce que ça fait vraiment
Démarre, arrête et redémarre le service.
Gère listes de domaines, listes d'adresses IP et stratégies, avec téléchargement depuis un dépôt.
Se met à jour seule. Un mode sans root s'appuie sur byedpi.

## Comment c'est branché
```mermaid
flowchart TD
  SG["settings.gradle.kts"] --> AB["app/build.gradle.kts"]
  AB --> SRC["app/src"]
  CT["rust/Cargo.toml"] --> LR["rust/src/lib.rs"]
  CM["rust/CMakeLists.txt"] --> LR
  LR --> SRC
  UPJ["update.json"] --> SRC
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Droits root recommandés pour un fonctionnement correct. L'arborescence contient un `google-services.json`, sans explication dans le README. La légalité du contournement dépend du pays.

## Ce que ce n'est pas
Pas un VPN documenté ni un outil d'anonymat. Sans le module zaprett, l'application sert surtout avec le mode byedpi. Documentation en russe seulement.

## Alternatives
Aucune retenue : l'application d'egor-white, dont celle-ci est la refonte, est abandonnée.

## Pour toi
Ignorer : outil réseau sous Android, sans apport data ou IA.

