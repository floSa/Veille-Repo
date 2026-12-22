---
schema: 1
depot: masonr/yet-another-bench-script
source_readme_sha: 2f6324ab30cf6531
ecrite_le: 2026-12-22
nature: outil
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# masonr/yet-another-bench-script

> **Script shell qui mesure disque, réseau et processeur** d'un serveur Linux sans installation.

## Le problème
Comparer des serveurs loués demande d'installer et lancer plusieurs outils de mesure, souvent avec des droits root.

## Ce que ça fait vraiment
Lance fio (disque), iperf3 (réseau) et Geekbench (processeur et mémoire).
Utilise des binaires portables si fio ou iperf3 sont absents, sans privilèges.
Sort un JSON, écrit dans un fichier ou envoyé à une URL.
Des options désactivent chaque test.

## Comment c'est branché
```mermaid
flowchart TD
  README["README.md"] --> Y["yabs.sh"]
  CR["bin/cross-compile.sh"] --> BIN["binaires fio et iperf3"]
  CO["bin/compile.sh"] --> BIN
  BIN --> Y
  Y --> GB["Geekbench"]
  Y --> JSON["sortie JSON"]
```

## Essayer
```bash
curl -sL yabs.sh | bash
wget -qO- yabs.sh | bash
curl -sL yabs.sh | bash -s -- -flags
```

## Coût et pièges
Gratuit (WTFPL). Les tests réseau saturent le lien et consomment beaucoup de bande passante (`-r` réduit, `-i` désactive). `curl | bash` exécute du code distant et des binaires téléchargés : lire le script avant.

## Ce que ce n'est pas
Ce n'est pas un banc d'essai de GPU ni un outil de supervision continue.
Les résultats Geekbench sont publiés sur une page web.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller : pratique pour comparer des VM avant d'y déployer, inutile pour évaluer un GPU.

