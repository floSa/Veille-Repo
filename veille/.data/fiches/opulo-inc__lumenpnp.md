---
schema: 1
depot: opulo-inc/lumenpnp
source_readme_sha: 6b849178d98bc5e3
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [service tiers]
cout: payant
maturite: utilisable
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# opulo-inc/lumenpnp

> **Machine de placement de composants électroniques en matériel libre**, pour petites séries de cartes.

## Le problème
Poser à la main des composants sur des circuits imprimés est lent et source d'erreurs.

## Ce que ça fait vraiment
Publie les plans FreeCAD, les cartes KiCad, la nomenclature et la configuration OpenPnP de la machine.
Des alimenteurs compatibles ont leur dépôt séparé.
Les exports (STL, schémas PDF, binaires) sont joints aux releases.

## Comment c'est branché
```mermaid
flowchart TD
  AS["src/assembly.FCStd"] --> FD["src/FDM"]
  AS --> OT["src/OTS"]
  MB["mobo.kicad_sch"] --> LB["lib/kicad"]
  CH["src/CHA"] --> MB
  OP["openpnp/machine.xml"] --> VS["vision-settings.xml"]
  BOM["bom.json"] --> OT
```

## Essayer
Aucune commande documentée ; le README renvoie au wiki.

## Coût et pièges
Matériel à acheter auprès d'Opulo ou à construire soi-même, pièces imprimées en 3D. Licence non identifiée par GitHub.

## Ce que ce n'est pas
Pas un logiciel : le pilotage passe par OpenPnP. La construction maison demande du temps et des compétences mécaniques et électroniques.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer pour la data ou l'IA : projet d'atelier électronique, pertinent seulement si tu fabriques des cartes.

