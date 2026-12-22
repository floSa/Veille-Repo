---
schema: 1
depot: piotrmocko/mzd-v74-tweaks
source_readme_sha: 7a038fb9fcce201e
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence à vérifier]
verdict: ignorer
---

# piotrmocko/mzd-v74-tweaks

> **Installeur USB** de personnalisations pour l'écran Mazda Connect de première génération.

## Le problème
Modifier le système multimédia d'origine demandait des manipulations en ligne de commande.

## Ce que ça fait vraiment
26 réglages : thèmes, icônes, navigation Android Auto ou CarPlay sur l'affichage tête haute, jeux à l'arrêt.
Peut aussi débloquer le tactile en roulant et passer les avertissements de sécurité.
Sauvegarde et restaure `/jci` depuis la clé USB.
Chaque réglage a son manifeste et ses scripts.

## Comment c'est branché
```mermaid
flowchart TD
A1["usb/autorun.sh"] --> A2["usb/installer.sh"]
A2 --> A3["usb/lib"]
A2 --> A4["usb/ui/app.js"]
A3 --> B1["usb/tweaks"]
B1 --> B2["src/mazda/patches"]
C1["tools/validate.py"] --> B1
```

## Essayer
Aucune commande : extraire le zip à la racine d'une clé FAT32 et la brancher, contact sur ACC.

## Coût et pièges
Firmware `74.00.324` exactement ; faire d'abord la sauvegarde JCI (20 à 30 minutes).
Risque pour le système du véhicule et la garantie ; certaines options touchent à la sécurité de conduite.

## Ce que ce n'est pas
Pas un outil Mazda officiel.
Incompatible avec les anciens firmwares et MZD-AIO.

## Alternatives
Aucune nommée comme remplaçant : MZD-AIO doit être retiré avant usage.

## Pour toi
Ignorer, car c'est une modification de véhicule sans lien avec la data ou l'IA.

