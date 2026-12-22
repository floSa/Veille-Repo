---
schema: 1
depot: kododake/AABrowser
source_readme_sha: fdd31dc42c849c6f
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, télémétrie]
verdict: ignorer
---

# kododake/AABrowser

> **Navigateur web** pour écrans Android Auto, destiné aux passagers ou au véhicule à l'arrêt.

## Le problème
Android Auto n'offre pas de navigateur généraliste. Impossible de consulter un site ou une vidéo sur l'écran de la voiture à l'arrêt.

## Ce que ça fait vraiment
Application Android native fondée sur WebView : onglets, favoris, page de démarrage à six tuiles, mode bureau ou mobile, mise à l'échelle, vidéo protégée Widevine L3. Aucun blocage de publicités.

## Comment c'est branché
```mermaid
flowchart TD
  MA["MainActivity.kt"] --> TM["TabManager.kt"]
  MA --> UI["BrowserUIManager.kt"]
  MA --> PR["BrowserPreferences.kt"]
  TM --> WV["ConfiguredWebView.kt"]
  UI --> NAV["NavigationManager.kt"]
  NAV --> WV
  MA --> UM["UmamiTracker.kt"]
```

## Essayer
Aucune commande documentée : installer l'APK des releases ou via Obtainium, puis activer « Sources inconnues » dans les paramètres développeur d'Android Auto.

## Coût et pièges
Gratuit, mais Android 15 minimum. Une instance Umami auto-hébergée reçoit l'ouverture de l'application et sa version avec un identifiant aléatoire. Des sites imitent le projet : n'utiliser que ce dépôt.

## Ce que ce n'est pas
Ce n'est pas un outil à utiliser en conduisant : l'auteur le demande explicitement. Ce n'est pas non plus un navigateur avec bloqueur de publicités.

## Alternatives
Aucune vraie alternative comparée ; l'auteur cite son autre projet AA Anything pour projeter d'autres applications.

## Pour toi
À ignorer : gadget automobile sans rapport avec la data ou le ML, avec un enjeu de sécurité routière.

