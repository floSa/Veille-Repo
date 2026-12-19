---
schema: 1
depot: openai/community-plugins
source_readme_sha: 502d09b943eefb87
ecrite_le: 2026-12-19
nature: liste
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# openai/community-plugins

> Catalogue communautaire de plugins pour Codex, installable comme marketplace Git, pour les utilisateurs de Codex.

## Le problème
Étendre Codex avec des compétences métier demande de trouver, vérifier et installer des plugins épars.

## Ce que ça fait vraiment
Le dépôt est une marketplace : `.agents/plugins/marketplace.json` liste les plugins, chacun dans `plugins/<nom>` avec son `.codex-plugin/plugin.json`. Y figurent Grafana Observability, ReviewOps, Local Review Workbench, React Native vers SwiftUI, Autodesk Fusion, Siemens NX, Physical Engineering et PCBA Engineering. Ajouter la marketplace n'installe rien : on installe plugin par plugin.

## Comment c'est branché
```mermaid
flowchart LR
  A[Codex] --> B[.agents/plugins/marketplace.json]
  B --> C[plugins/nom-du-plugin]
  C --> D[.codex-plugin/plugin.json]
  C --> E[README.md]
  F[tests/nom-du-plugin] --> C
```

## Essayer
```bash
codex plugin marketplace add openai/community-plugins \
  --ref main \
  --sparse .agents/plugins \
  --sparse plugins
codex plugin add grafana-observability@community-plugins
codex plugin marketplace upgrade community-plugins
```

## Coût et pièges
Nécessite Codex et, pour la plupart des plugins, Node.js 22.19+. Certains exigent des licences tierces (Autodesk, Siemens NX sous Windows). Les plugins déclarent des droits Read ou Write : à relire avant installation.

## Ce que ce n'est pas
Ce n'est pas un ensemble de plugins audités par OpenAI : le README dit de traiter chaque plugin comme du code que tu choisis d'exécuter. Les plugins d'ingénierie démarrent en mode fixture synthétique.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller : utile si tu utilises Codex (Grafana, revue de code), mais la plupart des plugins visent la CAO et l'ingénierie physique, loin d'un profil data / MLOps.

