---
schema: 1
depot: hyprwm/hyprland-plugins
source_readme_sha: 4587e5c4dee0b707
ecrite_le: 2026-12-22
nature: extension
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# hyprwm/hyprland-plugins

> **Extensions officielles du compositeur Hyprland**, pour personnaliser les fenêtres sous Linux.

## Le problème
Certaines fonctions visuelles, comme des barres de titre, ne sont pas dans le compositeur de base.

## Ce que ça fait vraiment
Plugins C++ : bordures supplémentaires, barres de titre, mise en évidence du focus, correctif de résolution pour CS:GO avec Vulkan.

## Comment c'est branché
```mermaid
flowchart TD
  H["hyprpm.toml"] --> C["CMakeLists.txt"]
  F["flake.nix"] --> C
  C --> B["hyprbars/main.cpp"]
  C --> O["borders-plus-plus/main.cpp"]
  C --> FO["hyprfocus/main.cpp"]
  B --> BD["barDeco.cpp"]
```

## Essayer
```bash
hyprpm update
hyprpm add https://github.com/hyprwm/hyprland-plugins
hyprpm enable <plugin-name>
```

## Coût et pièges
Il faut Hyprland. Seule l'installation par `hyprpm` est officiellement prise en charge ; les derniers commits exigent `hyprland-git`, sinon des erreurs de version.

## Ce que ce n'est pas
Pas utilisable avec un autre environnement graphique. Le README liste quatre plugins mais son exemple Nix cite `hyprexpo`, absent de la liste.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : personnalisation de bureau, sans effet sur le travail data.

