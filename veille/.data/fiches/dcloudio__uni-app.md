---
schema: 1
depot: dcloudio/uni-app
source_readme_sha: 98767193d23f95df
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# dcloudio/uni-app

> **Framework Vue** pour compiler une même application vers mobile, web et mini-programmes.

## Le problème
Maintenir des versions distinctes pour iOS, Android, HarmonyOS, web et chaque mini-programme multiplie le travail.

## Ce que ça fait vraiment
Un seul code Vue vise de nombreuses plateformes, mini-programmes chinois compris.
La branche principale, uni-app x, rend nativement sur mobile.
Le langage uts, proche de TypeScript, se compile en Kotlin, Swift, ArkTS ou JavaScript pour les plugins natifs.

## Comment c'est branché
```mermaid
flowchart TD
  M["src/uni_modules"] --> P["src/pages"]
  C["src/components"] --> P
  M --> U["examples/hello-uts"]
  P --> V["examples/hello-uvue"]
  V --> B["benchmark/"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Écosystème lié à DCloud et documentation en chinois. Les mini-programmes supposent des comptes chez chaque fournisseur.

## Ce que ce n'est pas
Les gains de performance annoncés viennent des mesures de l'éditeur. uni-app et uni-app x sont deux générations distinctes, sur des branches différentes.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : développement mobile multiplateforme centré sur le marché chinois, loin des besoins data.

