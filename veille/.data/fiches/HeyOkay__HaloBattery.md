---
schema: 1
depot: HeyOkay/HaloBattery
source_readme_sha: ae9941fb0006c2bf
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# HeyOkay/HaloBattery

> Application Windows qui affiche dans la zone de notification la batterie de la souris, du clavier et du casque.

## Le problème
Le niveau de batterie des périphériques sans fil est enfermé dans les logiciels propres à chaque fabricant.

## Ce que ça fait vraiment
Un anneau par appareil dans la barre d'état : orange de 21 à 30 %, rouge sous le seuil (20 % par défaut), animation de charge. Lecture directe via récepteur 2,4 GHz, câble USB ou Bluetooth, sans logiciel du fabricant. Alerte réglable par appareil, 12 langues. Écrit en C# (NativeAOT).

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A["Récepteur / USB / Bluetooth"] --> B["Processus natif HaloBattery.exe"]
  B --> C["Icônes de la barre d'état"]
  B --> D["Réglages WinUI 3 (processus enfant)"]
  B --> E["diagnostics.txt"]
```

## Essayer
Installer `HaloBattery-<version>-setup.exe` depuis les Releases, ou extraire le ZIP portable puis lancer `HaloBattery.exe`. Aucune ligne de commande documentée.

## Coût et pièges
Gratuit. Windows 10/11 x64 uniquement. Il faut fermer Synapse, G HUB et autres outils qui monopolisent le récepteur. Le rapport de diagnostic contient adresses MAC et numéros de série : à masquer avant de le poster.

## Ce que ce n'est pas
Pas multiplateforme (ni Linux ni macOS). Tous les appareils ne sont pas pris en charge : les protocoles viennent de projets ouverts et de captures de la communauté.

## Alternatives
Les logiciels des fabricants (Synapse, G HUB) que cet outil remplace.

## Pour toi
À ignorer : utilitaire de bureau Windows sans rapport avec la data, l'IA ou le MLOps.

