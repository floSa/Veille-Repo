---
schema: 1
depot: bol-van/zapret-win-bundle
source_readme_sha: 3d4443759e4f2e8f
ecrite_le: 2026-12-23
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée]
verdict: ignorer
---

# bol-van/zapret-win-bundle

> **Paquet Windows réunissant zapret et zapret2 pour contourner le filtrage réseau par inspection.**

## Le problème
Sous Windows, il manque iptables et NFQUEUE : faire tourner zapret demande un pilote de capture, un environnement shell et des scripts de lancement assemblés à la main.

## Ce que ça fait vraiment
Le dépôt livre `winws.exe` et `winws2.exe`, qui modifient les paquets interceptés par le pilote WinDivert puis les réinjectent.
Des fichiers `.cmd` lancent des stratégies d'exemple ou installent un service Windows.
`blockcheck` teste les méthodes de contournement qui fonctionnent sur la connexion. Un cygwin minimal permet d'exécuter ces scripts shell.

## Comment c'est branché
```mermaid
flowchart TD
    T["Trafic Windows"] --> D["WinDivert64.sys"]
    P["preset1_example.cmd / preset2_example.cmd"] --> W["winws.exe / winws2.exe"]
    D --> W
    L["zapret-antidpi.lua"] --> W
    W --> T
    B["blockcheck.cmd"] --> C["cygwin"]
```

## Essayer
Aucune commande à copier dans le README : on lance les fichiers fournis, par exemple `preset1_example.cmd` ou `blockcheck\blockcheck.cmd`, en administrateur.

## Coût et pièges
Gratuit, mais droits administrateur requis. Les antivirus peuvent signaler WinDivert. ARM64 impose le mode testsigning, et certaines configurations demandent de désactiver le démarrage sécurisé.
Aucune licence déclarée. Les scripts `service*.cmd` doivent être modifiés avant usage.

## Ce que ce n'est pas
Pas une solution en un clic : le README précise qu'il n'y a ni stratégie prête ni bouton, et qu'il faut comprendre zapret.
Ni un VPN ni un outil d'anonymat.

## Alternatives
- zapret : dépôt principal de la première génération, pour le code et la documentation.
- zapret2 : dépôt principal de la seconde génération.

## Pour toi
À ignorer pour un profil data ou IA : outil réseau Windows très spécialisé, dont le pilote et les réglages système ajoutent un risque sans lien avec ton métier.

