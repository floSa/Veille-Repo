---
schema: 1
depot: Kyosee/VeneraX
source_readme_sha: 7273450ed8caee39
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

# Kyosee/VeneraX

> **Lecteur de bandes dessinées multiplateforme extensible, fork de Venera.**

## Le problème
Lire et synchroniser des bandes dessinées locales et en ligne sur plusieurs appareils demande souvent plusieurs applications.

## Ce que ça fait vraiment
Lit des sources via des scripts d'extension JavaScript et des PDF locaux.
Synchronise par WebDAV, suit les mises à jour et télécharge en arrière-plan.
Traduction IA expérimentale : OCR local, puis envoi du texte à un LLM configuré par l'utilisateur.

## Comment c'est branché
```mermaid
flowchart TD
  main["lib/main.dart"] --> pages["lib/pages"]
  pages --> comps["lib/components"]
  pages --> found["lib/foundation"]
  found --> net["lib/network"]
  ocr["native/ocr - Rust"] --> found
  pkgs["packages/webdav_client"] --> found
```

## Essayer
```bash
flutter pub get
flutter build apk
flutter build linux
```

## Coût et pièges
Gratuit. La traduction peut coûter des appels à un LLM. Android exige sa propre clé de signature pour compiler. Le développement est annoncé comme piloté par IA.

## Ce que ce n'est pas
Ce n'est pas une bibliothèque de contenus : aucune source n'est fournie. La légalité des extensions ajoutées revient à l'utilisateur.

## Alternatives
- venera-app/venera : le projet d'origine.

## Pour toi
Ignorer, car c'est un lecteur de loisir ; seul le pipeline OCR puis LLM peut intéresser par curiosité.

