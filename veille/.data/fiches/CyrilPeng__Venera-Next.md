---
schema: 1
depot: CyrilPeng/Venera-Next
source_readme_sha: a0b919d7d6ce96e7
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

# CyrilPeng/Venera-Next

> **Lecteur de bandes dessinées** Flutter multiplateforme à sources extensibles en JavaScript, pour lecteurs.

## Le problème
Suivre des séries, lire des fichiers locaux et synchroniser sa progression entre appareils avec une seule application.

## Ce que ça fait vraiment
Lit dossiers d'images, CBZ, 7Z, PDF et EPUB illustrés ; défilement continu entre chapitres, mode TV et encre électronique.
Des extensions JavaScript fournies par l'utilisateur ajoutent des sources en ligne.
WebDAV synchronise réglages et progression, sauvegarde les fichiers ou lit une bibliothèque sur NAS.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["lib/main.dart"] --> RUN["lib/app_runtime"]
  RUN --> FND["lib/foundation"]
  RUN --> FEA["lib/features"]
  FEA --> NET["lib/network"]
  NET --> RH["packages/rhttp"]
  FEA --> NATV["packages/venera_native"]
  FEA --> WV["desktop_webview_window"]
```

## Essayer
```bash
winget install --id CyrilPeng.VeneraNext --exact
```
Sinon, installer l'APK, l'ipa, le DMG ou le paquet Linux depuis la dernière version stable.

## Coût et pièges
Gratuit, GPL-3.0. Aucune source fournie : à configurer soi-même, dans un cadre légal.
Linux exige glibc 2.35 ; la version HarmonyOS est en test et non signée.

## Ce que ce n'est pas
Pas un catalogue de mangas ni un service d'hébergement.
Les EPUB textuels, PDF chiffrés et MOBI ne sont pas pris en charge.

## Alternatives
- Venera : le projet d'origine, si tu ne veux pas des ajouts de cette branche.

## Pour toi
À ignorer en data / IA : c'est une application de lecture, sans lien avec ton travail.

