---
schema: 1
depot: Flowseal/zapret-discord-youtube
source_readme_sha: 97db646b7e189781
ecrite_le: 2026-12-23
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier]
verdict: ignorer
---

# Flowseal/zapret-discord-youtube

> **Scripts Windows** appliquant des stratégies zapret pour rétablir Discord et YouTube filtrés.

## Le problème
Certains fournisseurs d'accès filtrent ou ralentissent Discord et YouTube par inspection des paquets (DPI).
Configurer le moteur zapret à la main demande de connaître ses paramètres.

## Ce que ça fait vraiment
Des fichiers `general*.bat` lancent `winws.exe`, qui agit sur le trafic via le pilote WinDivert.
`service.bat` installe une stratégie en service Windows, gère les listes de domaines et d'IP, et lance diagnostics et tests.
Plusieurs stratégies sont fournies : il faut les essayer jusqu'à en trouver une qui marche.

## Comment c'est branché
```mermaid
flowchart TD
  U((Utilisateur)) --> S[service.bat]
  U --> G[general.bat]
  S --> G
  G --> W[winws.exe]
  W --> D[WinDivert64.sys]
  L[lists/ipset-all.txt] --> W
  S --> T[utils/targets.txt]
```

## Essayer
Le README décrit un usage sans ligne de commande : télécharger la release, décompresser dans un chemin sans caractères spéciaux, puis lancer le gestionnaire.
```bash
service.bat
```

## Coût et pièges
Gratuit, Windows uniquement. Installe un pilote et un service, et des antivirus ou anti-triche peuvent réagir à WinDivert.
Les stratégies cessent parfois de fonctionner. La légalité du contournement dépend du pays.

## Ce que ce n'est pas
Pas un VPN : il n'anonymise rien et ne change pas l'adresse IP.
Pas une solution garantie, et il ne répare pas les services qui bloquent eux-mêmes un pays.
La documentation est en russe.

## Alternatives
- bol-van/zapret-win-bundle : le moteur d'origine, pour qui veut composer ses propres réglages.

## Pour toi
Ignorer : c'est un contournement de filtrage réseau sous Windows, sans lien avec un travail data, IA ou MLOps.

