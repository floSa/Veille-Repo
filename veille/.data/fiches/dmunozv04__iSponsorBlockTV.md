---
schema: 1
depot: dmunozv04/iSponsorBlockTV
source_readme_sha: 197ac8e0220c18ba
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# dmunozv04/iSponsorBlockTV

> **Un service auto-hébergé qui saute les sponsors** de YouTube sur les télévisions et consoles.

## Le problème
Les extensions qui sautent les sponsors n'existent pas sur les applications de télévision.

## Ce que ça fait vraiment
Se connecte à l'application YouTube TV et passe les segments connus de SponsorBlock ; peut couper le son des publicités.
Compatible Apple TV, Android TV, consoles, Chromecast et Roku.
Un assistant textuel produit la configuration ; l'ajout se fait par découverte locale ou code TV.

## Comment c'est branché
```mermaid
flowchart TD
  main["src/main.py"] --> core["iSponsorBlockTV/main.py"]
  wiz["setup_wizard.py"] --> cfg["config_setup.py"]
  core --> cfg
  core --> ytl["ytlounge.py"]
  core --> dial["dial_client.py"]
  ytl --> api["api_helpers.py"]
```

## Essayer
Aucune commande dans le README : il renvoie au wiki d'installation.

## Coût et pièges
Gratuit, GPL-3.0 ; demande une machine toujours allumée avec accès à youtube.com. Les Shorts sont mal pris en charge.
Dépend d'interfaces YouTube qui peuvent changer.

## Ce que ce n'est pas
Ce n'est pas un bloqueur de publicités réseau.
La coupure du son ne marche pas avec AirPlay vers une autre enceinte.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour le travail : confort domestique, à la rigueur pour ton serveur personnel.

