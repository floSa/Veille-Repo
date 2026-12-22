---
schema: 1
depot: xoureldeen/Vectras-VM-Android
source_readme_sha: 3db778f183be4c1e
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# xoureldeen/Vectras-VM-Android

> **Application Android** pour lancer des machines virtuelles QEMU sur un téléphone.

## Le problème
Faire tourner un système d'exploitation de bureau sur Android demande d'assembler QEMU et un environnement Linux à la main.

## Ce que ça fait vraiment
Crée et configure des machines virtuelles (mémoire, disques, démarrage).
Embarque un Alpine Linux via PROOT avec un terminal.
Importe et exporte des paquets de ROM, et propose des boutiques de téléchargement.
Accélération 3dfx sur ARM64 et x86_64.

## Comment c'est branché
```mermaid
flowchart TD
  A["app/src"] --> SL["shell-loader/src"]
  A --> TV["terminal-view"]
  TV --> TE["terminal-emulator"]
  A --> Q["qemu/ scripts de build"]
  Q --> FX["3dfx/ wrappers"]
```

## Essayer
```bash
./gradlew :app:assembleRelease
```
Ou installer l'APK depuis les Releases.

## Coût et pièges
Gratuit ; l'édition Play Store est payante et différente. 3 Go de RAM au minimum, 8 Go conseillés.
La compilation demande Java 21, le SDK et le NDK Android.

## Ce que ce n'est pas
Ce n'est pas de la virtualisation aux performances natives.
Les boutiques ne donnent aucun droit sur les systèmes et logiciels tiers téléchargés.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car émuler un PC sur téléphone n'a pas d'usage en data ou MLOps.

