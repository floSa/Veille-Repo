---
schema: 1
depot: Tools-cx-app/meta-magic_mount-rs
source_readme_sha: f8f649e322d48aae
ecrite_le: 2026-12-22
nature: extension
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# Tools-cx-app/meta-magic_mount-rs

> Métamodule KernelSU et APatch qui applique des modifications Android sans toucher à la partition système.

## Le problème
Les modules Android rootés doivent modifier des fichiers système. Le faire sur la partition réelle est risqué et difficile à annuler.

## Ce que ça fait vraiment
Un binaire Rust lit `config.toml`, scanne les modules puis applique des montages bind ou magic avec prise en charge de SELinux.
Des marqueurs `.replace` et `.remove` remplacent ou masquent des dossiers. Des hooks Lua 5.4 permettent d'ignorer un module ou d'ajouter des montages.
Une interface web Vue (WebUI) pilote la configuration.

## Comment c'est branché
```mermaid
flowchart TD
  SH["module/metamount.sh"] --> MAIN["src/main.rs"]
  TOML["module/config.toml"] --> CFG["framework/config/mod.rs"]
  MAIN --> CFG
  MAIN --> SCAN["framework/scanner.rs"]
  SCAN --> MNT["framework/mount"]
  MNT --> PLAT["platform ksu.rs et selinux.rs"]
  APP["webui/src/App.vue"] --> MAIN
```

## Essayer
```bash
export ANDROID_NDK_HOME=<path/to/ndk>
export ANDROID_NDK_ROOT=$ANDROID_NDK_HOME
cargo xtask build
```

## Coût et pièges
Appareil rooté avec KernelSU ou APatch ; compiler demande Rust nightly, Android NDK, cargo-ndk et Node.js. Les anciens fichiers `custom` et `custom.lua` ne sont plus lus : il faut les convertir à la main.

## Ce que ce n'est pas
Ni un outil de root, ni un gestionnaire de modules. L'auteur annonce un rythme de mise à jour ralenti pour raison d'études, et le README est surtout en chinois.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : c'est de la personnalisation Android rootée, sans lien avec la data, l'IA ou le MLOps.

