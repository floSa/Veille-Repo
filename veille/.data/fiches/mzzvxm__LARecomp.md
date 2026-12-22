---
schema: 1
depot: mzzvxm/LARecomp
source_readme_sha: bff1045c98b880ed
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [GPU]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# mzzvxm/LARecomp

> **Recompilation statique Windows de Midnight Club Los Angeles, pour possesseurs du jeu.**

## Le problème
Le jeu est bloqué sur Xbox 360 à 30 images par seconde, et le déblocage sous émulateur double sa vitesse.

## Ce que ça fait vraiment
Traduit le code PowerPC en C++ natif via le SDK ReXGlue. Alimente la simulation avec le temps d'image réel, ajoute un menu de réglages, un installateur d'ISO, l'import de sauvegardes et un chargeur de mods. Quelques défauts de rendu et de vidéos restent connus.

## Comment c'est branché
```mermaid
flowchart TD
  MAN["larecomp_manifest.toml"] --> MC["src/mc_engine"]
  CFG["larecomp_config.toml"] --> MC
  MC --> GPU["src/gpu"]
  GPU --> GFX["src/native_gfx"]
  GFX --> SHP["src/shaderpack"]
  SET["src/settings"] --> MC
```

## Essayer
```bash
git submodule update --init --recursive
cmake --preset win-amd64-relwithdebinfo .
cmake --build out/build/win-amd64-relwithdebinfo
```

## Coût et pièges
ReXGlue SDK 0.10.0, Clang, Ninja, CMake et les fichiers de ta copie du jeu. Le mainteneur n'autorise pas encore la réutilisation de ses fonctions.

## Ce que ce n'est pas
Ce n'est pas le jeu : aucune donnée du disque n'est fournie. Ce n'est pas un outil de recompilation générique.

## Alternatives
Aucune retenue : Xenia est cité comme émulateur, sans dépôt nommé.

## Pour toi
Ignorer, car c'est un portage de jeu sans licence ouverte, sans lien avec la data ou le MLOps.

