---
schema: 1
depot: pelican-eggs/eggs
source_readme_sha: f4352c969e127919
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [archivé, dernier commit ancien]
verdict: ignorer
---

# pelican-eggs/eggs

> **Recueil archivé de modèles JSON** pour installer des serveurs dans le panel Pelican.

## Le problème
Décrire à la main l'installation et le lancement de chaque serveur de jeu ou de service est répétitif.

## Ce que ça fait vraiment
Chaque dossier par catégorie contient un README et des fichiers `egg-*.json`.
Les scripts communs de `scripts/` gèrent téléchargement et extraction.
Le dépôt est passé en lecture seule à partir du 13 mai 2024.
Son contenu a été réparti dans des dépôts séparés par catégorie.

## Comment c'est branché
Schéma simplifié d'après le diagramme du code.
```mermaid
flowchart TD
  GE["game_eggs/steamcmd_servers"] --> SCR["scripts/"]
  MC["game_eggs/minecraft"] --> SCR
  BOT["bots/"] --> GEN["generic/"]
  DB["database/"] --> STO["storage/"]
  MON["monitoring/"] --> SOFT["software/"]
  SOFT --> SCR
```

## Essayer
```bash
# Aucune commande documentée dans le README.
```

## Coût et pièges
Gratuit (MIT), mais il faut un panel Pelican pour s'en servir.
Les tickets et contributions doivent aller vers les nouveaux dépôts.

## Ce que ce n'est pas
Pas la source à jour : c'est une archive.
Pas un serveur ni un panel, seulement des descriptions d'installation.

## Alternatives
- Les dépôts par catégorie (Games, Database, Monitoring, etc.) annoncés dans le README : ce sont eux qui sont maintenus.

## Pour toi
Ignorer : le dépôt est archivé et vise l'hébergement de jeux, sans valeur pour un profil data / IA.

