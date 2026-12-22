---
schema: 1
depot: theos/theos
source_readme_sha: edf6c9d6564fc374
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier, matière insuffisante]
verdict: ignorer
---

# theos/theos

> **Système de build** à base de makefiles pour programmes iOS, macOS, Linux et Windows.

## Le problème
Compiler et empaqueter des programmes iOS hors des outils officiels demande une chaîne complexe.

## Ce que ça fait vraiment
Le projet inclut `common.mk` et un type (tweak, application) ; la cible choisie compile avec le préprocesseur Logos, puis un paquet deb est construit et installé à distance.

## Comment c'est branché
```mermaid
flowchart TD
  C["makefiles/common.mk"] --> T["tweak.mk"]
  T --> M["master/rules.mk"]
  M --> I["instance/rules.mk"]
  I --> L["bin/logos.pl"]
  I --> D["package/deb.mk"]
  D --> R["install/deb_remote.mk"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Besoin d'une chaîne de compilation et d'un SDK selon la cible, non documentés ici. Licence à vérifier.

## Ce que ce n'est pas
Pas un remplaçant généraliste d'Xcode. Le README fourni se limite à une phrase.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : outillage de développement iOS, sans lien avec data ou IA.

