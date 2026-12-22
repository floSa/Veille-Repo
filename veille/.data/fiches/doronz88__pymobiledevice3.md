---
schema: 1
depot: doronz88/pymobiledevice3
source_readme_sha: 428e19ccfac3621e
ecrite_le: 2026-12-22
nature: outil
deploiement: pip
prerequis: [version de Python]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# doronz88/pymobiledevice3

> **Outil CLI et API Python** pour piloter iPhone et iPad depuis Windows, Linux ou macOS.

## Le problème
Les outils Apple pour inspecter un appareil iOS sont liés à macOS et peu scriptables.

## Ce que ça fait vraiment
Découverte d'appareils, redirection de ports, syslog, gestion des applications et profils, accès aux fichiers.
Sauvegarde et restauration, mise à jour du firmware, capture réseau, rapports de plantage.
Un pont CDP permet de déboguer Safari et les WebViews avec Chrome DevTools ou Playwright.
Un skill est livré comme plugin Claude Code.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["__main__.py"] --> CLI["cli/"]
  CLI --> SRV["services/"]
  CLI --> REM["remote/"]
  REM --> DTX["dtx/"]
  BON["bonjour.py"] --> REM
  SRV --> RES["resources/"]
```

## Essayer
```bash
python3 -m pip install -U pymobiledevice3
pymobiledevice3 usbmux list
pymobiledevice3 syslog live
pymobiledevice3 apps list
```

## Coût et pièges
Gratuit, sous GPL-3.0 : attention si tu l'intègres dans un produit fermé.
Les outils développeur sur iOS 17 et plus passent par un tunnel à mettre en place.

## Ce que ce n'est pas
Pas un outil de jailbreak selon le README.
Les opérations de firmware et de restauration peuvent effacer l'appareil.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : utile pour automatiser des tests sur appareil réel ou laisser un agent manipuler un iPhone, hors cœur data.

