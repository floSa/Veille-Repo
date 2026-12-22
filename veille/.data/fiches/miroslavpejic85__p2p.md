---
schema: 1
depot: miroslavpejic85/p2p
source_readme_sha: 5d588dd657d017d3
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [dernier commit ancien, matière insuffisante]
verdict: ignorer
---

# miroslavpejic85/p2p

> Bureau à distance et messagerie pair à pair pour Windows, via le protocole UDT.

## Le problème
Prendre la main sur un PC distant sans service payant.

## Ce que ça fait vraiment
Deux pairs échangent leurs adresses, se connectent, puis envoient des messages ou contrôlent le bureau.
Interface WinForms, tunnel UDT, classes de chiffrement AES.

## Comment c'est branché
```mermaid
flowchart TD
  F["Form1.cs"] --> U["UdtSharpLib"]
  U --> C["Cryptography"]
  F --> D["StreamingDesktop"]
  D --> S["StreamingLibrary"]
  F --> FN["Functions.cs"]
```

## Essayer
Aucune commande documentée : compiler, lancer `p2p.exe` en administrateur sur les deux PC et échanger les adresses.

## Coût et pièges
Gratuit, MIT. Exécutable non signé, signalé par des antivirus selon l'auteur, et droits administrateur requis.

## Ce que ce n'est pas
Pas un équivalent complet de TeamViewer.
La sécurité n'est pas documentée ni auditée d'après le README.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer : outil Windows peu documenté et ancien, à ne pas exposer sur un réseau sérieux.

