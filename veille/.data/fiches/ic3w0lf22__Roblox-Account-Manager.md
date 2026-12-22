---
schema: 1
depot: ic3w0lf22/Roblox-Account-Manager
source_readme_sha: e4cc54ead01c1d1d
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [archivé, dernier commit ancien, licence copyleft, mainteneur unique]
verdict: ignorer
---

# ic3w0lf22/Roblox-Account-Manager

> **Gestionnaire Windows** de plusieurs comptes Roblox, pour passer de l'un à l'autre.

## Le problème
Jouer avec plusieurs comptes oblige à se déconnecter et se reconnecter sans cesse.

## Ce que ça fait vraiment
Il enregistre les comptes, chiffre leurs données localement, les trie et les groupe.
Il liste les serveurs d'un jeu, rejoint un serveur et peut ouvrir plusieurs clients si l'option est activée.
Il propose une API web locale et le contrôle des comptes par websocket avec un script côté jeu.

## Comment c'est branché
```mermaid
flowchart TD
  A1["AccountManager.cs"] --> A2["Classes Account"]
  A1 --> A3["Forms"]
  A1 --> A4["Nexus WebsocketServer"]
  A4 --> C2["RAMAccount.lua"]
  A2 --> B1["Resources"]
```

## Essayer
Aucune commande : télécharger l'archive dans les Releases, l'extraire et lancer `RBX Alt Manager.exe`.

## Coût et pièges
Les cookies et liens de connexion donnent le contrôle du compte : ne jamais les partager.
Des antivirus le signalent, et le multi-client peut être jugé malveillant par Roblox. .NET requis.

## Ce que ce n'est pas
Ce n'est pas un outil officiel Roblox.
Il n'est plus maintenu et ne tourne pas sur Mac. L'affirmation d'absence de risque de bannissement vient de l'auteur.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car le dépôt est archivé, manipule des identifiants et n'a aucun rapport avec la data.

