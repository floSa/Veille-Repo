---
schema: 1
depot: Seralyth/Seralyth-Menu
source_readme_sha: 3dbdede536bd9c0d
ecrite_le: 2026-12-23
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft, archivé, télémétrie]
verdict: ignorer
---

# Seralyth/Seralyth-Menu

> **Menu** de mods communautaire pour le jeu Gorilla Tag, destiné aux joueurs et aux moddeurs.

## Le problème
Selon le README, la scène de modding de Gorilla Tag s'est refermée derrière des paiements et du code obfusqué.
Ce menu en propose une version au code ouvert.

## Ce que ça fait vraiment
Greffon `.dll` pour Gorilla Tag, issu d'un fork d'ii's Stupid Menu, qui regroupe plus de mille mods selon le projet.
Il contacte des serveurs de Seralyth pour la télémétrie, l'administration, la synthèse vocale et le système d'amis.
Un mod d'assistant IA, à activer, envoie des requêtes à text.pollinations.ai.
La compatibilité est documentée pour Windows, macOS et Linux ; les vidéos ne fonctionnent pas sous macOS ni Linux.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  SRC["Code source et Directory.Build.props"] --> DLL["Seralyth-Menu.dll"]
  DLL --> PLG["Dossier plugins"]
  PLG --> JEU["Gorilla Tag"]
  JEU --> SRV["menu.seralyth.software"]
  JEU --> IA["text.pollinations.ai"]
```

## Essayer
Aucune commande documentée. Le README indique de télécharger la dernière version, de déposer `Seralyth-Menu.dll` dans le dossier plugins, puis de lancer Gorilla Tag. Depuis les sources : ajuster `Directory.Build.props` puis compiler avec `Ctrl + Shift + B`.

## Coût et pièges
Gratuit, avec dons possibles ; il faut posséder le jeu et disposer d'un dossier de greffons.
Le menu envoie des données à des serveurs tiers, dont un usage administratif : lire la politique de confidentialité. Le dépôt est archivé.

## Ce que ce n'est pas
Ce n'est pas un produit affilié à Gorilla Tag ou à Another Axiom, ni approuvé par eux.
Les noms, logos et visuels Seralyth ne sont pas couverts par la licence GPL-3.0.
Le README ne dit rien des risques de sanction en partie en ligne.

## Alternatives
Aucune alternative proposée ; le README cite seulement ii's Stupid Menu comme projet d'origine.

## Pour toi
À ignorer : c'est un menu de mods de jeu, archivé et bavard sur le réseau, sans apport pour un travail data, IA ou MLOps.

