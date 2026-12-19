---
schema: 1
depot: AienTech/dossier
source_readme_sha: 64a7c28119e52ea2
ecrite_le: 2026-12-19
nature: app
deploiement: docker
prerequis: [Docker, clé d'API]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# AienTech/dossier

> Outil auto-hébergé de recherche d'emploi : un profil, CV et lettre sur mesure, candidatures suivies.

## Le problème
Adapter CV et lettre à chaque offre, suivre ses candidatures et chercher des postes disperse le travail entre plusieurs outils.

## Ce que ça fait vraiment
Un profil unique alimente la rédaction d'un CV et d'une lettre pour chaque offre, avec les écarts signalés plutôt qu'inventés. Il agrège des portails d'emploi, suit les candidatures sur un tableau, exporte en PDF, et se connecte optionnellement à Gmail, Google Agenda et à Claude via MCP. Le modèle est au choix : Ollama ou LM Studio en local, ou une API hébergée.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  U["Navigateur"] --> APP["Dossier (un seul processus)"]
  APP --> DB[("PostgreSQL ou SQLite")]
  APP --> LLM["Modèle : Ollama, LM Studio ou API"]
  APP --> JOBS["Portails d'emploi"]
  APP --> PDF["Rendu PDF (Chromium)"]
```

## Essayer
```bash
mkdir ~/dossier && cd ~/dossier
curl -fsSL -o compose.yml https://raw.githubusercontent.com/AienTech/dossier/main/compose.production.yml
docker run --rm -it ghcr.io/aientech/dossier hash-password
docker compose up -d
```

## Coût et pièges
Environ 2 Go de mémoire et image d'environ 1,7 Go. Un modèle hébergé reçoit ton profil et les offres. Les API d'emploi (JSearch, Adzuna) peuvent demander leurs propres clés.

## Ce que ce n'est pas
Pas multi-utilisateur : un seul mot de passe, une seule instance par base. Interface en anglais, pour ordinateur uniquement.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer dans une veille data, IA ou MLOps : outil personnel de recherche d'emploi sans lien avec ton métier, même s'il est propre et auto-hébergeable.

