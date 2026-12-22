---
schema: 1
depot: Brazzo978/L.L.E-Legacy-Lockscreen-Effects
source_readme_sha: 01973ea2f2d1eae2
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier]
verdict: ignorer
---

# Brazzo978/L.L.E-Legacy-Lockscreen-Effects

> **Recrée sur Android récent les effets d'écran verrouillé d'anciens téléphones.**

## Le problème
Les effets des anciens Samsung, LG et Sony ont disparu.
Les retrouver demandait jusqu'ici de garder un vieil appareil.

## Ce que ça fait vraiment
Un service d'accessibilité détecte le verrouillage et superpose l'effet choisi.
Atelier de réglage des effets, sans root.
Aucune permission Internet ; les captures restent sur l'appareil.

## Comment c'est branché
```mermaid
flowchart TD
  MAN["AndroidManifest.xml"] --> CTRL["ControlActivity.java"]
  CTRL --> WIZ["SetupWizardActivity.java"]
  MAN --> ACC["ChargingAccessibilityService.java"]
  ACC --> OV["OverlayService.java"]
  OV --> REN["UnlockEffectRenderer.java"]
  CFG["EffectWorkshopConfig.java"] --> REN
  REN --> NAT["ports natifs C"]
```

## Essayer
Aucune commande documentée dans le README : installer l'APK depuis la release officielle et vérifier le SHA-256.

## Coût et pièges
Android 6 et ARM64. L'accessibilité est un accès étendu, et le journal avancé peut contenir des données personnelles.

## Ce que ce n'est pas
Ce n'est pas un écran verrouillé de remplacement complet.
Le comportement varie selon fabricants et mises à jour.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : personnalisation de téléphone, sans lien avec ton travail.

