---
schema: 1
depot: nomi-san/parsec-vdd
source_readme_sha: b953b150a59779fa
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# nomi-san/parsec-vdd

> **Écrans virtuels Windows** via le pilote Parsec, sans l'application Parsec, pour streaming et machines sans moniteur.

## Le problème
Une machine Windows sans écran, VM cloud GPU comprise, n'offre pas de bureau exploitable à la capture et aux outils graphiques.

## Ce que ça fait vraiment
L'application ParsecDisplay ajoute et retire des écrans depuis la barre système et règle résolution, fréquence et orientation, jusqu'à 4K 240 Hz. Un en-tête C/C++ unique permet de piloter le pilote par IOCTL.

## Comment c'est branché
```mermaid
flowchart TD
  prog["app/Program.cs"] --> win["app/MainWindow.xaml.cs"]
  prog --> cli["app/CLI.cs"]
  win --> ctl["app/Vdd/Controller.cs"]
  cli --> ctl
  ctl --> core["app/Vdd/Core.cs"]
  core --> dev["app/Device.cs"]
  demo["core/vdd-demo.cc"] --> hdr["core/parsec-vdd.h"]
```

## Essayer
```bash
.\parsec-vdd-0.45.0.0.exe /S
start /wait .\nefconw.exe --install-driver --inf-path ".\driver\mm.inf"
```

## Coût et pièges
Gratuit, droits administrateur pour le pilote. Incompatible avec le mode confidentialité de Parsec ; rien ne tourne avant ouverture de session.

## Ce que ce n'est pas
Pas un pilote écrit par ce projet : il est fourni par Parsec. Pas de HDR.

## Alternatives
- itsmikethetech/Virtual-Display-Driver : prend en charge le HDR.
- MolotovCherry/virtual-display-rs : très ajustable, mais non signé.

## Pour toi
À ignorer, sauf si tu pilotes des VM Windows GPU sans écran qui exigent un bureau actif.

