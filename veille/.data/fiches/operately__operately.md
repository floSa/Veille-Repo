---
schema: 1
depot: operately/operately
source_readme_sha: 1ae8e7b1b8c0031c
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: freemium
maturite: utilisable
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: surveiller
---

# operately/operately

> **Plateforme de pilotage** d'entreprise reliant objectifs, projets et équipes, auto-hébergeable.

## Le problème
Les outils génériques laissent chaque équipe inventer son suivi d'objectifs et ses points d'avancement.

## Ce que ça fait vraiment
Suit objectifs et OKR liés aux projets, tâches, jalons et points réguliers.
Offre espaces d'équipe, forums, documents et gestion des droits.
Une CLI, une API et des compétences pour agents permettent de créer objectifs et comptes rendus.

## Comment c'est branché
```mermaid
flowchart TD
  F1["turboui/src"] --> B1["app/lib Elixir"]
  C1["cli/src"] --> B1
  C2["desktop/src-tauri"] --> F1
  B2["app/priv"] --> B1
  O1["Dockerfile.prod"] --> B1
  O2["docker-compose.yml"] --> O1
```

## Essayer
```bash
wget -q https://github.com/operately/operately/releases/latest/download/operately-single-host.tar.gz
tar -xf operately-single-host.tar.gz
cd operately
./install.sh
docker compose up --wait --detach
```

## Coût et pièges
Auto-hébergement avec Docker, ou offre SaaS à tarif forfaitaire. Le README annonce Apache 2.0 mais GitHub ne l'identifie pas, et un dossier `app/ee` existe.

## Ce que ce n'est pas
Pas un espace libre à la Notion : les processus sont imposés. Visé pour des équipes de 5 à 100 personnes.

## Alternatives
Monday.com, Asana et Notion sont comparés dans le README, sans dépôt nommé.

## Pour toi
Surveiller : l'accès par CLI et compétences d'agents est un bon cas d'intégration d'IA dans le suivi d'équipe.

