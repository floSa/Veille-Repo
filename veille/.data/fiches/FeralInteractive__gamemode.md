---
schema: 1
depot: FeralInteractive/gamemode
source_readme_sha: e45ea9a6c46221db
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# FeralInteractive/gamemode

> **Démon Linux** qui applique temporairement des optimisations système quand un jeu le demande.

## Le problème
Les gouverneurs CPU économes d'Intel et AMD dégradent les performances en jeu.
Basculer les réglages à la main est fastidieux.

## Ce que ça fait vraiment
Ajuste gouverneur CPU, priorités d'entrée-sortie et de processus, mode de performance GPU, parcage de cœurs, inhibition de l'écran de veille et scripts.
Le jeu charge une bibliothèque qui contacte le démon ; la configuration vient de gamemode.ini.

## Comment c'est branché
```mermaid
flowchart TD
  R["gamemoderun"] --> L["client_loader.c"]
  L --> D["gamemode-dbus.c"]
  D --> C["gamemode-context.c"]
  INI["gamemode.ini"] --> CF["gamemode-config.c"]
  CF --> C
  C --> CPU["cpugovctl.c"]
  C --> GPU["gpuclockctl.c"]
```

## Essayer
```bash
git clone https://github.com/FeralInteractive/gamemode.git
cd gamemode
git checkout 1.8.2
./bootstrap.sh
gamemoded -t
```

## Coût et pièges
Gratuit ; des paquets existent sur de nombreuses distributions. Dépend de systemd et meson.
Les réglages GPU sont ignorés dans les fichiers de configuration du répertoire courant ou utilisateur.

## Ce que ce n'est pas
Pas un accélérateur miracle ni un outil Windows.
Les auteurs le présentent à l'origine comme une solution provisoire.

## Alternatives
non documenté dans le README.

## Pour toi
À ignorer : conçu pour le jeu ; pour de l'entraînement sur poste Linux, régler directement le gouverneur suffit généralement.

