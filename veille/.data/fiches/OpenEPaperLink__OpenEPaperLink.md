---
schema: 1
depot: OpenEPaperLink/OpenEPaperLink
source_readme_sha: 78a9a094d8e66b0b
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier]
verdict: surveiller
---

# OpenEPaperLink/OpenEPaperLink

> **Firmware** alternatif pour réutiliser des étiquettes électroniques e-paper de rayon, pour bricoleurs.

## Le problème
Les étiquettes e-paper récupérées dépendent d'un système propriétaire.

## Ce que ça fait vraiment
Un point d'accès à base d'ESP32 avec interface web envoie des contenus aux étiquettes par radio. Les étiquettes interrogent le point d'accès environ toutes les 40 secondes et reçoivent les données par blocs vérifiés.

## Comment c'est branché
```mermaid
flowchart TD
  WEB["ESP32_AP-Flasher/data"] --> AP["ESP32_AP-Flasher/src"]
  AP --> PR["oepl-proto.h"]
  TAG["ARM_Tag_FW TLSR"] --> PR
  PR --> RA["oepl-radio-v2.h"]
  TF["Tag_Flasher"] --> BIN["binaries/Tag"]
  TAG --> BIN
```

## Essayer
```bash
make clean
```
Seule commande citée ; la procédure d'installation est dans le Wiki.

## Coût et pièges
Matériel à acheter (étiquettes, ESP32, programmateur). Cartes fragiles, et le README est en grande partie obsolète selon ses auteurs.

## Ce que ce n'est pas
Pas un produit clé en main ni garanti. Ne fonctionne qu'avec les étiquettes prises en charge.

## Alternatives
non documenté

## Pour toi
À surveiller pour un affichage de métriques maison très basse consommation ; sinon sans intérêt MLOps.

