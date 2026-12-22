---
schema: 1
depot: pa-jesusf/KikoFlu
source_readme_sha: 27d359f77a4f752f
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# pa-jesusf/KikoFlu

> **Lecteur audio multiplateforme** pour œuvres doujin, relié à un serveur Kikoeru.

## Le problème
Écouter sa collection hébergée demande une interface web peu confortable, sans lecture en arrière-plan ni sous-titres flottants.

## Ce que ça fait vraiment
Client Flutter avec cache, téléchargements, lecture en arrière-plan, sous-titres de nombreux formats avec traduction en direct, sous-titres flottants, recherche par étiquettes et multi-comptes.

## Comment c'est branché
```mermaid
flowchart TD
  PUB["pubspec.yaml"] --> MN["lib/main.dart"]
  MN --> LS["lib/src"]
  L10["lib/l10n"] --> LS
  JAM["just_audio_media_kit"] --> LS
  LS --> AND["android"]
  LS --> IOS["ios"]
  TST["test"] --> LS
```

## Essayer
```bash
git clone https://github.com/pa-jesusf/KikoFlu.git
cd KikoFlu
flutter pub get
flutter build linux --release
```

## Coût et pièges
Gratuit. Il faut un serveur Kikoeru ou le service asmr.one. Flutter 3.44.1 ou plus ; l'IPA iOS n'est pas signé.

## Ce que ce n'est pas
Ce n'est ni le serveur ni une source de contenu. La traduction en mode LLM dépend d'un service dont le coût n'est pas détaillé.

## Alternatives
- Kikoeru : le serveur auto-hébergé auquel il se connecte, pas un substitut.

## Pour toi
À ignorer : lecteur de niche pour un catalogue audio, sans lien avec la data ou le ML.

