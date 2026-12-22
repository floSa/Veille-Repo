---
schema: 1
depot: termux/termux-boot
source_readme_sha: 0f69fd0679d8ce01
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# termux/termux-boot

> **Module** Termux qui exécute des scripts au démarrage d'un téléphone Android.

## Le problème
Les services lancés dans Termux ne redémarrent pas après un reboot.

## Ce que ça fait vraiment
Capte l'événement de démarrage et lance, par ordre alphabétique, les scripts placés dans `~/.termux/boot/`.

## Comment c'est branché
```mermaid
flowchart TD
  B["diffusion de démarrage"] --> R["BootReceiver.java"]
  R --> J["BootJobService.java"]
  J --> S["scripts ~/.termux/boot"]
  A["BootActivity.java"] --> M["AndroidManifest.xml"]
  M --> R
```

## Essayer
```bash
mkdir -p ~/.termux/boot/
```
Puis y placer un script appelant `termux-wake-lock` et `sshd`.

## Coût et pièges
Il faut ouvrir l'app une fois, et elle doit être signée avec la même clé que Termux : changer de source oblige à tout réinstaller.

## Ce que ce n'est pas
Pas un gestionnaire de services : ni relance ni supervision.

## Alternatives
termux-services : pour superviser des services, en complément.

## Pour toi
À ignorer, sauf si tu fais tourner un petit serveur de test sur un vieux téléphone.

