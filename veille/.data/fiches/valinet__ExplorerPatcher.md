---
schema: 1
depot: valinet/ExplorerPatcher
source_readme_sha: a9efbaab97cf9434
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# valinet/ExplorerPatcher

> **Modification** du shell Windows qui redonne barre des tâches et menu Démarrer façon Windows 10.

## Le problème
Windows impose sa barre des tâches, son menu Démarrer et son Alt+Tab, avec peu de réglages natifs.
Revenir au comportement de Windows 10 n'est pas proposé par le système.

## Ce que ça fait vraiment
Un installateur arrête `explorer.exe`, copie les fichiers puis applique les correctifs au shell.
Une fenêtre « Propriétés » permet de choisir le style de barre, de menu Démarrer et d'Alt+Tab.
Le programme intègre aussi un volet météo et un mécanisme de mise à jour.
La désinstallation passe par les Propriétés, le Panneau de configuration ou `ep_setup.exe /uninstall`.

## Comment c'est branché
```mermaid
flowchart TD
  U["Utilisateur"] --> S["ep_setup.c"]
  S --> P["dllmain.c"]
  U --> G["GUI.c"]
  G --> UP["updates.cpp"]
  P --> T["Taskbar10.cpp"]
  P --> M["StartMenu.c"]
  P --> W["ep_weather_host.c"]
```

## Essayer
```bash
ep_setup.exe /uninstall
```
Aucune commande d'installation : on télécharge `ep_setup.exe` (ou `ep_setup_arm64.exe`) depuis les Releases et on le lance. La commande ci-dessus désinstalle.

## Coût et pièges
Gratuit, dons proposés. Demande une élévation administrateur et redémarre l'explorateur.
Certaines fonctions manquent selon la version de Windows ; chaque nouvelle build peut casser des correctifs.

## Ce que ce n'est pas
Pas un thème ni un réglage officiel : il modifie le comportement du shell.
Sans objet hors de Windows. 388 issues ouvertes au catalogue.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Hors sujet pour un travail data ou IA : c'est du confort de poste Windows, à n'installer que si la barre des tâches te gêne vraiment.

