---
schema: 1
depot: The412Banner/winlator-contents
source_readme_sha: f8b4e2841565e482
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# The412Banner/winlator-contents

> **Catalogue JSON** de composants téléchargeables (Wine, Proton, DXVK, Box64) pour clients Winlator Android.

## Le problème
Les clients de la famille Winlator ont besoin de savoir quels composants existent et où les télécharger.
Sans index central, chacun maintient ses liens à la main.

## Ce que ça fait vraiment
`contents.json` liste les composants avec type, version et URL ; `wrappers.json` liste les wrappers graphiques avec somme MD5 et numéro de version servant de signal de mise à jour.
Les binaires ne sont pas dans le dépôt : ils sont publiés comme fichiers de release, surtout sur The412Banner/Nightlies.
Le dépôt héberge aussi les releases de l'application DroidDeck, dont le code est privé.

## Comment c'est branché
```mermaid
flowchart TD
  BB["linuxfs/build-base.sh"] --> LJ["linuxfs.json"]
  BP["desktop/build-pkg.sh"] --> DJ["desktop.json"]
  PK["desktop/base-packages.txt"] --> BP
  CJ["contents.json"] --> WJ["wrappers.json"]
  MC["steamlite/agent-src/main.cpp"] --> LJ
```

## Essayer
Aucune commande d'installation documentée : on consomme l'URL brute de `contents.json` depuis une application cliente.

## Coût et pièges
Gratuit. Aucune licence déclarée ; les binaires viennent de plusieurs auteurs tiers.
Le runtime Linux de DroidDeck pèse environ 790 Mo au premier lancement.

## Ce que ce n'est pas
Ce n'est ni un émulateur ni un client Winlator.
Ce n'est pas le code source de DroidDeck, ni un dépôt de binaires vérifiés par les éditeurs d'origine.

## Alternatives
- The412Banner/Nightlies : héberge les archives elles-mêmes, à consulter pour télécharger à la main.

## Pour toi
Ignorer : c'est un index pour le jeu Windows sur Android, sans rapport avec la data, l'IA ou le MLOps.

