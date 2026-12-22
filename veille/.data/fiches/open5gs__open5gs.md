---
schema: 1
depot: open5gs/open5gs
source_readme_sha: 920bedb1d035af5a
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft, matière insuffisante]
verdict: ignorer
---

# open5gs/open5gs

> **Implémentation** libre d'un cœur de réseau 4G et 5G, pour ingénieurs télécoms et laboratoires.

## Le problème
Monter un réseau mobile privé ou d'essai exige normalement un cœur de réseau propriétaire.

## Ce que ça fait vraiment
D'après le code, chaque fonction réseau (AMF, SMF, PCF, MME, SGW-C) est un démon de `src/`.
Les bibliothèques de `lib/` gèrent les interfaces HTTP 5G, NAS et GTP.
Chaque démon lit sa configuration YAML, et une interface web gère les abonnés.

## Comment c'est branché
```mermaid
flowchart TD
  CFG["configs/open5gs"] --> AMF["src/amf"]
  SBI["lib/sbi"] --> AMF
  SBI --> SMF["src/smf"]
  NAS["lib/nas"] --> AMF
  NAS --> MME["src/mme"]
  GTP["lib/gtp"] --> SMF
  WUI["webui/"] --> CFG
```

## Essayer
Aucune commande dans le README, qui renvoie à la documentation sur open5gs.org.

## Coût et pièges
Gratuit, mais il faut du matériel radio ou un simulateur pour un essai réel, et des compétences télécoms.

## Ce que ce n'est pas
Ce n'est pas une station de base radio.
Le README est presque vide : cette fiche repose sur l'architecture tirée du code. La licence est AGPL.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, sauf projet de données sur réseau mobile privé, car le domaine est purement télécom.

