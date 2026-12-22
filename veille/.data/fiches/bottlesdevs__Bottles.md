---
schema: 1
depot: bottlesdevs/Bottles
source_readme_sha: ee6aea54eba0065e
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# bottlesdevs/Bottles

> **Gestionnaire d'environnements Wine pour lancer des logiciels Windows sous Linux.**

## Le problème
Configurer Wine à la main (versions, DLL, dépendances) par logiciel est pénible.
Une modification casse souvent les autres programmes.

## Ce que ça fait vraiment
Gère des « bouteilles » isolées, chacune avec sa configuration.
Installe dépendances et DLL, dont DXVK, puis lance les programmes via Wine ou umu.
Interface GTK et ligne de commande ; distribué avant tout en Flatpak.

## Comment c'est branché
```mermaid
flowchart TD
  GUI["views/bottle_details.py"] --> MGR["managers/manager.py"]
  CLI["cli/cli.py"] --> MGR
  MGR --> CFG["models/config.py"]
  MGR --> DEP["managers/dependency.py"]
  MGR --> EX["wine/executor.py"]
  EX --> WC["wine/winecommand.py"]
  EX --> UMU["umu/executor.py"]
```

## Essayer
```bash
flatpak run org.flatpak.Builder --install --install-deps-from=flathub --default-branch=master --force-clean build-dir build-aux/com.usebottles.bottles.Devel.json
flatpak run com.usebottles.bottles.Devel
```

## Coût et pièges
Flatpak nécessaire ; sauvegarde tes données avant une version expérimentale.
La version locale et celle de Flathub partagent le même dossier de données.

## Ce que ce n'est pas
Pas une machine virtuelle ni une garantie de compatibilité Windows.
Pas un outil pour macOS ou Windows.

## Alternatives
Aucune citée dans le README.

## Pour toi
Utile si ton poste Linux doit faire tourner un logiciel métier Windows ; sans rôle dans un pipeline data.

