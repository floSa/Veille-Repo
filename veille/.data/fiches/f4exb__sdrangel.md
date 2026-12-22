---
schema: 1
depot: f4exb/sdrangel
source_readme_sha: 1c424b5a20c3a521
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# f4exb/sdrangel

> Interface Qt de radio logicielle et d'analyse de signaux pour divers matériels SDR.

## Le problème
Recevoir, démoduler ou émettre avec plusieurs boîtiers radio exige un logiciel commun.

## Ce que ça fait vraiment
Des plugins sources lisent les flux des boîtiers, `sdrbase/dsp` les traite et les distribue aux démodulateurs.
Une interface Qt ou une API web pilote le cœur, y compris en mode serveur sans écran.
Des modules `modem*` fournissent les décodeurs numériques.

## Comment c'est branché
```mermaid
flowchart TD
  DEV["devices"] --> SS["plugins/samplesource"]
  SS --> BASE["sdrbase/dsp"]
  BASE --> CRX["plugins/channelrx"]
  CTX["plugins/channeltx"] --> BASE
  BASE --> SK["plugins/samplesink"]
  GUI["sdrgui/gui"] --> BASE
  HTTP["httpserver"] --> BASE
```

## Essayer
Aucune commande documentée dans le README, qui renvoie au wiki et aux releases.

## Coût et pièges
Gratuit, GPL-3.0. Il faut un matériel SDR ; OpenGL 3.0 ou plus pour l'interface.

## Ce que ce n'est pas
Pas un simple lecteur radio : la prise en main suppose des notions de traitement du signal.
L'émission est soumise à la réglementation locale.

## Alternatives
- SDRangelcli : pour piloter à distance une instance, en complément.
- SDRangel-Docker : pour construire et lancer en conteneur.

## Pour toi
À ignorer : domaine radio, hors data et IA sauf projet de signal précis.

