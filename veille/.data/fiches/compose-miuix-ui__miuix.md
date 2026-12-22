---
schema: 1
depot: compose-miuix-ui/miuix
source_readme_sha: 9c74814c30ddf8e8
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: []
verdict: ignorer
---

# compose-miuix-ui/miuix

> **Composants d'interface** Compose Multiplatform inspirés de MIUI, pour développeurs Kotlin.

## Le problème
Reproduire ce style visuel sur plusieurs plateformes demande d'écrire ses propres composants.

## Ce que ça fait vraiment
Modules séparés pour les composants, réglages, icônes, flou, coins arrondis et navigation.
Thèmes clair et sombre, avec couleurs dynamiques Monet via `ThemeController`.
Une application de démonstration et un site de documentation accompagnent la bibliothèque.

## Comment c'est branché
```mermaid
flowchart TD
  C["miuix-core"] --> U["miuix-ui"]
  S["miuix-squircle"] --> U
  U --> P["miuix-preference"]
  U --> N["miuix-nav"]
  B["miuix-blur"] --> G["miuix-glass"]
  U --> E["example/shared"]
```

## Essayer
Dépendance Gradle, sans commande shell :
```bash
# implementation("top.yukonga.miuix.kmp:miuix-ui:<version>")
```

## Coût et pièges
Gratuit ; besoin réel : Kotlin et Gradle. API susceptibles de changer sans préavis.

## Ce que ce n'est pas
Pas une bibliothèque stable ni un kit officiel Xiaomi.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : interfaces mobiles Kotlin, hors de ton champ data / IA.

