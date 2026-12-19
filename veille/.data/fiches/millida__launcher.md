---
schema: 1
depot: millida/launcher
source_readme_sha: 3190259052786b9e
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence copyleft, télémétrie, dépend d'un SaaS]
verdict: ignorer
---

# millida/launcher

> Lanceur Minecraft multiplateforme, gratuit, avec gestion d'instances, catalogue de mods et comptes optionnels.

## Le problème
Installer et gérer des instances Minecraft, des loaders, de Java et des mods demande beaucoup de manipulations manuelles.

## Ce que ça fait vraiment
Application Tauri 2 (cœur Rust, interface React) qui télécharge la bonne version de Java, installe jeu et loaders, parcourt un catalogue via Modrinth et CurseForge. Connexion Microsoft officielle ou simple pseudo. Les amis, skins, notes et l'hébergement passent par `api.millida.net`.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  A[Interface React] --> B[Cœur Rust Tauri 2]
  B --> C[Java + jeu + loaders]
  B --> D[Modrinth / CurseForge]
  B --> E[api.millida.net]
  B --> F[Connexion Microsoft]
```

## Essayer
```bash
curl -fsSL https://launcher-storage.millida.net/setup/install.sh | sh
flatpak install --user https://launcher-flatpak.millida.net/millida-launcher.flatpakref
```

## Coût et pièges
Gratuit, sans publicité. Télémétrie activée par défaut, désactivable dans les réglages. Les fonctions de compte et d'hébergement dépendent des serveurs de l'éditeur. Un fork doit changer de nom et d'identifiant Azure.

## Ce que ce n'est pas
Pas un produit Mojang ni Microsoft. Les builds tierces ne sont pas prises en charge. La licence GPL ne couvre pas la marque ni les services.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : lanceur de jeu grand public sans rapport avec un profil data, IA ou MLOps.

