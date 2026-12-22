---
schema: 1
depot: Aglglg/No-Reload-Mod-Manager
source_readme_sha: 3962ed6711f8ca58
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# Aglglg/No-Reload-Mod-Manager

> **Gestionnaire de mods** pour jeux XXMI ou 3dmigoto qui change de skin sans recharger.

## Le problème
Changer de mod impose un rechargement du jeu et une gestion manuelle des dossiers.

## Ce que ça fait vraiment
Application Flutter : groupes de mods, raccourcis, manettes XInput, sauvegarde d'état.
Modifie les fichiers `.ini` avec des blocs `if-endif` via une bibliothèque C++, avec sauvegarde préalable.
Simule touches et mouvements de souris pour changer de mod en direct.

## Comment c'est branché
```mermaid
flowchart TD
  main["lib/main.dart"] --> tabs["lib/tabs"]
  tabs --> mm["mod_manager.dart"]
  mm --> ini["ini_handler_bridge.dart"]
  ini --> ih["IniHandler.cpp"]
  tabs --> hk["hotkey_handler.dart"]
  hk --> kp["keypress_simulator_manager.dart"]
  kp --> wine["lib/linux_wine_helper"]
```

## Essayer
Aucune commande : télécharger l'installateur, le lancer, puis Alt+W en jeu et vérifier le chemin Mods.

## Coût et pièges
Usage à vos risques, responsabilité des comptes exclue. Certains antivirus signalent le binaire. Les `.ini` des mods sont modifiés ; utiliser le Restorer avant de les redistribuer.

## Ce que ce n'est pas
Ce n'est pas un chargeur de mods : il faut XXMI ou 3dmigoto.
Il ne protège pas contre une sanction du jeu.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : outil de personnalisation de jeux, hors data et IA.

