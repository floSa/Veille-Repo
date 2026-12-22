---
schema: 1
depot: Facepunch/Facepunch.Steamworks
source_readme_sha: f74c7e9be93c677a
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# Facepunch/Facepunch.Steamworks

> **Enveloppe C# du SDK Steamworks** pour les développeurs de jeux Unity ou .NET.

## Le problème
Les liaisons C# existantes de Steamworks exposent des fonctions brutes, réclament une DLL tierce ou traînent des licences restrictives.

## Ce que ça fait vraiment
Offre une API objet : amis, succès, serveurs, voix, authentification, Workshop, Steam Cloud, inventaire.
Appels asynchrones et événements C#, côté client comme serveur, sur Windows, Linux et MacOS.
Un générateur lit `steam_api.json` pour produire les interfaces.

## Comment c'est branché
```mermaid
flowchart TD
  SDK["steam_api.json"] --> PR["Generator/Program.cs"]
  PR --> GI["Generated/Interfaces"]
  CL["SteamClient.cs"] --> WR["SteamFriends.cs SteamUgc.cs"]
  SV["SteamServer.cs"] --> WR
  WR --> GI
  GI --> SI["Classes/SteamInternal.cs"]
  SI --> DLL["steam_api64.dll"]
```

## Essayer
Aucune commande documentée. Le README montre l'initialisation en C# : `SteamClient.Init( 4000 );`, avec l'appid de votre jeu.

## Coût et pièges
Client Steam ouvert et appid requis, sinon l'initialisation lève une exception. Projet .NET, sans lien avec Python.

## Ce que ce n'est pas
Pas le SDK Steam : la DLL native de Valve reste nécessaire. Aucune utilité hors d'un jeu ou d'une application distribuée par Steam.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer pour un profil data ou IA : c'est de l'intégration de plateforme de jeu, sans rapport avec ton travail.

