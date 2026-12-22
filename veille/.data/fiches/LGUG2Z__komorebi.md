---
schema: 1
depot: LGUG2Z/komorebi
source_readme_sha: ba4bc6d665c3e6e3
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier, licence à clauses commerciales, mainteneur unique]
verdict: ignorer
---

# LGUG2Z/komorebi

> **Gestionnaire de fenêtres en mosaïque** pour Windows, piloté en ligne de commande.

## Le problème
Organiser beaucoup de fenêtres à la souris sous Windows fait perdre du temps.

## Ce que ça fait vraiment
Il étend le gestionnaire de fenêtres de Windows 10 et plus avec espaces de travail et dispositions.
La CLI `komorebic` se lie à des raccourcis via `whkd` ou AutoHotKey.
Des événements et messages sont exposés par sockets, pipes ou TCP.

## Comment c'est branché
```mermaid
flowchart TD
  WL["winevent_listener.rs"] --> PE["process_event.rs"]
  PE --> WM["window_manager.rs"]
  KC["komorebic/src/main.rs"] --> PC["process_command.rs"]
  PC --> WM
  WM --> MO["monitor.rs"]
  WM --> BM["border_manager"]
```

## Essayer
```powershell
komorebic.exe subscribe-socket <your socket name>
```
L'installation passe par scoop, winget ou les sources, sans commande dans le README.

## Coût et pièges
Usage au travail soumis à une licence commerciale payante ; redistribution interdite. Un message apparaît sur les appareils gérés par MDM.

## Ce que ce n'est pas
Pas un logiciel open source au sens habituel.
Rien pour Linux dans ce dépôt.

## Alternatives
- GlazeWM : autre gestionnaire en mosaïque pour Windows cité dans les remerciements.

## Pour toi
Ignorer au travail : la licence interdit l'usage professionnel sans abonnement.

