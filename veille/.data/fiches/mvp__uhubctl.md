---
schema: 1
depot: mvp/uhubctl
source_readme_sha: 6c50969419bad88f
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier]
verdict: surveiller
---

# mvp/uhubctl

> **Utilitaire pour couper et rallumer l'alimentation de ports USB sur hubs compatibles.**

## Le problème
Un périphérique USB bloqué oblige à le débrancher à la main.
À distance, c'est impossible.

## Ce que ça fait vraiment
Il liste les hubs à commutation par port et pilote chacun : `off`, `on`, `cycle`, `toggle`.
Sous Linux 6.0 et plus, il utilise l'interface du noyau.
Le README tient une liste de matériels compatibles.

## Comment c'est branché
```mermaid
flowchart TD
  mk["Makefile"] --> c["uhubctl.c"]
  ver["VERSION"] --> c
  udev["52-usb.rules"] --> c
  c --> hub["Hub USB intelligent"]
  rd["README.md"] --> hub
```

## Essayer
```bash
sudo apt install uhubctl
sudo uhubctl
sudo uhubctl -a off -p 2
```

## Coût et pièges
Peu de hubs coupent réellement le courant par port ; vérifier la liste avant d'acheter.
Couper un port intégré peut désactiver clavier ou souris.

## Ce que ce n'est pas
La commutation ne fonctionne pas sous Windows.
Certains hubs coupent les données mais pas la tension.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : utile pour redémarrer à distance une sonde ou un Raspberry Pi d'un banc de test, sinon sans objet.

