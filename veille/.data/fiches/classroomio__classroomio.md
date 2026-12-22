---
schema: 1
depot: classroomio/classroomio
source_readme_sha: 7c7faff905d8f6f1
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [Docker, Node, clé d'API]
cout: freemium
maturite: utilisable
gouvernance: entreprise
alertes: [licence copyleft]
verdict: surveiller
---

# classroomio/classroomio

> **Plateforme de formation** auto-hébergeable pour clients, partenaires et employés, avec outils de création de cours.

## Le problème
Former des clients ou des équipes avec des documents dispersés ne permet ni suivi ni certification.

## Ce que ça fait vraiment
Monorepo avec tableau de bord SvelteKit et API Hono, PostgreSQL et Redis.
Il gère cours, cohortes, parcours, certificats, académies de marque, API REST, webhooks et serveur MCP.
Un tuteur IA et un assistant de rédaction s'activent avec une clé de fournisseur.

## Comment c'est branché
Schéma simplifié d'après le README, le diagramme fourni décrivant une architecture ancienne.
```mermaid
flowchart TD
  U["navigateur"] --> D["apps/dashboard"]
  D --> A["apps/api"]
  A --> P["PostgreSQL"]
  A --> R["Redis"]
  J["apps/jobs"] --> R
  A --> S["stockage S3"]
```

## Essayer
```bash
git clone https://github.com/classroomio/classroomio.git
cd classroomio
cp .env.example .env
./classroomio.sh start
```

## Coût et pièges
Docker requis ; l'assistant IA facture ta clé OpenAI, Google ou Anthropic.
Changer le mot de passe de démonstration (`admin@test.com`) et générer les secrets. SSO et token-auth demandent une `LICENSE_KEY`.

## Ce que ce n'est pas
Ce n'est pas entièrement libre : des fonctions Enterprise sont sous clé.
Zapier est annoncé, pas livré.

## Alternatives
Non documenté : le README ne nomme aucun concurrent.

## Pour toi
À surveiller si tu dois former des équipes à un produit data, car l'auto-hébergement et le serveur MCP sont utiles, mais l'AGPL et la licence payante pèsent.

