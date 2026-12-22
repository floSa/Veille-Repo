---
schema: 1
depot: 1372Slash/Zenith
source_readme_sha: 7f8fed1706250f48
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# 1372Slash/Zenith

> **Application Android de bien-être numérique qui freine le défilement compulsif.**

## Le problème
Les réseaux et le défilement sans fin grignotent le temps de concentration.
Les limites natives se contournent d'un geste.

## Ce que ça fait vraiment
Surveille l'usage des applications et sites, impose pauses, délais, limites et plannings.
Ajoute Pomodoro, mode coucher, alarmes, séries et niveaux.
La variante « store » retire la permission Internet ; la variante « full » vérifie les mises à jour sur GitHub.

## Comment c'est branché
```mermaid
flowchart TD
  CAT["libs.versions.toml"] --> BLD["app/build.gradle.kts"]
  ROOT["settings.gradle.kts"] --> BLD
  BLD --> SRC["app/src - Kotlin"]
  SRC --> SCH["app/schemas"]
  BLD --> PRO["proguard-rules.pro"]
  FL["fastlane/metadata"] --> STORE["fiches store"]
```

## Essayer
Aucune commande documentée : cloner, ouvrir dans Android Studio Ladybug ou plus récent et lancer sur un appareil physique.

## Coût et pièges
Gratuit ; permissions étendues (usage, superposition, liste des applications, accessibilité en option).
Android peut tuer le service sans exemption d'optimisation de batterie.

## Ce que ce n'est pas
Pas un contrôle parental infaillible.
Pas disponible sur iOS.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer côté technique ; éventuellement un outil personnel de concentration, sans lien avec la data.

